---
layout: default
title: Safety Stock for Make-to-Stock Finished Goods
permalink: /projects/om-620-safety-stock/
---

# OM 620 | Safety Stock for Make-to-Stock Finished Goods

## Project Overview
This project estimates how much safety stock each to make-to-stock finished good would carry at 75%, 90%, and 95% service levels. [One Jupyter notebook](https://github.com/dannyr742/OM620_Ramirez/blob/main/notebooks/safety_stock.ipynb) connects Assignment 1's data preparation and transaction analysis to Assignment 2's SKU-level safety stock estimates.
- **Prepare and audit the data.** Standardize column names, correct lead times and sign errors, handle missing fields, and derive country from manufacturing site. Filter to finished goods produced for stock, then rank transactions by quantity and sales value.
- **Estimate and compare inventory buffers.** Summarize demand variability and average lead time by SKU. Calculate safety stock at three service levels using the assignment's normal formula and an empirical quantile comparison. Recalculate the 95% estimate after excluding zero-quantity rows.

## Safety Stock Calculation Workflow

### Step 1. Prepare and audit the transaction data

Assignment 1 established which records could support a safety stock calculation. We used the data dictionary to standardize field names, corrected lead-time entries to 14, 21, and 28 days, and handled missing SKU identifiers and reporting categories. We then filtered for finished goods made to stock and ranked transactions by order quantity and sales value to review the largest and smallest records. The resulting dataset contained 267,212 transactions for 375 SKUs.

### Step 2. Turn transactions into one row per SKU

For Assignment 2, Question 1, we grouped transactions by SKU and summarized the minimum, maximum, mean, median, variance, and standard deviation of order quantities, along with average lead time. This produced one row per SKU and supplied the two inputs used by the normal model: order-quantity standard deviation and average lead time.

### Step 3. Calculate safety stock at three service levels

For Question 2, we used the SKU-level table to estimate safety stock at 75%, 90%, and 95% service. For each SKU, we multiplied the service-level z-score by the standard deviation of order quantities and the square root of average lead time. This gave us three buffers per SKU and showed how much additional inventory a higher service target would require under the model.

### Step 4. Interpret the 95% results and check zero quantities

For Question 3, we identified the SKUs with the highest and lowest estimates and calculated the average across all 375 SKUs. We then repeated the 95% calculation after removing zero-quantity transactions. This checked whether those records materially changed the average buffer or which SKUs had the highest and lowest estimates.

### Step 5. Compare the normal model with observed order quantities

For the empirical comparison, we calculated the 75th, 90th, and 95th percentiles of each SKU’s observed order quantities, subtracted its mean order quantity, and applied the same lead-time scaling. Comparing the two sets of results SKU by SKU showed where similar overall averages could hide meaningful differences in individual inventory buffers.

## Findings
- The source contains 728,463 transactions from January 2023 through December 2025. After removing 4,109 records without a SKU, the finished goods make-to-stock subset includes 267,212 transactions, 375 SKUs, 18 known manufacturing sites, and 54 known divisions.
- At 95% service, the normal-model estimates range from 32.94 for SKU FE8A9BBE to 353.14 units for 084B19C4. The difference shows how much the model's inventory buffers vary across SKUs.
- Excluding zero-quantity records lowers the normal-model average at 95% from 106.42 to 105.58 units per SKU. The same SKUs retain the highest and lowest estimates.
- At 95%, the empirical estimate averages 103.06 units and is higher than the normal estimate for 276 of 375 SKUs. Among 71 higher variability SKUs with mixed lead times, the normal estimate is 41.79 units higher on average. The method comparison can therefore matter at the SKU level even when the overall averages are close.

| Service level | Normal model (avg. units per SKU) | Empirical quantiles (avg. units per SKU) |
| --- | ---: | ---: |
| 75% | 43.64 | 41.32 |
| 90% | 82.92 | 79.78 |
| 95% | 106.42 | 103.06 |

The baseline uses positive magnitudes for negative order quantities. The notebook retains the signed values for the Assignment 1 audit. The safety stock formulas use variation in quantity per order as a proxy for demand variability over time and scale by mean lead times in days. Treat the outputs as course estimates of safety stock.

## Selected code from the notebook
These excerpts follow the analysis in order. The [full notebook](https://github.com/dannyr742/OM620_Ramirez/blob/main/notebooks/safety_stock.ipynb) includes the imports, data loading, and audit checks.

## Correct lead times and quantities
After standardizing column names, correct the lead time entries, save original quantities, and keep only records with a SKU.

```python
transactions["lead_time"] = transactions["lead_time"].replace({1400: 14, 2100: 21, 2800: 28})
transactions["unit_price"] = transactions["unit_price"].abs()
transactions["order_quantity"] = transactions["order_quantity"].abs()
```

## Filter transactions and summarize each SKU
Select finished goods made to stock, calculate sales, and summarize order quantities and lead times by SKU.

```python
mts = transactions[(transactions["inventory_type"] == "FG") & (transactions["stocking_type"] == "MTS")]
mts.shape
```

```python
sku_stats = (
    mts
    .groupby("sku_number")
    .agg(
        min_quantity=("order_quantity", "min"),
        max_quantity=("order_quantity", "max"),
        mean_quantity=("order_quantity", "mean"),
        median_quantity=("order_quantity", "median"),
        var_quantity=("order_quantity", "var"),
        std_quantity=("order_quantity", "std"),
        mean_lead_time=("lead_time", "mean"),
    )
)
sku_stats.round(2)
```

## Calculate safety stock with the normal model
For each service level, multiply the normal z-score by the SKU's order quantity standard deviation and the square root of its mean lead time.

```python
z_75 = norm.ppf(0.75)
z_90 = norm.ppf(0.90)
z_95 = norm.ppf(0.95)
z_75, z_90, z_95
```

```python
safety_stock = sku_stats.assign(
    ss_75=z_75 * sku_stats["std_quantity"] * sku_stats["mean_lead_time"] ** 0.5,
    ss_90=z_90 * sku_stats["std_quantity"] * sku_stats["mean_lead_time"] ** 0.5,
    ss_95=z_95 * sku_stats["std_quantity"] * sku_stats["mean_lead_time"] ** 0.5,
)
safety_stock[["std_quantity", "mean_lead_time", "ss_75", "ss_90", "ss_95"]].round(2)
```

## Compare with empirical quantiles
Estimate the same three percentiles from each SKU's observed quantities. Subtract the SKU's mean order quantity and apply the same lead time scaling.

```python
quantiles = mts.groupby("sku_number").agg(
    q_75=("order_quantity", lambda x: mquantiles(x, prob=[0.75])[0]),
    q_90=("order_quantity", lambda x: mquantiles(x, prob=[0.90])[0]),
    q_95=("order_quantity", lambda x: mquantiles(x, prob=[0.95])[0]),
)
empirical = sku_stats.assign(q_75=quantiles["q_75"], q_90=quantiles["q_90"], q_95=quantiles["q_95"])
empirical = empirical.assign(
    ss_emp_75=(empirical["q_75"] - empirical["mean_quantity"]) * empirical["mean_lead_time"] ** 0.5,
    ss_emp_90=(empirical["q_90"] - empirical["mean_quantity"]) * empirical["mean_lead_time"] ** 0.5,
    ss_emp_95=(empirical["q_95"] - empirical["mean_quantity"]) * empirical["mean_lead_time"] ** 0.5,
)
empirical[["mean_quantity", "q_75", "q_90", "q_95", "ss_emp_75", "ss_emp_90", "ss_emp_95"]].round(2)
```

[View the OM 620 project on Github](https://github.com/dannyr742/OM620_Ramirez.git)

[Back to portfolio]({{'/' | relative_url }})