# flipkart-phone-web-scraping
Python web scraping project that extracts phone product data (price, rating, brand, specs) from Flipkart using BeautifulSoup, Requests, and Regex, with data cleaning and structuring in Pandas.
# Flipkart Phone Web Scraping and Data Extraction using Python

## Overview
This project is a Python-based web scraping pipeline that extracts real-time product data for mobile phones listed on Flipkart.com. It demonstrates end-to-end data collection, including bypassing bot detection with custom HTTP headers, parsing HTML with BeautifulSoup, handling pagination across multiple pages, and using Regular Expressions (Regex) to extract structured attributes from unstructured product descriptions. The final dataset is cleaned, transformed, and exported as a CSV file ready for analysis.

## Objective
To build an automated data extraction tool that collects product name, price, rating, number of ratings and reviews, brand, processor, RAM, ROM, battery capacity, display size, and camera specifications from Flipkart search results, and structure this data into a clean, analysis-ready format using Python.

## Key Skills Demonstrated
- Web Scraping
- Python Programming
- HTTP Requests and Headers
- HTML Parsing
- Data Extraction
- Regular Expressions (Regex)
- Data Cleaning
- Data Wrangling
- Pandas
- NumPy
- Exploratory Data Analysis (EDA) Preparation
- Automation
- CSV Data Export

## Tools and Technologies
| Category | Tools/Libraries |
|---|---|
| Programming Language | Python |
| Web Scraping | Requests, BeautifulSoup (bs4) |
| Browser Automation | Selenium |
| Data Handling | Pandas, NumPy |
| Text Processing | Regular Expressions (re) |
| Development Environment | Jupyter Notebook |

## Project Workflow
1. **Sending HTTP Requests**: Used the `requests` library with custom User-Agent headers to bypass Flipkart's bot detection and successfully retrieve page content (HTTP 200 response).
2. **Parsing HTML Content**: Used BeautifulSoup to parse raw HTML and locate product elements using class-based selectors.
3. **Extracting Product Attributes**: Extracted product name, price, rating, and number of ratings/reviews for each listed phone.
4. **Handling Pagination**: Automated data collection across 10 search result pages using a loop, capturing execution time per page.
5. **Data Structuring**: Compiled extracted data into a structured Pandas DataFrame.
6. **Data Cleaning**: Converted price and rating fields from string to numeric (float) data types by removing currency symbols and formatting characters.
7. **Feature Extraction using Regex**: Applied regular expressions to extract Brand, Processor, RAM, ROM, Battery Capacity, Display Size, and Camera specifications from unstructured product feature text.
8. **Data Export**: Exported the final cleaned and structured dataset to a CSV file for further analysis.

## Dataset Output
The final structured dataset (`Flipkart Phones.csv`) contains the following columns:
`Brand`, `Product_name`, `Processor`, `RAM`, `ROM`, `Battery`, `Display_Size`, `Camera`, `No_of_ratings`, `No_of_reviews`, `Rating`, `Price`

## How to Run
1. Clone this repository:
   ```
   git clone https://github.com/basit077/flipkart-phone-web-scraping.git
   ```
2. Install required dependencies:
   ```
   pip install numpy pandas matplotlib seaborn requests beautifulsoup4 selenium
   ```
3. Open the notebook:
   ```
   jupyter notebook Web_Scraping.ipynb
   ```
4. Run all cells to scrape data and generate the output CSV file.

## Project Structure
```
flipkart-phone-web-scraping/
│
├── Web_Scraping.ipynb        # Main Jupyter Notebook with full scraping and data cleaning code
├── Flipkart Phones.csv       # Extracted and cleaned dataset (generated after running notebook)
└── README.md                 # Project documentation
```

## Key Learnings
- Understanding how User-Agent headers help bypass basic anti-scraping measures.
- Writing robust regex patterns to extract structured information from inconsistent text data.
- Handling missing or unavailable data fields gracefully during extraction.
- Automating multi-page data collection while tracking performance (execution time per page).
- Cleaning and converting scraped text data into proper numeric data types for analysis.

## Future Improvements
- Add error handling and retry logic for failed requests.
- Store extracted data directly into a database (SQL) instead of CSV.
- Build a Power BI or Tableau dashboard on top of the extracted dataset for price and specification analysis.
- Extend scraping to multiple product categories.

## Author
**Peerzadha Abdul Basit**
Data Science Trainee | Python | SQL | Power BI
[LinkedIn](https://www.linkedin.com/in/peerzadha-abdul-basit) | [GitHub](https://github.com/basit077)

## Disclaimer
This project was built for educational purposes to demonstrate web scraping and data extraction skills. Web scraping should always be done in compliance with a website's Terms of Service and robots.txt policy.
