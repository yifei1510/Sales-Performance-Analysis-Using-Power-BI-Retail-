# Sales Performance & Quarterly Profit Analysis (Power BI)
## Executive Summary
This project analyses retail sales performance using Power BI, with a strong focus on quarterly profitability and structural business risk.

While overall sales volume remains relatively stable throughout the year, this analysis reveals significant profit volatility across quarters, including a net loss in Quarter 3. By breaking performance down by month, category, sub-category, customer, and payment method, the dashboard highlights how revenue alone can be misleading without understanding profit drivers.

The key outcome of this project is identifying why Quarter 3 generated negative profit despite consistent sales volume, and how profitability recovered in Quarter 4.

## Business Problem

Stakeholders initially relied on high-level sales totals to evaluate performance. However, this approach failed to answer critical business questions:

  •	Are stable sales volumes translating into healthy profit?
  
  •	Which quarters pose the highest financial risk?
  
  •	Are losses driven by seasonality, product mix, or customer behaviour?
  
  •	How early can profit issues be detected?

Without quarterly and monthly breakdowns, periods of financial underperformance—such as Quarter 3—could go unnoticed until year-end.

## Data Overview

The analysis used two raw Excel datasets:

Orders Dataset

| Column Name   | Data Type | Description                                                                            |
| ------------- | --------- | -------------------------------------------------------------------------------------- |
| Order ID      | Text      | Unique identifier for each customer order; primary key used to link with Order Details |
| Order Date    | Date      | Date when the order was placed                                                         |
| Customer Name | Text      | Name of the customer who placed the order                                              |
| State         | Text      | State where the order was placed                                                       |
| City          | Text      | City where the order was placed                                                        |



Orders Dataset

| Column Name  | Data Type    | Description                                                           |
| ------------ | ------------ | --------------------------------------------------------------------- |
| Order ID     | Text         | Foreign key linking each line item to the Orders dataset              |
| Sales Amount | Decimal      | Total revenue generated from the line item                            |
| Profit       | Decimal      | Net profit for the line item after costs                              |
| Quantity     | Whole Number | Number of units sold for the line item                                |
| Category     | Text         | High-level product category                                           |
| Sub-Category | Text         | Detailed product classification within each category                  |
| Payment Mode | Text         | Payment method used for the transaction (e.g., Credit Card, COD, UPI) |

## Methodology

### Data Preparation

  •	Cleaned and validated sales data using Power BI (Power Query)
  
  •	Ensured consistent logic across Quantity, Amount, and Profit fields
  
  •	Created reusable DAX measures for core KPIs

### Data Model

  Built a structured data model to support slicing by:
      Quarter
      Month
      Category & Sub-Category
      Customer
      Payment Mode
<img width="940" height="534" alt="image" src="https://github.com/user-attachments/assets/caaa0f45-1606-4a10-b725-a89b9a06957f" />

 ###    Dashboard Development

   Designed an interactive Power BI dashboard featuring:
   
          KPI cards (Quantity, Profit, Amount)
          Quarterly slicers (Qtr1 – Qtr4)
          Monthly profit trend analysis
          Category & sub-category profitability
          Customer revenue distribution
          Payment method contribution

  <img width="940" height="529" alt="image" src="https://github.com/user-attachments/assets/0275dd6a-1a32-4288-a4a5-fd6610576f31" />


