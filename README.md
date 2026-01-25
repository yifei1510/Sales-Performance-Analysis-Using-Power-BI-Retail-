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

## Key Insights

### Quarterly Performance Overview

	Qtr1: Strong and consistent profitability driven by Electronics and high-performing sub-categories

<img width="940" height="524" alt="image" src="https://github.com/user-attachments/assets/862d5348-6114-419c-b1a4-4be9df8ba8ff" />


	Qtr2: Profit volatility emerges, with a sharp loss in May offsetting gains in other months

  <img width="940" height="526" alt="image" src="https://github.com/user-attachments/assets/d4de9b96-5a80-4fae-9ee7-b1189998a78a" />


	Qtr3: ⚠️ Net negative profit despite stable sales volume

  <img width="940" height="522" alt="image" src="https://github.com/user-attachments/assets/c1b9ba18-376e-4302-bc05-9a143973d7e0" />


	Qtr4: Profitability rebounds sharply, led by Clothing and Electronics

<img width="940" height="520" alt="image" src="https://github.com/user-attachments/assets/4746c5e9-2fb8-4cf3-8920-a8ac884ecc92" />

### Qtr3 Deep Dive: Negative Profit Analysis

	Q3 stands out as the most critical period:
	
		Total profit for the quarter is negative
		
		Two out of three months (July and September) generated losses
		<img width="694" height="357" alt="image" src="https://github.com/user-attachments/assets/1d151cb0-e2d9-450e-bacf-b387cabb5de4" />

		Sales volume remained comparable to other quarters

		<img width="693" height="354" alt="image" src="https://github.com/user-attachments/assets/9a7d64f0-3723-4e70-888d-8bdf512027cc" />


	This indicates that the issue is not demand-related, but instead driven by:
	
		Unfavorable product mix
		
		Reduced margins
		
		Possible discounting or cost increases
		
		Ineffective seasonal strategy
		
	This quarter highlights a classic business risk: revenue stability masking profitability problems.

### Product & Category Insights

	•	Electronics dominates profitability in Q1 but underperforms in Q3
	
	•	Furniture becomes the primary profit driver during weaker periods
	
	•	Sub-category performance varies significantly by quarter, indicating strong seasonality

### Customer & Payment Method Insights

	•	Revenue is spread across multiple customers, but profit quality varies by quarter
	
	•	Payment method distribution shifts slightly across periods but does not offset margin loss in Q3

## Business Recommendations
	Based on this analysis, I recommend:
		•	Quarterly profit reviews, not just annual or revenue-based reporting
		
		•	Early monthly monitoring to detect loss trends before they impact the full quarter
	
		•	Seasonal product strategy adjustments, particularly ahead of Q3
		
		•	Margin-focused decision-making, ensuring high sales volume aligns with profitability

## Business Impact

	This dashboard enables stakeholders to:
	
		•	Detect loss-making periods earlier
		
	    •	Understand the difference between revenue performance and profit health
		
	    •	Reduce financial risk through better seasonal planning
		
	    •	Make data-driven adjustments to product and pricing strategies

	
	The project demonstrates how interactive BI reporting can uncover hidden business risks that static summaries often miss.

## Next Steps

	Potential future enhancements include:
	
		•	Profit margin and cost analysis
		
		•	Quarter-over-quarter (QoQ) trend tracking
		
		•	Product-level discount impact analysis
		
		•	Sales and profit forecasting
