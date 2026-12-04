# Bank Customer Churn Analysis – Power BI

## Project Overview

This project focuses on analyzing customer churn in the banking sector using Microsoft Power BI. The objective is to understand customer attrition patterns, identify factors associated with churn, evaluate customer retention, and highlight high-risk customer segments.

An interactive three-page dashboard was developed to transform customer data into meaningful business insights and support data-driven retention strategies.

## Business Objectives

- Analyze overall customer churn and retention rates.
- Identify customer characteristics associated with higher churn.
- Examine churn patterns across age groups, geography, credit scores, and product usage.
- Identify high-risk customer segments.
- Provide actionable recommendations to improve customer retention.

## Tools & Technologies

- **Power BI Desktop** – Dashboard development and visualization
- **Power Query** – Data cleaning and transformation
- **DAX** – Measures and KPI calculations
- **Microsoft Excel** – Source data preparation

## Dataset

The project uses three source files:

- `Bank_Churn.csv`
- `Bank_Churn_Messy.xlsx`
- `Bank_Churn_Data_Dictionary.csv`

The dataset contains customer-related information such as credit score, geography, age, tenure, account balance, number of products, active membership, estimated salary, and churn status.

## Data Preparation

Data cleaning and transformation were performed using Power Query across three tables:

- `Bank_Churn`
- `Account_Info`
- `Customer_Info`

Key operations included:
- Promoting headers and changing data types.
- Removing duplicate records and unnecessary columns.
- Splitting columns by delimiter.
- Creating conditional and custom columns.
- Filtering rows and replacing values.
- Renaming columns.
- Trimming and cleaning text values.

## Data Model

The project contains three tables:

- `Bank_Churn`
- `Account_Info`
- `Customer_Info`

A one-to-one relationship was configured between `Bank_Churn` and `Account_Info` using `Customer ID`, with bidirectional cross-filtering. `Customer_Info` was kept as a disconnected table.

## DAX Measures

A total of 14 DAX measures were created to calculate key performance indicators and support the dashboard analysis.

- Active Customer%
- Active Customers
- Average Balance
- Average Credit Score
- Average Products
- Average Tenure
- Churn Rate
- Churned Customers
- High Risk Churn Rate
- High-Risk Churned Customers
- High-Risk Customers
- Retained Customers
- Retention Rate %
- Total Customers

## Dashboard Pages

### 1. Churn Overview

Provides a high-level view of customer churn and retention through key performance indicators and overall customer distribution.

### 2. Churn Drivers

Explores customer churn patterns across different demographic and account-related factors to identify segments associated with higher churn.

### 3. Customer Risk & Retention

Focuses on high-risk customer segments and examines churn patterns across age groups, membership status, geography, credit score bands, and balance groups.

## Key Insights

The dashboard analysis highlighted several patterns:

- Overall customer churn was approximately 20.4%.
- Inactive customers showed a higher churn rate than active customers.
- Customers aged 50–59 represented a high-churn age segment.
- Certain combinations of age and membership status showed particularly high churn.
- The defined high-risk segment showed a 100% churn rate within the identified group.

*Note: These are preliminary observations from the dashboard and should be interpreted in the context of the selected filters and segment sizes.*

## Business Recommendations

- Develop targeted retention strategies for inactive customers.
- Monitor older customer segments showing higher churn.
- Identify early warning indicators for customers likely to leave.
- Review product usage patterns and customer engagement.
- Use customer segmentation to prioritize retention efforts.

## Project Files

- **Power BI Dashboard:** Interactive `.pbix` file.
- **Documentation:** Detailed project report in PDF format.
- **Raw Data:** Original source datasets.
- **README:** Project overview and methodology.

## Conclusion

This project demonstrates the use of Power BI, Power Query, and DAX to analyze banking customer churn and present business-focused insights through interactive dashboards. It strengthened practical skills in data cleaning, data modeling, KPI development, data visualization, and analytical storytelling.

---

**Developed using:** Microsoft Power BI | Power Query | DAX | Excel



**Note:** The Power BI dashboard file (`.pbix`) can be downloaded from this repository and opened using Microsoft Power BI Desktop. Dashboard screenshots and PDF documentation are provided for users who want to review the project without downloading the file.
