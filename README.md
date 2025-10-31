# Install required libraries
!pip install yfinance scikit-learn matplotlib pandas

# Import dependencies
import yfinance as yf
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_squared_error, r2_score


ticker = "AAPL"  # You can change this to any stock symbol, e.g., "TSLA", "GOOG", "MSFT"
data = yf.download(ticker, start="2015-01-01", end="2025-10-30")

# Show first few rows
print("Sample data:")
print(data.head())


data = data[['Close']]
data['Target'] = data['Close'].shift(-1)
data.dropna(inplace=True)

# Features and labels
X = data[['Close']].values
y = data['Target'].values

# Train-test split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, shuffle=False)


model = LinearRegression()
model.fit(X_train, y_train)


y_pred = model.predict(X_test)

# Evaluate
mse = mean_squared_error(y_test, y_pred)
r2 = r2_score(y_test, y_pred)

print(f"\n📊 Model Evaluation for {ticker}:")
print(f"Mean Squared Error: {mse:.4f}")
print(f"R² Score: {r2:.4f}")


plt.figure(figsize=(10,6))
plt.plot(y_test, label="Actual Prices", color='blue')
plt.plot(y_pred, label="Predicted Prices", color='red')
plt.title(f"{ticker} Stock Price Prediction (Linear Regression)")
plt.xlabel("Days")
plt.ylabel("Price ($)")
plt.legend()
plt.grid(True)
plt.show()


latest_price = np.array(data['Close'].iloc[-1]).reshape(1, 1)
predicted_price = model.predict(latest_price)

print(f"\n💰 Last Closing Price: ${latest_price[0][0]:.2f}")
print(f"🔮 Predicted Next Day Price: ${predicted_price[0]:.2f}")# Install required libraries
!pip install yfinance scikit-learn matplotlib pandas

# Import dependencies
import yfinance as yf
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from sklearn.model_selection import train_test_split
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_squared_error, r2_score


ticker = "AAPL"  # You can change this to any stock symbol, e.g., "TSLA", "GOOG", "MSFT"
data = yf.download(ticker, start="2015-01-01", end="2025-10-30")

# Show first few rows
print("Sample data:")
print(data.head())


data = data[['Close']]
data['Target'] = data['Close'].shift(-1)
data.dropna(inplace=True)

# Features and labels
X = data[['Close']].values
y = data['Target'].values

# Train-test split
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, shuffle=False)


model = LinearRegression()
model.fit(X_train, y_train)


y_pred = model.predict(X_test)

# Evaluate
mse = mean_squared_error(y_test, y_pred)
r2 = r2_score(y_test, y_pred)

print(f"\n📊 Model Evaluation for {ticker}:")
print(f"Mean Squared Error: {mse:.4f}")
print(f"R² Score: {r2:.4f}")


plt.figure(figsize=(10,6))
plt.plot(y_test, label="Actual Prices", color='blue')
plt.plot(y_pred, label="Predicted Prices", color='red')
plt.title(f"{ticker} Stock Price Prediction (Linear Regression)")
plt.xlabel("Days")
plt.ylabel("Price ($)")
plt.legend()
plt.grid(True)
plt.show()


latest_price = np.array(data['Close'].iloc[-1]).reshape(1, 1)
predicted_price = model.predict(latest_price)

print(f"\n💰 Last Closing Price: ${latest_price[0][0]:.2f}")
print(f"🔮 Predicted Next Day Price: ${predicted_price[0]:.2f}")
