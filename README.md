# 🛍️ Sutra E-commerce Market Research

A Python-based market research project that automatically scrapes product data from an e-commerce fashion store, organizes it into structured datasets, and generates pricing insights for competitor analysis.

---

## 📌 Project Overview

This project was developed to automate the process of collecting product information from an online fashion store.

Instead of manually browsing hundreds of products, the scraper collects product details from multiple categories, exports them into CSV files, and performs basic market research by identifying pricing trends.

The project demonstrates how Python can be used for marketing intelligence and competitor analysis.

---

## 🚀 Features

- Scrape products from multiple categories
- Extract product names
- Extract product prices
- Extract product URLs
- Export clean CSV datasets
- Identify highest-priced products
- Identify lowest-priced products
- Generate market research insights

---

## 📂 Product Categories

The scraper collects products from:

- 👕 T-Shirts
- 👔 Shirts
- 👖 Pants
- 🩳 Shorts
- 🏠 Home Wear
- 🎒 Accessories

---

## 🛠️ Technologies

- Python
- Requests
- BeautifulSoup4
- Pandas
- CSV
- Jupyter Notebook

---

## 📊 Project Workflow

1. Connect to the e-commerce website.
2. Download product pages.
3. Extract:
   - Product Name
   - Product Price
   - Product Link
4. Save each category into CSV.
5. Load datasets using Pandas.
6. Analyze prices.
7. Identify highest and lowest priced products.
8. Generate market research insights.

---

## 📁 Project Structure

```
Sutra-Ecommerce-Market-Research/

│
├── notebook.ipynb
├── Sutra_Tshirts.csv
├── Sutra_Shirts.csv
├── Sutra_Pantalons.csv
├── Sutra_Shorts.csv
├── Sutra_Home_Clothes.csv
├── Sutra_Accessories.csv
├── screenshots/
│   ├── scraper.png
│   ├── csv_output.png
│   ├── analysis.png
│   └── results.png
│
├── requirements.txt
└── README.md
```

---

## 📈 Example Insights

The analysis includes:

- Highest-priced products
- Lowest-priced products
- Product links
- Category pricing comparison

These insights can support:

- Competitor Analysis
- Pricing Strategy
- Marketing Research
- Product Benchmarking

---

## 📸 Screenshots

### Data Collection

![Scraper](Screenshoots/scraper.png)

---

### CSV Output

![CSV](Screenshoots/csv_output.png)

---

### Pricing Analysis

![Analysis](Screenshoots/analysis.png)

---

### Results

---

# 📊 Results

The scraper successfully collected product information and generated structured datasets for market analysis.

### 🛍️ Scraped Products

![Products](screenshots/Products_Table.png)

---

### 📄 CSV Output

The extracted data is automatically exported into CSV files for further analysis.

![CSV Output](screenshots/CSV_Output.png)

---

### 📈 Highest Priced Products

The project identifies the most expensive products across the selected categories.

![Highest Prices](screenshots/Highest_Prices.png)

---

### 💰 Lowest Priced Products

The project also highlights the lowest-priced products to support pricing strategy and competitor benchmarking.

![Lowest Prices](screenshots/Lowest_Prices.png)
---

## 💼 Business Use Cases

- Competitor Monitoring
- Pricing Intelligence
- Market Research
- Marketing Analytics
- E-commerce Data Collection

---

## 🔮 Future Improvements

- Export to Excel
- Interactive Dashboard
- Price Trend Visualization
- Scheduled Daily Scraping
- Email Reports
- Support Multiple Fashion Stores

---

## 👤 Author

**Karim Maher**

Marketing • Data Science • Flutter

GitHub:
https://github.com/karimhenish
