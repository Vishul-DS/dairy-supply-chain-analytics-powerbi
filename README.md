#  Dairy Supply Chain Analytics — Power BI Dashboard

A 5-page Power BI dashboard that connects **farm production → inventory → sales** for a dairy business, so management can see performance, stock risk and farm efficiency in one place.

![Executive Overview](screenshots/01_executive_overview.png)

---

## 1. Business Problem

A dairy company produces at farms in several locations, holds stock, and sells through multiple channels to customers in different places. Production, inventory and sales are usually analysed separately, so management cannot easily answer:

- Which **products, brands, channels and locations** drive revenue?
- Is **stock aligned with demand**, or is there overstock and risk of stock-outs on perishable goods?
- **What needs to be reordered**, and where?
- Are **farms producing efficiently** (by location, farm size, cows and land)?

**Goal:** one interactive dashboard that answers these questions and supports faster sales, inventory and production decisions.

## 2. Dashboard Pages

Every page answers one business question and uses the same layout: header with page navigation, slicer row, KPI cards, then charts.

### Page 1 — Executive Overview
**Question:** *How is the business performing overall?*
**KPIs:** Total Revenue · Total Quantity Sold · Total Production · Current Inventory · Sell-through % · Reorder Required
**Charts:** Monthly Revenue Trend · Revenue by Sales Channel · Revenue by Product · Revenue by Brand · Revenue by Location
**Slicers:** Year, Sales Channel

![Executive Overview](screenshots/01_executive_overview.png)

|  Analysis | Result |
|---|---|
| Total revenue | 58.73 M | 
| Quantity sold | 1.07 M|
| Best month in the revenue trend | Jan 2021 |
| Worst month in the revenue trend | Aug 2022 |
| Top sales channel by revenue | Retail |
| Product by revenue | Curd |
| Brand by revenue | Amul |
| Location by revenue | Chandigarh |

### Page 2 — Sales Analysis
**Question:** *What sells, where, through which channel and at what price?*
**KPIs:** Total Revenue · Total Quantity Sold · Average Selling Price · Revenue per Sold Unit
**Charts:** Monthly Sales Revenue Trend · Quantity Sold by Sales Channel · Quantity Sold by Product · Revenue by Customer Location · Revenue vs Quantity Sold by Product
**Slicers:** Year, Sales Channel, Product Name

![Sales Analysis](screenshots/02_sales_analysis.png)

|  Analysis | Result |
|---|---|
| Channel that sells the most units | Retail |
| Best-selling product and top customer locations | Curd and Chandigarh |
| Products with high quantity but low revenue (or the opposite) in the scatter | Ice Cream |

### Page 3 — Product Analysis
**Question:** *Which products, brands and storage types perform best, and does stock match sales?*
**KPIs:** Total Revenue · Total Quantity Sold · Current Inventory · Sell-through %
**Charts:** Average Selling Price by Product · Sell-through % by Product · Inventory vs Quantity Sold by Product · Revenue by Brand · Revenue by Storage Condition · Shelf Life vs Revenue
**Slicers:** Year, Product Name, Storage Condition

![Product Analysis](screenshots/03_product_analysis.png)

|  Analysis | Result |
|---|---|
| Products with the highest sell-through % | Paneer |
| Products with the lowest sell-through % | Curd |
| Products holding more stock than they sell | Curd |
| Best brand and storage condition by revenue | Amul and Refrigerated |

### Page 4 — Inventory & Supply Chain
**Question:** *Where is stock at risk and what must be reordered?*
**KPIs:** Current Inventory · Reorder Required · Total Reorder Quantity · Inventory Utilization %
**Charts:** Current Inventory by Product · Stock Status Split · Reorder Quantity by Location · Reorder Required by Product · Inventory Risk Details (table)
**Slicers:** Year, Location, Product Name, Stock Status

![Inventory & Supply Chain](screenshots/04_inventory_supply_chain.png)

|  Analysis | Result |
|---|---|
| Records that need reordering | 21.06 % |
| Records with stock available | 78.94 % |
| Products that need reordering most | Buttermilk |
| Locations that need reordering most | Delhi |
| Total reorder quantity | 97K |

### Page 5 — Farm & Operations
**Question:** *Are the farms producing efficiently?*
**KPIs:** Total Land Area · Total Cows · Total Production · Total Production Value · Production per Cow · Production Value per Unit
**Charts:** Production by Location · Production by Farm Size · Production per Cow by Farm Size · Production vs Revenue by Location · Farm Operations Details (table)
**Slicers:** Year, Location, Farm Size

![Farm & Operations](screenshots/05_farm_operations.png)

|  Analysis | Result |
|---|---|
| Locations with the highest production | Delhi |
| Farm size with the highest production per cow | Large |
| Locations where high production turn into revenue | Delhi and Chandigarh | 
| Locations where high production does not turn into revenue | Haryana |

## 3. Data Model

Star schema: one fact table with lookup tables around it.

- **Fact:** `FactDairy`
- **Dimensions:** `DimDate`, `DimProduct`, `DimLocation`, `DimChannel`, `DimCustomerLocation`
- **Measures table:** `_Measures`

`DimLocation` = farm / production location. `DimCustomerLocation` = where customers are.

