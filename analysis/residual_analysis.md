# Residual Analysis — Multiple Regression Model

## 1. Predicted Sales Calculation

The final model selected for residual analysis is the Multiple Regression model 
with 11 predictors. Predicted sales for each record were calculated using the 
following equation:

*monthly_sales = 79,274.52 + 1.2003(marketing_spend) + 34.0034(footfall) − 45,730.96(avg_discount_pct) + 300,183.43(inventory_availability_pct) + 13,563.58(customer_rating) + 6,184.76(reg_North) + 18,678.42(reg_South) + 18,109.96(reg_West) + 12,786.00(type_Airport) − 11,002.40(type_HighStreet) − 29,091.73(type_Residential)*

**Predicted values are stored in the MR_fitted column of the Predictions Residuals sheet in the workbook.**

## 2. Residual Calculation

Residuals were calculated as:

Residual = Actual monthly_sales − Predicted monthly_sales

1. A positive residual means the model under-predicted sales for that record.
2. A negative residual means the model over-predicted sales for that record.

## 3. Residual 
- 5 records with the largest positive residuals:

* STR-1028: 1127223
* STR-1073: 106193
* STR-1019: 92631
* STR-1069: 91669
* STR-1050: 89536

- 5 records with the largest negative residuals:

* STR-1007: -112680
* STR-1012: -119858
* STR-1014: -99952
* STR-1017: -159545
* STR-1023: -145888

**Large positive residuals (model under-predicting):**
These records represent stores that outperformed what their observable characteristics would suggest. STR-1028, an East region Mall store, generated ₹112,716 more than predicted in April 2025. STR-1073 and STR-1019 are both Residential stores in the East that significantly exceeded predictions in March 2025. This pattern suggests that certain stores benefit from unmeasured advantages such as a particularly effective store manager, a local event driving unusual traffic, or a competitor closing nearby. These are factors the model cannot capture from the available variables alone.

**Large negative residuals (model over-predicting):**
These records represent stores that underperformed relative to their characteristics. STR-1017, a West region High Street store, fell ₹159,553 short of its predicted sales in March 2025, the largest single negative residual in the dataset. STR-1023, a South Mall store, underperformed by ₹145,874 in February 2025. These gaps could reflect localised disruptions such as temporary store closures, supply chain failures, local economic downturns, or unusually strong competitor activity during those months, none of which are captured in the current dataset.

## 4. Under-prediction and Over-prediction by Store Type and Region

**Residual standard deviation by store type:**

| Store Type  | Mean Residual | Std Dev    | Min Residual  | Max Residual |
|-------------|:---------------:|:------------:|:---------------:|:--------------:|
| Airport     | ≈ 0           | ₹39,928    | −₹70,603      | ₹74,568      |
| High Street | ≈ 0           | ₹40,318    | −₹159,553     | ₹91,656      |
| Mall        | ≈ 0           | ₹45,280    | −₹145,874     | ₹112,716     |
| Residential | ≈ 0           | ₹44,192    | −₹119,865     | ₹106,199     |

**Residual standard deviation by region:**

| Region | Mean Residual | Std Dev    | Min Residual  | Max Residual |
|--------|:---------------:|:------------:|:---------------:|:--------------:|
| East   | ≈ 0           | ₹43,090    | −₹80,681      | ₹112,716     |
| North  | ≈ 0           | ₹38,026    | −₹99,070      | ₹89,551      |
| South  | ≈ 0           | ₹43,683    | −₹145,874     | ₹76,303      |
| West   | ≈ 0           | ₹44,742    | −₹159,553     | ₹91,656      |

**Key observations:**

- High Street stores show the widest residual range of any store type, spanning 
    from −₹159,553 to +₹91,656. This suggests the model struggles most with High 
    Street locations, likely because High Street performance is heavily influenced 
    by hyperlocal factors such as pedestrian footfall patterns, nearby retail mix, 
    and road access, none of which are captured in the current variables. The 
    type_HighStreet dummy can only account for an average level effect and cannot 
    reflect this store-level variability.

- Mall stores have the highest residual standard deviation at ₹45,280, indicating 
    that even among stores of the same type, performance varies considerably beyond 
    what the model's variables can explain. Individual Mall characteristics such as 
    anchor tenant presence, car parking availability, and mall management quality 
    likely play a role.

- West region stores show the largest negative residuals overall, with a minimum 
    of −₹159,553. This suggests the model may be systematically over-predicting for 
    certain West region stores, possibly because the reg_West dummy captures an 
    average regional premium that does not apply uniformly to all stores in that 
    region.

- Airport stores show the tightest residual range at ±₹70,603 to ₹74,568, 
    suggesting the model predicts Airport store performance most consistently. This 
    is likely because airport retail environments are more standardised and less 
    subject to localised disruptions than High Street or Residential locations.

- Overall, the mean residual of approximately zero across all store types and 
    regions confirms the model is not systematically biased in any single direction. 
    However, the variability in residual spread across store types and regions 
    indicates that a more granular model incorporating store-level fixed effects or 
    additional location-specific variables could further improve predictive accuracy.









