# AdventureWorks Sales Analysis — Power BI

![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?logo=powerbi&logoColor=black)
![DAX](https://img.shields.io/badge/DAX-Time%20Intelligence-blue)
![Power Query](https://img.shields.io/badge/Power%20Query-ETL-217346)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

An executive sales dashboard for **AdventureWorks**, a fictional global bike and accessories retailer. It covers 2020–2022 and tracks revenue, profit, orders and returns against monthly targets, then drills down to the product, region and customer level.

![AdventureWorks Executive Dashboard](https://github.com/user-attachments/assets/862a84ad-8aef-4ffd-a392-ebb272ba1d67)

📄 A static export of every page is available in [`docs/POWERBIPROJECT.pdf`](docs/POWERBIPROJECT.pdf).

---

## Headline numbers

| Revenue | Profit | Orders | Return rate |
|:------:|:------:|:------:|:-----------:|
| **$24.9M** | **$10.5M** | **25.2K** | **2.2%** |

## Report pages

| Page | What it shows |
|------|---------------|
| **Executive overview** | KPI cards; weekly revenue with trend line and forecast band; month-to-date revenue, orders and returns vs. goal; orders by category; top 10 products with conditionally formatted return %; most-ordered and most-returned product types |
| **Geography** | Map of sales with a continent slicer (Europe, North America, Pacific) |
| **Product detail** | Product picker with gauges for monthly orders, revenue and profit vs. target, plus weekly profit and weekly returns trends |
| **Customers** | 10.5K unique customers, weekly active customers, orders by income level and occupation, a top-100 customer table and a top-customer spotlight card |

Navigation uses icon buttons on the side rail, like an app.

## Key insights

- **Revenue roughly tripled** from early 2020 to mid-2022, with a step change in 2022.
- **Accessories** lead order volume (17.0K) ahead of Bikes (13.9K) and Clothing (7.0K).
- **Sport-100 helmets** have the highest return rates (~2.7–3.3%), which makes them the first candidates for a quality or sizing review.
- **Tires & Tubes** is the most-ordered product type, while **Shorts** is the most-returned.

## Techniques

- **Power Query**: data cleaning, type fixes and calculated columns.
- **Data model**: sales and returns facts related to product, customer, territory and calendar lookup tables.
- **DAX**: revenue, profit, orders, return rate, unique customers, and current-month vs. previous-month/goal measures.
- **Visual design**: KPI cards, gauges, sparklines, conditional formatting, slicers and drill-through-style navigation.

## Repository structure

```
.
├── dashboard/
│   └── POWERBIPROJECT.pbix     # Power BI report
├── docs/
│   └── POWERBIPROJECT.pdf      # PDF export of all pages
├── LICENSE
└── README.md
```

## How to open

Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows) and open `dashboard/POWERBIPROJECT.pbix`. If you don't have Windows, view the [PDF export](docs/POWERBIPROJECT.pdf).

## Skills demonstrated

`Star-schema modelling` · `DAX time intelligence` · `KPI & goal tracking` · `Conditional formatting` · `Executive reporting`

## License

[MIT](LICENSE) © Sohan Chandra
