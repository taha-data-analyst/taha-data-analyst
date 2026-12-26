<p align="center">
  <img src="./assets/hero.svg" width="100%" alt="Mohammad Taha, Data Analyst and Business Analyst. Excel, Power BI, SQL, Power Query, DAX, Python basics." />
</p>

<p align="center">
  <!-- LinkedIn URL confirmed from the current public GitHub READMEs. Add a public email only if you want one displayed here. -->
  <a href="https://www.linkedin.com/in/mohammad--taha--/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square" alt="LinkedIn" /></a>
  
  <a href="https://github.com/taha-data-analyst/DATA_SCIENCE/tree/main/PROJECTS"><img src="https://img.shields.io/badge/All_projects-2F81F7?style=flat-square&logo=github&logoColor=white" alt="All projects" /></a>
</p>

## About

Hi, I'm Taha, a data analyst who mostly works in **Excel, Power BI and SQL**.

What I enjoy is the part between a vague business question and a clear answer: working out which numbers actually matter, cleaning the data until I trust it, and putting the result in a dashboard or a short summary that someone can act on. I use Python (pandas) when a dataset is too messy or too big for Excel.

The projects below come from my data analytics training. They cover customer retention for a retailer, delivery delays for a logistics network, social media campaigns, banking customers and the games market. I'm looking for a **Data Analyst, Business Analyst or BI Analyst** role.

<p align="center">
  <img src="./assets/numbers.svg" width="100%" alt="From my projects: 8 dashboard pages in 2 Power BI reports, about 30 DAX measures in a 5-table model, 34 SQL statements across 5 tables, 11 PivotTables across 6 Excel workbooks, 1,000 records collected from a REST API." />
</p>

## Tools

<p align="center">
  <img src="./assets/tech-stack.svg" width="100%" alt="Excel, Power BI, Power Query, DAX, SQL (MySQL), Python, Pandas, Matplotlib, Jupyter, statistics" />
</p>

| | How I use it |
|---|---|
| **Excel** | Power Query for loading and cleaning, PivotTables and PivotCharts, slicers, Excel Tables with structured references, `RANK.EQ`, `CORREL`, moving averages, conditional formatting |
| **Power BI** | Power Query, multi-table data models, DAX measures (churn rate, repeat rate, CLV, promotion share), KPI cards, slicers and sync slicers, bookmarks, drill-through, row-level security |
| **SQL** (MySQL) | joins, `GROUP BY`/`HAVING`, CTEs, window functions (`RANK() OVER (PARTITION BY …)`), subqueries, data-quality checks, KPI queries |
| **Python** (basics) | pandas for cleaning and aggregation, Matplotlib and Seaborn for charts, pulling data from an API with `requests` |
| **Business analysis** | turning a question into KPIs, segmenting customers, comparing before vs after, writing recommendations for non-technical readers |

## Projects

### Customer Retention Dashboard · Power BI

<img src="./assets/projects/tesco-loyalty-promotion.jpg" width="100%" alt="Loyalty and Promotion dashboard: 51% promo transactions, spend with vs without promotion, churn by loyalty tier, points earned vs redeemed." />

A retailer (Tesco dataset) wanted to know who is leaving, and whether loyalty tiers and promotions are keeping customers. I brought five tables into Power Query (customers, transactions, loyalty, stores, churn labels), cleaned them, built the relationships, and wrote around 30 DAX measures: churn rate, repeat rate, purchase tiers, promotion share, average spend with and without promotion, and a CLV measure with percentile-based segments.

The report has four main pages (Overview, Loyalty & Promotions, Stores & Regions, Customer Segments), all sharing the same slicers for region, income group, loyalty tier and store type. **84.67%** of customers came back for a repeat purchase, and **51%** of transactions used a promotion.

My recommendations: put loyalty incentives behind the highest-value customers, run targeted promotions in the regions with the most churn, and make reward points easier to redeem. Members were earning far more points than they spent.

<table>
  <tr>
    <td width="50%"><img src="./assets/projects/tesco-store-region.jpg" width="100%" alt="Store and region page: average transaction by store type, churn by region and store opening year." /></td>
    <td width="50%"><img src="./assets/projects/tesco-overview-kpi.jpg" width="100%" alt="Overview page with KPI cards for churn, CLV and repeat purchase rate." /></td>
  </tr>
</table>

