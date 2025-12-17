# Stock Trend Prediction 📈

A web-based stock price trend prediction application built using **Python**, **LSTM neural networks**, and **Streamlit**.  
The app allows users to fetch historical stock data and visualize price trends interactively.

---

## Features

- Fetches historical stock data using **Yahoo Finance**
- Interactive UI built with **Streamlit**
- Visualizes closing price trends
- Uses an **LSTM model** for stock price prediction
- Supports multiple stock ticker symbols (e.g., AAPL, MSFT, GOOGL)
- 
## Tech Stack
- Python 3.10
- NumPy
- Pandas
- Matplotlib
- yfinance
- Scikit-learn
- TensorFlow / Keras
- Streamlit

---
## 📂 Project Structure
Stock-Price-Prediction/
│
├── app.py
├── LSTM Model.ipynb
├── Kera_model.h5
├── Kera_model.keras
├── .gitignore
└── README.md

---

## Installation & Setup

git clone https://github.com/aniketrawat1/Stock-Price-Prediction.git
cd Stock-Price-Prediction
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
streamlit run app.py

