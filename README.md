☕ Coffee Sales Dashboard

An interactive Excel dashboard that analyzes coffee sales across time, countries, customers and products.

![Coffee Sales Dashboard](images/dashboard.png)

📌 Objective

To turn raw coffee order data into a single view that answers:

- How do sales change over time for each coffee type?
- Which countries generate the most sales?
- Who are the top customers?
- Which coffee and roast combinations sell the most units?

✨ Features

| Visual | What it shows |
|---|---|
| Total Sales Over Time | Quarterly trend for Arabica, Excelsa, Liberica and Robusta |
| Sales by Country | United States, Ireland and United Kingdom |
| Top 5 Customers | Highest-spending customers |
| Units Sold by Coffee and Roast Type | Dark, Light and Medium roasts compared for each coffee |

Filters: order date timeline, roast type, pack size and loyalty card.

🔍 Key Insights

*Based on the full dataset with no filters applied.*

- The United States contributes about 79% of total sales.
- Medium-roast Arabica sells the most units of any coffee and roast combination.
- Light roast leads in units for Excelsa, Liberica and Robusta.

🛠️ Tools Used

Microsoft Excel: PivotTables, PivotCharts, slicers and timeline.
Formulae- XLOOKUP, INDEX MATCH, IF Conditions and some basic concepts of excel

## 📂 Repository Structure

```
├── Coffee Sales Dashboard.xlsx   # Dashboard workbook
├── coffeeOrdersData.xlsx         # Source data
├── images/
│   └── dashboard.png             # Dashboard preview
└── README.md
```

🚀 How to Use

1. Download Data and dashboard files.
2. Open `Coffee Sales Dashboard.xlsx` in desktop Excel.
3. Use the timeline and slicers to filter the data.

🔧 My Changes

- Grouped the sales trend by quarter for easier reading
- Started the Top 5 Customers axis at zero for a fair comparison
- Added the Units Sold by Coffee and Roast Type chart

Credits

- Tutorial:https://www.youtube.com/watch?v=m13o5aqeCbM&t=1199s
- Dataset and original project:https://github.com/mochen862/excel-project-coffee-sales

👤 Author

Gunn Kalra, third-year Data Science student at The NorthCap University
