# Sales Forecasting & Demand Prediction Analysis (Excel + Power BI)

A final-project data analysis on the SuperStore retail dataset: cleaning 51,290 order lines, finding sales trends and seasonal patterns, forecasting future sales, and presenting everything in an interactive Power BI dashboard with business recommendations.

![Dashboard](images/dashboard.png)

📊 [View the full Power BI dashboard (PDF)](dashboard/new.pdf)

## Objective

Understand how a retail business can forecast future sales and customer demand from historical data, to improve sales planning and inventory management. The project answers:

1. Which months have the highest sales?
2. Is there any seasonal pattern in sales?
3. What is the overall sales trend (increasing or decreasing)?
4. Which products are expected to have high demand in the future?
5. How can the company improve demand planning?

## Dataset

SuperStore Orders dataset (Kaggle): **51,290 order lines**, 01-Jan-2011 to 31-Dec-2014, covering 25,035 orders, 10,292 products and 147 countries across 7 markets.

Columns include: order_id, order_date, ship_date, ship_mode, customer_name, segment, state, country, market, region, product_id, category, sub_category, product_name, sales, quantity, discount, profit, shipping_cost, order_priority.

## Tools & Skills

- **Microsoft Excel:** data cleaning, Pivot Tables
- **Power BI:** interactive dashboard, DAX measures, trend forecasting
- Time series and seasonality analysis
- Business insight generation

## Workflow

### 1. Data Cleaning (Excel)
- Removed commas from the `sales` column (2,630 rows) and converted it to numeric
- Converted `order_date` and `ship_date` from text (dd-mm-yyyy) to Date type
- Trimmed extra spaces in product names (16 rows)
- Checked for exact duplicate rows: none found, no rows removed
- Added 5 columns from the order date: quarter, month number, month name, week number, weekday
- Every step is recorded in the `cleaning_Log` sheet

### 2. Key Figures

| Metric | Value |
|---|---|
| Total Sales | 12,642,905 |
| Total Profit | 1,469,034 |
| Total Quantity Sold | 178,312 |

### 3. Analysis (Pivot Tables in Excel)
Yearly, monthly and weekday sales trends; category, sub-category and regional performance.

**Category and sub-category: sales and profit**

![Category pivot](images/piot2.png)

**Monthly, yearly and weekday sales**

![Monthly, yearly and weekly pivot](images/pivot.png)

**Region: sales and profit**

![Region pivot](images/pivot1.png)

### 4. Dashboard (Power BI)
**SuperStore Sales Trend & Forecasting Dashboard**, one interactive page with:
- KPI cards: Total Sales, Total Profit, Total Quantity
- Historical & Forecasted Sales Trend (2011-2015) with a confidence band
- Total Sales by region
- Total Sales by month and Peak Sales Months (September, November, December)
- Total Sales by sub-category and category
- Slicers for Region, Category and Year

## Key Insights

### Overall trend: increasing

| Year | Sales | Growth vs previous year |
|---|---|---|
| 2011 | 2,259,511 | - |
| 2012 | 2,677,493 | +18.5% |
| 2013 | 3,405,860 | +27.2% |
| 2014 | 4,300,041 | +26.3% |

Sales in 2014 were about 90% higher than in 2011.

### Seasonality and peak periods
- **Peak months:** December (1,580,816) and November (1,551,319), together about 25% of total sales. Q4 alone accounts for about 34%.
- **Secondary peaks:** September, August and June.
- **Low months:** February (543,768) and January (675,141), plus a dip in July.
- Clear seasonal pattern: sales build through the second half of the year and peak at year-end.

### Weekly pattern
Monday to Friday are similar (Friday highest at 2,322,959). Saturday is about half a weekday (1,177,975) and Sunday is the lowest (222,313). The data does not explain why.

### Products and regions
- **Technology** leads in both sales (4,744,691) and profit (663,779). Top sub-categories by sales: Phones, Copiers, Chairs, Bookcases and Storage.
- **Tables** is the only loss-making sub-category (profit -64,083 on 757,034 sales), with an average discount of about 29% versus 15-16% for Phones, Chairs and Bookcases.
- **Central** is the top region (2,822,399, about 22% of sales). **Southeast Asia** has high sales (884,438) but very low profit (17,852).

### Forecast and expected high-demand products
The dashboard uses Power BI's built-in forecasting on the sales line chart (12 forecast periods, 95% confidence band, seasonality set to 12), which extends the historical monthly trend into 2015. It is a basic trend-based forecast, based on past patterns only and does not account for pricing changes, promotions or market conditions. Phones, Copiers, Chairs and Bookcases, and the Technology category, are expected to keep high demand, especially in November and December. This is an expectation drawn from past sales, not a product-level forecast.

## Business Recommendations

1. **Plan inventory for Q4:** build stock of top-selling products before October.
2. **Prepare for the low season:** reduce inventory and run promotions in January, February and July.
3. **Review Tables pricing:** loss-making with heavy discounting.
4. **Review Southeast Asia margins:** check discounts and shipping costs.
5. **Use the weekly pattern:** consider weekend promotions and plan staffing around weekday demand.
6. **Focus on strong products:** keep Phones, Copiers, Chairs and Bookcases available.

## Repository Structure

```
sales-forecasting-demand-prediction-powerbi-excel/
├── README.md
├── data/
│   └── supersore.xlsx                    # raw data, cleaned data, pivots, cleaning log
├── dashboard/
│   ├── new.pbix                          # Power BI dashboard (interactive)
│   └── new.pdf                           # dashboard export (PDF)
├── docs/
│   ├── Final_Project___Sales_Forecasting__Demand_Prediction_Analysis-01_1.docx   # project brief
│   └── SuperStore_Insights_Summary.docx  # final insights and recommendations
└── images/
    ├── dashboard.png                     # dashboard screenshot
    ├── piot2.png                         # category / sub-category pivot
    ├── pivot.png                         # monthly, yearly, weekly pivots
    └── pivot1.png                        # region pivot
```

## How to Use

1. Open `data/supersore.xlsx` in Excel. Sheets: `RAW` (original data), `Cleaned` (cleaned data), `pivot` (analysis), `cleaning_Log` (cleaning steps).
2. View the dashboard directly by opening `dashboard/new.pdf`. For the interactive version, open `dashboard/new.pbix` in Power BI Desktop (free to download).

## Notes

- 76 rows share the same order_id and product_id. They were kept, as they may be separate order lines.
- One zero-sales row (order US-2014-102288) was kept.
- The forecast is a trend-based projection, not a statistical model of promotions or external factors.

## Author

**Anshika Jain**
B.Tech CSE (Artificial Intelligence), Teerthanker Mahaveer University
[LinkedIn](https://www.linkedin.com/in/anshika-jain-0b1781326) | anshikajain203@gmail.com
