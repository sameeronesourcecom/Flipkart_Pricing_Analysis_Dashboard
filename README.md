# 🛍️ Flipkart Product Pricing Dashboard

## 🧪 Data Preprocessing with Google Colab

The dataset was downloaded and cleaned using Google Colab. Below is the code used to prepare the data for Power BI analysis:

```python
# 01. Download dataset from KaggleHub
import kagglehub
path = kagglehub.dataset_download("PromptCloudHQ/flipkart-products")
print("Path to dataset files:", path)

# 02. List all files
import os
files = os.listdir(path)
print("Files in dataset:", files)

# 03. Load dataset
import pandas as pd
file_path = os.path.join(path, "flipkart_com-ecommerce_sample.csv")
df = pd.read_csv(file_path)
print("✅ First 5 records:")
print(df.head())

# 04. View column names
print(df.columns.tolist())

# 05. Clean and transform
df['discounted_price'] = pd.to_numeric(df['discounted_price'], errors='coerce')
df['retail_price'] = pd.to_numeric(df['retail_price'], errors='coerce')
df.dropna(subset=['discounted_price'], inplace=True)
df['Date'] = pd.to_datetime('today')
print(df[['product_name', 'discounted_price', 'retail_price', 'Date']].head())

# 06. Export cleaned data
df.to_csv("flipkart_prices_cleaned.csv", index=False)

# Download the cleaned CSV
from google.colab import files
files.download("flipkart_prices_cleaned.csv")


This Power BI dashboard analyzes product pricing and discount trends from Flipkart's e-commerce platform.

## 📊 Key Features
- Cleaned and transformed product pricing data
- Calculated discount percentages
- Interactive visuals: bar chart, pie chart, line chart, table, KPI cards
- Slicers for product name and date filtering

## 📁 Files Included
- `Flipkart_Pricing_Analysis.pbix`: Power BI dashboard
- `flipkart_data.csv`: Raw dataset
- `dashboard_screenshot.png`: Visual preview

## 📈 Insights
- Top discounted products identified
- Price trends across categories
- Distribution of discounts by product

## 🔗 Connect
Feel free to explore, fork, or reach out for collaboration!
