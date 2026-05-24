<p align="center">
  <img src="Data/Uzhavan AI.png" alt="Uzhavan AI Banner" width="100%"/>
</p>

# Uzhavan AI — Crop Yield Prediction System

> **Uzhavan** (உழவன்) means *Farmer* in Tamil.  
> An AI-powered system to predict crop yield using soil and weather data, built to empower Indian farmers with data-driven agricultural insights.

---

## 📌 Problem Statement

Farmers in India lack access to data-driven tools to accurately predict crop yields before harvest, leading to poor planning, resource wastage, and economic losses. **Uzhavan AI** addresses this by predicting crop yield using soil parameters (pH, N, P, K) and weather data (rainfall, temperature, humidity), empowering farmers with actionable insights for smarter agricultural decisions.

---

## 🎯 Objectives

- Predict crop yield (ton/ha) based on soil and weather inputs
- Support multiple crops across Indian states and seasons
- Provide a reproducible ML pipeline from data to prediction

---

## 🗂️ Project Structure

```
Uzhavan-AI-India-Crop-Yield-Prediction/
│
├── data/
│   └── crop_dataset.csv                 # Dataset
│
├── cropyieldprediction.ipynb            #  EDA and model buildng
|
|
└── README.md                            # Project documentation
```

---

## 📊 Dataset

The dataset is **synthetically generated** for development and testing purposes.

| Column | Description | Unit |
|---|---|---|
| State | Indian state | — |
| District | District within state | — |
| Crop | Crop type (Rice, Wheat, Maize, etc.) | — |
| Season | Kharif / Rabi / Zaid | — |
| Year | Crop year | 2010–2023 |
| N | Nitrogen content | kg/ha |
| P | Phosphorus content | kg/ha |
| K | Potassium content | kg/ha |
| pH | Soil acidity/alkalinity | — |
| Rainfall | Seasonal rainfall | mm |
| Temperature | Average temperature | °C |
| Humidity | Relative humidity | % |
| **Yield** | **Target variable — crop yield** | **ton/ha** |

- **Rows:** 10,000
- **Crops covered:** Rice, Wheat, Maize, Cotton, Sugarcane, Soybean, Groundnut, Mustard, Barley, Chickpea, Tomato, Potato
- **States covered:** 12 major Indian agricultural states

---

## ⚙️ Methodology

### 1. Data Preprocessing
- Removed duplicate records
- Handled missing values (median for numerical, mode for categorical)
- Outlier treatment using IQR capping
- Label encoding for categorical columns (Crop, Season, State, District)

### 2. Feature Engineering
| New Feature | Formula |
|---|---|
| NPK_Total | N + P + K |
| Temp_Humidity_Index | Temperature × Humidity / 100 |
| Rainfall_per_Temp | Rainfall / Temperature |
| pH_Optimal | 1 if pH ∈ [6.0, 7.0] else 0 |

### 3. Model Used

**Linear Regression** (scikit-learn)

- Simple, interpretable, and fast
- Trained on 80% of data, tested on 20%
- 5-Fold Cross Validation applied

### 4. Model Evaluation Metrics

| Metric | Description |
|---|---|
| MAE | Mean Absolute Error |
| RMSE | Root Mean Squared Error |
| R² Score | Coefficient of Determination |

---

## 🛠️ Tech Stack

| Tool | Purpose |
|---|---|
| Python 3.x | Core language |
| Pandas | Data manipulation |
| NumPy | Numerical computing |
| Scikit-learn | ML model & preprocessing |
| Matplotlib / Seaborn | Visualization |
---

## 📦 Requirements

```
pandas
numpy
scikit-learn
matplotlib
seaborn
```

> Install all with: `pip install -r requirements.txt`

---

## 🔮 Future Scope

- [ ] Integrate real soil and weather data from government APIs
- [ ] Add more ML models (Random Forest, XGBoost) for comparison
- [ ] Build a REST API using Flask or FastAPI
- [ ] Develop a mobile-friendly UI for farmers
- [ ] Support regional language inputs (Tamil, Hindi, Punjabi)
- [ ] Add satellite/remote sensing data as features
