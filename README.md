
# Mercedes-Benz Stock Price Prediction Using XGBoost

## 1. Project Overview

This project demonstrates the complete Machine Learning Lifecycle using a regression model to predict Mercedes-Benz stock prices.

The project uses historical Mercedes-Benz stock market data and applies the XGBoost Regressor algorithm to predict the next trading day's Adjusted Closing Price.

It covers data collection, data preprocessing, exploratory data analysis, feature engineering, model training, testing, evaluation, cross-validation, and visualization.

## 2. Project Objective

- To perform Exploratory Data Analysis (EDA) on historical stock market data.
- To identify and handle missing values using different techniques.
- To detect and remove duplicate records.
- To identify potential outliers using the IQR method.
- To perform feature engineering and target variable creation.
- To build a regression model using XGBoost.
- To evaluate model performance using different train-test ratios.
- To compare actual and predicted stock prices.

## 3. Dataset Description

**Dataset Name:** Mercedes Stock Dataset

**File Name:** Mercedes_Stock.csv

The dataset contains historical stock market information.

### Dataset Attributes

| Column | Description |
|---|---|
| Date | Trading date |
| Open | Opening stock price |
| High | Highest stock price |
| Low | Lowest stock price |
| Close | Closing stock price |
| Adj Close | Adjusted closing stock price |
| Volume | Number of shares traded |

### Target Variable

The target variable is created using the next trading day's Adjusted Closing Price.

```python
df["Target"] = df["Adj Close"].shift(-1)
```

## 4. Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Jupyter Notebook / Google Colab

## 5. Machine Learning Lifecycle

### Step 1: Import Required Libraries

Import the necessary Python libraries for data manipulation, visualization, preprocessing, model building, and evaluation.

### Step 2: Load the Dataset

Load the Mercedes stock dataset using Pandas.

Perform initial data inspection using:

- head()
- tail()
- shape
- columns
- describe()
- info()

### Step 3: Exploratory Data Analysis (EDA)

Perform exploratory data analysis to understand the dataset.

**Operations performed:**

- Missing value analysis
- Duplicate record identification
- Descriptive statistical analysis
- Histogram visualization
- Boxplot visualization
- Correlation heatmap
- Historical stock price trend visualization

### Step 4: Data Preprocessing

Perform data cleaning and preprocessing.

**Missing Value Handling Techniques:**

- Mean Imputation
- Median Imputation
- Forward Fill
- Backward Fill

**Other preprocessing operations:**

- Duplicate record removal
- Outlier detection using the Interquartile Range (IQR) method

### Step 5: Feature Engineering

Convert the Date column into datetime format.

Extract additional features:

- Year
- Month
- Weekday

Create the target variable using the next trading day's adjusted closing price.

### Step 6: Train-Test Splitting

Divide the dataset chronologically into training and testing datasets.

The following train-test ratios are evaluated:

| Training Data | Testing Data |
|---|---|
| 50% | 50% |
| 60% | 40% |
| 70% | 30% |
| 80% | 20% |
| 90% | 10% |

Chronological splitting is used to preserve the time-series order of stock market observations.

### Step 7: Encoding and Normalization

Apply preprocessing techniques using Scikit-learn pipelines.

**Numerical Features:**
- Median Imputation
- StandardScaler

**Categorical Features:**
- Most Frequent Imputation
- OneHotEncoder

### Step 8: Model Building

Use the XGBoost Regressor algorithm for stock price prediction.

**Model Configuration:**

```python
XGBRegressor(
    n_estimators=300,
    learning_rate=0.05,
    max_depth=5,
    subsample=0.8,
    colsample_bytree=0.8,
    objective="reg:squarederror",
    random_state=42,
    n_jobs=-1
)
```

### Step 9: Model Training and Testing

Train the XGBoost regression model using different train-test ratios.

Generate predictions for each testing dataset.

Compare the model performance across all five ratios.

### Step 10: Model Evaluation

Evaluate the model using the following regression metrics:

**1. Mean Absolute Error (MAE)**

Measures the average absolute difference between actual and predicted values.

**2. Mean Squared Error (MSE)**

Measures the average squared difference between actual and predicted values.

**3. Root Mean Squared Error (RMSE)**

Measures prediction error in the same unit as the stock price.

**4. R² Score**

Measures how well the model explains the variation in the target variable.

### Step 11: Time Series Cross-Validation

Apply TimeSeriesSplit with five splits to evaluate model performance across different time periods.

Calculate:
- Individual Cross-Validation RMSE
- Average Cross-Validation RMSE
- Standard Deviation

### Step 12: Performance Visualization

Visualize model performance using:

- MAE and RMSE comparison graph
- R² Score comparison graph
- Actual vs Predicted stock price graph

### Step 13: Best Model Performance

Compare the evaluation results for all train-test ratios.

Select the best-performing train-test ratio based on the lowest testing RMSE.

## 6. Project Structure

```text
Mercedes-Stock-Price-Prediction/
│
├── ML_TASK_REGRESSION_(2).ipynb
│
├── Mercedes_Stock.csv
│
└── README.md
```

## 7. Installation and Execution

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/Mercedes-Stock-Price-Prediction.git
```

### Step 2: Navigate to the Project Folder

```bash
cd Mercedes-Stock-Price-Prediction
```

### Step 3: Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost jupyter
```

### Step 4: Open Jupyter Notebook

```bash
jupyter notebook
```

### Step 5: Load the Dataset

```python
df = pd.read_csv("Mercedes_Stock.csv")
```

### Step 6: Execute the Notebook

Open `ML_TASK_REGRESSION_(2).ipynb` and execute all cells sequentially.

## 8. Results

The model performance is evaluated using:

- MAE
- MSE
- RMSE
- R² Score

Different training and testing proportions are compared to identify the split with the lowest test RMSE.

The notebook generates graphical comparisons of actual and predicted stock prices.

**Note:** Refer to the notebook output cells for the actual numerical evaluation results.

## 9. Conclusion

This project demonstrates the complete Machine Learning Lifecycle for Mercedes-Benz stock price prediction using the XGBoost Regression algorithm.

Data preprocessing techniques were applied to handle missing values and duplicate records. Exploratory Data Analysis was performed to understand stock price distributions, correlations, and historical trends.

Feature engineering was used to extract date-related information and create the next trading day's adjusted closing price as the target variable.

The XGBoost model was trained and evaluated using different train-test ratios. Regression evaluation metrics and time-series cross-validation were used to assess model performance.

Finally, actual and predicted stock prices were visualized to understand the prediction performance of the model.

## 10. Future Enhancements

- Experiment with additional time-series forecasting techniques.
- Include technical indicators such as Moving Average and RSI.
- Perform hyperparameter optimization.
- Incorporate additional market indicators.
- Evaluate the model on newer stock market data.

## 11. Disclaimer

This project is developed for educational and learning purposes only.

Stock market prices are influenced by several economic and market factors. Historical data does not guarantee future stock performance.

This project should not be considered financial or investment advice.

## Author

**Vanapalli Raghavendra**

B.Tech – Artificial Intelligence and Data Science
