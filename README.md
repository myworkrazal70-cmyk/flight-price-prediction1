# ✈️ Flight Price Prediction App

This is a Machine Learning web application that predicts flight ticket prices based on various features such as airline, source/destination cities, flight class, and duration.

## 🚀 Features
* **Predictive Model:** Uses a Random Forest Regressor ($R^2 \approx 0.97$).
* **Interactive UI:** Built with Streamlit for real-time price estimation.
* **Optimized:** Model is compressed using `lzma` for efficient GitHub hosting.

## 📂 Project Structure
* `app.py`: The Streamlit web application code.
* `flight_price_model.pkl`: Trained Random Forest model.
* `scaler.pkl`: Saved StandardScaler for feature normalization.
* `columns.pkl`: List of feature columns for data alignment.
* `requirements.txt`: List of required Python libraries.

## 🛠️ How to Run Locally
1. Clone this repository.
2. Install dependencies: `pip install -r requirements.txt`
3. Run the app: `streamlit run app.py`

## 📊 Dataset
The model was trained on the [Flight Price Prediction dataset](https://www.kaggle.com/datasets/shubhambathala/flight-price-prediction) containing ~300,000 flight records.
