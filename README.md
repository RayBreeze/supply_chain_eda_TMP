# Supply Chain Analytics — Exploratory Data Analysis

## Project Title

**Supply Chain Analytics: Exploratory Data Analysis and Operational Insights** 
by Samman Das, 5th Sem, Computer Science & Engineering Department

## Brief Problem Statement

Supply chains connect product sales, inventory management, procurement, manufacturing, quality inspection, and logistics. Inefficiencies in these activities can increase costs, delay fulfillment, reduce product availability, and affect profitability.

This project analyzes a 100-record, 24-column supply-chain dataset to understand product-level revenue, inventory position, supplier quality, manufacturing performance, and shipping trade-offs. The workflow uses Python, Pandas, NumPy, Matplotlib, Seaborn, and SciPy.

The analysis covers data-quality checks, feature engineering, univariate/bivariate/multivariate exploration, supplier and logistics comparisons, statistical hypothesis checks, and practical business recommendations.

## Summary of Findings

- **Dataset quality:** The dataset contains 100 records and 24 columns. Initial checks found no missing values, duplicate full rows, or duplicate SKU identifiers.
- **Revenue distribution:** Median revenue generated is approximately **6,006.35**, while mean revenue is approximately **5,776.05**. The top 10% of SKUs contribute approximately **16.6%** of total revenue, so revenue is not overwhelmingly concentrated in a tiny group of products.
- **Product-category revenue:** Skincare contributes the highest aggregate revenue (**241,628.16**), followed by haircare (**174,455.39**) and cosmetics (**161,521.27**).
- **Inspection outcomes:** **23%** of records are marked Pass, **36%** Fail, and **41%** Pending. The large Pending share limits definitive quality conclusions until inspections are completed.
- **Defect rates:** Mean defect rate is approximately **2.28%**, with a median of **2.14%**. Using the notebook's illustrative 2% screening threshold (not a threshold supplied by the dataset owner), **55%** of records exceed that level.
- **Supplier quality:** Supplier 5 has the highest mean defect rate (**2.67%**) among the five suppliers; Supplier 1 has the lowest (**1.80%**). Supplier 4 has 12 Fail records and no Pass records in this sample; its six Pending records are not confirmed failures.
- **Location quality:** Chennai has the highest mean defect rate by location (**2.64%**) in this sample. Group sizes differ, so this is a descriptive signal requiring validation with batch-level data.
- **Shipping trade-offs:** Sea has the lowest mean shipping cost (**4.97**) but the highest mean shipping time (**7.12**). Road has the lowest mean shipping time (**4.72**). Air averages **6.02** in shipping cost and **5.12** in shipping time. These are unnormalized averages because distance, weight, and shipment size are unavailable.
- **Lead-time profile:** Total lead time, calculated as `Lead times + Manufacturing lead time`, has a median of **31** and a mean of **30.73** dataset units. There are no calendar timestamps, so this is a duration comparison rather than a time trend.
- **Inventory relationship:** Stock levels and number of products sold have a very weak rank association (Spearman correlation approximately **0.06**). Stock levels alone do not explain sales volume in these records.
- **Profitability caveat:** The notebook calculates the requested indicative margin proxy using revenue minus manufacturing, shipping, and other costs. Its mean is approximately **86.1%**, but cost fields are not defined as per-unit, per-order, or aggregate amounts. This must not be interpreted as an audited profit margin.

## Business Recommendations

1. **Review supplier quality:** Investigate Supplier 5's elevated average defect rate and Supplier 4's inspection outcomes. Validate findings with batch-level defect counts and inspection sample sizes before changing supplier allocations.
2. **Resolve pending inspections:** Complete the 41% of records marked Pending before treating inspection outcomes as final.
3. **Optimize logistics with normalized measures:** Consider the observed cost-speed trade-off between modes, but normalize by shipment distance, weight, dimensions, and volume before changing carrier or mode allocation.
4. **Improve replenishment planning:** Investigate SKUs with low stock relative to sales and long procurement lead times. Set reorder points using demand history, lead-time variability, and a defined safety-stock policy.
5. **Validate product economics:** Confirm the accounting basis of each cost field and calculate contribution margin consistently per unit or per order before changing prices or product mix.
6. **Collect more operational data:** Capture dated order, production, dispatch, delivery, replenishment, and stockout events to support forecasting and service-level measurement.

## Repository Structure

```text
supply_chain_eda/
├── data/
│   └── supply_chain_data.csv
├── Supply_Chain_Analytics_EDA.ipynb
├── README.md
└── requirements.txt
```

## How to Run

1. Clone or download the repository.
2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Launch Jupyter:

   ```bash
   jupyter notebook
   ```

4. Open `Supply_Chain_Analytics_EDA.ipynb` and run cells from top to bottom.

The notebook expects the dataset at `data/supply_chain_data.csv` when run from the repository root.

## Tools and Libraries

- Python
- Jupyter Notebook
- Pandas and NumPy
- Matplotlib and Seaborn
- SciPy

## Limitations

- The dataset contains 100 cross-sectional SKU-level records and no explicit calendar timestamps.
- There is no batch/lot identifier or inspection sample count.
- The definitions of `Availability`, `Stock levels`, `Lead times`, and `Lead time` are not documented.
- Cost aggregation levels and currency units are not explicitly defined.
- Shipment distance, weight, dimensions, and service-level targets are absent.
- Findings are descriptive and support hypothesis generation, not causal conclusions or definitive supplier/carrier scorecards.
