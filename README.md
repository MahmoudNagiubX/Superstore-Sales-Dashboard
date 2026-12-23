<a id="top"></a>

<p align="center">
  <img src="docs/images/banner.webp" alt="Superstore Sales Dashboard: four years of store sales, explored in Excel" width="100%" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/tool-Excel-1D6F42?style=flat-square" alt="tool: Excel" />
  <img src="https://img.shields.io/badge/period-2015%20to%202018-1D6F42?style=flat-square" alt="period: 2015 to 2018" />
  <img src="https://img.shields.io/badge/sales-2.26%20million-1D6F42?style=flat-square" alt="sales: 2.26 million" />
</p>

<p align="center">
  <a href="#overview"><b>Overview</b></a> &nbsp;•&nbsp; <a href="#findings"><b>Findings</b></a> &nbsp;•&nbsp; <a href="#getting-started"><b>Getting started</b></a> &nbsp;•&nbsp; <a href="#limitations"><b>Limitations</b></a>
</p>

<p align="center">
  <img src="docs/images/dashboard.webp" alt="Excel dashboard with total revenue, monthly trend, and sales by category, region and segment" width="100%" />
</p>

## Overview

An interactive Excel dashboard over 2.26 million in store sales from 2015 to 2018. The slicers filter every chart by region, category or segment.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/animated/months-dark.svg" />
    <img src="docs/animated/months-light.svg" alt="Bars of sales for each month grow, a line joins them, and November is marked as the peak." width="100%" />
  </picture>
</p>

## Findings

| Question | Answer |
| :--- | :--- |
| Which category sells most? | Technology, 827,456 |
| Which region sells most? | West, 710,220 |
| Which customers buy most? | Consumers, 1,148,061, about half of all sales |
| When do sales peak? | November, 350,162, and they stay high in December |

## How it works

Pivot tables summarise the sales data, and every chart on the dashboard reads from them.

<details>
<summary><b>See the pivot tables behind the charts</b></summary>

<br />

<img src="docs/images/pivot-tables.webp" alt="Pivot tables of sales by category, region, segment and month" width="100%" />

</details>

## Built with

<p align="center">
  <img src="https://img.shields.io/badge/Excel-1D6F42?style=for-the-badge" alt="Excel" />
  <img src="https://img.shields.io/badge/Power%20Query-1D6F42?style=for-the-badge" alt="Power Query" />
  <img src="https://img.shields.io/badge/PivotTables-1D6F42?style=for-the-badge" alt="PivotTables" />
</p>

## Getting started

1. Download [`Superstore_Dashboard.xlsx`](Superstore_Sales_Dashboard/Superstore_Dashboard.xlsx).
2. Open it in Excel on a computer. Slicers may not work in other spreadsheet apps.
3. Click a slicer button to filter the page.

## Limitations

- The pictures here were taken before a correction to the two order cards. They show 9,800 orders and an average of 231, which count every product row. The workbook now counts the 4,922 different orders, with an average order value of 459.
- The three cards at the top show the whole data set and don't change with the slicers.

## Data

The data is the Superstore Sales dataset from Kaggle.

---

<p align="center">
  Built by <a href="https://github.com/MahmoudNagiubX"><b>Mahmoud Nagiub</b></a>, Software Engineering student at the Egyptian Chinese University
  <br />
  <a href="https://github.com/MahmoudNagiubX">GitHub</a> &nbsp;•&nbsp; <a href="https://www.linkedin.com/in/mahmoudnagiubb/">LinkedIn</a> &nbsp;•&nbsp; <a href="#top">Back to top</a>
</p>
