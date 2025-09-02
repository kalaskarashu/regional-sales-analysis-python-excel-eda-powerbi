
#  Regional Sales Analysis — EDA & Visualization

_Analyzing regional sales success of User Engagement and Success Metrics decisions using Python, Power Bi._

---

## 📌 Table of Contents
- <a href="#overview">Project Overview</a>
- <a href="#Problem Statement">Problem Statement</a>
- <a href="#dataset">Data Ingestion</a>
- <a href="#tools--technologies">Tools & Technologies</a>
- <a href="#project-structure">Project Structure</a>
- <a href="#research-questions--key-findings">Key Insights & Objectives</a>
- <a href="#how-to-run-this-project">How to Run This Project</a>
- <a href="#final-recommendations">Analysis and Conclusion</a>
- <a href="#author--contact">Author & Contact</a>

---
<h2><a class="anchor" id="overview"></a>📌 Project Overview</h2>

This Exploratory Data Analysis (EDA) notebook provides a deep dive into Acme Co.'s USA sales data from 2014 to 2018. The analysis covers several key areas:

- Data Profiling & Cleaning: Verified schema, handled missing budget data, and corrected data types.

- Univariate & Bivariate Analysis: Explored data distributions for metrics like revenue, margin, and unit price, and broke down performance by product, channel, and region.

- Trend & Seasonality: Charted sales patterns over months and years to identify recurring surges and dips.

- Outlier Detection: Identified extreme transactions in revenue and unit price data.

- Correlation & Segmentation: Assessed relationships between key metrics and clustered customers based on revenue vs. profit margin.

---
<h2><a class="anchor" id="Problem Statement"></a>🎯 Problem Statement</h2>

The primary goal of this project is to analyze Acme Co.’s 2014–2018 sales data to identify key revenue and profit drivers across products, channels, and regions. The analysis also aims to uncover seasonal trends and outliers to align performance against budgets. The insights gained will be used to optimize pricing, promotions, and market expansion strategies for sustainable growth and to reduce concentration risk.

---
<h2><a class="anchor" id="dataset"></a>Data Ingestion</h2>

The analysis uses data from a single Excel file, Regional Sales Dataset (1).xlsx, which contains multiple sheets. The data is loaded into several pandas DataFrames:

- df_sales (Sales Orders)

- df_customers (Customers)

- df_products (Products)

- df_regions (Regions)

- df_state_reg (State Regions)

- df_budgets (2017 Budgets)
---

<h2><a class="anchor" id="tools--technologies"></a>Tools & Technologies</h2>

To run this notebook, you need to import the following libraries:

- pandas

- numpy

- os

- matplotlib.pyplot

- seaborn

These libraries are essential for data handling and visualization within the project. The notebook is configured to use the seaborn whitegrid style and a default figure size of (10, 6) for plotting.

---
<h2><a class="anchor" id="project-structure"></a>Project Structure</h2>

```
regional-sales-analysis/
│
├── README.md
├── .gitignore
├── requirements.txt
├── PPT --- Regional Sales Analysis.pdf
│
├── notebooks/                  # Jupyter notebooks
│   ├── database_creation.ipynb
│   ├── analysis_review.ipynb
│
├── dashboard/                  # Dashboard
│   ├── SALES REPORT.pbix
│
├── data/                  # Raw Data and Final Data
│   ├── Regional Sales Dataset.xlsx
│   ├── Sales_data(EDA Exported).xlsx
|
├── images             
│   ├── Page 1.png
│   ├── Page 2.png
│   ├── Page 3.png
│   ├── 1.png
```


---
<h2><a class="anchor" id="research-questions--key-findings"></a>🎯 Key Insights & Objectives</h2>

The analysis of the sales data delivered several actionable insights that will guide strategic decision-making and support the development of a Power BI dashboard.

- Identify Top Performers: Pinpoint the top-performing products, channels, and regions that are driving revenue and profit.

- Uncover Trends: Discover seasonal trends and anomalies to optimize planning.

- Spot Risks: Highlight pricing and margin risks associated with outlier transactions.

- Inform Strategy: Provide data-driven insights to inform and guide strategies for pricing, promotions, and market expansion.

---

---
<h2><a class="anchor" id="how-to-run-this-project"></a>How to Run This Project</h2>

1. Clone the repository:
```bash
git clone https://github.com/your-username/regional-sales-analysis-python-excel-eda-powerbi.git
cd regional-sales-analysis

```
2. Open and run notebooks:
```
   jupyter notebook EDA_Regional_Sales_Analysis.ipynb
```


---
<h2><a class="anchor" id="final-recommendations"></a>🚀 Analysis and Conclusion</h2>

The analysis of the sales data revealed the following key insights:

- Product-Channel Performance: The Export channel, particularly through Distributor sales, showed significant growth.

- Seasonal Trends: There is a clear seasonal pattern with sales peaking in May-June and a noticeable trough in January. The year 2017 exhibited an unusual spike in the first half of the year.

- Outlier Risks: The Wholesale channel shows a high potential for risk from outliers, with high variability in profits and large transaction values.

- Profitability: Profitability varies significantly by region and is not always correlated with revenue. Some high-revenue regions may have low-profit margins.

Based on these findings, the following recommendations were made:

- Refine Pricing: Adjust pricing to account for seasonal variations, especially for specific products and channels, such as back-order and promotional SKUs.

- Increase Profit Margins: Apply pricing strategies from top-performing products to mid- and low-tier products, and focus on cost reduction for underperforming items.

- Target Export Growth: Focus on targeted overseas marketing and new distributor partnerships to capitalize on the growth of the Export channel.

- Optimize Seasonal Planning: Shift promotional and marketing spending to align with seasonal patterns, particularly targeting the January trough and May-June peak, while also investigating the anomaly observed in 2017.

---
<h2><a class="anchor" id="author--contact"></a>Author & Contact</h2>

**Ashutosh Kalaskar**  
Data Analyst  
📧 Email: kalaskarashu@gmail.com
