# Dummy Variable Approach & Regression Methodology

**Avoidance of Dummy Variable trap:**
Including all categories in a standard regression intercept creates a state of perfect multicollinearity, for an instance we put all 4 of the regions in the regression, excel would get stuck in a perfect mathematical loop, where it wont be able to decide what store belongs to whicvh region, when we remove one category type from the region and use it as baseline, excel can make a stronger decision with solid evidence since if a store doe not belong to the three chosen category types, it MUST belong to the baseline and so forth. 

**Explanation Selected Reference Categories:**
These are the baselines decided for this model:
**Variable A:** region
**Total Categories:** 4
**Reference Category:**East, West, North, South
**Reference Category Omitted:** East

Excel Dummy Column Formulas (Row 2):
1. reg_West: =IF('Cleaned Data'!C2="West", 1, 0)
2. reg_North: =IF('Cleaned Data'!C2="North", 1, 0)
3. reg_South: =IF('Cleaned Data'!C2="South", 1, 0)

Interpretation: The baseline model intercept will reflect the native performance metrics of a store located in the East region.

**Variable B:** store_type
**Total Categories:** 4
**Reference Category:**Mall, High Street, Residential, Airport
**Reference Category Omitted:** Mall

**Excel Dummy Column Formulas (Row 2):**

1. type_HighStreet: =IF('Cleaned Data'!D2="HighStreet", 1, 0)
2. type_Residential: =IF('Cleaned Data'!D2="Residential", 1, 0)
3. type_Airport: =IF('Cleaned Data'!D2="Airport", 1, 0)

## Regression Models Summary
**Regression Equations:**
* MODEL 1(Monthly_sales vs Marketing Spend): **monthly_sales = 560777.35 + 2.1296 * marketing_spend**

* MODEL 2(Monthly_sales vs Footfall):  **monthly_sales = 446410.58 + 35.6780 * footfall**

* MODEL 3(Multiple Regression Model): **monthly_sales = 79,339.71 + 1.2002(marketing_spend) + 34.0035(footfall) − 457.3614(avg_discount_pct) + 300,179.63(inventory_availability_pct) + 13,548.49(customer_rating) + 6,184.86(region_North) + 18,676.80(region_South) + 18,109.76(region_West) + 12,784.08(type_Airport) − 11,004.46(type_HighStreet) − 29,093.02(type_Residential)** 

4. R-Squared 
- Monthly_sales vs Marketing Spend: **0.1672**

- Monthly_sales vs Footfall: **0.7362**

- Multiple Regression Model: **0.8320**

5. Coefficients
- Monthly_sales vs Marketing Spend: **2.1296**

- Monthly_sales vs Footfall: **35.6780**

- Multiple Regression Model:

    marketing_spend: **1.2002**

    footfall: **34.0035**

    avg_discount_pct: **-457.3614**

    inventory_availability_pct: **300,179.63**

    customer_rating: **13,548.49**

    region_North: **6,184.86**

    region_South: **18,676.80**

    region_West: **18,109.76**

    type_Airport: **12,784.08**

    type_HighStreet: **-11,004.46**

    type_Residential: **-29,093.02**

6. P-Value 
- Monthly_sales vs Marketing Spend:**2.48E-14**

- Monthly_sales vs Footfall:**4.75E-94**

- Multiple Regression Model:

    marketing_spend: **< 0.001**

    footfall: **< 0.001**

    avg_discount_pct: **0.211**

    inventory_availability_pct: **<0.001**

    customer_rating: **0.005**

    region_North: **0.380**

    region_South: **0.009**

    region_West: **0.004**

    type_Airport: **0.187**

    type_HighStreet: **0.091**

    type_Residential: **<0.001**

7. Direction of Relationship

