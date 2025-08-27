This is a comprehensive technical review for your project to collect meeting minutes and speech data from the Jeonju City Council and Jeonbuk Provincial Council websites.

---

### a. Overall Feasibility Assessment

This project is **technically feasible**. Web scraping is a well-established technique for data collection.

**Expected Difficulty Level: Medium.**
The primary challenges will stem from:
1.  **Dynamic Content:** Websites often load content using JavaScript, requiring more advanced scraping techniques.
2.  **Diverse Document Formats:** Handling HTML is straightforward, but extracting text from PDF and especially HWP (Hangul Word Processor) files introduces significant complexity.
3.  **Website Structure Volatility:** Minor changes to the target websites' HTML structure can break the scraper, requiring ongoing maintenance.

### b. Recommended Technology Stack

*   **Programming Language:** **Python**
    *   **Reason:** Python is the de facto standard for web scraping, data processing, and NLP due to its rich ecosystem of libraries, readability, and strong community support.

*   **Key Libraries:**
    *   **Web Crawling & Scraping:**
        *   **`requests`**: For making HTTP requests to fetch web page content. It's lightweight and efficient for static content.
        *   **`BeautifulSoup4` (bs4)**: For parsing HTML and XML documents. It provides a Pythonic way to navigate, search, and modify the parse tree.
        *   **`Selenium`**: **Crucial for dynamic content.** While `requests` and `BeautifulSoup` are excellent for static HTML, many modern websites load content dynamically using JavaScript. `Selenium` automates a real browser (e.g., Chrome, Firefox) to render the page, allowing you to interact with elements and scrape content that appears after JavaScript execution.
            *   **Why not just Requests + BeautifulSoup?** If the target content (e.g., meeting lists, speech text) is loaded via AJAX calls or JavaScript rendering *after* the initial page load, `requests` will only get the initial HTML, missing the dynamic content. `Selenium` simulates a user browsing the page, ensuring all dynamic content is loaded before scraping.
        *   **`Scrapy` (Optional, for scalability):** A powerful, high-level web crawling framework. If the project scales significantly or requires advanced features like distributed crawling, built-in pipelines, and robust error handling, `Scrapy` is an excellent choice. For this initial scope, `requests` + `BeautifulSoup` + `Selenium` might suffice.
    *   **Data Processing:**
        *   **`pandas`**: For efficient data manipulation, cleaning, and transformation. It's invaluable for structuring the scraped data into DataFrames before saving to the database.
    *   **Database Interaction:**
        *   **`SQLAlchemy`**: A powerful SQL toolkit and Object Relational Mapper (ORM). It allows you to interact with various databases (PostgreSQL, SQLite, etc.) using Python objects, abstracting away raw SQL queries and making database operations more robust and maintainable.
        *   **`psycopg2` (for PostgreSQL) / `sqlite3` (built-in for SQLite):** The specific database drivers. `SQLAlchemy` uses these under the hood.
    *   **Document Parsing (Critical):**
        *   **`pdfminer.six` or `PyPDF2`**: For extracting text from PDF documents. These libraries can parse PDF structures and extract textual content.
        *   **`python-hwp` or `hwp5`**: For parsing HWP files. These are community-driven libraries that attempt to reverse-engineer the HWP format. **Be aware: HWP parsing is notoriously difficult and these libraries may have limitations or require specific system dependencies.** (More details in Challenges section).

*   **Database:** **PostgreSQL**
    *   **Reason:** PostgreSQL is a robust, open-source relational database known for its reliability, feature richness, and scalability. It supports complex queries, JSONB (for semi-structured data if needed), and has excellent support for full-text search, which can be beneficial for future NLP analysis. While SQLite is good for prototyping, PostgreSQL is better suited for a production-ready system that will store and serve data for NLP.

### c. Step-by-Step Implementation Plan