`Power BI` `DAX` `Power Query` `Data modelling` · [files](https://github.com/taha-data-analyst/DATA_SCIENCE/tree/main/PROJECTS/POWER%20BI) · [report (PDF)](https://github.com/taha-data-analyst/DATA_SCIENCE/blob/main/PROJECTS/POWER%20BI/Tesco%20Project-.pdf) · [walkthrough video](https://www.loom.com/share/7c6befe167034254ad299b3c042843ad)

---

### Delivery Delay Analysis · SQL

<img src="./assets/projects/sql-logistics-cover.svg" width="100%" alt="SQL from the project: ranking warehouses by on-time delivery percentage with RANK() OVER." />

An e-commerce logistics network (Amazon dataset) with deliveries running late. The data was five tables in MySQL: orders, routes, warehouses, delivery agents and shipment tracking. I cleaned it first: I found duplicate orders, filled missing traffic delays, standardised dates and flagged deliveries recorded before their order date. Then I answered the operations questions:

- which routes are slowest on average, and which have more than 20% of shipments late
- which warehouses are bottlenecks (processing time above the network average)
- on-time delivery % ranked by warehouse, and by agent within each route
- how the fastest 5 agents compare with the slowest 5, and the most common delay reasons
- headline KPIs: on-time delivery %, average delay by region, average traffic delay per route

<details>
<summary>One of the queries: finding bottleneck warehouses</summary>

```sql
-- warehouses that take longer than the overall average to process an order
WITH avg_processing AS (
    SELECT AVG(processing_time_min) AS global_avg
    FROM warehouses
)
SELECT warehouse_id, location, processing_time_min
FROM warehouses, avg_processing
WHERE processing_time_min > global_avg;
```
</details>

`MySQL` `CTEs` `Window functions` `Joins` · [the SQL script](https://github.com/taha-data-analyst/DATA_SCIENCE/blob/main/PROJECTS/MySQL/Amazon%20sql%20project.sql)

---

### Social Media Campaign Analysis · Excel

<img src="./assets/projects/excel-campaign-cover.svg" width="100%" alt="Excel techniques used: Power Query, PivotTables, slicers, RANK.EQ, CORREL, moving average." />

A beverage brand's social media team wanted to know which platforms, content types, hashtags and campaigns were worth the budget. I built six workbooks. Power Query loads and cleans the post, follower and campaign data, including splitting the hashtag lists into rows. Calculated columns give engagement rate and net follower growth, and PivotTables with slicers break engagement down by platform, content type and hashtag.

On the campaign side I calculated engagement per unit of budget, compared engagement before vs during each campaign, and smoothed weekly follower growth with a 3-week moving average. The most useful finding was that ad spend barely moved follower growth (**r ≈ 0.09**). In my analysis, Instagram and YouTube with video, reel and carousel content gave the best engagement, so that's where I suggested shifting effort.

`Excel` `Power Query` `PivotTables` `Slicers` · [workbooks](https://github.com/taha-data-analyst/DATA_SCIENCE/tree/main/PROJECTS/EXCEL)

---

### Game Market Analysis · Python + Power BI (capstone)

<img src="./assets/projects/capstone-powerbi-dashboard.jpg" width="100%" alt="Power BI dashboard: 1,000 games, 2M reviews, average Metacritic 79.75, average rating 3.69, release trend, ESRB split, top genres, rating distribution." />

For my capstone I wanted to understand what separates well-rated games from the rest. There was no ready-made dataset, so I collected one with a short Python script against the RAWG API: 1,000 games with 19 attributes (genre, platform, ratings, reviews, Metacritic score, ESRB rating and so on). I cleaned it in pandas and built a four-page Power BI report with KPI cards, genre and release trends, a Top Games page, bookmarks for navigation, drill-through and row-level security roles.

Critic scores lined up closely with player ratings. A Random Forest reached R² 0.672 on one saved holdout split. The notebook now includes a mean-prediction baseline comparison, but its result still needs to be run and saved. Metacritic score had the highest feature importance in this fit; that describes predictive association, not causation. Action and adventure titles dominate the catalogue, and releases peaked in the mid-2010s.

<table>
  <tr>
    <td width="50%"><img src="./assets/projects/capstone-powerbi-features.jpg" width="100%" alt="Power BI features used: Key Influencers visual, bookmarks, slicers, KPI cards, word cloud and RLS roles." /></td>
    <td width="50%"><img src="./assets/projects/game-feature-importance.png" width="100%" alt="Feature importance chart with Metacritic score highest." /></td>
  </tr>
</table>

`Power BI` `Python` `pandas` `REST API` · [files](https://github.com/taha-data-analyst/DATA_SCIENCE/tree/main/PROJECTS/CAPSTONE%20PROJECT) · [walkthrough video](https://www.loom.com/share/f83e91705b78446b90f172a2ce06ea99)

---

### Online Shopper Behaviour · Python

An 800-response shopping survey (Amazon customers). I cleaned it (157 missing values, inconsistent labels, duplicate column names) and looked at how people search, why they abandon carts and how much they trust reviews. High shipping cost was the top reason for leaving a cart (224 of 800). I also created rule-based and exploratory K-means segments. These are descriptive survey findings, not validated predictions of future purchasing. The notebook is now titled Customer Behaviour & Segmentation because it does not implement market-basket association rules.

<img src="./assets/projects/amazon-cart-abandonment.png" width="100%" alt="Cart abandonment reasons: high shipping costs 224, better price elsewhere 206, changed mind 194, others 176." />

`Python` `pandas` `Seaborn` · [notebook](https://github.com/taha-data-analyst/DATA_SCIENCE/blob/main/PROJECTS/MACHINE%20LEARNING/Customer%20Behaviour%20and%20Segmentation.ipynb) · [report](https://github.com/taha-data-analyst/DATA_SCIENCE/blob/main/PROJECTS/MACHINE%20LEARNING/ML_Project_Amazon.pdf) · [video](https://www.loom.com/share/d938e761af424b5ca8c7919f56082a64)

---

### Banking Customer Behaviour & Risk · Python

Transaction data for a bank's customers. I built credit, debit and net-flow columns, tracked monthly trends, ranked accounts by net inflow, and flagged accounts that went quiet for 60+ days. I also flagged overdraft risk, unusually large withdrawals and outlier transactions. I expected high-volume accounts to hold bigger balances, but a t-test showed no real difference (p = 0.90). That's useful to know before building a strategy around it.

<img src="./assets/projects/bank-credit-vs-debit.png" width="100%" alt="Monthly credits vs debits line chart." />

`Python` `pandas` `Matplotlib` · [notebook](https://github.com/taha-data-analyst/DATA_SCIENCE/blob/main/PROJECTS/PYTHON/Project.ipynb) · [video](https://www.loom.com/share/de4c5380524841048294fa2a1604524f)

## All projects

| Project | Business area | Main tool | |
|---|---|---|---|
| Customer Retention Dashboard | Retail | Power BI, DAX | [open](https://github.com/taha-data-analyst/DATA_SCIENCE/tree/main/PROJECTS/POWER%20BI) |
| Delivery Delay Analysis | Logistics | SQL (MySQL) | [open](https://github.com/taha-data-analyst/DATA_SCIENCE/tree/main/PROJECTS/MySQL) |
| Social Media Campaign Analysis | Marketing | Excel | [open](https://github.com/taha-data-analyst/DATA_SCIENCE/tree/main/PROJECTS/EXCEL) |
| Game Market Analysis (capstone) | Gaming | Power BI, Python | [open](https://github.com/taha-data-analyst/DATA_SCIENCE/tree/main/PROJECTS/CAPSTONE%20PROJECT) |
| Online Shopper Behaviour | E-commerce | Python | [open](https://github.com/taha-data-analyst/DATA_SCIENCE/tree/main/PROJECTS/MACHINE%20LEARNING) |
| Banking Customer Behaviour & Risk | Banking | Python | [open](https://github.com/taha-data-analyst/DATA_SCIENCE/tree/main/PROJECTS/PYTHON) |
| DATA_SCIENCE project collection | Analytics portfolio | Excel, Power BI, SQL, Python | [open](https://github.com/taha-data-analyst/DATA_SCIENCE) |
| Analytics portfolio landing page | Portfolio | Multiple | [open](https://github.com/taha-data-analyst/data-analytics-portfolio) |
| Existing profile README draft (repo name needs correction) | Profile | Markdown | [open](https://github.com/taha-data-analyst/-taha-data-analyst) |

Files are available in these folders as notebooks, SQL scripts, reports, or zipped Excel and capstone workbooks. Videos are linked where available.

## Learning

- Internshala training programme (the game market capstone above)
<!-- TODO: add certificates here only if you can link to them, e.g.
- Certificate name, Issuer (Month Year) · [verify](https://link)
-->

## Contact

If you'd like to talk about any of these projects, including what I'd change now, reach me on [LinkedIn](https://www.linkedin.com/in/mohammad--taha--/) or through [GitHub](https://github.com/taha-data-analyst).

<img src="./assets/footer.svg" width="100%" alt="" />

