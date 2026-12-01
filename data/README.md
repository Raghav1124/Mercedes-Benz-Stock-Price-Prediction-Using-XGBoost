
# Mercedes-Benz Stock Price Dataset

## About Dataset

This dataset contains historical stock market data of Mercedes-Benz, collected from Kaggle.

It provides daily stock trading information, including opening price, highest price, lowest price, closing price, adjusted closing price, and trading volume.

The dataset can be used for financial data analysis, exploratory data analysis (EDA), data visualization, time-series analysis, and machine learning applications.

## Dataset Information

- **Dataset Name:** Mercedes-Benz Stock Price Dataset
- **Source:** Kaggle
- **File Format:** CSV
- **File Name:** Mercedes_Stock(2).csv
- **Total Records:** 7,511
- **Total Attributes:** 7
- **Date Range:** 1996 – 2026

## Dataset Description

The dataset contains the following attributes:

| Attribute | Description |
|---|---|
| Date | Date of stock market trading |
| Open | Opening stock price |
| High | Highest stock price during the trading day |
| Low | Lowest stock price during the trading day |
| Close | Closing stock price |
| Adj Close | Adjusted closing stock price |
| Volume | Total number of shares traded |

## Dataset Structure

```text
Mercedes-Stock-Dataset/
│
├── Mercedes_Stock(2).csv
│
└── README.md
```

## Applications

This dataset can be used for:

- Stock market data analysis
- Exploratory Data Analysis (EDA)
- Data cleaning and preprocessing
- Statistical analysis
- Data visualization
- Time-series analysis
- Stock price prediction
- Regression-based machine learning

## Loading the Dataset

The dataset can be loaded using Pandas:

```python
import pandas as pd

# Load the CSV dataset
df = pd.read_csv("Mercedes_Stock(2).csv")

# Display first five records
print(df.head())

# Display dataset dimensions
print(df.shape)

# Display dataset information
print(df.info())
```

## Dataset Source

The dataset was obtained from Kaggle.

**Platform:** Kaggle

**Dataset:** Mercedes-Benz Stock Price Dataset

**Dataset URL:** Add the original Kaggle dataset URL here.

## Disclaimer

This dataset is intended for educational, analytical, and research purposes.

Historical stock market information does not guarantee future stock performance and should not be considered financial or investment advice.

