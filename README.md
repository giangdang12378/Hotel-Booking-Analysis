# 🏨 Hotel Booking Analysis

An end-to-end **Data Analytics** and **Machine Learning** project built using **Python** and **Power BI**.

The objective of this project is to analyze hotel booking behavior, identify the main factors influencing booking cancellations, and build a machine learning model to predict whether a booking will be canceled.

---

# 📌 Project Overview

Hotel booking cancellations can significantly impact hotel revenue, room allocation, and operational planning.

This project analyzes over **119,000 hotel bookings** between **2015 and 2017** to:

- Explore booking patterns
- Understand cancellation behavior
- Build interactive business dashboards
- Develop a machine learning model for cancellation prediction

---

# Dataset

**Dataset:** Hotel Booking Demand Dataset

**Source:** https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand

- Total Records: **119,390**
- Time Period: **2015 – 2017**
- Hotels:
  - City Hotel
  - Resort Hotel

Target Variable:

- **is_canceled**
  - 0 = Not Canceled
  - 1 = Canceled

---

## Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Power BI
- Jupyter Notebook

---

# 📂 Project Workflow

## 1. Data Cleaning

Performed data preprocessing including:

- Handling missing values
- Data type conversion
- Duplicate checking
- Data validation

---

## 2. Feature Engineering

Created additional features to improve analysis:

- Lead Time Group
- Booking Length
- Booking Changes Group
- Stay Length

---

## 3. Exploratory Data Analysis (EDA)

Explored:

- Booking trends
- Cancellation patterns
- Customer behavior
- Market segments
- Hotel performance

---

## 4. Power BI Dashboard

Developed an interactive dashboard consisting of three pages.

### Executive Overview

![Executive Overview](images/executive_overview.png)

Shows:

- Total Bookings
- Cancellation Rate
- Average ADR
- Average Lead Time
- Monthly Booking Trends
- Customer Type Distribution

---

### Cancellation Analysis

![Cancellation Analysis](images/cancellation_analysis.png)

Analyzes cancellation behavior by:

- Lead Time
- Deposit Type
- Booking Changes
- Distribution Channel
- Market Segment

---

### Customer & Booking Insights

![Customer Insights](images/customer_booking_insights.png)

Provides insights into:

- Booking Length Distribution
- Average Stay Length
- ADR by Market Segment
- Booking Trends
- Customer Types

---

# Machine Learning

## Objective

Predict whether a hotel booking will be canceled.

Target Variable:

```
is_canceled
```

### Models Implemented

- Logistic Regression
- Decision Tree
- Random Forest

---

## Model Performance

| Model | Accuracy |
|--------|----------|
| Logistic Regression | 81% |
| Decision Tree | 85% |
| Random Forest | **89%** |

Random Forest achieved the best overall performance and was selected as the final model.

## Random Forest Confusion Matrix

![Random Forest](images/confusion_matrix_rf.png)

---

## Feature Importance

![Feature Importance](images/feature_importance.png)

The Random Forest model identified the following variables as the most important predictors:

- Lead Time
- ADR
- Deposit Type
- Previous Cancellations
- Total Special Requests

---

# 💡 Key Business Insights

- Customers with longer lead times are significantly more likely to cancel their bookings.
- Deposit type strongly influences cancellation behavior.
- Higher room prices (ADR) are associated with higher cancellation risk.
- Previous cancellation history is an important predictor of future cancellations.
- Customers with more special requests tend to have lower cancellation rates.
- Lead Time was consistently identified as the strongest predictor of cancellation in both the dashboard analysis and the Random Forest model.

---

# Business Value

This project demonstrates how data analytics and machine learning can support hotel management by:

- Identifying bookings with high cancellation risk.
- Supporting overbooking strategies.
- Improving room allocation planning.
- Assisting pricing and cancellation policy decisions.

---

# 📁 Project Structure

```
HOTEL-BOOKING-ANALYTICS
│
├── data
│   ├── raw
│   └── processed
│
├── notebooks
│   ├── 01_data_cleaning.ipynb
│   └── 02_machine_learning.ipynb
│
├── powerbi
│   └── Hotel_Booking_Dashboard.pbix
│
├── images
│   ├── Cancellation_Analysis.png
│   ├── confusion_matrix_dt.png
│   ├── confusion_matrix_logistic.png
│   ├── confusion_matrix_rf.png
│   ├── Customer_&_Booking_Insights.png
│   ├── Executive_Overview.png
│   └── feature_importance.png
│
├── README.md
└── requirements.txt
```

---

# How to Run

1. Clone the repository

```
git clone https://github.com/giangdang12378/Hotel-Booking-Analysis.git
```

2. Install dependencies

```
pip install -r requirements.txt
```

3. Open the notebooks using Jupyter Notebook or VS Code.

4. Open the Power BI dashboard using Power BI Desktop.

---

# 👤 Author

**Ho Giang Dang**

GitHub https://github.com/giangdang12378

LinkedIn https://www.linkedin.com/in/giang-%C4%91%E1%BA%B7ng-h%E1%BB%93-8a7aa0350/

Portfolio https://giangdang12378.github.io/portfolio/
