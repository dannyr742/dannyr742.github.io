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

## Findings so far
- The source contains 728,463 transactions from January 2023 through December 2025. After removing 4,109 records without a SKU, the finished goods make-to-stock subset includes 267,212 transactions, 375 SKUs, 18 known manufacturing sites, and 54 known divisions.
- At 95% service, the normal-model estimates range from 32.94 for SKU FE8A9BBE to 353.14 units for 084B19C4. The difference shows how much the model's inventory buffers vary across SKUs.
- Excluding zero quantity records lowers the normal-model average at 95% from 16.42 to 105.58 units. The highest and lowest ranked SKUs stay the same.
- At 95%, the emprical estimate averages 103.06 units and is higher than the normal estimate for 276 of 375 SKUs. Among 71 higher variability SKUs with mixed lead times, the normal estimate is 41.79 units higher on average. The method comparison can therefore matter at the SKU level even when the overall averages are close.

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
transactions["original_order_quantity"] = transactions["order_quantity"]
transactions["order_quantity"] = transactions["order_quantity"].abs()
transactions["transaction_date"] = pd.to_datetime(transactions["transaction_date"], format="%Y-%m-%d")

category_columns = ["inventory_type", "stocking_type", "manufacturing_site", "division_code"]
transactions = transactions.dropna(subset=["sku_number"]).fillna(
    dict.fromkeys(category_columns, "Unknown")
)
```

## Filter transactions and summarize each SKU
Select finished goods made to stock, calculate sales, and summarize order quantities and lead times by SKU.

```python
mts = transactions.loc[
    transactions["inventory_type"].eq("FG") & transactions["stocking_type"].eq("MTS")
].copy()
mts["sales"] = mts["order_quantity"] * mts["unit_price"]

sku_stats = mts.groupby("sku_number").agg(
    min_quantity=("order_quantity", "min"),
    max_quantity=("order_quantity", "max"),
    mean_quantity=("order_quantity", "mean"),
    median_quantity=("order_quantity", "median"),
    var_quantity=("order_quantity", "var"),
    std_quantity=("order_quantity", "std"),
    mean_lead_time=("lead_time", "mean"),
)
```

## Calculate safety stock with the normal model
For each service level, multiply the normal z-score by the SKU's order quantity standard deviation and the square root of its mean lead time.

```python
service_levels = [0.75, 0.90, 0.95]
z_scores = {f"{level:.0%}": norm.ppf(level) for level in service_levels}
lead_time_scale = np.sqrt(sku_stats["mean_lead_time"])

safety_stock = pd.DataFrame({
    label: z * sku_stats["std_quantity"] * lead_time_scale
    for label, z in z_scores.items()
})
```

## Compare with empirical quantiles
Estimate the same three percentiles from each SKU's observed quantities. Subtract the SKU's mean order quantity and apply the same lead time scaling.

```python
quantiles = pd.DataFrame(
    mts.groupby("sku_number")["order_quantity"]
    .apply(lambda quantities: mquantiles(quantities.to_numpy(), prob=service_levels).tolist())
    .tolist(),
    index=sku_stats.index,
    columns=safety_stock.columns,
)
empirical_stock = quantiles.sub(sku_stats["mean_quantity"], axis="index").mul(
    lead_time_scale, axis="index"
)
```

[View the OM 620 project on Github](https://github.com/dannyr742/OM620_Ramirez.git)

[Back to portfolio]({{'/' | relative_url }})