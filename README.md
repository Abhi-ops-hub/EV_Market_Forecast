# 🚗 EV Market Analysis & Forecasting in India

## 📌 Project Overview

This project analyzes the **Indian automotive market** to understand the growth and adoption of Electric Vehicles (EVs). Using historical vehicle registration data, the project examines market trends across different **vehicle categories, powertrain types, and Indian states**.

The analysis is extended with an **EV market share forecast up to 2028**, providing an estimated future growth trend along with upper and lower confidence bounds.

The project was developed primarily using **Microsoft Excel**, including data analysis, pivot tables, market share calculations, forecasting, and visualization.

---

## 🎯 Objectives

The main objectives of this project are to:

* Analyze the growth of the EV market over recent years.
* Compare the market share of different vehicle categories.
* Study the transition from ICE vehicles towards EVs and other alternative powertrains.
* Identify states with high vehicle registration activity.
* Analyze historical EV market share trends.
* Forecast the future growth of EV market share up to **2028**.
* Provide a range of possible future outcomes using confidence bounds.

---

# 📊 Key Analysis

## 1️⃣ EV Market Forecast

The forecasting analysis uses historical EV market share data to estimate future EV adoption.

The historical trend shows a significant increase in EV market share from approximately:

* **2020:** ~1%
* **2021:** ~2%
* **2022:** ~4%
* **2023:** ~6%
* **2024:** ~7%

Based on the historical growth pattern, the project forecasts continued growth in EV market share from **2025 to 2028**.

### 📈 Forecasted EV Market Share

| Year | Forecast Trend |
| ---- | -------------: |
| 2025 |            ~9% |
| 2026 |           ~11% |
| 2027 |        ~12–13% |
| 2028 |           ~14% |

The forecast indicates that EV adoption could approximately **double compared with the 2024 market share by 2028**, based on the historical trend used in this analysis.

### 🔮 Confidence Bounds

Instead of providing only one predicted value, the forecast also includes:

* **Forecast** – Expected EV market share.
* **Lower Confidence Bound** – A conservative growth scenario.
* **Upper Confidence Bound** – A higher EV adoption scenario.

For 2028, the forecast range is approximately:

```text
Lower Scenario  → ~13%
Expected Trend  → ~14%
Upper Scenario  → ~15–16%
```

This range is useful because future EV adoption can be affected by several external factors, including:

* Government policies and subsidies
* Charging infrastructure development
* Battery prices
* Fuel prices
* Consumer preferences
* Availability of EV models
* Economic conditions

### 📊 Forecast Visualization

![EV Market Forecast](Visualisation/Forecast.png)

---

# 🚙 2️⃣ Vehicle Category Analysis

The project analyzes the distribution of vehicles across different categories, including:

* Light Motor Vehicles
* Two Wheelers
* Light Goods Vehicles
* Three Wheelers

The visualization shows that **Light Motor Vehicles and Two Wheelers represent the largest share of the dataset**, while commercial and three-wheeler categories represent smaller proportions.

This analysis helps understand which vehicle segments contribute most significantly to the overall automotive market.

![Vehicle Category Market Share](Visualisation/Market_share_by_type_ofVehivle_2W%2C3W%2C4W.png)

---

# ⚡ 3️⃣ Powertrain Market Share Analysis

The project compares the market share of different powertrain technologies from **2020 to 2025**.

The powertrain categories include:

* **ICE** – Internal Combustion Engine
* **EV** – Electric Vehicle
* **Hybrid**
* **CNG/LPG**

### Key Observations

* ICE vehicles continue to dominate the market.
* ICE market share shows a gradual decline over the analyzed period.
* EV market share increases significantly from 2020 onwards.
* Alternative powertrain technologies are gradually gaining importance in the automotive market.

This transition provides the foundation for forecasting future EV adoption.

![Powertrain Market Share](Visualisation/Powertrain_market_share_per_year.png)

---

# 🗺️ 4️⃣ State-wise Vehicle Registration Analysis

The project also analyzes vehicle registrations across different Indian states and union territories.

The visualization highlights states with the highest registration activity, including:

* Tamil Nadu
* Uttar Pradesh
* Maharashtra
* Karnataka
* Kerala
* Gujarat
* Rajasthan
* Madhya Pradesh

