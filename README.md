# 🌎 Climate Analysis of Brazil – INMET Data

Comprehensive climate analysis of Brazil using historical meteorological data from INMET (National Institute of Meteorology).

---

## 📌 Project Objective

This project aims to:

- Analyze temperature evolution across Brazilian regions
- Identify the hottest and coldest states
- Detect extreme heat events (P95 methodology)
- Study precipitation distribution
- Perform statistical trend analysis
- Build a simple 10-year temperature projection
- Create spatial visualizations using choropleth maps

---

## 📊 Dataset

- Source: INMET (via Kaggle)
- Period: 2000 – 2026
- Stations: Nationwide coverage
- Variables:
  - Average temperature
  - Maximum temperature
  - Minimum temperature
  - Precipitation
  - Region and State information

---

## 🧠 Methodology

1. Data cleaning and preprocessing  
2. Time feature engineering (year, month, decade)  
3. Aggregation by region and state  
4. Extreme heat detection using 95th percentile  
5. Linear regression for trend estimation  
6. Spatial analysis using GeoJSON choropleth maps  
7. 10-year projection using regression model  

---

## 🔥 Key Findings

- Statistically significant warming trend detected.
- Increase in extreme heat events over time.
- Regional temperature heterogeneity across Brazil.
- Southern states show higher thermal amplitude.
- Forecast model indicates continued warming in the next decade.

---

## 🗺️ Visual Insights

### Temperature Trend with Regression
(Insert image here)

### Choropleth Map – Average Temperature by State
(Insert image here)

### Animated Map – Climate Evolution Over Time
(Insert image here)

---

## 📈 Technologies Used

- Python
- Pandas
- NumPy
- Plotly
- SciPy
- KaggleHub

---

## ⚙️ How to Run

```bash
git clone https://github.com/your-username/climate-analysis-brazil.git
cd climate-analysis-brazil
pip install -r requirements.txt
jupyter notebook
