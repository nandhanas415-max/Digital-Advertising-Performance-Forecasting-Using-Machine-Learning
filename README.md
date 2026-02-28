# Digital Advertising Performance Forecasting Using Machine Learning

## 📌 Problem Statement
Digital marketing campaigns generate large volumes of performance data, but businesses often struggle to predict which campaigns will deliver strong conversion results.  
This project builds a regression-based machine learning model to forecast ad conversions and support data-driven marketing decisions.

---

## 📊 Dataset Information
- Dataset Name: KAG_conversion_data.csv
- Source: Kaggle
- Rows: 1,143
- Columns: 11

### Key Features:
- ad_id
- xyz_campaign_id
- age
- gender
- interest
- Impressions
- Clicks
- Spent
- Total_Conversion
- Approved_Conversion

The dataset contains campaign performance metrics along with demographic targeting information.

---

## 🛠 Tools & Technologies Used
- Python (Pandas, NumPy)
- Scikit-learn (Regression Modeling)
- Matplotlib & Seaborn (Visualization)
- Power BI (Interactive Dashboard)
- Streamlit (Real-time Prediction App)

---

## 🔄 Methodology
1. Data cleaning and preprocessing
2. Exploratory Data Analysis (EDA)
3. Correlation analysis between impressions, clicks, spend, and conversions
4. Regression model development to predict Total Conversions
5. Model evaluation using performance metrics
6. Dashboard creation in Power BI
7. Deployment of Streamlit app for real-time prediction

---

## 📈 Key Insights
- Higher impressions alone do not guarantee higher conversions.
- Targeted demographic segments showed better ROI compared to broad campaigns.
- Moderate spending with optimized targeting improved conversion efficiency.
- Click behavior strongly influences conversion performance.

---

## 💡 Business Impact
This project helps marketing teams:
- Predict campaign conversion outcomes before heavy investment
- Identify high-performing audience segments
- Reduce inefficient ad spending
- Improve overall campaign ROI

---

## 📊 Dashboard Preview
<img width="1186" height="692" alt="Screenshot (124)" src="https://github.com/user-attachments/assets/c942bd2d-7409-4adb-9d1b-b875e02301fd" />

Higher impressions do not always lead to higher conversions
Age group 30–34 shows better conversion rates.
Female users have slightly higher approved conversions.
Moderate spending often outperforms very high spend.
Campaign efficiency varies by user interest and demographic.



---

## 🚀 Streamlit Application
<img width="1163" height="697" alt="Screenshot (125)" src="https://github.com/user-attachments/assets/f86054d1-a744-4825-b536-bc1dbb4ed76f" />

The Streamlit application allows users to input campaign metrics and generate real-time conversion predictions for decision support.
