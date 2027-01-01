# Supermarket Sales Analysis Dashboard (BlinkIT Grocery Data)

!\[Microsoft Excel](https://img.shields.io/badge/Microsoft\_Excel-217346?style=for-the-badge\&logo=microsoft-excel\&logoColor=white)
!\[Data Analytics](https://img.shields.io/badge/Data\_Analytics-0A66C2?style=for-the-badge\&logo=databricks\&logoColor=white)
!\[Interactive Dashboard](https://img.shields.io/badge/Dashboard-Interactive-orange?style=for-the-badge)
!\[Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=for-the-badge)

An interactive Excel analytics dashboard and statistical study built for the **Sapphire IQ Data Analytics Project**, analyzing **8,523 product records**, **1,559 unique items**, and **10 retail outlets** to evaluate overall sales performance, category contributions, outlet comparisons, and statistical patterns.

\---

## Dashboard Preview

*(Replace the image paths below with screenshots of your Excel tabs uploaded to a `/screenshots` folder in your repository.)*

|Interactive Dashboard|Statistical Analysis \& Outlets|
|:-:|:-:|
|!\[Interactive Dashboard](screenshots/interactive\_dashboard.png)|!\[Statistical Analysis](screenshots/statistical\_analysis.png)|

\---

## Executive Summary

|Key Metric|Value|Notes|
|-|:-:|-|
|**Total Sales Revenue**|**1,201,681.49**|Across 8,523 records and 10 outlets|
|**Average Sales per Record**|**140.99**|Median: 143.01|
|**Average Product Visibility**|**6.61%** (0.0661)|7.05% excluding 526 zero-visibility records|
|**Average Customer Rating**|**3.97 / 5.0**|Consistent across formats (3.93–4.07)|

*(Note: The source `Sales` column contains plain numeric values without a currency symbol; all figures are reported in source dataset units.)*

\---

## Repository Structure

```text
├── screenshots/                                      # Dashboard \\\\\\\\\\\\\\\& chart preview images
│   ├── interactive\\\\\\\\\\\\\\\_dashboard.png
│   └── statistical\\\\\\\\\\\\\\\_analysis.png
├── Supermarket\\\\\\\\\\\\\\\_Sales\\\\\\\\\\\\\\\_Analysis\\\\\\\\\\\\\\\_Dashboard.xlsx         # 7-tab interactive Excel dashboard \\\\\\\\\\\\\\\& analysis
├── Sapphire IQ Supermarket Sales Analysis(V.2).pdf   # Project brief \\\\\\\\\\\\\\\& analytical objectives
└── README.md                                         # Project documentation
```

\---

## Excel Workbook Overview (`Supermarket\\\\\\\\\\\\\\\_Sales\\\\\\\\\\\\\\\_Analysis\\\\\\\\\\\\\\\_Dashboard.xlsx`)

The workbook is fully formula-driven (`SUMIFS`, `COUNTIFS`, `AVERAGEIFS`, `CORREL`, `STDEV.S`, `QUARTILE.INC`) and organized into **7 linked tabs**:

1. **`Interactive\\\\\\\\\\\\\\\_Dashboard`** — Dynamic dropdown slicers (`Outlet Type`, `Outlet Location`, `Fat Content`) powering 6 KPI cards, a 16-category breakdown, Top 4 vs. Remaining 12 rollup, Outlet Type summary, and 3 embedded charts.
2. **`Category\\\\\\\\\\\\\\\_and\\\\\\\\\\\\\\\_Outlets`** — Low Fat vs. Regular comparisons across Outlet Types and Location Tiers, clustered column chart, and a conditional-formatted Category × Outlet Type % share matrix.
3. **`Visibility\\\\\\\\\\\\\\\_and\\\\\\\\\\\\\\\_Relationships`** — 6-band visibility breakdown, live Pearson correlation calculation, average-sales column chart, and a 250-point scatter plot.
4. **`Statistical\\\\\\\\\\\\\\\_Analysis`** — Full descriptive statistics, 25-unit sales distribution histogram, all 14 high-sales Z-score records ($Z > 2.0$), bottom 10 records, and all 10 individual outlets ranked.
5. **`Data\\\\\\\\\\\\\\\_Quality\\\\\\\\\\\\\\\_Audit`** — Complete audit log of data cleaning steps and master-data anomalies.
6. **`Clean\\\\\\\\\\\\\\\_Data`** — All 8,523 cleaned records with standardized fat-content labels and live Z-score formulas.
7. **`BlinkIT Grocery Data`** — Untouched original source dataset preserved for reference.

\---

## Key Analytical Findings

### 1\. Product Category \& Outlet Comparison

* **Top 4 vs. Remaining 12 Categories:** **Fruits and Vegetables** (178,124.08), **Snack Foods** (175,433.92), **Household** (135,976.53), and **Frozen Foods** (118,558.88) generate **608,093.41 (50.6%)** of total revenue, compared with **593,588.08 (49.4%)** across the other 12 categories.
* **Category Extremes:** **Fruits and Vegetables** leads total sales (14.8% share), while **Seafood** is lowest (9,077.87; 0.8% share across 64 records). On an *average* sales basis, **Household** leads (**149.42**) and **Baking Goods** trails (**126.38**).
* **Outlet Type Breakdown:**

|Outlet Type|Outlets|Records|Total Sales|% Share|Avg Sales|
|-|:-:|:-:|:-:|:-:|:-:|
|**Supermarket Type1**|6|5,577|787,549.89|65.5%|141.21|
|**Grocery Store**|2|1,083|151,939.15|12.6%|140.29|
|**Supermarket Type2**|1|928|131,477.78|10.9%|141.68|
|**Supermarket Type3**|1|935|130,714.67|10.9%|139.80|
|**Total**|**10**|**8,523**|**1,201,681.49**|**100.0%**|**140.99**|

### 2\. Outlet Performance, Visibility \& Establishment Year

* **Low Fat vs. Regular:** After standardizing five raw labels (`LF`, `low fat`, `Low Fat`, `reg`, `Regular`), **Low Fat** drives **776,319.69 (64.6%)** and **Regular** drives **425,361.80 (35.4%)**, with nearly identical average sales (**140.71** vs. **141.50**).
* **Visibility vs. Sales:** Shelf visibility shows **no meaningful linear relationship** with sales (Pearson $r = -0.0013$ across all rows; $-0.0057$ excluding zero-visibility records).
* **Outlet Establishment Year (2011–2022):** **2018** leads total sales (**204,522.26**, 17.0%) solely because two outlets opened that year (`OUT019` Grocery Store and `OUT027` Supermarket Type3). All single-Supermarket cohorts sit tightly between **129,103.96** and **133,103.91**, while average sales (**139.42–143.12**) and customer ratings (**3.94–3.99**) show no age effect.

### 3\. Statistical Analysis of Sales

* **Distribution:** Mean = **140.99** | Median = **143.01** | Min = **31.29** | Max = **266.89** | Std. Dev. = **62.28** | IQR = **91.82** (Q1 = 93.83, Q3 = 185.64) | CV = **44.2%** | Skewness = **+0.13** | Excess Kurtosis = **-0.89**.
* **Outliers:** **0 formal outliers** under the $1.5 \\times \\text{IQR}$ rule. Under a stricter $Z > 2.0$ threshold (sales $> 265.54$), **14 high-sales records** stand out—led by `FDS13` and `FDR25` (**Canned**, **266.89** each). `DRK12` (**Soft Drinks**, **31.29**) is the lowest record.
* **Group Variance:** Average sales is flat across Outlet Types (**139.80–141.68**) and Location Tiers (**140.87–141.17**), proving that revenue differences across outlets are driven by **record volume**, not ticket size.

\---

## Data Quality Audit \& Recommendations

* **Master Data Cleanup:** Standardized 5 fat-content variants; flagged **526 zero-visibility records (6.2%)**, **1,463 missing `Item Weight` cells (17.2%)**, and conflicting `Outlet Size` tags on `OUT010`, `OUT017`, and `OUT045`.
* **Prioritize Top 4 Categories:** Focus replenishment and space allocation on Fruits \& Vegetables, Snack Foods, Household, and Frozen Foods (50.6% of sales) rather than over-allocating shelf visibility to slow movers.
* **Review Under-Indexed Lines \& Grocery Assortment:** Audit pricing/pack sizes in **Baking Goods (126.38 avg)** and **Health \& Hygiene (130.82 avg)**, and evaluate SKU assortment depth in Grocery Stores (`OUT010`, `OUT019`), which match Supermarkets on ticket size and ratings but carry \~40% fewer records.

\---

## 

