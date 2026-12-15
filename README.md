# Customer-Churn-Analysis
# 📊 Telecom Customer Churn Analysis

## 📌 Project Overview

Telecom Customer Churn Analysis is a data analytics project that focuses on understanding customer behaviour and identifying the key factors contributing to customer churn.

The project uses Python, SQL and Power BI to clean, explore and analyse telecom customer data. It also presents business insights through an interactive Power BI dashboard to help understand customer retention patterns.

The analysis is based on the **Telco Customer Churn dataset**, which contains information about 7,043 customers, including their demographics, services, contract details, monthly charges and churn status.

## 🎯 Project Objectives

- Understand customer churn patterns.
- Clean and prepare raw customer data.
- Perform Exploratory Data Analysis (EDA).
- Analyse customer behaviour using Python and SQL.
- Identify factors associated with higher customer churn.
- Create an interactive Power BI dashboard.
- Generate meaningful business insights and recommendations.

## 🛠️ Tools and Technologies

| Tool | Purpose |
|---|---|
| Python | Data cleaning and analysis |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| SQL | Data querying and analysis |
| Power BI | Interactive dashboard |
| Google Colab | Notebook development |

## 📂 Dataset Information

**Dataset:** Telco Customer Churn

**Total Records:** 7,043 customers

The dataset contains customer information such as:

- Customer demographics
- Gender and senior citizen status
- Tenure
- Contract type
- Internet and phone services
- Monthly charges
- Total charges
- Payment methods
- Customer churn status

## 📁 Project Structure

```text
telecom-customer-churn-analysis/
│
├── data/
│   ├── raw/
│   │   └── WA_Fn-UseC_-Telco-Customer-Churn.csv
│   │
│   ├── processed/
│   │   └── cleaned_customer_churn.csv
│   │
│   └── analysis_outputs/
│       ├── contract_churn_analysis.csv
│       ├── monthly_charges_churn_analysis.csv
│       ├── service_churn_analysis.csv
│       └── tenure_churn_analysis.csv
│
├── images/
│   ├── dashboard_overview_1.webp
│   └── dashboard_overview_2.webp
│
├── notebooks/
│   └── Customer_Churn_Analysis.ipynb
│
├── powerbi/
│   └── Customer_Churn_Dashboard.pbix
│
├── README.md
├── requirements.txt
└── .gitignore
```

## 🔍 Project Workflow

### 1. Data Cleaning and Preparation

- Loaded the raw telecom customer dataset.
- Checked for missing and duplicate values.
- Handled inconsistent data formats.
- Converted relevant columns into appropriate data types.
- Prepared the dataset for further analysis.

### 2. Exploratory Data Analysis (EDA)

Performed exploratory analysis to understand customer behaviour and churn patterns.

The analysis covered:

- Customer distribution by gender.
- Churn distribution.
- Customer tenure.
- Contract types.
- Monthly charges.
- Internet and phone services.
- Number of services used by customers.

### 3. SQL Analysis

Used SQL queries to analyse customer data and identify patterns.

The analysis focused on:

- Churn by contract type.
- Customer churn by tenure.
- Monthly charges and churn.
- Churn based on the number of services.
- Customer segmentation and aggregation.

### 4. Power BI Dashboard

Created an interactive dashboard to present the analysis and business insights.

Dashboard highlights:

- Total customer overview.
- Customer churn distribution.
- Churn by contract type.
- Churn by tenure group.
- Churn by number of services.
- Customer demographics.
- Interactive charts and visualizations.

## 📊 Dashboard Preview

### Dashboard Overview 1

![Dashboard Overview 1](images/dashboard_overview_1.webp)

### Dashboard Overview 2

![Dashboard Overview 2](images/dashboard_overview_2.webp)

## 💡 Key Business Insights

The analysis highlighted the following findings:

1. **New Customer Churn:** Customers with 0–12 months of tenure had a churn rate of approximately 47.44%, indicating that new customers are more likely to leave.

2. **Month-to-Month Contracts:** Customers with month-to-month contracts had a churn rate of approximately 42.71%, showing a higher churn tendency compared with customers on longer contracts.

3. **Monthly Charges:** Customers with higher monthly charges showed a churn rate of approximately 37.82%, suggesting a relationship between pricing and customer retention.

4. **Single-Service Customers:** Customers using only one service had a churn rate of approximately 45.76%, indicating a potential opportunity to improve service engagement.

5. **Two-Year Contracts:** Customers with two-year contracts had a churn rate of approximately 2.83%, showing stronger customer retention.

## 📈 Business Recommendations

Based on the analysis, the following recommendations can help improve customer retention:

- Introduce special offers and onboarding support for new customers.
- Encourage month-to-month customers to consider long-term contracts.
- Review pricing plans for customers with higher monthly charges.
- Promote relevant additional services to improve customer engagement.
- Introduce loyalty benefits for existing customers.
- Monitor customer churn patterns regularly.

## ▶️ How to Run the Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/telecom-customer-churn-analysis.git
```

### Step 2: Open the Google Colab Notebook

1. Open [Google Colab](https://colab.research.google.com/).
2. Select **File → Upload Notebook**.
3. Upload `Customer_Churn_Analysis.ipynb`.
4. Upload the required dataset when prompted.
5. Run the notebook cells to perform the analysis.

### Step 3: Install Required Libraries

If needed, run:

```python
!pip install pandas numpy matplotlib seaborn
```

### Step 4: Open the Power BI Dashboard

1. Download the `.pbix` file from the `powerbi` folder.
2. Open it using Microsoft Power BI Desktop.
3. Explore the dashboard and its visualizations.

## 🚀 Future Improvements

- Add more customer segmentation analysis.
- Explore additional factors affecting customer retention.
- Improve dashboard interactivity.
- Include more detailed customer behaviour analysis.
- Update the analysis with newer customer data.

## 👩‍💻 Author

**Sakshi Shimpi**

Aspiring Data Analyst

**Skills:** Python | SQL | Power BI | Excel | Data Cleaning | Exploratory Data Analysis | Data Visualization

---

⭐ If you find this project useful, consider giving the repository a star!
