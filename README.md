# Coke Sales Analysis

## Project overview

This project analyzes Coca-Cola beverage sales in 2021 to identify how revenue, sales volume, and operating performance vary over time and across regions, beverage brands, and retailers.

## Dataset

The source workbook is [`Coke-sales-analysis-stubs.xlsx`](./Coke-sales-analysis-stubs.xlsx). Its `Data` sheet contains 3,888 monthly retailer-and-brand records covering 54 retailer/state/city locations and six beverage brands.

The data includes invoice date, retailer, region, state, city, beverage brand, price per unit, units sold, total sales, operating profit, and operating margin.

## Headline results

- **Total sales:** $8,684,027.50
- **Units sold:** 17,148,250
- **Weighted operating margin:** 36.55%
- **Highest sales month:** December, $1,045,775
- **Lowest sales month:** March, $483,530
- **Highest-volume month:** July, 1,762,500 units

### Regional performance

The West had the highest total regional sales at **$2,835,100**. Because regions have different numbers of locations, sales were also compared per location per month: the Southeast led at approximately **$19,273**, while the Midwest was lowest at approximately **$7,373**.

### Brand performance

Coca-Cola generated the highest brand sales at **$2,015,890** (23.2% of total sales). Dasani Water ranked second at **$1,725,837.50**. Fanta had the lowest sales at **$1,031,650**. Coca-Cola had the highest weighted operating margin (39.35%); Diet Coke had the lowest (33.37%).

### Retailer performance

Sodapop had the highest total sales at **$4,403,630**, and also the largest footprint with 32 locations. On a per-location-per-month basis, FizzySip led at approximately **$17,948**. BevCo had the highest weighted operating margin at 41.97%.

## Analysis approach

- Sum `Total Sales`, `Units Sold`, and `Operating Profit` for each comparison.
- Calculate weighted operating margin as total operating profit divided by total sales.
- Calculate sales per unit as total sales divided by units sold.
- Normalize retailer and regional annual sales by the number of locations and 12 months to make groups with different footprints more comparable.

## Interpretation and limitations

December led revenue, but July led unit volume, indicating that revenue and volume do not move identically. Sales per unit is a descriptive ratio and does not establish that price changes caused sales changes.

These results describe the supplied 2021 data. The workbook does not include factors such as promotions, inventory availability, marketing spend, or competitor activity, so the analysis cannot establish causal drivers of sales.
