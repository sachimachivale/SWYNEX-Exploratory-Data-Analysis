# SWYNEX – Exploratory Data Analysis (EDA)

## 📌 Project Overview

This project is part of **Task 2 of my internship at SWYNEX Technologies**.

The main objective of this project is to perform Exploratory Data Analysis (EDA) on a Food Delivery Dataset using Python. The analysis helps understand the dataset, identify patterns and trends, compare delivery times, and discover useful insights.

## 🎯 Objectives

- Understand the structure of the dataset.
- Calculate important statistical measures.
- Identify patterns and trends in delivery time.
- Analyze the effect of traffic, weather, distance, and other factors.
- Create visualizations to understand the data.
- Identify unusual values (outliers).

## 🛠️ Tools and Technologies Used

- **Python** – Programming language
- **Google Colab** – Development environment
- **Pandas** – Data analysis and manipulation
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical visualization

## 📂 Dataset Information

The project uses a cleaned Food Delivery Dataset.

- **Total Records:** 1,000
- **Total Columns:** 9

### Dataset Columns

| Column Name | Description |
|---|---|
| Order_ID | Unique order identification |
| Distance_km | Delivery distance in kilometres |
| Weather | Weather conditions |
| Traffic_Level | Traffic conditions |
| Time_of_Day | Time of order |
| Vehicle_Type | Delivery vehicle |
| Preparation_Time_min | Food preparation time |
| Courier_Experience_yrs | Courier experience in years |
| Delivery_Time_min | Total delivery time in minutes |

## 🔍 Steps Performed

1. **Importing Libraries:** Imported Pandas, NumPy, Matplotlib, and Seaborn.
2. **Loading Dataset:** Loaded the cleaned Food Delivery Dataset using Pandas.
3. **Data Inspection:** Checked dataset shape, column names, data types, and statistical information.
4. **Data Quality Check:** Checked missing values and duplicate records.
5. **Statistical Analysis:** Calculated mean, median, standard deviation, minimum, and maximum values.
6. **Data Visualization:** Created histograms, count plots, bar charts, scatter plots, and a correlation heatmap.
7. **Category Analysis:** Compared delivery times based on traffic, weather, time of day, and vehicle type.
8. **Distance Analysis:** Compared average delivery times across different distance groups.
9. **Correlation Analysis:** Studied relationships between numerical variables.
10. **Outlier Detection:** Used the IQR method to identify unusual delivery-time values.

## 📊 Key Findings and Insights

The analysis revealed the following important insights:

1. **Traffic:** High traffic has the highest average delivery time of approximately 64.81 minutes.
2. **Weather:** Snowy weather has the highest average delivery time of approximately 67.11 minutes.
3. **Delivery Distance:** Average delivery time increases with distance, from 34.33 minutes for 0–5 km to 79.40 minutes for 15–20 km.
4. **Distance Correlation:** Delivery distance has a strong positive correlation of 0.781 with delivery time.
5. **Preparation Time:** Preparation time has a positive correlation of 0.307 with delivery time.
6. **Time of Day:** Average delivery times are relatively similar across morning, afternoon, evening, and night.
7. **Outliers:** Six delivery-time outliers were identified using the IQR method.

## 📈 Visualizations Created

The project includes:

- Delivery Time Distribution Histogram
- Order Count by Categories
- Average Delivery Time by Traffic
- Average Delivery Time by Weather
- Average Delivery Time by Vehicle Type
- Scatter Plots for Numerical Variables
- Correlation Heatmap
- Average Delivery Time by Distance Group
- Delivery Time Outlier Box Plot

## 📝 Conclusion

This Exploratory Data Analysis project helped me understand the Food Delivery Dataset and discover meaningful patterns.

The analysis showed that delivery distance, traffic conditions, and weather are important factors associated with delivery time. Visualizations and statistical methods helped identify trends and unusual values in the dataset.

Through this task, I gained practical experience in Python, data analysis, statistical calculations, and data visualization.

## 📁 Project Files

- `Exploratory_Data_Analysis.ipynb` – Jupyter Notebook containing the analysis and visualizations.
- `Food_Delivery_Cleaned.csv` – Cleaned dataset used for the analysis.
- `README.md` – Project documentation.

## 👩‍💻 Internship Details

**Company:** SWYNEX Technologies  
**Task:** Task 2 – Exploratory Data Analysis  
**Domain:** Data Analytics  
**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Google Colab

---

*This project was completed as part of my Data Analytics Internship at SWYNEX Technologies.*
