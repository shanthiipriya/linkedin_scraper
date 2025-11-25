# LinkedIn Scraper and Parser Project

This project provides a Streamlit web application and supporting scripts to search, scrape, parse, and analyze LinkedIn posts for marketing and research purposes.

## Features

- Search LinkedIn posts by event keywords, companies, or specific post URLs via SerpAPI-powered Google search.
- Fetch LinkedIn post HTML content using ScrapingBee API or local scraper.
- Parse LinkedIn post HTML to extract metadata such as author, likes, comments, content, images, and posting date.
- Interactive filtering by company, date range, and more.
- Export results to JSON and Excel files.
- Batch scraping and parsing utilities for offline analysis.

## Getting Started

### Prerequisites

- Python 3.7+
- Pip (Python package manager)

### Installation

1. Clone the repository:

   ```bash
   git clone <your-repo-url>
   cd final
   ```

2. (Optional) Create and activate a virtual environment:

   ```bash
   python -m venv env
   source env/bin/activate  # On Windows: env\Scripts\activate
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

### Environment Variables

Set your API keys as environment variables or enter them in the Streamlit sidebar:

- `SERPAPI_KEY` - API key for SerpAPI (Google search API)
- `SCRAPINGBEE_KEY` - API key for ScrapingBee (web scraping with JS rendering)

### Running the Application

Start the Streamlit app:

```bash
streamlit run app_streamlit.py
```

### Project Structure

- `app_streamlit.py`: Main Streamlit application.
- `scraper.py`: Fetches LinkedIn post HTML using ScrapingBee.
- `parse_linkedin_post.py`: Parses LinkedIn post HTML into structured data.
- `linkedin_batch_parse_and_save.py`: Batch processing scripts for LinkedIn data.
- `run_pipeline.py`: Orchestration of scraping and parsing pipeline.
- `html_pages/`: Sample or cached HTML pages (ignored in git).
- `html_temp/`: Temporary HTML storage (ignored in git).
- `parsed_jsons/`: Parsed JSON outputs (ignored in git).

### Notes

- Make sure to keep your API keys secure and do not commit them to the repository.
- Output files like Excel and JSON combined files are excluded from version control via `.gitignore`.

## License

Specify license information here if applicable.
