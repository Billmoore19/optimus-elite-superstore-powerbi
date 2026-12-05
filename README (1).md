# Optimus-Elite Superstore — Power BI Sales Analysis

An interactive two-page Power BI dashboard and presentation analysing four years of sales (2011–2014) for Optimus-Elite Superstore, a retailer operating across Nigeria's six geopolitical zones and the FCT.

![Dashboard overview](dashboard_overview.png)

![Dashboard details](dashboard_details.png)

## Business questions answered
1. What are the store's total revenue and profit?
2. How many products does it sell, and how many units were sold?
3. Which five products generated the least profit?
4. How did each regional manager perform?
5. Which product sub-category brings in the most profit?
6. Which order priority level contributed the most profit?
7. Which month of 2013 was the most profitable?
8. Which are the top five and bottom five states by profit?
9. Which customer segment contributed the most profit?
10. How has revenue trended over the years?

## Key findings
| Measure | Result |
|---|---|
| Total revenue | ₦14.21M |
| Total profit | ₦12.12M (85.3% margin) |
| Units sold | 6,033 |
| Orders | 999 |
| Products | 54 |

- **Revenue doubled**, from ₦2.5M in 2011 to ₦5.0M in 2014. The biggest jump was in 2013 (+39%).
- **Phones** are the most profitable sub-category at ₦4.7M, about 39% of total profit.
- **Consumer** is the leading segment at ₦5.94M (48.98% of profit).
- **Medium-priority orders** contributed the most profit at ₦5.2M.
- **Zainab Abubakar (North West)** is the top regional manager at ₦2.36M. **Emmanuel Okafor (South East)** trails at ₦1.48M.
- **June** was the most profitable month of 2013 (₦0.55M), with December close behind (₦0.51M).
- **Yobe** is the most profitable state (₦479,836). The top 5 states earned 2.3× the profit of the bottom 5, and Bauchi was lowest (₦156,048).
- The least profitable product, **DTM-AP-7926**, earned ₦58,569.

## Recommendations
1. Protect the Phones business while growing Tables, Accessories and Copiers to reduce reliance on one category.
2. Build an improvement plan for the South East, comparing its product mix and segments with the North West.
3. Study what drives the top states (Yobe, Katsina, Ogun) before setting targets for the weakest (Bauchi, Osun).
4. Plan stock, staffing and promotions around the June and December peaks.
5. Grow the Home Office segment, currently the smallest at 18.5% of profit.

## How it was built
- **Power Query:** data loading and cleaning
- **Data model:** Orders, Products, Customers and Managers tables with a Calendar date table
- **DAX measures and columns:**
  ```DAX
  Revenue = Orders1[Price] * Orders1[Quantity]
  Profit = (Orders1[Price] - Orders1[Cost of Sales]) * Orders1[Quantity]
  Units Sold = SUM(Orders1[Quantity])
  Number of Products = DISTINCTCOUNT(Orders1[Product ID])
  ```
- **Interactivity:** Year and Manager slicers filter every visual, plus a reset button
- **Visuals:** KPI cards, revenue and profit combo chart, monthly trend, Top N and Bottom N tables and bar charts

## Files
- `dashboard_overview.png`, `dashboard_details.png` — dashboard screenshots
- `<OPTIMUS-ELITE_SUPERSTOREE.pptx>` — project presentation

The Power BI file and dataset aren't included in this repository for data-privacy reasons. They're available on request.
