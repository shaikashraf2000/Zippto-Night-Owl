# 🌙 Zippto Night Owl - Midnight to 4 AM Business Performance Analysis

### Data Analytics | Python | Pandas | NumPy | Power BI | Excel

**An end-to-end business analytics project investigating the demand, customer behaviour, operational performance and unit economics of Zippto's midnight grocery delivery service.**

---

## 📌 Project Overview

Zippto is a 10-minute grocery delivery platform that introduced a midnight delivery service operating between **12:00 AM and 4:00 AM** across four cities.

The business introduced a free-delivery experiment for a randomly assigned group of customers to understand whether removing delivery fees could increase night-time ordering behaviour and customer retention.

However, two important business questions emerged:

- **Finance:** Are midnight delivery operations generating sustainable contribution margins, or are they increasing operating losses?
- **Growth:** Does midnight availability encourage repeat purchases and build long-term customer habits?

This project analyses 16 weeks of operational data to evaluate night-time demand, revenue, customer behaviour, delivery performance and the free-delivery experiment.

The objective is to transform raw operational data into actionable business insights and support data-driven decisions.

## 🎯 Business Objectives

1. Evaluate overall delivered-order performance and data quality.
2. Compare night-time and daytime order demand.
3. Analyse GMV, net GMV, AOV and refund performance across cities.
4. Evaluate delivery performance and operational costs.
5. Identify repeat customers and night-time purchasing behaviour.
6. Measure the impact of free delivery on night-time customer activity.
7. Develop an interactive Power BI dashboard for business stakeholders.
8. Present findings and recommendations from a financial and growth perspective.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Data cleaning, processing and analysis |
| Pandas | Data manipulation and transformation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Exploratory data visualization |
| Jupyter Notebook / Google Colab | Python analysis environment |
| Microsoft Excel | Data validation and reporting |
| Power BI | Interactive business intelligence dashboards |
| DAX | KPI calculations and business metrics |
| Power Query | Data transformation and cleaning |
| GitHub | Project documentation and version control |

## 📂 Dataset Overview

The project uses multiple datasets representing Zippto's order operations, customers, stores, riders and experiment assignments.

| Dataset | Description |
|---|---|
| `orders.csv` | Order transactions, GMV, discounts, delivery fees and timestamps |
| `customers.csv` | Customer information and signup dates |
| `stores.csv` | Store details and night-service availability |
| `riders.csv` | Rider information |
| `experiment_assignment.csv` | Customer-level free-delivery experiment groups |
| `cost_rider_by_hour.csv` | Hour-wise rider operating costs |
| `cost_sheet.json` | Business cost assumptions and financial parameters |

**Business scope:**

- Analysis period: 16 weeks
- Night delivery window: 12:00 AM–4:00 AM IST
- Launch date: 28 September 2026
- Cities: Bengaluru, Mumbai, Gurugram and Hyderabad
- Comparison: Night-time vs daytime performance
- Experiment: Free-delivery treatment group vs control group

## 🔄 Project Workflow

### 1. Data Understanding and Collection

- Reviewed the available datasets and their structures.
- Identified relevant columns, data types and relationships.
- Examined transaction, customer, store, rider and experiment information.
- Understood the business requirements and assessment questions.

### 2. Data Cleaning and Preparation

Performed data-quality checks to prepare reliable analytical datasets.

Key validation activities:

- Identifying exact duplicate records and repeated order IDs.
- Standardising inconsistent city names.
- Handling mixed UTC and IST timestamps.
- Converting timestamps into Indian Standard Time.
- Identifying test orders.
- Reviewing cancelled, refunded and delivered orders.
- Validating missing values and data types.
- Separating original order records from refund transactions.

### 3. Exploratory Data Analysis (EDA)

Conducted exploratory analysis using Python, Pandas and NumPy.

Analysis areas:

- Total delivered orders.
- City-wise order distribution.
- Night vs day order volume.
- Hourly order demand.
- Average Order Value (AOV).
- GMV and refund analysis.
- Weekly night-time demand trends.
- Customer repeat behaviour.
- Free-delivery experiment performance.

### 4. Business Metrics and Unit Economics

Evaluated important business metrics to understand financial and operational performance.

| Metric | Business Purpose |
|---|---|
| Delivered Orders | Measures completed order volume |
| GMV | Measures gross merchandise value |
| Net GMV | GMV after refunds |
| AOV | Measures average order value |
| Refund Rate | Measures refunded GMV relative to GMV |
| Night Order Share | Measures the proportion of night orders |
| Repeat Customer Rate | Measures customer repeat behaviour |
| On-Time Delivery % | Measures delivery reliability |
| Contribution Margin | Evaluates revenue after applicable operating costs |

