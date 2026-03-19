# SpaceX-Data-Web-Scraping
## 🌐 SpaceX Web Scraping & Data Processing

This project demonstrates end-to-end data collection of SpaceX launch records using **web scraping techniques**. Instead of relying on APIs, data is extracted directly from web pages by parsing HTML content and transforming it into a structured dataset suitable for analysis.

---

### 🛠️ Libraries Used

```python
import sys
import requests
from bs4 import BeautifulSoup
import re
import unicodedata
import pandas as pd
```

* **`requests`** → Sends HTTP requests to fetch webpage content
* **`BeautifulSoup`** → Parses HTML and enables efficient data extraction
* **`re` (Regular Expressions)** → Cleans and extracts specific patterns from raw text
* **`unicodedata`** → Normalizes text by handling special/unicode characters
* **`pandas`** → Structures data into DataFrames for analysis
* **`sys`** → Handles system-level operations (used where required)

---

### ⚙️ Data Extraction Process

1. **Webpage Request**

   * HTML content is fetched using `requests.get()`

2. **HTML Parsing**

   * The raw HTML is parsed using **BeautifulSoup** with `html.parser`

3. **Data Identification**

   * Relevant elements (tables, tags, classes) are located
   * Launch-specific details such as mission name, date, rocket, payload, and outcome are identified

4. **Data Extraction**

   * Required fields are extracted from HTML tags
   * Nested elements are carefully handled to avoid missing values

5. **Data Cleaning**

   * Text is cleaned using:

     * `re` for pattern matching
     * `unicodedata` for normalization
   * Missing or inconsistent values are handled

6. **Data Structuring**

   * Extracted data is stored in lists/dictionaries
   * Converted into a **Pandas DataFrame**

---

### 🔄 Workflow

Web Page → HTTP Request → HTML Content → Parsing (BeautifulSoup) → Data Extraction → Data Cleaning → Data Structuring → Final Dataset

---

### 🔑 Key Features

* Efficient HTML parsing using **BeautifulSoup**
* Handling of nested and irregular HTML structures
* Text cleaning with regex and unicode normalization
* Robust handling of missing or inconsistent data
* Conversion of unstructured web data into structured datasets

---

### 🎯 Outcome

The final output is a clean and structured dataset containing SpaceX launch details, which can be used for:

* Exploratory Data Analysis (EDA)
* Visualization
* Machine Learning tasks

---

This project highlights practical skills in **web scraping, data cleaning, and preprocessing**, essential for real-world data analysis when structured data sources are not readily available.
