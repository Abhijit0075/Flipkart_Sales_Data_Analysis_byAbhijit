# Flipkart_Sales_Data_Analysis_byAbhijit
# Flipkart Sales Analysis

Exploratory data analysis (EDA) of 1,000 Flipkart orders (February 2024 to February 2025) using Python.

## Folder structure

```
Flipkart_Sales_Data_Analysis_byAbhijit/
├── flipkart_sales.csv
├── flipkart_analysis.ipynb

├── Flipkart_Detailed_Report.pdf     # full presentation report
├── requirements.txt
└── README.md
```
## How to run

```bash
git clone https://github.com/<your-username>/flipkart-sales-analysis.git
cd flipkart-sales-analysis
pip install -r requirements.txt
jupyter notebook notebooks/flipkart_analysis.ipynb
```

In the notebook, load the data with:

```python
df = pd.read_csv("../data/flipkart_sales.csv")
```

## Analysis steps

1. **Data check:** column types, missing values and duplicates.
2. **Univariate:** median, variance, skewness, kurtosis, frequency and mode.
3. **Temporal:** monthly orders and daily quantity trend.
4. **Bivariate:** correlations, revenue by category and product, payment methods.
5. **Multivariate:** category, price tier, payment method and sales.

## Key findings

- Total revenue is about ₹7.52 crore.
- Electronics earns the most (23% of revenue).
- Educational Book is the top product by orders and revenue.
- July 2024 is the busiest month.
- UPI is the most used payment method; Wallet brings the most revenue.
- Price has almost no linear link with quantity or rating.

> **Note:** The price patterns suggest this is sample data, so treat the findings as a learning exercise, not as real Flipkart performance.

## Tools

Python, Pandas, Matplotlib, Seaborn, SciPy, Jupyter

## Copyright and usage

© 2026 Abhijit Ghosh

This project is open for educational and research use only. Reproduction, redistribution, or commercial usage of this dataset or notebook without permission is strictly prohibited.
