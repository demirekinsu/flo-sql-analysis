
# flo-sql-analysis

Customer and sales analysis on the FLO dataset using T-SQL (subqueries, window functions, CROSS APPLY).

## Dataset
FLO customer data (omnichannel: online + offline). Main table: `FLO`.

## Questions Covered
- Distinct customer count, total orders and revenue
- Average revenue per order, by last order channel
- Revenue by store type and by first order year
- Most popular categories (including parsed multi-value categories)
- Top customers by revenue, shopping frequency
- Most recent shoppers

## Techniques
Aggregations, subqueries, `ROW_NUMBER()`, `CROSS APPLY`, `STRING_SPLIT`

## How to Run
1. Create the `CUSTOMERSS` database
2. Load the dataset into the `FLO` table
3. Run queries in `flo-sql-analizi.sql` one by one
