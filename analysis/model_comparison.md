# Regression Model Comparison
## Overview 
Three regression models were built to predict monthly_sales across 320 retail store observations. This document compares their performance, significant variables, business usefulness, and limitations.

| Metric | SR1 (marketing_spend) | SR2 (footfall) | MR (all variables) |
|---|:---:|:---:|:---:|
| Dependent Variable | monthly_sales | monthly_sales | monthly_sales |
| Independent Variables | marketing_spend | footfall | marketing_spend, footfall, avg_discount_pct, inventory_availability_decimal, customer_rating, region_North, region_South, region_West, type_Airport, type_HighStreet, type_Residential |
| Number of Predictors | 1 | 1 | 11 |
| R-squared | 0.1672 | 0.7363 | 0.8320 |
| Adjusted R-squared | 0.1645 | 0.7350 | 0.8260 |
| F-statistic p-value | 2.48E-14 | 4.75E-94 | 3.15E-112 |
| SSE | 2.86 × 10¹² | 9.06 × 10¹¹ | 5.77 × 10¹¹ |
| SD Residual | ₹94,697 | ₹53,290 | ₹42,532 |
| Mean Residual | ≈ 0 | ≈ 0 | ≈ 0 |
| Significant Variables | marketing_spend | footfall | marketing_spend, footfall, inventory_availability_decimal, customer_rating, region_South, region_West, type_Residential |
| Non-significant Variables | — | — | avg_discount_pct, region_North, type_Airport, type_HighStreet |
| Overall Model Significant? | Yes | Yes | Yes |
| Preferred Model | No | No | Yes |

* SSE decreases across all three models confirming each successive model reduces unexplained error. The MR model has the lowest average prediction error at ₹42,532 per store per month.

## Business Usefulness

**SR1 (marketing_spend):**
Statistically significant but weak in explanatory power at R² = 0.1672. 
Useful as a starting point to confirm marketing spend is not wasted, but insufficient for sales forecasting or strategic decision-making on its own.The ₹1.20 return per ₹1 of marketing spend is a useful ROI benchmark for marketing budget discussions.

**SR2 (footfall):**
The strongest single-variable model with R² = 0.7363. Highly useful for 
operational decisions as footfall is a directly observable and manageable KPI. A coefficient of ₹34.00 per visitor gives management a concrete target to work toward through traffic-driving initiatives such as promotional events, loyalty programmes, and location visibility improvements.

**MR (all variables):**
The most complete and business-relevant model at R² = 0.8320. Useful for multi-factor decision-making across marketing, operations, inventory, and customer experience. The model confirms that inventory availability and customer rating carry independent financial weight beyond footfall, and that store type and region create structural differences that should be reflected in differentiated targets and resource allocation.

## Limitations

**SR1:**
Explains only 16.7% of sales variance, meaning 83.3% of what drives sales is not captured. Cannot account for footfall, store characteristics, or operational factors. Not suitable as a standalone forecasting tool.

**SR2:**
Strong but incomplete. The remaining 26.4% of unexplained variance means footfall alone cannot fully predict sales outcomes. Does not account for regional differences, store type effects, or operational variables like inventory availability and customer satisfaction.

**MR:**
Despite explaining 83.2% of variance, the model carries the following 
limitations. Four variables were not statistically significant, suggesting the model could be refined. The model assumes a linear relationship between all predictors and sales, which may not hold across all store types or regions. It does not account for seasonality, competitor activity, or macroeconomic factors that could affect retail performance. Causality cannot be established from regression alone, only association.

