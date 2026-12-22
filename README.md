<div align="center">

<img src="docs/images/banner.webp" alt="Superstore Sales Dashboard: four years of store sales, explored in Excel" width="100%" />

**An interactive Excel dashboard over 2.26 million in store sales from 2015 to 2018.**

<img src="https://img.shields.io/badge/Excel-1D6F42?style=for-the-badge" alt="Excel" />
<img src="https://img.shields.io/badge/Power%20Query-1D6F42?style=for-the-badge" alt="Power Query" />
<img src="https://img.shields.io/badge/PivotTables-1D6F42?style=for-the-badge" alt="PivotTables" />

</div>

<img src="docs/images/dashboard.webp" alt="Excel dashboard with total revenue, monthly trend, and sales by category, region and segment" width="100%" />

## What it shows

| Question | Answer |
|---|---|
| Which category sells most? | Technology, 827,456 |
| Which region sells most? | West, 710,220 |
| Which customers buy most? | Consumers, 1,148,061, about half of all sales |
| When do sales peak? | November, 350,162, and they stay high in December |

The slicers filter every chart by region, category or segment.

## Open it

1. Download [`Superstore_Dashboard.xlsx`](Superstore_Sales_Dashboard/Superstore_Dashboard.xlsx).
2. Open it in Excel on a computer. Slicers may not work in other spreadsheet apps.
3. Click a slicer button to filter the page.

<details>
<summary>The pivot tables behind the charts</summary>

<img src="docs/images/pivot-tables.webp" alt="Pivot tables of sales by category, region, segment and month" width="100%" />

</details>

## Limitations

The "Number of Orders" card counts the 9,800 rows in the data, and each row is one product in an order. There are 4,922 different orders, so the average order is worth about 459, not the 231 on the card, which is the average per row.

## Data

Superstore Sales dataset from Kaggle.

## Author

Built by **Mahmoud Nagiub**, Software Engineering student at the Egyptian Chinese University. More projects on [my GitHub profile](https://github.com/MahmoudNagiubX).
