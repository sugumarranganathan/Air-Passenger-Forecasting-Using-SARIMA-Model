# Air-Passenger-Forecasting-Using-SARIMA-Model


https://colab.research.google.com/drive/1wHl_y1egdsEMgIMNY63b4u83IkK26KfE#scrollTo=beCnyRHySQfR

# ✈️ Air Passenger Forecasting Using SARIMA Model

## 📌 Project Overview

This project focuses on forecasting international airline passenger traffic using the **SARIMA (Seasonal AutoRegressive Integrated Moving Average)** model.

Air passenger data exhibits strong seasonality and trend patterns. Traditional ARIMA models struggle to capture seasonal behavior effectively. SARIMA extends ARIMA by incorporating seasonal components, making it suitable for monthly airline passenger forecasting.

The model analyzes historical passenger data and predicts future passenger demand for the next 12 months.

---

## 🎯 Objectives

* Analyze historical air passenger data
* Check stationarity using the Augmented Dickey-Fuller (ADF) Test
* Apply seasonal differencing
* Build a SARIMA forecasting model
* Evaluate model performance using RMSE
* Forecast future passenger traffic
* Visualize historical and predicted passenger trends

---

## 📊 Dataset Information

| Attribute        | Details                          |
| ---------------- | -------------------------------- |
| Dataset          | International Airline Passengers |
| Frequency        | Monthly                          |
| Target Variable  | Number of Passengers             |
| Time Period      | Historical Airline Traffic Data  |
| Forecast Horizon | Next 12 Months                   |

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Statsmodels
* Scikit-Learn

---

## 📈 Project Workflow

```text
Load Dataset
      ↓
Data Cleaning
      ↓
Convert Date Column
      ↓
Set Date as Index
      ↓
Time Series Visualization
      ↓
ADF Stationarity Test
      ↓
Seasonal Differencing
      ↓
ADF Test After Differencing
      ↓
Train-Test Split (80%-20%)
      ↓
Build SARIMA Model
SARIMA(1,1,1)(1,1,1,12)
      ↓
Forecast Test Data
      ↓
RMSE Evaluation
      ↓
Actual vs Forecast Comparison
      ↓
Future Forecast (12 Months)
      ↓
Residual Error Analysis
      ↓
Export Forecast Results
```

---

## 🔍 Stationarity Check

The Augmented Dickey-Fuller (ADF) Test was used to determine whether the time series was stationary.

| p-value | Interpretation |
| ------- | -------------- |
| < 0.05  | Stationary     |
| > 0.05  | Non-Stationary |

Since airline passenger data contains trend and seasonality, seasonal differencing was applied to achieve stationarity.

---

## 📉 SARIMA Model Configuration

```python
SARIMA(1,1,1)(1,1,1,12)
```

Where:

### Non-Seasonal Parameters

* p = 1 → Auto Regression
* d = 1 → Differencing
* q = 1 → Moving Average

### Seasonal Parameters

* P = 1 → Seasonal AR
* D = 1 → Seasonal Differencing
* Q = 1 → Seasonal MA
* s = 12 → Monthly Seasonality

---

## 📊 Model Evaluation

### RMSE (Root Mean Squared Error)

```text
RMSE = 30.14
```

| RMSE Range | Performance |
| ---------- | ----------- |
| >100       | Poor        |
| 50–100     | Average     |
| 20–50      | Good        |
| <20        | Excellent   |

✅ **Model Performance: Good**

---

## 📈 Forecast Insights

The SARIMA model successfully captured both trend and seasonal patterns.

### Key Forecast Findings

| Metric           | Value                            |
| ---------------- | -------------------------------- |
| Forecast Horizon | 12 Months                        |
| Lowest Forecast  | 424 Passengers                   |
| Highest Forecast | 656 Passengers                   |
| Peak Season      | June – August                    |
| Model Type       | Seasonal Time Series Forecasting |

---

## 📉 Visualizations Included

* Historical Passenger Trend
* Seasonal Difference Plot
* Actual vs Forecast Comparison
* Next 12 Months Forecast
* Residual Error Analysis

---

## 📂 Output Files

Generated forecast results are exported as:

```text
Air_Passenger_SARIMA_Forecast.csv
```

---

## 🚀 Future Improvements

* Hyperparameter Optimization
* Auto-SARIMA Implementation
* Compare with Prophet Model
* Compare with LSTM Deep Learning Model
* Interactive Forecast Dashboard using Streamlit

---

## 📚 Learning Outcomes

Through this project, I learned:

* Time Series Forecasting
* Seasonal Pattern Analysis
* Stationarity Testing
* SARIMA Model Building
* Forecast Evaluation Metrics
* Residual Diagnostics

---

## 👨‍💻 Prepared by

**Sugumar Ranganathan**


* Python
* Machine Learning
* Time Series Forecasting
* Business Analytics

### Connect With Me

📧 [contact.sugumarai@gmail.com](mailto:contact.sugumarai@gmail.com)

⭐ If you found this project useful, please consider giving it a star on GitHub.
