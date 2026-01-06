# Maryland State Employees Scraper

![OpenTheBooks Logo](https://www.openthebooks.com/cms/images/layout/homepage/logo-2025.png)

## Project
A Python scraper for extracting Maryland public employee salary data from OpenTheBooks
. 

### Features

- **Scrapes Year, Employer, Name, Title, Annual Wages, and Source**.

- Filters data for **2024** and salaries **≥ $100,000**.

- Handles dynamic content using Playwright.

- Exports results to **csv**.

## Main Libraries

This project uses the following main Python libraries:

- cloudscraper:	Bypass Cloudflare protections and fetch HTML pages
- beautifulsoup4:	Parse and extract data from HTML pages
- pandas:	Process and export the data to CSV

## Notes

This site uses dynamic JavaScript, so a headless browser is required.

Be respectful of the website’s terms of service and robots.txt.

Large datasets may take a few minutes to load due to pagination.
