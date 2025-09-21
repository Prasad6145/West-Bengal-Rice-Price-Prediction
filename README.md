🌾 West Bengal Rice Price Forecasting

This project uses Facebook Prophet to forecast rice prices in West Bengal based on agricultural market data. The aim is to provide actionable insights for farmers, traders, and policymakers to plan better and maximize profits.

📊 Dataset

The dataset should be in CSV format and contain the following columns:

Column	Description
state	State name (must include West Bengal for filtering).
district	District where the data was recorded.
market	Market name.
commodity	Type of commodity (Rice in this case).
variety	Variety of rice.
arrival_date	Date when the commodity arrived (DD/MM/YYYY format).
min_price	Minimum recorded price on that day.
max_price	Maximum recorded price on that day.
modal_price	Most common price (used for forecasting).
update_date	The last date when this entry was updated.

📌 Important:

Ensure arrival_date is in DD/MM/YYYY format.

Ensure modal_price is numeric (no special characters like ₹, commas, or text).

🚀 Features

Upload one or multiple CSV files containing rice price data.

Filters data for West Bengal automatically.

Uses Facebook Prophet to build a time series model.

Forecasts rice prices for up to 365 days.

Interactive Streamlit interface with:

Forecast plots

Seasonal component plots

Downloadable forecast results# west-bengal-paddy-price-prediction

📈 Example Forecast

Upload CSV(s) with rice price data.

Select number of days for prediction (default: 365).

View forecasted rice prices and seasonal trends.

🌍 Live Demo

If deployed (e.g., on Render or Streamlit Cloud), you can access it here:

👉 Live App Link