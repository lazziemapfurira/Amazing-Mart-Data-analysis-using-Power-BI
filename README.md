# Amazing Mart Sales and Profitability Dashboard (Power BI)

![Power BI](https://img.shields.io/badge/Power%20BI-DAX%20%7C%20Power%20Query-F2C811?logo=powerbi&logoColor=black)

An interactive Power BI finance dashboard for **Amazing Mart**, a European retailer, covering **2013–2016**: revenue, profit, products, customers and the impact of discounting. The dataset is a public sample and does not represent a real company.

![Overview page](overview.png)

## Headline numbers
| Revenue | Profit | Orders | Customers | Units sold |
|---|---|---|---|---|
| **$2M** | **$283K** | **8K** | **792** | **30K** |

## Key insights and recommendations

**1. Deep discounts destroy profit.**
10% and 15% discounts add profit (+$96K and +$17K), but 40%, 50% and 60% discounts all lose money. The 50% discount brings in the most discounted revenue ($83K) yet loses $86K.
➜ *Cap discounts at around 20% and reserve deeper cuts for clearing stock.*

**2. A few sub-categories drive revenue.**
Bookcases ($294K), copiers ($290K), phones ($283K) and storage ($272K) lead revenue. Paper, envelopes, fasteners and labels contribute least.
➜ *Focus stock and marketing on the top four, and review the range in the bottom group.*

**3. Sales are seasonal.**
Revenue peaks in June, September, November and December, with clear dips in July and October.
➜ *Plan stock, staffing and promotions around the peak months.*

**4. Revenue is concentrated in three markets.**
France ($0.61M), Germany ($0.49M) and the UK ($0.42M) generate most of the revenue.

**5. Consumers are the core segment.**
They placed 4,174 of the 8,047 orders. The most loyal customers placed up to 28 orders.
➜ *Build a loyalty programme around repeat consumer buyers.*

## Dashboard pages
The report has six pages: Overview, Revenue, Discount Impact, plus drill-through pages for Product, Discount and Country details.

| Revenue | Discount impact |
|---|---|
| ![Revenue page](Revenue.png) | ![Discount page](discount.png) |

## Data model and preparation
- **Source:** [Amazing Mart EU sample data](https://github.com/pavanjuturu/Tableau/blob/master/AmazingMartEU2.xlsx), with two related tables (orders and order breakdown) linked by primary and foreign keys
- **Cleaning (Power Query):** removed 7 incomplete rows out of 8,051
- **Modelling:** star schema

![Data model](Data%20modeling.png)

**Sample DAX and calculated columns**
```DAX
Discount Revenue     = OrderBreakdown[Discount] * OrderBreakdown[Sales]
Selling Price        = OrderBreakdown[Sales] / OrderBreakdown[Quantity]
Days to Ship Product = DATEDIFF(ListOfOrders[Order Date], ListOfOrders[Ship Date], DAY)
```

## Skills demonstrated
Power Query cleaning · data modelling (star schema) · DAX measures and calculated columns · drill-through pages · dashboard design · turning insights into business recommendations

## How to view
Download [`AmazingMart Dashboard Final.pbix`](AmazingMart%20Dashboard%20Final.pbix) and open it in Power BI Desktop (free). The source data is in [`data/`](data/).

## Author
**Lazarus Mapfurira**: Data Analyst, Harare · [GitHub](https://github.com/lazziemapfurira) · [LinkedIn](https://www.linkedin.com/in/lazarusmapfurira10/)
