Task Objective

The goal of this task is to predict the next day’s closing stock price using historical market data and a regression model.


Dataset Used

1-Source: Yahoo Finance

2-Access Method: yfinance Python library

3-Stock Selected: Apple Inc. (AAPL)


Tools & Libraries

1-Python

2-yfinance

3-Pandas

4-Scikit-learn

5-Matplotlib


Features & Target

Input Features:

1-Open price

2-High price

3-Low price

4-Volume

Target Variable:

1-Next day closing price


Model Used

1-Linear Regression

Chosen because it is simple, interpretable, and suitable for short-term prediction tasks.


Steps Performed

1-Downloaded historical stock data

2-Selected relevant features

3-Shifted closing price to predict next day value

4-Split data into training and testing sets

5-Trained Linear Regression model

6-Evaluated using Mean Absolute Error (MAE)

7-Visualized actual vs predicted prices


Evaluation Metric

1-Mean Absolute Error (MAE)


Visualization

1-Line plot comparing actual closing prices with predicted prices


Conclusion

The model provides reasonable short-term predictions.
While Linear Regression works as a baseline, more advanced models are required for long-term or highly volatile forecasting.
