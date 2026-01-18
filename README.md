# 📈 Stock Market Predictor ML

A Deep Learning-based web application that predicts stock price trends using **Long Short-Term Memory (LSTM)** networks. Built with Python and Streamlit, this tool provides real-time data visualization and technical analysis.

## 🚀 Overview
This project uses historical stock data from Yahoo Finance to analyze trends using Moving Averages and predicts future prices based on a pre-trained Keras model.



[Image of Stock Market Moving Average Crossover Chart]


## ✨ Features
* **Real-time Data:** Fetches the latest stock data using the `yfinance` API.
* **Technical Indicators:** Visualizes 50-day, 100-day, and 200-day Moving Averages (MA).
* **AI Forecasting:** Uses an LSTM model trained on historical price action to predict the next day's closing price.
* **Interactive UI:** User-friendly dashboard built with Streamlit.

## 🛠️ Tech Stack
* **Language:** Python 3.x
* **Framework:** [Streamlit](https://streamlit.io/)
* **Deep Learning:** [TensorFlow / Keras](https://www.tensorflow.org/)
* **Data Analysis:** Pandas, NumPy
* **Visualization:** Matplotlib

## 📋 Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Pravanjan78901234/stock-market-prediction-ml.git](https://github.com/Pravanjan78901234/stock-market-prediction-ml.git)
   cd stock-market-prediction-ml
   ```


2. **Install required libraries:**
   ```bash
   pip install numpy pandas yfinance keras tensorflow streamlit matplotlib scikit-learn
   ```


3. **Model Path: Ensure the Stock Predictions Model.keras file is in your project directory. Update the path in app.py if necessary:**
   ```bash
   model = load_model('Stock Predictions Model.keras')
   ```

   
4. **Run the app:**
   ```bash
   streamlit run app.py
   ```


## 📊 Visualizations
* **The application generates the following insights:**
* **Price vs MA50:** Shows short-term momentum.
* **Price vs MA50 vs MA100:** Comparison of short and medium-term trends.
* **Price vs MA100 vs MA200:** Long-term trend analysis (Golden/Death Crosses).
* **Prediction vs Original:** Evaluates the accuracy of the LSTM model.


## ⚠️ Disclaimer
This software is for **educational purposes only**. Stock market investments are subject to market risks. Do not use this tool as financial advice.   
   
