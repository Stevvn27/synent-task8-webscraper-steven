# synent-task8-webscraper-steven
# Web Scraper

A Python web scraping utility built for **Task 8** of the **Synent Technologies Python Development Internship**. This tool retrieves data from target web pages, extracts structured fields, and exports the results into clean **CSV** and **JSON** formats.

## Project Overview
The goal of this task is to demonstrate HTTP requests, HTML parsing, data extraction, structured file exporting (`csv` and `json`), and resilient error handling for network or parsing issues.

## Features
- **HTTP Page Retrieval:** Fetches target web pages using `requests` with status code validation.
- **HTML Parsing & Extraction:** Parses HTML content using `BeautifulSoup` to extract structured records (such as quotes, authors, tags, or item fields).
- **Multi-Format Export:** Saves extracted data cleanly into both `scraped_quotes.csv` and `scraped_quotes.json` (or your target output filenames).
- **Graceful Error Handling:** Handles connection errors, timeouts, missing HTML elements, and file write issues without crashing.

## Tech Stack
- **Language:** Python 3.x
- **Libraries:** `requests`, `beautifulsoup4`
- **Standard Modules:** `csv`, `json`
## How to Run
1. Download or clone the repository.
2. Run the script in your terminal:
   ```bash
   python web_scraper.py

## Project Structure
```text
synent-task8-webscraper-steven/
├── web_scraper.py       # Main web scraping and export script
├── scraped_quotes.csv   # Exported CSV dataset
├── scraped_quotes.json  # Exported JSON dataset
└── README.md            # Project documentation
