# customer_behaviour_analysis
data analytics project showcasing customer behaviour analysis using python , sql , power BI
# Customer Shopping Behavior Analysis

## 📌 Overview

This project focuses on analyzing customer shopping behavior to identify purchasing patterns, customer preferences, sales trends, and revenue insights.

The project follows an end-to-end data analytics workflow, starting with data loading and exploratory data analysis (EDA), followed by data cleaning, SQL-based analysis, dashboard development, and business reporting.

The objective is to transform raw customer data into meaningful insights that can support better business decisions.

## 📂 Dataset

**Dataset:** Customer Shopping Behavior Dataset

The dataset contains customer-level shopping information, including:

- Customer ID
- Age and Gender
- Category and Item Purchased
- Purchase Amount
- Review Rating
- Shipping Type
- Discount Applied
- Subscription Status
- Previous Purchases
- Frequency of Purchases

The dataset is used to understand customer purchasing habits, spending patterns, product performance, and subscription behavior.

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis and preprocessing |
| Pandas & NumPy | Data manipulation and cleaning |
| Jupyter Notebook | Exploratory Data Analysis |
| PostgreSQL | Database management and SQL analysis |
| MySQL / SQL Server | Alternative database platforms |
| Power BI | Interactive dashboard development |
| Gamma AI | Presentation and PPT creation |
| MS Excel | Data inspection and reporting |

## 🔄 Project Workflow

### 1. Data Loading
- Imported the dataset using Pandas.
- Loaded the data into a Jupyter Notebook.
- Inspected the dataset structure, columns, and data types.

### 2. Exploratory Data Analysis (EDA)
- Used `head()`, `info()`, and `describe()` to understand the dataset.
- Identified missing values.
- Examined numerical and categorical variables.
- Explored customer demographics and purchasing patterns.

### 3. Data Cleaning & Transformation
- Handled missing review ratings using category-wise median values.
- Standardized column names.
- Created age groups using quartile-based segmentation.
- Converted purchase frequency into numerical day values.
- Removed redundant columns after checking data consistency.
- Prepared the cleaned dataset for database analysis.

### 4. SQL Analysis

Loaded the cleaned dataset into PostgreSQL using SQLAlchemy and performed business-oriented SQL analysis.

Key SQL concepts used:

- SELECT, WHERE, GROUP BY, ORDER BY
- Aggregate Functions (SUM, AVG, COUNT)
- Subqueries
- CASE Statements
- Common Table Expressions (CTEs)
- Window Functions (ROW_NUMBER)
- Filtering using HAVING

**Business Questions Explored:**

1. Revenue comparison between male and female customers.
2. Customers using discounts while spending above average.
3. Top 5 products based on average review ratings.
4. Comparison of Standard and Express shipping spending.
5. Spending comparison between subscribers and non-subscribers.
6. Products with the highest discount usage percentage.
7. Customer segmentation into New, Returning, and Loyal customers.
8. Top 3 most purchased products within each category.
9. Subscription behavior among repeat buyers.
10. Revenue contribution by different age groups.

### 5. Dashboard Development – Power BI

Developed an interactive Power BI dashboard to present important business metrics and analytical findings.

The dashboard focuses on:
- Customer demographics
- Purchase behavior
- Revenue analysis
- Product and category performance
- Subscription insights
- Discount and shipping analysis

### 6. Reporting & Presentation

- Prepared a business-oriented analytical report summarizing the findings.
- Created a PowerPoint presentation using Gamma AI.
- Presented key insights and findings in a clear and understandable format.

## 📊 Dashboard

The Power BI dashboard provides a visual overview of customer shopping behavior and business performance.

**Dashboard Preview:**

<!-- Add your Power BI dashboard screenshot here -->

![Dashboard Preview](images/dashboard.png)

## 📈 Key Analysis & Results

The project aims to identify actionable insights in the following areas:

- Customer spending patterns across demographics.
- Product popularity and customer satisfaction.
- Revenue contribution across customer segments.
- Impact of discounts on purchasing behavior.
- Subscription trends and repeat customer behavior.
- Shipping preferences and purchasing frequency.

The analysis helps understand customer behavior and supports data-driven business decisions.

## 📁 Project Structure

```text
Customer-Behavior-Analysis/
│
├── data/
│   └── customer_shopping_behavior.csv
│
├── notebooks/
│   └── sales_analysis.ipynb
│
├── sql/
│   └── customer_behavior_sql_queries.sql
│
├── dashboard/
│   └── customer_behavior_dashboard.pbix
│
├── report/
│   └── customer_behavior_report.pdf
│
├── presentation/
│   └── customer_behavior_presentation.pptx
│
├── images/
│   └── dashboard.png
│
├── requirements.txt
│
└── README.md
```

## ⚙️ How to Run

### Prerequisites

Make sure you have installed:

- Python 3.x
- Jupyter Notebook
- PostgreSQL
- Power BI Desktop

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/Customer-Behavior-Analysis.git
```

### Step 2: Navigate to the Project Folder

```bash
cd Customer-Behavior-Analysis
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Load the Dataset

Place the dataset inside the `data` folder and update the file path in the notebook if required.

### Step 5: Run the Python Notebook

```bash
jupyter notebook
```

Open `sales_analysis.ipynb` and execute the cells sequentially.

### Step 6: Connect PostgreSQL

Configure your PostgreSQL database connection using your own database credentials.

Load the cleaned dataset into PostgreSQL and execute the SQL queries from the `sql` folder.

### Step 7: Explore the Dashboard

Open the Power BI `.pbix` file using Power BI Desktop.

## 🎯 Skills Demonstrated

- Data Cleaning & Preprocessing
- Exploratory Data Analysis (EDA)
- Python Programming
- Pandas & NumPy
- SQL Query Writing
- PostgreSQL Database Integration
- Data Visualization
- Power BI Dashboard Development
- Business Analysis
- Data Storytelling & Reporting

## 👨‍💻 Author

**Subrata Kundu**

Aspiring Data Analyst | Python | SQL | PostgreSQL | Power BI

[LinkedIn](https://www.linkedin.com/in/subrata-kundu-283a6a286)

---

⭐ If you find this project useful, feel free to explore the repository!
