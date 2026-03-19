# Rwanda CO2 Emissions Prediction MVP

An end-to-end machine learning pipeline for predicting weekly CO2 emissions across geographic locations in Rwanda using satellite-derived atmospheric data.

## 🎯 Project Overview

- **Training Data**: 79,023 rows × 76 columns (2019-2021)
- **Test Data**: 24,353 rows × 75 columns (2022)
- **Target Variable**: CO2 emissions in tonnes (heavily right-skewed)
- **Geographic Coverage**: Rwanda (lat: -3.3 to -0.51, lon: 28.2 to 31.5)

## 🚀 Quick Start

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

2. **Launch Jupyter Notebook:**
   ```bash
   jupyter notebook rwanda_co2_emissions_prediction.ipynb
   ```

3. **Run Streamlit App (optional):**
   ```bash
   streamlit run co2_emission_app.py
   ```

## 📊 Pipeline Components

### 1. Data Ingestion & Cleaning
- Load train/test CSV files
- Drop columns with >90% missing values (UvAerosolLayerHeight)
- Impute remaining missing values with median
- Remove duplicate rows

### 2. Target Transformation
- Apply `log1p` transform to handle right skew (skew ~10.17)
- Inverse transform predictions using `expm1`

### 3. Feature Engineering
- **Cyclical Features**: `sin_week`, `cos_week` from week numbers
- **Location Clustering**: `location_id` from rounded coordinates
- **Temporal Features**: Lag emissions (previous week)
- **Rolling Features**: 4-week rolling mean per location

### 4. Model Training
- **Baseline**: Random Forest Regressor
- **Primary**: XGBoost Regressor (handles missing values natively)
- **Validation**: 5-fold cross-validation stratified by year
- **Metric**: RMSE on log-transformed target

### 5. Model Evaluation
- MAE, RMSE, and R² on validation set
- Predicted vs actual scatter plots
- Residual distribution analysis
- Top 20 feature importance visualization

### 6. Geographic Visualization
- Interactive Folium map of Rwanda
- Color-coded markers (green=low, red=high emissions)
- Popups showing coordinates and predicted values
- Regional emission analysis

### 7. Deployment (Optional)
- Streamlit web application
- Input: latitude, longitude, week number, year
- Output: predicted CO2 emission
- Interactive mini-map display

## 🎯 Success Criteria

✅ **Validation RMSE < 0.5** (log scale)  
✅ **Clean geo-visualization** across Rwanda  
✅ **End-to-end pipeline** in single notebook  

## 📁 Project Structure

```
Climate Change Modeling/
├── rwanda_co2_emissions_prediction.ipynb  # Main notebook
├── requirements.txt                       # Dependencies
├── README.md                             # This file
├── co2_emission_app.py                   # Streamlit app
├── rwanda_co2_emissions_map.html         # Interactive map
└── train.csv / test.csv                  # Data files (add your data)
```

## 🔧 Tech Stack

- **Core**: Python, Pandas, NumPy
- **ML**: Scikit-learn, XGBoost
- **Visualization**: Matplotlib, Seaborn, Folium
- **Deployment**: Streamlit, Jupyter

## 📈 Model Performance

- **Random Forest**: Baseline performance
- **XGBoost**: Primary model with better accuracy
- **Cross-validation**: 5-fold stratified by year
- **Key Features**: Temporal cycles, location clustering, lag emissions

## 🗺️ Geographic Insights

- **Coverage**: Entire Rwanda with satellite sensor data
- **Regional Analysis**: North, South, East, West emission patterns
- **Interactive Map**: Color-coded by emission levels
- **Temporal Trends**: Weekly predictions for 2022

## 🚀 Next Steps

1. **Data Integration**: Connect to real satellite APIs
2. **Advanced Features**: Weather data, economic indicators
3. **Ensemble Methods**: Combine multiple models
4. **Cloud Deployment**: Scale predictions across regions
5. **Uncertainty Quantification**: Add confidence intervals

## 📞 Contact

For questions or collaboration opportunities, please refer to the project documentation or open an issue.

---

**Note**: Replace the sample data in the notebook with your actual train/test CSV files for production use.
