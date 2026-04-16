# 🚗 Car Data Analysis & Price Prediction

## 📌 Overview

This project focuses on **data analysis and basic machine learning** on a car dataset to uncover insights related to **fuel efficiency, performance, and pricing**.

The workflow includes **data cleaning, exploratory data analysis (EDA), visualization, and predictive modeling** to understand how different features influence car prices and efficiency.

---

## 🎯 Objective

* Analyze car dataset to identify key patterns and relationships
* Understand factors affecting **fuel efficiency and pricing**
* Build a basic machine learning model to predict car prices

---

## 📂 Dataset

The dataset contains information about various cars, including:

* Make, Model, Type
* Origin (Asia, Europe, etc.)
* Engine Size, Cylinders, Horsepower
* MPG (City & Highway)
* Price (MSRP, Invoice)
* Weight, Length, Wheelbase

---

## ⚙️ Tools & Technologies

* Python 🐍
* Pandas
* Matplotlib
* Seaborn
* Scikit-learn

---

## 🧹 Data Cleaning

* Handled missing values using **mean, median, and mode**
* Converted price columns (`MSRP`, `Invoice`) from **string to numeric format**
* Ensured dataset consistency for accurate analysis

---

## 🔍 Exploratory Data Analysis

### 📊 Brand Distribution

* Identified dominant brands in the dataset
* Observed imbalance in brand representation

### 📉 Fuel Efficiency Analysis

* Heavier vehicles tend to have **lower fuel efficiency**
* Certain regions produce more fuel-efficient cars

### 💰 Price Analysis

* Horsepower shows a **positive relationship with price**
* Premium brands have higher average pricing

---

## 📈 Visualizations

* Scatter plot: **Weight vs MPG (Fuel Efficiency)**
* Bar chart: **Fuel efficiency across regions**
* Heatmap: **Correlation between numerical features**

---

## 🤖 Machine Learning (Basic)

### Models Used:

* Linear Regression
* Random Forest Regressor

### 📊 Performance:

* Linear Regression → **R² = 0.73**
* Random Forest → **R² = 0.79**

### 📌 Key Insight:

* Random Forest performed better, indicating **non-linear relationships** in car pricing

---

## 🔎 Feature Importance

* Identified key factors influencing car prices:

  * Engine Size
  * Horsepower
  * Weight

---

## 📊 Key Insights

* Heavier cars generally have **lower mileage**
* Higher horsepower leads to **higher prices**
* Dataset is **skewed toward certain brands (e.g., Toyota)**
* Car pricing is influenced by **multiple interacting factors**

---

## 🚀 How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/your-username/car-data-analysis.git
   ```

2. Install dependencies:

   ```bash
   pip install pandas matplotlib seaborn scikit-learn
   ```

3. Run the script:

   ```bash
   python car_dataset.py
   ```

---

## 📈 Future Improvements

* Add more features (categorical encoding)
* Improve model accuracy with advanced algorithms
* Build interactive dashboard (Streamlit / Power BI)

---

## 👩‍💻 Author

**Korupolu Siri**

---

## ⭐ Conclusion

This project demonstrates how **data analysis combined with basic machine learning** can uncover meaningful insights and build predictive models. It highlights the importance of **data preprocessing, visualization, and interpretation** in real-world datasets.

---
<img width="652" height="529" alt="Image" src="https://github.com/user-attachments/assets/e2c66556-b4ee-44be-9645-0fd563d9085f" />
<img width="675" height="536" alt="Image" src="https://github.com/user-attachments/assets/8bde1122-3b51-4d88-8343-d07a729f8350" />
<img width="692" height="470" alt="Image" src="https://github.com/user-attachments/assets/d63bf544-add9-45e8-adc2-621ee6558fde" />
<img width="899" height="625" alt="Image" src="https://github.com/user-attachments/assets/6fb3411d-667a-4835-912d-90344003ba4b" />
