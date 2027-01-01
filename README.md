# Tokopedia Price Optimization

A group project for Prescriptive Data Science that combines demand prediction and price optimization. The objective is to maximize estimated revenue per listing while limiting price changes and the predicted decline in sales.

## Approach

- Clean 29,519 Tokopedia listings, retaining 27,240 products.
- Train `HistGradientBoostingRegressor` on `log(1 + units sold)` with a negative monotonic constraint on relative price. Split by store into fitting, calibration, and test sets.
- Evaluate up to 42 price candidates per product using a ±30% price band, category-based P10–P90 bounds with an initial-price exception, and at most 5% predicted sales decline per product.
- Compare nine sensitivity scenarios, run 1,000 paired residual-bootstrap simulations, and compare grid search with integer programming on 100 test products.

## Results

| Metric | Result |
| --- | ---: |
| Test listings | 5,365 |
| R² (log scale) | 0.196 |
| MAE (log scale) | 1.867 |
| Baseline MAE (log scale) | 2.071 |
| Median recommended price change | +13.5% |
| Median predicted revenue change per product | +18.1% |
| Median simulated aggregate revenue change | +11.72% |
| Simulation P5–P95 | +7.77% to +15.19% |

The integer programming and grid search comparison produced the same objective value on the 100-product sample. The table summarizes the recorded execution of the local notebook. The public notebook provides the workflow and regenerates results when run with the dataset. These figures are model estimates from a single snapshot, not causal effects or guaranteed revenue gains. Cost data are unavailable, so the objective is revenue rather than profit.

## Run locally

1. Download [Indonesia E-Commerce Dataset: Tokopedia Listings](https://www.kaggle.com/datasets/pandaa12/indonesia-e-commerce-dataset-tokopedia-listings) and put the CSV in the repository root as `produk_tokopedia.csv`.
2. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Open `tokopedia_price_optimization.ipynb` in Jupyter or VS Code with the repository root as the working directory and run all cells.

The raw dataset and listing-level outputs are not redistributed. The notebook's original executable code is preserved; all cell outputs were cleared in the public copy to prevent redistribution of listing-level records. This is an academic group project, with AI assistance during development, debugging, and documentation. The group confirmed verification and permission to publish the code.
