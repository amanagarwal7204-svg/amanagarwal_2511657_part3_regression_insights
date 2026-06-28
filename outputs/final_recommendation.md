# FINAL RECOMMENDATION 
## Business Interpretation of each Regression Model:
### Monthly_sales vs Marketing Spend: 
There is a positive and statistically significant relationship between marketing spend and monthly sales. Every ₹1 invested in marketing returns approximately ₹2.13 in sales on average, suggesting a positive ROI signal. However, R² = 0.1672 means marketing spend alone leaves 83.3% of sales variation unexplained — many other factors are clearly at play. This model is too limited to be used for sales forecasting on its own, but it does confirm that marketing investment is not wasted.
### Monthly_sales vs Footfall: 
Footfall is by far the strongest single predictor of monthly sales in this dataset. A ₹35.68 sales increase per additional visitor means that strategies driving store traffic — such as loyalty programmes, promotional events, improved signage, or favourable store locations — are likely to have a direct and substantial impact on revenue. The high R² of 0.7363 means this single variable alone captures nearly three quarters of what drives sales differences across stores and months, making it an operationally meaningful KPI that management should monitor and prioritise.
### Multiple Regression Model:
*marketing_spend (1.2002)*: Each additional ₹1 of marketing spend is associated with ₹1.20 in monthly sales, holding all other variables constant. This is notably lower than the ₹2.13 observed in the simple regression — the difference is because footfall and other variables are now absorbing variance that marketing spend was previously capturing alone. 
*footfall (34.0035):* Each additional store visitor adds ₹34.00 to monthly sales, all else equal. This is the single most impactful numerical predictor in the model and is consistent with SR Model 2. Even in the presence of 10 other variables, footfall dominates.
*inventory_availability_pct (300,179.63):* A one-unit increase in this variable represents moving from 0% to 100% inventory availability — an extreme scenario. More practically, a 10 percentage point improvement in availability. For e.g. from 80% to 90%, represented as 0.80 to 0.90 is associated with approximately ₹30,018 more in monthly sales. 
*customer_rating (13,548.49):* Each one-point improvement in customer rating is associated with ₹13,548 more in monthly sales. This suggests that service quality and customer experience have a tangible financial return, not just a reputational one.
*region_South (18,676.80) and region_West (18,109.76):* South and West region stores outperform East region stores (the baseline) by approximately ₹18,677 and ₹18,110 per month respectively, after controlling for all other variables. 
*type_Residential (−29,093.02):* Residential stores underperform Mall stores (the baseline) by ₹29,093 per month on average — the largest store type effect in the model and statistically significant at p < 0.001. This likely reflects lower footfall, reduced impulse purchasing behaviour, and a narrower catchment area compared to Mall locations.

### Variables That Are Statistically Weak or Difficult to Interpret
**avg_discount_pct:Not statistically significant:**
The negative direction likely reflects reverse causality, where underperforming stores discount more heavily to drive sales rather than discounting itself causing lower sales. This variable cannot be reliably interpreted and should be excluded from any refined model or investigated further with additional data. This variable cannot be reliably interpreted and should be excluded from any refined model.

**region_North:Not statistically significant.**
The positive coefficient versus the East baseline cannot be distinguished from random variation. There is no reliable evidence 
that North stores perform differently from East stores once other factors are controlled.

*type_Airport — Not useful*
Not statistically significant (p = 0.187). The positive coefficient of ₹12,784 versus Mall stores is directionally plausible given the captive and typically high-spending nature of airport retail customers, but the result is too unreliable to act on. High variability across individual airport locations likely explains the wide standard error, and more data or a location-specific analysis would be needed before drawing any conclusions.

*type_HighStreet — Not useful*
P = 0.091, which is close but does not meet the 0.05 significance threshold. The negative coefficient of ₹11,004 versus Mall stores aligns with well-documented trends in declining High Street retail performance, and this variable might reach significance with a larger sample size. For now it must be treated as inconclusive and excluded from a refined model, though the directional finding is worth noting as contextual evidence.

### Is this variable useful?
**Simple Regression Models:**

- Monthly_sales vs Marketing Spend: Moderately useful:
The variable is statistically significant and the direction is logical, but its low explanatory power means it cannot serve as a standalone predictor. It is better used as one of several variables in a multiple regression model, which is confirmed by the MR results where its coefficient remains significant at p < 0.001. 

- Monthly_sales vs Footfall: Highly useful:
Footfall is statistically significant, has the largest R² of any single predictor tested, and carries a clear and actionable business meaning. It remains the dominant predictor even in the full multiple regression model (coefficient 34.00, p < 0.001), confirming its robustness. This should be treated as the primary performance lever in any sales improvement strategy.

**Multiple Regression Model:**

 *marketing_spend — Useful*  
Statistically significant (p < 0.001) and positively directed. While its coefficient drops from ₹2.13 in the simple regression to ₹1.20 in the full model, it remains a reliable predictor. The reduced coefficient simply reflects that footfall was previously absorbing some of marketing's credit. Every ₹1 of marketing spend still returns ₹1.20 in sales after controlling for everything else, a positive and actionable finding.

