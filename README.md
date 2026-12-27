# Battery SOH Prediction (NASA B0005)

Predicting the State of Health (SOH) of a lithium-ion cell from NASA's battery aging data, with the results shown in an interactive Power BI dashboard.

![Dashboard](dashboard.png)

## Data
NASA battery aging dataset, cell B0005, 168 discharge cycles. SOH dropped to 66.25% by the last cycle.

## Models
Linear, Ridge and Lasso regression, each tested with and without the time feature.

| Features | Model | MAE (SOH points) | R² |
|---|---|---|---|
| With time | Linear Regression | 0.37 | 1.00 |
| With time | Ridge | 0.84 | 0.99 |
| With time | Lasso | 0.92 | 0.99 |
| Without time | Linear Regression | 0.76 | 0.99 |
| Without time | Ridge | 0.95 | 0.98 |
| Without time | Lasso | 1.03 | 0.98 |

## Key findings
- Linear Regression had the lowest error in both feature sets.
- Removing the time feature raised its MAE from 0.37 to 0.76.

## Limitations
- The results come from a single cell, so they may not carry over to other batteries.
- If the time feature is the discharge duration, it is closely tied to capacity, so the "without time" results are the more meaningful ones.

## Dashboard
SOH degradation curve, actual vs predicted SOH, MAE comparison, a model results table, and selectors for the model and feature set.

## Tools
Power BI, DAX
