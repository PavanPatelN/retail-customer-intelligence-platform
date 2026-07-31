# 📊 Retail Customer Intelligence Platform

## Customer Segmentation, Product Recommendation & Business Analytics

🔗 **Live App:** https://retail-customer-intelligence-platform-jkmnnfvutrpugbsn2wyyox.streamlit.app

🔗 **GitHub Repository:** https://github.com/PavanPatelN/retail-customer-intelligence-platform

---

# 📌 Project Overview

Retail Customer Intelligence Platform is an end-to-end Data Science and Machine Learning project designed to help retail businesses analyze customer purchasing behavior and make data-driven decisions.

The project uses **RFM (Recency, Frequency, Monetary) Analysis** and **K-Means Clustering** to segment customers based on purchasing patterns. It also implements an **Item-Based Collaborative Filtering** recommendation engine to suggest similar products based on customer purchase history.

An interactive **Streamlit** web application provides business users with customer insights, product recommendations, executive dashboards, and analytics in real time.

---

# 🎯 Project Objectives

- Segment customers based on purchasing behavior
- Identify High-Value, Medium-Value, Low-Value, and At-Risk customers
- Build a Machine Learning-based product recommendation system
- Develop an interactive business analytics dashboard
- Provide actionable business insights for marketing and customer retention
- Create a production-ready Streamlit application

---

# 📊 Dataset

**Source:** Online Retail Transaction Dataset

**Dataset Type:** Transactional E-Commerce Data

### Key Features

- InvoiceNo
- InvoiceDate
- CustomerID
- Description
- Quantity
- UnitPrice
- Country

> **Note:** The original dataset files (`online_retail.csv` and `cleaned_online_retail.csv`) are not included in this GitHub repository because they exceed GitHub's web upload size limit. To keep the repository lightweight and accessible, only the source code, notebooks, and trained model are provided.
>
> You can download the Online Retail dataset from the UCI Machine Learning Repository or another publicly available source, then place the dataset files inside the `data/` folder before running the application.

---

# 🧠 Methodology

## 1. Data Preprocessing

- Removed missing CustomerID records
- Filtered cancelled and invalid transactions
- Removed duplicate records
- Created TotalPrice feature
- Cleaned and prepared the dataset for analysis

---

## 2. Exploratory Data Analysis (EDA)

Performed detailed exploratory analysis including:

- Country-wise sales analysis
- Product-wise sales analysis
- Revenue distribution
- Transaction trends
- Correlation analysis
- Customer purchasing behavior

---

## 3. RFM Analysis

Calculated customer metrics using:

- **Recency** – Days since the customer's last purchase
- **Frequency** – Number of purchases made
- **Monetary** – Total amount spent by the customer

---

## 4. Customer Segmentation

Applied **K-Means Clustering** to classify customers into four business segments:

- 👑 High Value Customers
- ⭐ Medium Value Customers
- 🌱 Low Value Customers
- ⚠️ At-Risk Customers

These customer segments help businesses create targeted marketing strategies and improve customer retention.

---

## 5. Product Recommendation System

Developed an **Item-Based Collaborative Filtering** recommendation engine using **Cosine Similarity** on the customer-product purchase matrix.

The recommendation system suggests products that are commonly purchased together based on historical buying patterns.

---

# 🖥️ Application Features

### 👥 Customer Segmentation

- Customer Lookup
- RFM Analysis
- Customer Segment Prediction
- Customer Comparison
- Marketing Strategy Recommendations

### 🛍️ Product Recommendation

- Item-Based Collaborative Filtering
- Similar Product Recommendations
- Product Search
- Cosine Similarity Recommendations

### 📈 Business Analytics Dashboard

- Executive KPI Dashboard
- Customer Distribution Analysis
- Revenue Analysis
- Monthly Revenue Trend
- Cluster Analysis
- Interactive Plotly Visualizations

---

# 📁 Project Structure

```
retail-customer-intelligence-platform/

│── app.py
│── README.md
│── requirements.txt

├── data/
│   ├── online_retail.csv
│   └── cleaned_online_retail.csv

├── notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_data_preprocessing.ipynb
│   ├── 03_eda.ipynb
│   ├── 04_rfm_clustering.ipynb
│   └── 05_recommendation_system.ipynb

├── models/
│   └── rfm_kmeans.pkl

└── .gitignore
```

---

# ⚙️ Technologies Used

### Programming Language

- Python

### Data Analysis

- Pandas
- NumPy

### Data Visualization

- Plotly
- Matplotlib
- Seaborn

### Machine Learning

- Scikit-learn
- K-Means Clustering
- Cosine Similarity

### Web Framework

- Streamlit

### Version Control

- Git
- GitHub

---

# 📈 Business Value

This platform enables businesses to:

- Identify loyal and high-value customers
- Detect customers likely to churn
- Improve customer retention strategies
- Increase cross-selling opportunities
- Personalize marketing campaigns
- Support data-driven decision making

---

# 🚀 How to Run the Project

### Clone the repository

```bash
git clone https://github.com/PavanPatelN/retail-customer-intelligence-platform.git
```

### Navigate to the project directory

```bash
cd retail-customer-intelligence-platform
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Run the application

```bash
streamlit run app.py
```

---

# 📷 Dashboard Preview

*(Add screenshots of your application after uploading them to GitHub.)*

---

# 👨‍💻 About This Project

This project demonstrates practical applications of customer analytics, machine learning, and business intelligence using real-world retail transaction data.

The current version includes UI enhancements, dashboard improvements, business KPI visualizations, customer segmentation, and an interactive recommendation system built using Streamlit.

---

# 👤 Author

## Pavan Patel N

📧 Email: **pavanmce09@gmail.com**

🔗 GitHub: **https://github.com/PavanPatelN**

🔗 LinkedIn: **https://www.linkedin.com/in/pavan-patel-n/**

---

# 📄 License

This project is intended for educational, learning, and portfolio purposes.

If you build upon existing open-source work, please follow the applicable license terms and provide appropriate attribution where required.
