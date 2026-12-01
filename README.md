# ASOS Size Stockout & Price Exposure Analysis

## Overview
Exploratory analysis of the ASOS catalog dataset (`products_asos.csv`) in `asos_phantom_revenue.ipynb` using `pandas`, `matplotlib`, and `seaborn`. The notebook measures partial size stockouts across product listings and estimates price exposure (`lost_revenue`) from out-of-stock size options across brands and price quartiles.

## Data
The dataset (`products_asos.csv`, last modified Aug 3, 2023) is hosted in [Google Drive](https://drive.google.com/file/d/1qsT6tqVoCVf15LUAknFq-EwIphJOh22X/view?usp=drive_link) (inside the `asos analysis` folder) rather than stored directly inside this repository. In `asos_phantom_revenue.ipynb`, it is loaded from `/Users/mac/Downloads/products_asos.csv`, so update the file path if running the notebook on another machine.

## What the Code Does
- **Price parsing & filtering:** Loads `products_asos.csv`, converts `price` using `pd.to_numeric(..., errors='coerce')`, and drops rows where `price` is missing (`NaN`).
- **Brand extraction & cleanup:** Casts `description` to string (`str`), extracts the first word after `' by '` via `get_brand()` (defaulting to `'unknown'` when `' by '` is missing or parsing fails), maps cut-off or concatenated brand tokens (`'New' -> 'New Look'`, `'River' -> 'River Island'`, `'Miss' -> 'Miss Selfridge'`, `'TopshopWelcome' -> 'Topshop'`) into `brand`, and filters `df_clean` to brands with more than 5 listings (`brand_counts > 5`).
- **Stockout & exposure calculation:** Splits `size` on commas to count total size entries and counts `'Out of stock'` occurrences via `calculate_phantom_revenue()` to compute `stockout_count`, `stockout_rate` (`0.0` to `1.0`), and `lost_revenue = stockout_rate * price`.
- **Quartile & brand analysis:** Splits `df_clean` into four quartile price tiers (`Budget`, `Mid-Low`, `Mid-High`, `Premium`) with `pd.qcut(..., q=4)` to summarize mean `stockout_rate` and total `lost_revenue`, and plots a scatter chart (`avg_stockout_rate` vs. `avg_price`, sized by `total_lost_revenue` and annotated by brand) for brands with over 100 products (`total_products > 100`).

## Data & Method Caveats
- **`lost_revenue` is estimated price exposure, not realized sales:** Multiplying `stockout_rate` by `price` estimates exposure tied to out-of-stock size entries, since the dataset does not provide actual sales volume, per-size demand, or full-product sell-through.
- **Price text handling:** Using `pd.to_numeric(..., errors='coerce')` followed by `dropna(subset=['price'])` drops rows with non-numeric text prefixes (such as sale or range labels) rather than extracting numeric values first, and does not separate current/sale prices from original list prices.
- **Brand extraction limits:** Grabbing `.split(' by ')[1].split()[0]` only captures the first word after `' by '`, leaving listings without `' by '` as `'unknown'` and requiring explicit entries in `brand_map` for multi-word or concatenated brand names.
- **Volume filtering:** Restricting `df_clean` to `brand_counts > 5` and the scatter plot to `total_products > 100` focuses on higher-volume brands and excludes smaller catalogs.
