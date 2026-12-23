# D-Mart-Retail-Sales-Dashboard
An interactive Excel dashboard that analyses 15,345 retail orders (January 2023 to December 2024) across sales, revenue, profit, customers and delivery.

> This is a learning and portfolio project. It is not affiliated with or endorsed by D-Mart (Avenue Supermarts Ltd).

## Business questions
- Which regions and categories drive sales?
- How do sales change month to month?
- Which cities are the most profitable?
- How do customers pay, and which customer types bring in revenue?
- How long does delivery take?

## Dashboard features
- **KPIs:** Total Sales, Net Revenue, Total Profit, Profit Margin, Total Orders, Average Delivery Days
- **Charts:** Region-wise sales, category-wise sales, monthly sales trend, city-wise profit, payment mode share, customer type revenue
- **Filters:** Region and category slicers, order date timeline

## Tools and techniques
Microsoft Excel, Power Query, data model (Power Pivot), PivotTables, PivotCharts, slicers, timeline, `GETPIVOTDATA` and `TEXT`

## Headline numbers (all data, no filters)
| Metric | Value |
|---|---|
| Orders | 15,345 |
| Total sales | ₹3.93 crore |
| Net revenue (after 10% discount) | ₹3.53 crore |
| Total profit | ₹68.7 lakh |
| Profit as % of sales | 17.5% |
| Average delivery time | 4.0 days |

## Key insights
- North has the highest sales (about ₹1.01 crore) and East the lowest (about ₹95 lakh).
- Electronics leads the categories, but all five are within about 5% of each other.
- Chennai earns the most profit and Pune the least, by a small margin.
- UPI, card and cash each account for about a third of sales.

## Data fields
`order_id`, `order_date`, `delivery_date`, `region`, `city`, `category`, `customer_type`, `payment_mode`, `quantity`, `sales`, `discount`, `Net_Revenue`, `profit`

## How to use
1. Download `D-Mart_Dashboard.xlsx`.
2. Open it in desktop Excel (2016 or later recommended).
3. Open the dashboard sheet and use the slicers and timeline to filter.

## Author
## Pranab Nandi ##
