# Customer Churn Analysis | Python

## Project Overview
This project analyzes customer churn data to understand why customers leave a subscription-based service. Using Python, I performed data cleaning, exploratory data analysis (EDA), KPI calculations, and data visualization to identify customer retention problems and provide actionable business recommendations.

## Project Objectives
- Calculate the baseline customer churn rate.
- Measure monthly recurring revenue (MRR) loss.
- Calculate average historical customer revenue.
- Analyze churn by contract type, customer tenure, and payment method.
- Identify patterns using data visualizations.
- Recommend strategies to improve customer retention.

## Tools & Technologies
- Python
- Pandas
- Matplotlib
- Seaborn
- Jupyter Notebook

## Dataset Information
- Total Records: 5,000 customers
- Total Columns: 20
- Data includes customer demographics, subscription details, payment methods, monthly charges, tenure, support tickets, and churn information.

## Key Performance Indicators (KPIs)

| KPI | Result |
|---|---:|
| Total Customers | 5,000 |
| Churned Customers | 1,057 |
| Baseline Churn Rate | 21.14% |
| Monthly Revenue Loss | ₹10,64,435 |
| Average Historical Revenue per Customer | ₹10,743.99 |

*Note: Average historical revenue per customer is used as a simplified CLV proxy. It is not a predictive customer lifetime value.*

## Key Findings

### 1. Churn by Contract Type
- Month-to-month: 30.48%
- One year: 11.76%
- Two year: 5.98%

Month-to-month customers have the highest churn rate.

### 2. Churn by Customer Tenure
- 0–6 months: 31.27%
- 7–12 months: 19.56%
- 13–24 months: 14.01%
- 25+ months: 6.95%

New customers are more likely to leave, especially during their first six months.

### 3. Churn by Payment Method
- Cash at store: 26.87%
- Net banking: 24.19%
- UPI AutoPay: 19.21%
- Credit card: 18.72%

Cash-at-store customers have the highest churn rate among the payment groups.

## Business Recommendations
1. Improve onboarding and support for new customers.
2. Offer discounts and benefits for long-term contracts.
3. Encourage convenient automatic payment methods.
4. Improve customer service and resolve complaints quickly.
5. Identify customers at risk of leaving and contact them early.

## Visualizations
The project includes:
- Bar plots for churn by contract type, tenure, and payment method.
- Boxplots for monthly charges and customer tenure by churn status.
- A correlation heatmap.
- A bar plot showing common customer churn reasons.

## Conclusion
The analysis shows an overall customer churn rate of 21.14%. New customers and month-to-month subscribers represent important retention opportunities. By improving customer onboarding, offering long-term contract benefits, and enhancing payment convenience and customer support, the company may reduce churn and protect recurring revenue.

## Skills Demonstrated
- Data Cleaning
- Exploratory Data Analysis (EDA)
- Data Type Conversion
- Missing Value Analysis
- KPI Calculation
- GroupBy Analysis
- Data Visualization
- Business Insights
- Data-Driven Recommendations
