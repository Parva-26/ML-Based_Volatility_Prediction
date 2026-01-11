# Machine Learning-Based Volatility Prediction of Major Global Tech Stocks

### Overview
This project applies machine learning techniques to predict short-term high volatility periods in leading global technology stocks.  
By combining historical price data, technical indicators, and classification algorithms, the model identifies potential risk periods — helping investors and analysts anticipate market instability.

The study focuses on 10 top global tech companies:
> `MSFT`, `AAPL`, `NVDA`, `GOOGL`, `META`, `TSM`, `AVGO`, `ORCL`, `ASML`, `TCEHY`



### Objective
To build a machine learning model that can:
1. Analyze historical stock price trends and volatility patterns.
2. Classify daily periods into High Volatility (1) or Low Volatility (0).
3. Identify which technical indicators contribute most to volatility risk.



### Key Features
- Data Collection: Automatic retrieval of 3 years of historical stock data using `yfinance`.  
- Feature Engineering: Creation of financial indicators such as moving averages, RSI, and momentum.  
- Machine Learning Model: Random Forest Classifier for binary volatility prediction.  
- Model Explainability: Feature importance visualization to interpret model behavior.  
- Finance-Ready Visuals:  
  - Multi-line stock price charts  
  - Volatility and returns distribution plots  
  - Correlation heatmaps  
  - Confusion matrix and ROC curve  
  - Highlighted “high volatility” periods on timeline  



### Technologies Used
| Category | Tools / Libraries |
|-----------|------------------|
| Data | `pandas`, `numpy`, `yfinance` |
| Visualization | `matplotlib`, `seaborn` |
| Machine Learning | `scikit-learn` |
| Environment | `Jupyter Notebook`, `Python 3.x` |



### Project Workflow
1. Data Retrieval — Download 2022–2025 daily adjusted closing prices for all 10 tickers.  
2. Preprocessing — Compute returns, rolling volatility, and technical indicators.  
3. Target Creation — Label days as *high volatility* if daily volatility > 75th percentile.  
4. Model Training — Train Random Forest Classifier on engineered features.  
5. Evaluation — Assess using accuracy, ROC-AUC, confusion matrix.  
6. Visualization & Insights — Plot key trends and interpret results.



### Results
- The Random Forest model achieved strong accuracy in identifying high-volatility periods.  
- Feature importance showed **momentum** and **recent volatility trends** as major predictors.  
- Visualizations clearly demonstrate model interpretability and volatility clustering in tech stocks.

## Sample Visualizations

### Volatility Classification Performance
![Confusion Matrix](images/Confusion_Matrix.png)

### ROC Curve
![ROC Curve](images/ROC Curve for Volatility Prediction.png)

### Daily Returns
![Daily Returns](images/Distribution of Daily Returns.png)

### High Volatility Periods
![Volatility Timeline](images/Predicted High Volatility Periods.png)
