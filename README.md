# Logistics Performance & SLA Compliance Dashboard (Power BI)

An interactive Power BI dashboard analyzing **50,000 shipment orders** to track delivery speed, SLA compliance, product-category late fees, and monthly issue trends.

![Logistics Dashboard Overview](dashboard_overview.png)

## Key Metrics (Headline KPIs)
* **Total Orders:** 50,000
* **Average Delivery Time:** 5.99 days
* **Total Late Fees:** ₹173,400
* **Issue Rate %:** 19.88%

## Data Model & Power Query
* Cleaned raw Excel sheets (`shipment` and `SLA_targets`) in Power Query by removing blank rows and trailing empty columns.
* Built a **Many-to-One (`*:1`)** relationship with **Single** cross-filter direction linking `shipment[Customer_Region]` to `SLA_targets[Regions]`.
* Stored all calculations in a dedicated `Measure_` table.

## Core DAX Measures
```dax
Total Orders = COUNTROWS(shipment)

AVG Delivery Time = AVERAGE(shipment[Delivery_Days])

Total Late Fees = SUM(shipment[Late_fee_estimate])

Issue Rate % = DIVIDE(CALCULATE([Total Orders], shipment[Order_Issues] = "ISSUE"), [Total Orders], 0)