| Variable | Direction | Significant? | Meaning |
| :--- | :--- | :--- | :--- |
| marketing_spend | Positive ↑ | Yes (p < 0.001) | More spend → higher sales |
| footfall | Positive ↑ | Yes (p < 0.001) | More visitors → higher sales |
| avg_discount_pct | Negative ↓ | No (p = 0.211) | Higher discounts → lower sales (not significant) |
| inventory_availability_pct| Positive ↑ | Yes (p < 0.001) | Better stock availability → higher sales |
| customer_rating | Positive ↑ | Yes (p = 0.005) | Higher ratings → higher sales |
| region_North | Positive ↑ | No (p = 0.380) | North stores outsell East baseline (not significant) |
| region_South | Positive ↑ | Yes (p = 0.009) | South stores outsell East baseline |
| region_West | Positive ↑ | Yes (p = 0.004) | West stores outsell East baseline |
| type_Airport | Positive ↑ | No (p = 0.187) | Airport stores outsell Mall baseline (not significant) |
| type_HighStreet | Negative ↓ | No (p = 0.091) | High Street stores underperform Mall baseline (not significant) |
| type_Residential | Negative ↓ | Yes (p < 0.001) | Residential stores significantly underperform Mall baseline |

8. Is this variable useful?
- *Monthly_sales vs Marketing Spend: Moderately useful:* The variable is statistically significant and the direction is logical, but its low explanatory power means it cannot serve as a standalone predictor. It is better used as one of several variables in a multiple regression model, which is confirmed by the MR results where its coefficient remains significant at p < 0.001. 

- *Monthly_sales vs Footfall: Highly useful:* Footfall is statistically significant, has the largest R² of any single predictor tested, and carries a clear and actionable business meaning. It remains the dominant predictor even in the full multiple regression model (coefficient 34.00, p < 0.001), confirming its robustness. This should be treated as the primary performance lever in any sales improvement strategy.

- Multiple Regression Model:
    **Intercept:** The model's base intercept is ₹79,339.71. Because its p-value is 0.097, this baseline value isn't statistically significant on its own, but it serves a very specific structural purpose.n practical business terms, this number represents the theoretical baseline monthly sales for our standard reference store, which is a Mall location in the East Region, under the assumption that its marketing spend, footfall, discounts, customer ratings, and inventory availability are all sitting at absolute zero.
    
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

    *avg_discount_pct — Not useful*
    Not statistically significant (p = 0.211). The negative coefficient of ₹457.36 per percentage point of discount is directionally puzzling and likely reflects reverse causality, where stores that are already underperforming may be discounting more heavily to drive sales rather than discounting itself causing lower sales. This variable cannot be reliably interpreted and should be excluded from any refined model or investigated further with additional data.

    *region_North — Not useful* 
    Not statistically significant (p = 0.380). The positive coefficient of ₹6,185 versus the East baseline cannot be distinguished from random variation. There is no reliable evidence that North stores perform differently from East stores once other factors are controlled, and this variable should be dropped from any refined model.

    *type_Airport — Not useful*
    Not statistically significant (p = 0.187). The positive coefficient of ₹12,784 versus Mall stores is directionally plausible given the captive and typically high-spending nature of airport retail customers, but the result is too unreliable to act on. High variability across individual airport locations likely explains the wide standard error, and more data or a location-specific analysis would be needed before drawing any conclusions.

    *type_HighStreet — Not useful*
    P = 0.091, which is close but does not meet the 0.05 significance threshold. The negative coefficient of ₹11,004 versus Mall stores aligns with well-documented trends in declining High Street retail performance, and this variable might reach significance with a larger sample size. For now it must be treated as inconclusive and excluded from a refined model, though the directional finding is worth noting as contextual evidence.

### Conclusion
*Model Selected:* Multiple Regression Model

*Reasoning:*

The Multiple Regression model was selected as the final model as it achieves an R-squared of 0.8320, explaining 83.2% of the variation in monthly sales across all 320 observations. This represents a meaningful improvement over SR1 (R² = 0.1672) and SR2 (R² = 0.7363). The model also carries the lowest SSE at 5.77 × 10¹¹ and the lowest standard error at ₹43,285, confirming it produces the most accurate predictions of the three models tested.

Seven of eleven predictors are statistically significant at p < 0.05 and the overall model Significance F of 3.12E-112 confirms the model is not a result of chance. The four non-significant variables were retained to document their lack of significance as required. The MR model satisfies all assignment requirements including more than three numerical predictors, at least one dummy variable, and monthly_sales as the dependent variable.


