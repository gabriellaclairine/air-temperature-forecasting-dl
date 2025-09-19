# 🌡️ Air Temperature Forecasting with Deep Learning

This project develops **deep learning models** to forecast **air temperature** using environmental and pollutant sensor data.  
It includes **exploratory data analysis (EDA)**, preprocessing, time series decomposition, and deep learning forecasting architectures.

---

## ⚙️ Project Workflow

1. **Exploratory Data Analysis (EDA)**  
   - Reviewed distributions of meteorological and pollutant variables.  
   - Explored seasonal and trend patterns of air temperature.  
   - Checked for missing values and anomalies.  

2. **Preprocessing**  
   - Cleaned and normalized features using **RobustScaler**.  
   - Engineered time-based features for sequence modeling.  
   - Prepared multivariate inputs (pollutants, weather indicators).  

3. **Time Series Decomposition**  
   - Applied **classical decomposition** and **STL decomposition** to study long-term trends and seasonality in temperature.  

4. **Deep Learning Modeling**  
   - Implemented models such as fully connected networks, with potential extensions to **LSTM, GRU, or Transformers**.  
   - Trained on historical data to forecast future air temperature.  
   - Evaluated models using **MAE, RMSE, R², and MAPE**.  

---

## 📈 Results and Conclusion

- Deep learning models captured seasonal patterns in **air temperature** effectively.  
- Forecasts achieved reasonable accuracy compared to baseline statistical methods.  
- The approach demonstrates the potential of combining environmental variables with deep learning for **climate and pollution studies**.
