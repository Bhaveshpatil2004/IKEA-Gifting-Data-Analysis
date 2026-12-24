# 🎁 IKEA Gifting | Retail Customer Intelligence & RFM Analysis

**Turning Retail Data into Customer Insights with SQL, Python & Power BI**

## 🌟 About the Project

How can a retail business identify its most profitable customers, predict customer inactivity, and improve retention?

This project explores these questions using two years of historical retail transaction data. It examines purchasing patterns, customer value, revenue distribution, and seasonal sales performance through an end-to-end data analytics approach.

The project uses the UCI Online Retail II dataset (December 2009 – December 2011), presented through a fictional IKEA Gifting business scenario.

## ⚠️ Project Disclaimer

IKEA Gifting is an independent fictional business scenario developed for educational and portfolio purposes. It has no affiliation with the actual IKEA brand. All findings are derived from publicly available, anonymized transaction data.

## 🎯 Business Objectives

The analysis aims to help the business answer important questions:

- Who are the customers contributing the most revenue?
- Which customer groups demonstrate strong purchasing loyalty?
- How many customers have become inactive?
- Which customers should be prioritized for retention campaigns?
- How does revenue change across months, quarters, and years?
- What opportunities exist to improve seasonal sales performance?

## 🧰 Technology Stack

| Tool | Application |
|---|---|
| SQL | Data preparation, validation and exploration |
| Python | Customer behavior and RFM analysis |
| Pandas & NumPy | Data processing and calculations |
| Jupyter Notebook | Analytical development |
| Power BI | Interactive business reporting |
| DAX | Custom KPIs and analytical measures |

## ⚙️ Analytical Process

**01 | Understanding Business Requirements**
- Translated business objectives into measurable analytical questions.
- Documented KPIs, business rules, and expected outcomes in a BRD.
- Established the 90-day customer inactivity definition.

**02 | Preparing the Data with SQL**
- Imported both sections of the Online Retail II dataset.
- Examined transaction structure, missing values, and data consistency.
- Cleaned and standardized transaction records.
- Prepared the data for customer-level analysis.

**03 | Exploring Customer Behavior with Python**
- Performed exploratory data analysis using Pandas and NumPy.
- Calculated customer-level Recency, Frequency, and Monetary metrics.
- Created RFM scores ranging from 1 to 5.
- Classified 5,881 customers into six behavioral segments.
- Developed a 90-day inactivity-based churn indicator.

**04 | Building the Power BI Report**
Developed a three-page interactive reporting solution:

- **Home & Navigation:** Dashboard landing page and report navigation.
- **Business Overview:** Revenue performance, sales trends, and customer KPIs.
- **RFM Analysis:** Customer segmentation, value distribution, and churn insights.

Additional features include DAX calculations, interactive filters, and cross-page navigation.

## 👥 Understanding Customer Segments

RFM analysis evaluates customers using three behavioral dimensions:

- **Recency (R):** Measures the time elapsed since the latest purchase.
- **Frequency (F):** Measures the number of distinct purchase transactions.
- **Monetary (M):** Measures the total revenue contributed by a customer.

### Six Customer Groups Identified

| Segment | Business Interpretation |
|---|---|
| 🏆 Champions | Highest-value and highly engaged customers |
| 💎 Loyal | Customers with consistent purchasing behavior |
| ⚠️ At Risk | Valuable customers showing signs of inactivity |
| 🆕 New | Recently acquired customers |
| 🔍 Needs Attention | Customers requiring targeted engagement |
| 💤 Lost | Customers with prolonged purchasing inactivity |

## 📊 Project Highlights & Discoveries

The analysis revealed several important business patterns:

- **1,067,371** raw transaction records examined.
- **5,881** customers included in the RFM segmentation.
- Approximately **$17.4 million** in reported revenue.
- Champions account for approximately **68% of reported revenue**, despite representing around 22% of customers.
- Overall inactivity-based churn is approximately **50.86%**.
- At Risk customers represent a valuable target group for customer reactivation.
- Q4 demonstrates strong seasonal revenue performance, highlighting the importance of festive and gifting demand.
- Quarterly churn trends show improvement from Q1 to Q4.

## 💡 Turning Analysis into Business Actions

The findings can support practical business decisions:

- **Customer Loyalty:** Introduce exclusive rewards for Champions.
- **Retention Marketing:** Prioritize high-value At Risk customers for win-back campaigns.
- **Customer Acquisition:** Build onboarding strategies that encourage New customers to make repeat purchases.
- **Revenue Optimization:** Develop personalized offers based on purchasing behavior.
- **Seasonal Planning:** Align inventory and marketing activities with Q4 demand.
- **Marketing Efficiency:** Avoid spending excessive retention budgets on low-value inactive customers.

## 📂 Repository Contents

| File | Details |
|---|---|
| `README.md` | Project documentation and analytical summary |
| `IKEA Gifting BRD.docx` | Business requirements and KPI definitions |
| `Ikea Dashboard as PDF.pdf` | Power BI dashboard export |
| `IKEA SQL Queries.zip` | SQL scripts and Power BI report |
| `IKEA Gifting Dataset.zip` | Original dataset archive |

*Large source datasets are kept separate from standard Git commits to maintain repository efficiency.*

## 🏁 Final Outcome

This project demonstrates a complete analytics workflow, starting from raw transactional data and ending with interactive business intelligence.

By integrating SQL, Python, and Power BI, the project showcases how customer-level data can be transformed into actionable insights for revenue optimization, customer retention, and smarter marketing decisions.

## 📌 Skills & Concepts Applied

`SQL` `Python` `Pandas` `NumPy` `Exploratory Data Analysis` `RFM Modeling` `Customer Analytics` `Churn Analysis` `Power BI` `DAX` `KPI Development` `Business Intelligence`

**Built with a data-driven mindset | End-to-End Data Analytics Portfolio Project**
