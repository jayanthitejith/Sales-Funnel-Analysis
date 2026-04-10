# Sales Funnel Analysis — E-Commerce

**Tools:** SQL, Tableau  
**Data:** 9,887 row e-commerce event dataset

## Business Question
Where in the purchase funnel are customers dropping off, 
and what can be done to improve conversion?

## Methodology
- Analyzed 5 funnel stages: page_view → add_to_cart → 
  checkout → payment_info → purchase
- Calculated drop-off rates between each stage
- Calculated conversion rate by traffic source
- Identified highest and lowest performing channels

## Key Findings
- 69% of visitors never add to cart — the critical drop-off 
  is at product discovery, not payment
- Payment page has only 8% drop-off — UI/UX changes 
  there would have minimal impact
- Email traffic converts at 33.9% vs social at 6.9% — 
  nearly 5x difference
- Organic drives the most traffic (41%) but converts 
  at only 16.8%
- Overall conversion rate: 16.5%

## Recommendation
- Prioritize email capture campaigns — email visitors 
  are 5x more likely to purchase
- Improve product discovery and browse experience 
  to recover the 69% drop-off at add-to-cart stage
- Reduce investment in social traffic given its 
  poor conversion rate

## Project Structure
sales-funnel-analysis/
├── data/
│   └── sales_funnel.csv
├── analysis.sql
└── README.md

## Dashboard
[SalesFunnelAnalysis](https://public.tableau.com/app/profile/j.tejith/viz/SalesFunnelAnalysis-ECommerce/FunnelAnalysis)