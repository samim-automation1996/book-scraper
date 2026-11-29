# Book Scraper

A Python web scraper that collects book data from [Books to Scrape](https://books.toscrape.com) and exports it to CSV and Excel.

## Features
- Scrapes all 50 catalogue pages (1,000 books)
- Extracts title, price and star rating (1-5)
- Saves clean UTF-8 data to `books.csv`
- Converts the data to `books.xlsx` for easy use in Excel

## Requirements
- Python 3
- requests
- beautifulsoup4
- openpyxl

Install with:

    pip install requests beautifulsoup4 openpyxl

## Usage

    python scraper.py     # creates books.csv
    python to_excel.py    # creates books.xlsx

## Output
| Name | Price | Rating |
|------|-------|--------|
| A Light in the Attic | £51.77 | 3 |
| Tipping the Velvet | £53.74 | 1 |

## Customization
I build custom scrapers and data-automation scripts. Need data from a website exported to CSV or Excel? Get in touch via GitHub.
