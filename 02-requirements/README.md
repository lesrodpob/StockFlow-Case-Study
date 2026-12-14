# Functional design | Version 1

StockFlow organizes retail information around business workflows rather than isolated database records.

## Inventory reconciliation

Physical quantities are compared with system stock. Custom counting lists and historical records support recurring verification. Discrepancies can be reviewed through loss management and inventory adjustment tracking. The adjustment workflow records corrections performed in the external retail system; it does not directly overwrite ERP stock.

## Financial control

Daily cash reconciliation brings together sales, expenses, credits and other payment activity. Monthly closing consolidates commercial and financial information for management review.

## Commercial analysis

Product, sales and purchasing information supports investigation of inventory movements, commercial performance and replenishment needs.

## Data continuity

Synchronization publishes retail data for consumption by the application modules. The integration separates operational reporting from the external transaction system.
