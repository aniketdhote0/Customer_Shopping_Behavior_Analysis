# Customer Shopping Behavior Analysis
Data analytics project analyzing retail customer shopping trends, demographics, and purchasing patterns. Built with Python for EDA, SQL for business querying, and an interactive Power BI dashboard for executive reporting.

## 1. Overview

The **Customer Shopping Behavior Analysis** project focuses on understanding customer purchasing patterns, shopping preferences, and spending behavior using data analytics tools.

The project involves analyzing 3,900 customer transactions to identify meaningful patterns, explore customer segments, evaluate product performance, and generate business insights.

The complete analytics workflow includes Python, SQL, and Power BI, from data loading and preprocessing to database analysis and interactive dashboard development.

## 2. Dataset

The dataset contains customer shopping transaction information.

**Dataset Details:**

- Total Records: 3,900
- Total Columns: 18
- Missing Values: 37 in the Review Rating column.

**Key Features:**

- Customer Demographics: Age, Gender, Location, Subscription Status.
- Purchase Information: Item Purchased, Category, Purchase Amount, Season, Size, Color.
- Shopping Behavior: Discount Applied, Promo Code Used, Previous Purchases, Frequency of Purchases.
- Customer Feedback: Review Rating.
- Order Details: Shipping Type.

## 3. Tools & Technologies

| Technology       | Purpose                              |
| ---------------- | ------------------------------------ |
| Python           | Data analysis and preprocessing      |
| Pandas           | Data manipulation and cleaning       |
| Jupyter Notebook | Python development                   |
| PostgreSQL       | Database management and SQL analysis |
| SQL              | Business data analysis               |
| Power BI         | Interactive dashboard development    |
| GitHub           | Project hosting and documentation    |

## 4. Project Steps

### Step 1: Data Loading

- Imported the dataset using Python and Pandas.
- Explored the dataset structure and dimensions.
- Used `df.info()` and `df.describe()` for initial analysis.

### Step 2: Exploratory Data Analysis (EDA)

- Analyzed customer demographics.
- Explored purchasing patterns.
- Examined product categories and preferences.
- Identified missing values and inconsistencies.

### Step 3: Data Cleaning & Preprocessing

- Handled missing Review Rating values using the median rating of each product category.
- Standardized column names using snake_case.
- Created an `age_group` column.
- Created a `purchase_frequency_days` column.
- Checked redundant columns and removed `promo_code_used`.

### Step 4: SQL Analysis

Connected Python with PostgreSQL and imported the cleaned dataset for SQL analysis.

**Business Questions Answered:**

1. Revenue by Gender.
2. High-Spending Discount Users.
3. Top 5 Products by Rating.
4. Shipping Type Comparison.
5. Subscribers vs. Non-Subscribers.
6. Discount-Dependent Products.
7. Customer Segmentation.
8. Top 3 Products per Category.
9. Repeat Buyers & Subscriptions.
10. Revenue by Age Group.

### Step 5: Power BI Dashboard

- Developed an interactive dashboard.
- Created visualizations for important business metrics.
- Analyzed revenue, customer segments, and product performance.
- Added filters for interactive data exploration.

### Step 6: Project Report

- Documented the complete analytics workflow.
- Presented SQL analysis and results.
- Summarized dashboard insights.
- Included business recommendations.

## 5. Dashboard

An interactive Power BI dashboard was developed to visualize customer shopping behavior and business performance.

**Key Performance Indicators (KPIs):**

| Metric                  |    Value |
| ----------------------- | -------: |
| Total Customers         |    3,900 |
| Total Revenue           | $233,081 |
| Average Purchase Amount |   $59.76 |
| Average Review Rating   |     3.75 |

**Dashboard Visualizations:**

- Customer Distribution by Subscription Status.
- Revenue by Gender.
- Top 10 Products by Revenue.
- Revenue by Category.
- Revenue by Age Group.

**Interactive Filters:**

- Subscription Status
- Gender
- Product Category
- Shipping Type
- Payment Method

## 6. Results & Insights

The analysis identified several important business insights:

- Male customers generated higher total revenue than female customers.
- Express shipping had a higher average purchase amount than Standard shipping.
- Non-subscribers generated higher total revenue than subscribers.
- Gloves had the highest average rating among the five products analyzed.
- Hats had the highest percentage of discounted purchases.
- Loyal customers represented the largest customer segment.
- Young Adults contributed the highest revenue among the analyzed age groups.
- Clothing generated the highest revenue among the product categories shown in the dashboard.

## 7. Business Recommendations

Based on the analysis, the following recommendations were identified:

- **Grow Subscriptions:** Introduce exclusive offers and early-access benefits to encourage subscriptions.
- **Strengthen Customer Loyalty:** Develop targeted rewards for New, Returning, and Loyal customers.
- **Optimize Discount Strategy:** Analyze discounted products to avoid unnecessary markdowns.
- **Improve Product Positioning:** Promote products with strong sales performance and high customer ratings.
- **Refine Targeted Marketing:** Use customer demographics and purchasing patterns to improve marketing campaigns.

## 8. Skills Demonstrated

This project demonstrates practical experience in:

- Python Programming
- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Data Manipulation using Pandas
- SQL Query Writing
- PostgreSQL Database Integration
- Business Data Analysis
- Data Visualization
- Power BI Dashboard Development
- Data-Driven Decision Making
- Business Intelligence
- Data Analytics and Reporting

## 9. Author

**Aniket Dhote**

Data Analytics Enthusiast

GitHub: aniketdhote0

---


Customer Shopping Behavior Analysis/
│
├── dataset/
│   └── customer_shopping_behavior.csv
│
├── Python/
│   └── customer_shopping_analysis.ipynb
│
├── SQL/
│   └── customer_analysis.sql
│
├── PowerBI/
│   └── customer_shopping_dashboard.pbix
│
├── Report/
│   └── project_report.pdf
│
└── README.md

<img width="1194" height="672" alt="Screenshot 2026-12-07 160655" src="https://github.com/user-attachments/assets/3aefb696-d3f6-42f9-91dc-157ae400d340" />



⭐ If you find this project useful, consider giving this repository a star!

