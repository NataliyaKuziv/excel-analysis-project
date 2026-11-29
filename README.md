# Sales Performance & KPI Analysis in Excel

An interactive Excel project combining data preparation, business calculations, KPI monitoring, and visual analysis.

Developed as part of an **Excel Business Analysis and Forecasting** course, this workbook brings sales, targets, accounts receivable, and sales representatives’ compensation into a single reporting environment.

**Period:** 2014–2016 · **Currency:** Ukrainian hryvnia (UAH) · **Workbook language:** Ukrainian

> Explore the report screenshots below without downloading Excel. Click any image to open it at full size. The screenshots are static views; interactive controls are available in the workbook.

[Download the Excel workbook](Excel-Sales-and-KPI-Analysis.xlsx)

## Contents

- [Business objectives](#business-objectives)
- [Tools and techniques](#tools-and-techniques)
- [Data preparation and calculations](#data-preparation-and-calculations)
- [Dashboard 1 — KPI monitoring](#dashboard-1--kpi-monitoring)
- [Dashboard 2 — Business performance overview](#dashboard-2--business-performance-overview)
- [Dashboard 3 — Relationships between indicators](#dashboard-3--relationships-between-indicators)
- [Selected findings](#selected-findings)
- [How to use the workbook](#how-to-use-the-workbook)

## Business Objectives

I built the workbook to explore:

- Sales performance against targets.
- Differences across regions, sales representatives, and customer types.
- Leading sales representatives and customer segments.
- Accounts receivable and compensation relative to sales.
- Relationships between sales, markup, and other business indicators.

## Tools and Techniques

| Area | Techniques used |
|---|---|
| Data preparation | Power Query, grouping, combining files, merging queries |
| Data organization | Excel Tables, structured references, supporting worksheets |
| Calculations | SUMIFS, INDEX/MATCH, VLOOKUP, IF, IFERROR |
| Reporting | PivotTables, PivotCharts, GETPIVOTDATA |
| Interactivity | Drop-down lists, slicers, timeline, dynamic chart inputs |
| Presentation | Conditional formatting, sparklines, navigation links, worksheet protection |

## Data Preparation and Calculations

### 1. Consolidated the source data

I used Power Query to prepare sales, sales targets, and accounts receivable in a central analytical table.

- Aggregated detailed sales to **year, month, region, sales representative, and customer type**.
- Standardized month identifiers and matching fields.
- Combined sales target files.
- Merged targets and accounts receivable with sales records.
- Loaded the consolidated table into Excel for calculations and reporting.

This established a consistent level of detail across the different sources.

### 2. Calculated compensation and bonuses

I calculated base salary, sales target bonuses, accounts receivable bonuses, and total compensation using conditional aggregations and lookup formulas.

Salary and bonuses were allocated across customer types in proportion to their share of each representative’s monthly sales:

```text
Allocated compensation = Representative compensation ×
                        (Sales for customer type / Representative total sales)
```

### 3. Calculated business indicators

The workbook includes sales revenue, volume, target achievement, average selling price, markup on cost, accounts receivable days, and compensation as a share of sales.

Ratios use the relevant aggregated totals rather than simple averages of row-level percentages.

```text
Average selling price = Sales revenue / Sales volume
Sales target achievement = Actual sales / Sales target
Markup on cost = (Sales revenue − Cost) / Cost
Accounts receivable days = Accounts receivable / Monthly sales × 30
Compensation share = Total compensation / Sales revenue
```

## Dashboard 1 — KPI Monitoring

**Purpose:** compare monthly and annual results across the company, regions, and sales representatives.

I used formula-driven reports, drop-down selectors, conditional formatting, and linked charts to make the analysis responsive to the selected year and indicators.

### Detailed performance table

The table combines organizational detail with monthly results. Colors, status icons, and sparklines help users scan performance and deviations.

[![KPI dashboard: controls and detailed performance table](images/KPI_1.png)](images/KPI_1.png)

*The upper portion of the report shows indicator selectors, the reporting year, the threshold control, and company/region/representative detail.*

<details>
<summary>View annual totals and sparklines</summary>

[![KPI dashboard: annual totals and trend sparklines](images/KPI_2.png)](images/KPI_2.png)

*The right-hand section of the same table shows December, annual totals, and compact trend charts.*

</details>

### Company-level monthly and annual comparison

[![Company-level monthly and annual KPI comparison](images/KPI_3.png)](images/KPI_3.png)

*Example selection: 2014, sales at cost and sales target achievement. The red target reference supports comparison with the selected goal.*

### Regional contribution to sales

[![Regional sales trends and annual contribution](images/KPI_4.png)](images/KPI_4.png)

*The stacked area chart shows regional trends over the year. The doughnut chart summarizes each region’s share of the selected sales measure.*

### Regional target achievement

[![Regional target achievement against a 100 percent goal](images/KPI_5.png)](images/KPI_5.png)

*Monthly and annual regional comparisons against the 100% sales target achievement goal.*

## Dashboard 2 — Business Performance Overview

**Purpose:** provide a filterable summary of results and compare sales representatives and customer types.

I built this report with PivotTables and PivotCharts, using **GETPIVOTDATA** to connect headline indicators to the filtered results.

### Filters and headline indicators

[![Performance dashboard: slicers, timeline, and headline indicators](images/Indicators_1.png)](images/Indicators_1.png)

*Users can filter by sales representative, region, customer type, and period. The summary includes revenue, volume, target achievement, markup, accounts receivable days, average selling price, and compensation share.*

### Rankings and comparison charts

[![Sales representative and customer-type rankings with comparison charts](images/Indicators_2.png)](images/Indicators_2.png)

*Rankings and charts compare sales, target achievement, compensation share, and customer-type performance. The customer-type tables in this saved view display all six types, despite their “Top 3” headings.*

### Sales contribution

[![Sales contribution among the top five representatives and across customer types](images/Indicators_3.png)](images/Indicators_3.png)

*The left chart shows contribution within the selected top-five sales representatives. The right chart shows the distribution across the customer types displayed.*

## Dashboard 3 — Relationships Between Indicators

**Purpose:** visually explore how business indicators vary together.

I created two bubble charts: one for sales representatives and one for customer types. Drop-down lists control the year, X-axis, Y-axis, and bubble size. Supporting tables use **SUMIFS** and **INDEX/MATCH** to retrieve the selected values.

[![Bubble charts comparing sales representatives and customer types](images/Correlations.png)](images/Correlations.png)

*This view compares invoice sales on the X-axis with markup on cost on the Y-axis. Bubble size also represents markup, with all years selected.*

These charts support exploratory comparison. They do not establish causation or statistical significance.

## Selected Findings

The workbook’s saved annual summaries show:

| Indicator | 2014 | 2015 | 2016 |
|---|---:|---:|---:|
| Sales revenue, million UAH | 105.67 | 96.70 | 92.54 |
| Estimated accounts receivable days | 20.4 | 16.1 | 7.0 |
| Sales target achievement | 100.2% | 99.8% | 100.4% |

- Revenue declined over the three-year period.
- Estimated accounts receivable days also declined.
- Annual sales target achievement remained close to 100%.

These findings describe the course dataset. They do not demonstrate that the workbook caused a business improvement. Receivable-day values are period summaries of the project’s monthly indicator.

## Workbook Organization

I added a navigation menu and internal hyperlinks between the reports, hid supporting worksheets, and protected the workbook structure to make the reporting interface easier to use.

### Screenshot label guide

| Ukrainian label | English meaning |
|---|---|
| Рік | Year |
| Менеджер | Sales representative |
| Регіон | Region |
| ТипКлієнту / ТипКлиієнту | Customer type |
| Продажі_інв_UAH | Invoice sales, UAH |
| Продажі_соб_UAH | Sales at cost, UAH |
| Викон_Плану | Sales target achievement |
| Націнка_% | Markup on cost |
| Ціль | Target |
| По осі X / Y | X-axis / Y-axis |
| Розмір бульбашок | Bubble size |
| (все) | All years |

## How to Use the Workbook

1. [Download the workbook](Excel-Sales-and-KPI-Analysis.xlsx).
2. Open it in Microsoft Excel desktop.
3. Use the navigation menu to access the reports.
4. Explore the drop-down lists, slicers, and timeline.

The workbook contains external data connections and salary references. Refreshing these links requires the original source files and updated file paths. The saved results can be explored without refreshing them.

## Data Source

Training materials supplied as part of the **Excel Business Analysis and Forecasting** course. This repository presents an educational project.