**Data source:** [Dairy Goods Sales Dataset on Kaggle](https://www.kaggle.com/datasets/suraj520/dairy-goods-sales-dataset)

## 4. Key Metrics

| Metric | Meaning |
|---|---|
| Total Revenue | Total sales revenue |
| Total Quantity Sold | Units sold |
| Average Selling Price | Average price at which products were sold |
| Revenue per Sold Unit | Revenue earned per unit sold |
| Total Production | Quantity produced |
| Total Production Value | Value of what was produced |
| Production Value per Unit | Value per unit produced |
| Sell-through % | Share of the available product that was sold |
| Current Inventory | Stock currently held |
| Reorder Required | Items flagged as needing a reorder |
| Total Reorder Quantity | Quantity suggested for reorder |
| Inventory Utilization % | Quantity sold as a share of quantity sold plus stock |
| Total Land Area / Total Cows | Farm land (acres) and herd size |
| Production per Cow | Output per cow |

## 5. Key Insights

1.  Top revenue drivers
    • By Product -- Curd
    • By Brand -- Amul
    • By Location -- Chandigarh
    • By Channel -- Retail
    • By Storage -- Refrigerated
2.  Sales trend and seasonality
    • Multi-Year Range (2019–2022): Monthly revenue consistently fluctuates between roughly ₹ 0.8M and ₹ 1.7M over the four-year period without a permanent upward or downward structural shift.
    • Seasonal Peaks: Sales repeatedly spike around January–February (notably reaching ~₹ 1.6M in both Jan 2021 and Jan 2022) as well as July–September (peaking around ₹ 1.5M in 2019 and ₹ 1.4M in 2020).
    • Seasonal Dips: Revenue regularly softens in April–May (dropping below ₹ 1.0M in May 2021) and hits a multi-year low of around ₹ 0.8M in August 2022 and stays soft in October 2022.
3.  Stock risk and reorder needs
    • Overall Inventory Health: Current inventory stands at 1.09M units with an overall Product Sell-through of 49.55% (Inventory Utilization: 49.60%).
    • Reorder Volume: 911 items require reordering (representing 21.06% of records, while 78.94% have stock available), totaling 97K units in reorder quantity.
    • Highest Risk Products: Buttermilk (104 reorders needed) and Yogurt (103 reorders needed) have the highest reorder counts, followed by Milk (97) and Curd (96). Meanwhile, Curd holds the largest current stock at 134K units and the lowest sell-through rate (47.37%), whereas Paneer has the highest sell-through (51.25%).
    • Highest Risk Locations: Delhi (13.2K reorder units) and Chandigarh (11.5K reorder units) account for the largest reorder quantities, followed by Maharashtra (7.3K).

4.  Farm efficiency
    • Overall Capacity & Output: Across 2.18M acres and 238K cows, total production is 2.17M units valued at ₹ 118.32M (Production Value per Unit: ₹ 54.64).
    • Yield per Cow: The overall average is 9.11 units per cow. Large and Small farms tie for the highest efficiency at 9.2 units per cow, slightly outperforming Medium farms at 8.9 units per cow.
    • Production by Farm Size: Large farms generate the highest total volume at 0.75M units, while Medium and Small farms produce 0.71M units each.
    • Top Producing Locations: Delhi and Chandigarh lead all regions at 0.26M units each—nearly double the next closest states, Uttar Pradesh and Madhya Pradesh (0.14M units each).

## 6. Recommendations

1. Fix Stockouts in Top Hubs (Delhi & Chandigarh): Prioritize automated safety-stock buffers for Delhi and Chandigarh—which drive ₹ 14.5M in combined revenue but account for 24.7K of your 97K reorder units—while trimming excess Curd inventory (134K units sitting at a 47.37% sell-through rate) via targeted promotions.
2. Align Cold-Chain Supply with Seasonal Peaks: Ramp up Refrigerated inventory (₹ 34M revenue driver) ahead of predictable January–February (~₹ 1.6M) and July–September (~₹ 1.5M) demand spikes, and scale back production batches before the April–May dip (<₹ 1.1M) to prevent spoilage.
3. Boost Medium-Farm Yield in Core Regions: Standardize feeding and herd management across Medium farms—which lag at 8.9 units/cow compared to 9.2 units/cow for Large and Small farms—focusing specifically on high-cow-count hubs like Delhi and Chandigarh to increase output without adding herd size.

## 7. Tools & Skills

Power BI Desktop · DAX measures · Star-schema data modelling · Slicers and cross-filtering · KPI cards · Page navigation · Dashboard layout and design

## 8. Repository Structure

```
├── Dairy_Supply_Chain_Final.pbix
├── README.md
└── data/
   └── dairy_dataset.csv
└── screenshots/
    ├── 01_executive_overview.png
    ├── 02_sales_analysis.png
    ├── 03_product_analysis.png
    ├── 04_inventory_supply_chain.png
    └── 05_farm_operations.png
```

## 9. How to Use

1. Download `Dairy_Supply_Chain_Final.pbix`.
2. Open it in **Power BI Desktop**.
3. Use the page navigator (top right) and the slicers to explore each page.

## 10. Author

**VISHUL KAUSHIK** · [LinkedIn](https://www.linkedin.com/in/vishul-kaushik-523a70425/) · [GitHub](https://github.com/Vishul-DS)
