```markdown
# Web Scraping Screener.in Data

This notebook demonstrates how to scrape company data from Screener.in using Python. It leverages libraries like `requests`, `BeautifulSoup`, `pandas`, and `concurrent.futures` for efficient data extraction.

## 1. Importing Libraries and Setup

First, we import all the necessary libraries and apply some initial configurations.

```python
import requests
import asyncio
import aiohttp
import nest_asyncio
import pandas as pd
from bs4 import BeautifulSoup

from tqdm import tqdm
import re
import regex
import urllib

from concurrent.futures import ThreadPoolExecutor
import time
from datetime import datetime, timedelta

# Apply nest_asyncio to allow running asyncio within a Jupyter environment
nest_asyncio.apply()
# Enable tqdm for pandas operations for progress visualization
tqdm.pandas()

# Helper function to get current date and time in a specific format
def date_time(): return (datetime.utcnow() + timedelta(hours=5, minutes=30)).strftime('%Y-%m-%d_%H-%M-%S')
```

## 2. Setting up Request Headers and Cookies

To interact with websites, especially those with security measures, it's often necessary to provide appropriate headers and cookies. This section defines a `csrftoken` and a set of `headers` that mimic a browser's request.

```python
cookies = {
    'csrftoken': 'tRioYPlexxgMUTLFah4CDSKtKpa3HPOM',
}

headers = {
    'accept': 'text/html,application/xhtml+xml,application/xml;q=0.9,image/avif,image/webp,image/apng,*/*;q=0.8,application/signed-exchange;v=b3;q=0.7',
    'accept-language': 'en-US,en;q=0.9,en-IN;q=0.8,ta;q=0.7',
    'priority': 'u=0, i',
    'sec-ch-ua': '"Not(A:Brand";v="99", "Microsoft Edge";v="133", "Chromium";v="133"',
    'sec-ch-ua-mobile': '?0',
    'sec-ch-ua-platform': '"Windows"',
    'sec-fetch-dest': 'document',
    'sec-fetch-mode': 'navigate',
    'sec-fetch-site': 'none',
    'sec-fetch-user': '?1',
    'upgrade-insecure-requests': '1',
    'user-agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/133.0.0.0 Safari/537.36 Edg/133.0.0.0',
    # 'cookie': 'csrftoken=tRioYPlexxgMUTLFah4CDSKtKpa3HPOM',
}

# Example of making a GET request (this cell is for demonstration and not directly used in the scraping function below)
# response = requests.get('https://www.screener.in/company/SWIGGY/consolidated/', cookies=cookies, headers=headers)
```

## 3. Installing `cloudscraper` (Optional but Recommended)

For websites that employ more sophisticated anti-scraping mechanisms (like JavaScript challenges), `cloudscraper` can be a useful tool. It's designed to bypass these protections.

```bash
pip install cloudscraper
```

```python
import cloudscraper
# Create a cloudscraper instance
scraper = cloudscraper.create_scraper()
```

## 4. Defining the Scraping Function

This function `screener_fetch_fun` takes a company URL as input, fetches its data from Screener.in using a scraping API, parses the HTML content using `BeautifulSoup`, and extracts key company information such as title, ratios, and links.

```python
def screener_fetch_fun(url):
    """
    Fetches and parses company data from a given Screener.in URL.

    Args:
        url (str): The URL of the company page on Screener.in.

    Returns:
        dict: A dictionary containing extracted company data or an empty dict if an error occurs.
    """
    try:
        # Using a scraping API to fetch the content
        response = requests.get(f'https://scraper.api.airforce/scrape?url={url}', cookies=cookies, headers=headers)
        soup = BeautifulSoup(response.text, 'lxml')
        div_tag = soup.find('div', id="top")

        result = {}
        # Extracting company title
        title = div_tag.find('h1').text
        result['title'] = title

        # Extracting company ratios
        for span in div_tag.find('div', class_="company-ratios").find_all('li'):
              name = span.find('span', class_="name").text.strip().replace('\n', '').replace('  ', '')
              value = span.find('span', class_="value").text.strip().replace('\n', '').replace('  ', '')
              result[name]=value

        # Extracting company links (BSE, NSE, website)
        for i in [i['href'] for i in div_tag.find('div', class_='company-links show-from-tablet-landscape').find_all('a')]:
            if 'bse' in i:
                result['BSE']= i
            elif 'nse' in i:
                result['NSE']=i
            else:
                result['website']=i
        result['url'] = url
        return result
    except Exception as e:
        print(f"Error processing URL {url}: {e}")
        return {'url': url} # Return at least the URL even if scraping fails
```

## 5. Loading Input Data

We load a list of company URLs from an Excel file. This file is assumed to be in a Google Drive path.

```python
# Assuming the Excel file is located in Google Drive
input_df = pd.read_excel('/content/drive/MyDrive/Company Projects/screener/data/main_page_all_companies_from_screener.in_screen_07-03-2025.xlsx')
```

## 6. Data Cleaning and Preparation

Before scraping, it's good practice to clean the input data, such as removing duplicate URLs.

```python
# Remove duplicate URLs to avoid redundant scraping
input_df = input_df.drop_duplicates()

# Display the column names of the input DataFrame
input_df.columns

# Extract the list of URLs from the 'Urls' column
urls = input_df['Urls'].tolist()

# Display the extracted URLs (optional)
# urls
```

## 7. Parallel Scraping

To speed up the data collection process, we use `ThreadPoolExecutor` to scrape multiple company URLs concurrently. `tqdm` is used to display a progress bar.

```python
# Use ThreadPoolExecutor for parallel scraping
with ThreadPoolExecutor(max_workers=10) as executor:
    results = list(tqdm(executor.map(screener_fetch_fun, urls), total=len(urls)))
```

## 8. Consolidating Scraped Data

The results from the parallel scraping are collected and converted into a pandas DataFrame.

```python
# Convert the list of dictionaries into a pandas DataFrame
harvest_df = pd.json_normalize(results)

# Check for missing values in the harvested data
harvest_df.isna().sum()
```

## 9. Saving Harvested Data

The scraped data is saved to a CSV file with a timestamp in its name for versioning.

```python
# Save the harvested data to a CSV file with a timestamp
harvest_df.to_csv(f'/content/drive/MyDrive/Company Projects/screener/data/screener_data_{date_time()}.csv', index=False)
```

## 10. Loading Previously Harvested Data (Optional)

This section shows how to load previously saved scraped data, useful for further analysis without re-scraping.

```python
# Load previously saved scraped data
harvest_df = pd.read_csv('/content/drive/MyDrive/Company Projects/screener/data/screener_data_2025-03-07_16-54-47.csv')

# Display the loaded data
harvest_df
```

## 11. Merging DataFrames

Finally, the original input DataFrame (containing initial company information and URLs) is merged with the harvested data based on the company URL.

```python
# Display columns of the input DataFrame again to confirm
input_df.columns

# Merge the original input DataFrame with the harvested data
final_df = pd.merge(input_df, harvest_df, left_on='Urls', right_on='url', how='left')

# The merged DataFrame 'final_df' now contains all original data plus the scraped details.

# Optional: Save the final merged DataFrame to an Excel file
# final_df.to_excel(
# '/content/drive/MyDrive/Company Projects/screener/data/Public Companies Details Harvested from the screener site 10-03-2025.xlsx',
# )
```

This notebook provides a comprehensive workflow for scraping financial data from Screener.in, including setup, data extraction, parallel processing, and data consolidation.
```