*footfall — Highly useful*
The strongest predictor in the entire model. Significant at p < 0.001 with a coefficient of ₹34.00 per additional visitor. It was the dominant variable in SR Model 2 and retains that dominance here. No other variable comes close to its individual contribution. Any store performance strategy should treat footfall as the primary lever.

*inventory_availability_pct — Highly useful*
Significant at p < 0.001. Every 10 percentage point improvement in stock availability adds approximately ₹30,018 in monthly sales. This is operationally significant as it quantifies the direct revenue cost of stockouts and makes a strong case for investment in inventory management and supply chain reliability.

*customer_rating — Useful*
Significant at p = 0.005. Each one-point improvement in customer rating adds ₹13,548 to monthly sales. This confirms that customer experience is not just a soft metric but carries a measurable and statistically reliable financial impact. Worth including in any operational improvement plan.

*region_South — Useful*
Significant at p = 0.009. South stores outperform the East baseline by ₹18,677 per month after controlling for all other factors. This regional effect is genuine and should inform decisions around store investment, staffing, and target setting across regions.

*region_West — Useful*
Significant at p = 0.004. West stores outperform East by ₹18,110 per month. Similar to region_South, this is a genuine regional difference that survives controls for store type, footfall, and all other variables in the model.

*type_Residential — Useful* 
Significant at p < 0.001 with a coefficient of ₹29,093 below the Mall baseline. It is useful precisely because it flags a structural underperformance. Residential stores consistently lag Mall stores by nearly ₹30,000 per month, and this finding is actionable. Management should set differentiated targets for residential locations and investigate whether operational adjustments can close this gap.

## Final Business Recommendations
### 1. Factors Most Strongly Associated with Monthly Sales

The analysis identifies footfall as the dominant driver of monthly sales,with a coefficient of ₹34.00 per visitor and an R² of 0.7363 in isolation.In the full model, inventory availability, customer rating, marketing spend, and regional location also show statistically significant associations.Together these five factors account for the majority of the 83.2% of sales variance explained by the multiple regression model. Residential store type is also strongly associated, though negatively, representing a structural performance gap of ₹29,092 per month relative to Mall stores.

### 2. Variables Leadership Should Focus On
Footfall is the highest priority, at ₹34.00 per additional visitor it offers the largest return of any single variable and should be tracked as the primary store performance KPI. Inventory availability at ₹30,018 per 10 percentage point improvement represents a highly measurable operational lever that directly translates supply chain performance into revenue. Customer rating at ₹13,548 per point demonstrates that service quality has a quantifiable financial return and should be treated as a revenue metric rather than a soft indicator. Marketing 
spend at ₹1.20 per ₹1 invested confirms a positive return and should be maintained, though it should not be treated as a substitute for footfall-driving strategies.

### 3. Variables That Should Not Be Over-interpreted

Four variables returned statistically insignificant results and should not be used to drive business decisions in their current form. avg_discount_pct(p = 0.211) carries a counterintuitive negative coefficient that likely reflects reverse causality rather than a true relationship. region_North (p = 0.380) shows no reliable difference from the East baseline. type_Airport (p = 0.187) and type_HighStreet (p = 0.091) both fall outside the significance threshold and their coefficients should not be acted upon without further data. Leadership should resist drawing operational conclusions from these variables until a larger dataset or additional controls can confirm or deny the relationships.

### 4. Recommended Business Actions

Based on the statistically significant findings of the final model, the following actions are recommended in order of expected financial impact:

Invest in footfall growth through promotional events, loyalty schemes, store location reviews, and visibility improvements. Apply differentiated sales targets by store type, as Residential stores face a structural disadvantage of ₹29,092 per month versus Mall stores and should not be benchmarked on the same scale. Prioritise inventory management to reduce stockout frequency, as each 10 percentage point improvement in availability adds approximately ₹30,018 in monthly sales. Formalise customer experience investment by treating customer rating as a tracked revenue KPI rather than an operational afterthought. Study South and West regional operations to identify best practices that could be replicated in East and North stores, where performance lags by approximately ₹18,000 per month.

### 5. Risks and Limitations Leadership Should Keep in Mind

The dataset covers only four months from January to April 2025, which is insufficient to capture seasonal variation, annual trading cycles, or long-term trends. Any decisions made on the basis of this model should be revisited once a full year of data is available. The model explains 83.2% of sales variance, meaning 16.8% remains unexplained by the current variables. Factors such as competitor activity, local economic conditions, store management quality, and demographic shifts are not captured and could be influencing results in ways the model cannot detect. Residual analysis also shows that High Street and West region stores carry the largest prediction errors, indicating the model is less reliable for these segments and findings for those groups should be interpreted with additional caution.
### 6. Why Regression Shows Association and Not Causation

A statistically significant coefficient confirms that two variables move together consistently across the dataset. It does not confirm that changing one variable will directly cause a change in sales. Confounding variables, reverse causality, and omitted factors can all influence coefficients in ways the model cannot separate. For example, the negative coefficient on avg_discount_pct likely reflects struggling stores discounting reactively rather than discounting suppressing sales. Similarly, footfall and sales may both be driven by an unmeasured factor such as store location quality rather than footfall alone driving revenue. The findings of this analysis should therefore be used to prioritise areas for further investigation and controlled testing rather than as direct proof that any single intervention will produce a guaranteed sales uplift.