1.  **Initial Website Analysis & PoC (Proof of Concept):**
    *   **Analyze Website Structure:** Manually inspect the HTML structure of both list and detail pages using browser developer tools (Inspect Element). Identify unique CSS selectors or XPath expressions for meeting titles, dates, speaker names, speech content, and document links.
    *   **Inspect Network Requests:** Use the browser's Network tab to identify any AJAX calls or form submissions that load dynamic content. This will determine if `Selenium` is strictly necessary or if `requests` can mimic the calls.
    *   **Check `robots.txt`:** Verify the `robots.txt` file on both domains (`https://council.jeonju.go.kr/robots.txt`, `https://council.jbdc.go.kr/robots.txt`) to understand allowed/disallowed crawling paths.
    *   **Develop Minimal PoC:** Write small, isolated scripts to fetch a single list page and a single detail page from each council, demonstrating basic content extraction.

2.  **Crawler Development (List Pages):**
    *   **Pagination Logic:** Implement logic to navigate through all pages of meeting lists. This might involve clicking "Next" buttons (Selenium) or constructing URLs with page numbers (requests).
    *   **Meeting URL Extraction:** Extract the URL for each individual meeting's detail page, along with basic metadata (e.g., meeting date, title) from the list pages.
    *   **Store URLs:** Save the extracted detail page URLs to a temporary queue or file to be processed by the detail page scraper.

3.  **Scraper Development (Detail Pages):**
    *   **Fetch Detail Content:** For each meeting URL, fetch the content. Use `Selenium` if the content is dynamically loaded.
    *   **Speaker & Speech Extraction:** Parse the detail page to extract speaker names, their affiliations (if available), and the corresponding speech text.
    *   **Document Download & Parsing:**
        *   Identify links to attached documents (PDF, HWP).
        *   Download these files.
        *   Implement logic to call the appropriate document parsing library (`pdfminer.six`, `python-hwp`) to extract text from these files.
        *   Integrate the extracted text into the main speech content.

4.  **Data Parsing and Cleaning Logic:**
    *   **Text Normalization:** Remove extraneous whitespace, special characters, and standardize line breaks from extracted speech text.
    *   **Data Type Conversion:** Convert dates to a consistent format (e.g., `YYYY-MM-DD`).
    *   **Missing Data Handling:** Implement strategies for handling cases where certain data points (e.g., speaker affiliation) might be missing.

5.  **Database Schema Design:**
    *   Design the relational database schema (as detailed in section e) to store the scraped data efficiently.

