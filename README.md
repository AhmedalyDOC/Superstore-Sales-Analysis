# 📊 Superstore Analytics | Power BI Dashboard

**English** | [العربية](README.ar.md)

An interactive Power BI report analyzing **sales performance** and **product profitability** for a retail Superstore (2014–2017).

## 📑 Report Pages

### Home
The landing page, with navigation buttons to both analysis pages.

![Home Page](images/home.png)

### Sales Overview
- **KPIs:** Total Sales, Total Profit and Total Quantity, with dynamic year-over-year arrows on Sales and Profit.
- **Charts:** Sales by Quarter, Month and Sub-Category.
- **Filters:** Year, Category, Segment and City.

![Sales Overview](images/sales-overview.png)

### Product Analysis
- **KPIs:** Most Profitable Product, Best Selling Product, Total Categories and Total Products (sub-category level).
- **Charts:** Sales by Category, Profit by Category, Profit by Sub-Category and a Top 10 Sub-Category treemap.

![Product Analysis](images/product-analysis.png)

## ✨ Interactive Features
- **Navigation buttons** between Home, Sales Overview and Product Analysis.
- **Collapsible filter panel** built with bookmarks, including a Clear All Slicers button.
- **Custom tooltips** comparing Sales and Profit with the previous year.
- **Drillthrough** to a Why page with a decomposition tree.
- **Conditional formatting** that colors visuals based on year-over-year performance.

## 🧮 Data Model & DAX
- A **Calendar table** covering the dataset's date range, related to the sales data.
- **Base measures:** `Total Sales`, `Total Profit`.
- **Time intelligence:** previous-year Sales and Profit using `CALCULATE`.
- **Dynamic indicators:** `IF` logic for arrow direction and colors.
- **Top performers:** `VAR`-based measures returning the best-selling and most profitable products.

## 💡 Key Insights
- **$2.30M** in sales and **$286K** in profit (12.5% margin).
- **Phones** lead in sales, while **Copiers** lead in profit.
- **Furniture** has strong sales but only a **2.5% margin**.
- **Tables** are the biggest loss-maker (about **-$18K**).

## 🎨 Color Palette
| Color | Hex |
|---|---|
| Green | `#1C7851` |
| Orange | `#EE7330` |

## 🛠️ Tools
Power BI Desktop · Power Query · DAX

## 👤 Author
**Ahmed Aly** · [LinkedIn](https://www.linkedin.com/in/ahmedsena/)