Contribution margin requires the correct treatment of discounts, delivery revenue, gross margin, rider costs, packaging costs and night-store operating costs, including eligible store-nights with no orders.

### 5. Power BI Dashboard Development

Developed an interactive business intelligence report with five analytical sections.

**Dashboard 1 – Executive Overview**
- Total delivered orders
- Total GMV and Net GMV
- Average Order Value
- Contribution Margin
- Night repeat rate
- On-time delivery performance

**Dashboard 2 – Night vs Day Performance**
- Hourly order demand
- Night vs day order comparison
- Night vs day AOV
- City-wise delivery performance
- Night order share

**Dashboard 3 – City-wise Unit Economics**
- City-wise GMV and Net GMV
- Delivered orders by city
- Delivery fees and discounts
- Rider cost analysis
- Night-enabled store distribution

**Dashboard 4 – Customer Behaviour**
- Total and repeat customers
- Repeat customer rate
- Night active customers
- Night repeat rate
- Customer distribution by city
- Customer signup trends

**Dashboard 5 – Experiment Analysis**
- Treatment vs control groups
- Assigned customers
- Night-time conversion rate
- Night orders per assigned user
- Night order frequency
- AOV comparison

## 📊 Key Business Questions

The analysis is designed to answer the following questions:

1. How many delivered orders remain after data cleaning?
2. Which city generates the highest Net GMV after launch?
3. What percentage of delivered orders occur at night?
4. How does Night AOV compare with Day AOV?
5. Is on-time delivery performance different between night and day?
6. What is the contribution margin per order for night and day operations?
7. Which city has the most negative contribution margin per night order?
8. What percentage of night customers place at least two night orders?
9. How does the refund rate compare between night and day?
10. How many duplicate order records were removed?
11. How many timestamps were originally recorded in UTC?
12. Does free delivery increase night-time ordering frequency compared with the control group?

## 📁 Repository Structure

```text
Zippto-Night-Owl/
│
├── Python_Project_Zippto_Night_Owl.ipynb
│
├── Zippto_Night_Owl_Final_Report.docx
│
├── Zippto_Final_Business_Results.xlsx
│
├── Zippto_Final_Validation_Report.xlsx
│
├── initial_data_quality_report.csv
│
├── zippto_gmv_analysis.csv
│
├── zippto_night_owl.pbix
│
├── zippto_night_owl_v1.zip
│
└── README.md
```

## 📈 Business Value

This project supports business decision-making in the following areas:

- **Financial Performance:** Understand revenue, refunds and operating expenses.
- **Operational Efficiency:** Compare delivery performance across different hours and cities.
- **Customer Retention:** Identify repeat purchasing patterns and night-time customer activity.
- **Growth Strategy:** Evaluate the impact of free delivery on customer ordering behaviour.
- **Business Intelligence:** Provide stakeholders with interactive dashboards and measurable KPIs.

## 🔍 Analytical Approach and Validation

Data-driven recommendations depend on reliable data and correctly defined metrics.

The project considers:

- Duplicate-record validation.
- UTC-to-IST timestamp consistency.
- Refund-to-original-order mapping.
- Delivered-order filtering.
- Store-night operating costs, including zero-order nights.
- Experiment randomisation checks.
- Treatment and control comparisons.
- Statistical significance and confidence intervals.
- Weekly experiment performance to identify novelty effects.

## 📦 Project Deliverables

The repository includes:

- Python EDA notebook.
- Data validation report.
- Excel business analysis results.
- Power BI dashboard file.
- Final project report.
- Source dataset archive.

## 🚀 Project Outcome

The objective is to provide a structured assessment of whether Zippto's midnight delivery service creates sustainable business value.

By combining customer behaviour, operational performance, financial analysis and experiment evaluation, the project helps identify opportunities to improve profitability, service efficiency and customer retention.

---

## 👨‍💻 Author

**Shaik Ashraf**

Data Analyst | Python | SQL | Excel | Power BI

- **GitHub:** https://github.com/shaikashraf2000
- **Project Repository:** https://github.com/shaikashraf2000/Zippto-Night-Owl
- **LinkedIn:** [Shaik Ashraf](https://www.linkedin.com/in/shaik-ashraf-830156275/)

---

⭐ If you find this project useful, feel free to explore the repository and share your feedback.

**#DataAnalytics #Python #PowerBI #EDA #BusinessIntelligence #DataVisualization #CustomerAnalytics #UnitEconomics #A_BTesting**