6.  **Database Interaction Implementation:**
    *   **Connection:** Establish a connection to the PostgreSQL database using `SQLAlchemy`.
    *   **Table Creation:** Write scripts to create the defined tables if they don't exist.
    *   **Data Insertion:** Implement logic to insert the cleaned and structured data into the appropriate tables. Use `SQLAlchemy`'s ORM capabilities for robust insertion and update operations.
    *   **Idempotency:** Design the insertion process to be idempotent (i.e., running the scraper multiple times doesn't create duplicate entries for the same meeting/speech). This can be achieved by checking for existing records based on unique identifiers (e.g., `meeting_url`).

7.  **Error Handling, Logging & Monitoring:**
    *   Implement comprehensive `try-except` blocks for network errors, parsing failures, and file I/O issues.
    *   Use Python's `logging` module to record the scraping process, errors, and warnings.
    *   Consider basic monitoring (e.g., number of pages scraped, number of errors) to track scraper health.

8.  **Scheduling (Optional, for ongoing updates):**
    *   If periodic updates are required, use a scheduler like `APScheduler` (Python library) or system-level `cron` jobs (Linux) / Task Scheduler (Windows) to run the scraper at defined intervals.

### d. Key Challenges & Mitigation Strategies

1.  **Handling Various Document Formats (HTML, PDF, HWP):**
    *   **HTML:**
        *   **Strategy:** Use `BeautifulSoup4` with robust CSS selectors or XPath expressions.
        *   **Mitigation:** Prioritize well-structured HTML.
    *   **PDF:**
        *   **Strategy:** Download the PDF file. Use `pdfminer.six` or `PyPDF2` to extract text.
        *   **Mitigation:** Be prepared for variations in PDF structure (e.g., scanned PDFs, PDFs with complex layouts). For scanned PDFs, Optical Character Recognition (OCR) tools (like Tesseract, or cloud-based OCR services like Google Cloud Vision API) might be necessary, adding significant complexity and potential cost.
    *   **HWP (Hangul Word Processor):** **This is the most significant technical hurdle.** HWP is a proprietary format primarily used in Korea.
        *   **Strategy:**
            1.  **Python Libraries (`python-hwp`, `hwp5`):** These libraries are based on reverse engineering. They might work for simpler HWP files but can struggle with complex layouts, embedded objects, or newer HWP versions. Their reliability needs thorough testing.
            2.  **External Tools/APIs (Most Reliable):**
                *   **Hancom Office SDK/API:** If Hancom (the creator of HWP) provides an official SDK or API for text extraction, this would be the most reliable but likely comes with licensing costs.
                *   **Cloud Conversion Services:** Some Korean cloud providers or specialized services might offer HWP to text/PDF conversion APIs. This offloads the complexity but introduces dependency and cost.
                *   **Headless Hancom Office (Complex):** A highly complex approach involves setting up a virtual machine (e.g., Linux with Wine) and installing a headless version of Hancom Office, then automating the conversion process via scripting. This is resource-intensive and fragile.
        *   **Mitigation:**
            *   **Prioritize:** Focus on HTML and PDF first, as they are more manageable.
            *   **Evaluate HWP Necessity:** Determine how critical HWP content is for your NLP analysis. If it's a small percentage or less critical, consider a manual or semi-manual process for these files as a fallback.
            *   **Research & Testing:** Thoroughly research and test the capabilities of `python-hwp`/`hwp5` with a diverse set of HWP files from the target sites.
            *   **Budget for External Solutions:** If HWP content is crucial, budget for potential external API costs or significant development time for complex local solutions.

2.  **Dynamic Websites (JavaScript):**
    *   **Strategy:** Use `Selenium` with a headless browser (e.g., `webdriver_manager` to manage browser drivers, `selenium.webdriver.ChromeOptions` for headless mode). This ensures the page fully renders before scraping.
    *   **Mitigation:** For performance, after initial analysis, try to identify the specific AJAX requests that load the data. If possible, replicate these requests directly using `requests` (e.g., by sending POST requests with appropriate payloads and headers). This avoids the overhead of a full browser, but requires deeper network analysis.

3.  **Website Structure Changes:**
    *   **Strategy:**
        *   **Robust Selectors:** Use more general and stable CSS selectors or XPath expressions (e.g., targeting `id` attributes or unique class names that are less likely to change, or relative paths).
        *   **Modular Design:** Encapsulate scraping logic for each website and each type of page (list vs. detail) into separate, well-defined functions or classes.
        *   **Error Handling:** Implement specific error handling for `ElementNotFoundException` (Selenium) or `AttributeError` (BeautifulSoup) to quickly identify when selectors break.
    *   **Mitigation:**
        *   **Regular Testing:** Implement automated tests for the scraper to detect breakage quickly.
        *   **Monitoring & Alerts:** Set up monitoring for scraping failures and configure alerts (e.g., email, Slack) to notify you when the scraper breaks.
        *   **Version Control:** Keep the scraping code under version control to easily revert to working versions.

4.  **Legal and Ethical Considerations:**
    *   **`robots.txt` Compliance:** Always check and strictly adhere to the rules specified in the `robots.txt` file of both websites. This file dictates which parts of the site crawlers are allowed or disallowed to access.
    *   **Terms of Service (ToS):** Review the websites' terms of service or legal notices for any explicit prohibitions against automated data collection or scraping. While government websites are generally more open, it's good practice.
    *   **Rate Limiting & Politeness:**
        *   **Strategy:** Implement delays (`time.sleep()`) between requests to avoid overwhelming the server. Start with a conservative delay (e.g., 1-5 seconds) and adjust as needed.
        *   **User-Agent:** Set a custom, identifiable `User-Agent` string in your requests (e.g., `Mozilla/5.0 (compatible; YourProjectName/1.0; +your_email@example.com)`). This helps administrators identify your scraper if they notice unusual traffic.
    *   **Data Usage:** Ensure the collected data is used only for the stated purpose (NLP analysis) and in compliance with any data privacy regulations.
    *   **Mitigation:** Be prepared to pause or modify your scraping activities if contacted by the website administrators.

### e. Recommended Database Schema

Here's a simple and logical table structure for storing the data in PostgreSQL:

```sql
-- Table to store information about the councils
CREATE TABLE councils (
    council_id SERIAL PRIMARY KEY, -- Unique ID for each council (e.g., 1 for Jeonju, 2 for Jeonbuk)
    council_name VARCHAR(255) NOT NULL, -- Name of the council (e.g., 'Jeonju City Council', 'Jeonbuk Provincial Council')
    base_url VARCHAR(255) NOT NULL, -- Base URL of the council's meeting minutes page
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Table to store information about each meeting
CREATE TABLE meetings (
    meeting_id SERIAL PRIMARY KEY, -- Unique ID for each meeting
    council_id INTEGER NOT NULL REFERENCES councils(council_id), -- Foreign key to councils table
    meeting_date DATE NOT NULL, -- Date of the meeting
    meeting_title VARCHAR(500) NOT NULL, -- Title/name of the meeting
    meeting_url VARCHAR(1000) UNIQUE NOT NULL, -- URL to the detail page of the meeting (unique to prevent duplicates)
    scraped_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP, -- Timestamp when the meeting data was last scraped
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Table to store individual speeches within meetings
CREATE TABLE speeches (
    speech_id SERIAL PRIMARY KEY, -- Unique ID for each speech
    meeting_id INTEGER NOT NULL REFERENCES meetings(meeting_id), -- Foreign key to meetings table
    speaker_name VARCHAR(255) NOT NULL, -- Name of the speaker
    speaker_affiliation VARCHAR(255), -- Affiliation or position of the speaker (e.g., '의원', '시장') - NULLABLE
    speech_text TEXT NOT NULL, -- The full text of the speech
    speech_order INTEGER, -- Order of the speech within the meeting (useful for reconstruction) - NULLABLE
    source_document_type VARCHAR(50), -- Type of the source document (e.g., 'HTML', 'PDF', 'HWP') - NULLABLE
    source_document_url VARCHAR(1000), -- URL to the original document (if applicable, e.g., PDF/HWP attachment) - NULLABLE
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Indexes for performance
CREATE INDEX idx_meetings_council_id ON meetings(council_id);
CREATE INDEX idx_meetings_meeting_date ON meetings(meeting_date);
CREATE INDEX idx_speeches_meeting_id ON speeches(meeting_id);
CREATE INDEX idx_speeches_speaker_name ON speeches(speaker_name);
```

**Explanation of Columns:**

*   **`councils` Table:** Stores static information about the two councils.
    *   `council_id`: Primary key.
    *   `council_name`: Full name of the council.
    *   `base_url`: The root URL for their meeting minutes section.
*   **`meetings` Table:** Stores metadata for each unique meeting.
    *   `meeting_id`: Primary key.
    *   `council_id`: Foreign key linking to the `councils` table.
    *   `meeting_date`: Date of the meeting.
    *   `meeting_title`: Title of the meeting.
    *   `meeting_url`: The unique URL to the meeting's detail page. This should be used to prevent duplicate entries.
    *   `scraped_at`: Timestamp of when this meeting's data was last successfully scraped.
*   **`speeches` Table:** Stores the actual speech content and speaker information.
    *   `speech_id`: Primary key.
    *   `meeting_id`: Foreign key linking to the `meetings` table.
    *   `speaker_name`: Name of the individual who gave the speech.
    *   `speaker_affiliation`: Optional, but useful for NLP (e.g., '의원' - council member, '시장' - mayor).
    *   `speech_text`: The core content, the full text of the speech.
    *   `speech_order`: Useful if speeches within a meeting have a defined order.
    *   `source_document_type`: Indicates if the speech came from HTML, PDF, or HWP.
    *   `source_document_url`: If the speech was extracted from an attached document, this stores the URL to that document.

This schema provides a solid foundation for collecting and analyzing the data. Remember to implement proper indexing for frequently queried columns to ensure good performance for your NLP tasks.