State-wise analysis can help identify regions with high automotive demand and can potentially support future analysis of **regional EV adoption patterns**.

![State-wise Vehicle Registrations](Visualisation/State_VS_registration.png)

---

# 🔬 Forecasting Methodology

The forecasting process follows the workflow below:

```text
Historical Vehicle Registration Data
                │
                ▼
        Data Cleaning & Preparation
                │
                ▼
     Market Share Calculation
                │
                ▼
 Historical EV Adoption Trend Analysis
                │
                ▼
      Excel Forecasting Method
                │
                ▼
      Future EV Market Projection
                │
                ▼
 Confidence Bounds & Trend Analysis
                │
                ▼
     EV Market Forecast: 2025–2028
```

### Forecasting Approach

The historical EV market share trend from previous years is used as the input for forecasting future adoption.

The forecasting model identifies the historical growth pattern and projects the expected EV market share for future years.

The final output consists of:

1. **Historical Values**
2. **Forecasted Values**
3. **Lower Confidence Bound**
4. **Upper Confidence Bound**

This approach provides a more realistic representation than a single-point forecast because future market conditions are uncertain.

---

# 🛠️ Tools & Technologies

| Tool                  | Usage                              |
| --------------------- | ---------------------------------- |
| **Microsoft Excel**   | Data cleaning and analysis         |
| **Pivot Tables**      | Data aggregation and summarization |
| **Excel Forecasting** | Future EV market share prediction  |
| **Excel Charts**      | Market trend visualization         |
| **Data Analysis**     | Market share and trend analysis    |

---

# 📁 Project Structure

```text
EV_Market_Forecast/
│
├── analyze.xlsx
│   ├── Data Analysis
│   ├── Pivot Tables
│   ├── Market Share Analysis
│   └── EV Market Forecasting
│
├── Visualisation/
│   ├── Forecast.png
│   ├── Market_share_by_type_ofVehivle_2W,3W,4W.png
│   ├── Powertrain_market_share_per_year.png
│   └── State_VS_registration.png
│
└── README.md
```

---

# 💡 Key Insights

Based on the analysis, the following observations can be made:

📈 **EV adoption is growing steadily**, with market share increasing significantly between 2020 and 2024.

⚡ **The market is gradually transitioning towards alternative powertrains**, although ICE vehicles still hold the majority market share.

🔮 **The forecast suggests continued EV growth through 2028**, with expected market share reaching approximately **14%**, depending on future market conditions.

📊 **Confidence bounds provide a range of possible outcomes**, indicating that EV market share could vary based on policy, infrastructure, technology, and consumer demand.

🗺️ **Vehicle registrations are concentrated in specific states**, indicating differences in automotive demand across India.

---

# 🚀 Future Improvements

This project can be extended further using Python and Machine Learning techniques.

Possible improvements include:

### 📈 Advanced Forecasting Models

* Linear Regression
* ARIMA
* SARIMA
* Facebook Prophet
* XGBoost
* LSTM Neural Networks

### 🔍 Additional Features

Future forecasting models could include external variables such as:

* Fuel prices
* EV subsidies
* Battery prices
* Charging station availability
* GDP growth
* Income levels
* State-wise EV policies
* Vehicle prices

### 🤖 Machine Learning Pipeline

```text
Historical EV Data
       +
External Market Factors
       │
       ▼
Feature Engineering
       │
       ▼
Train/Test Data Split
       │
       ▼
Forecasting Model Training
       │
       ▼
Model Evaluation
       │
       ├── MAE
       ├── RMSE
       └── MAPE
       │
       ▼
Future EV Market Prediction
```

This would allow the project to move from **trend-based forecasting in Excel** toward a more advanced **data-driven EV market prediction system**.

---

# 📌 Repository

The complete project contains the Excel analysis file and all visualization outputs.

## 👨‍💻 Author

**Abhishek Goswami**

Aspiring Data Analyst | Automotive & EV Enthusiast

### Skills Demonstrated

* Data Cleaning
* Data Analysis
* Microsoft Excel
* Pivot Tables
* Market Share Analysis
* Trend Analysis
* Forecasting
* Data Visualization
* Automotive Market Analysis
* Electric Vehicle Market Research

---

⭐ **If you found this project interesting, consider giving the repository a star!**
