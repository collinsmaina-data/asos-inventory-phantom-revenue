# ASOS Size Stockout & Price Exposure Analysis

## Overview
Exploratory analysis of `products_asos.csv` (`asos_phantom_revenue.ipynb`) using `pandas`, `matplotlib`, and `seaborn` to measure partial size stockouts (`Out of stock` entries per listing) and estimate price exposure (`stockout_rate * price`) across brands and price quartiles.

## What the Code Does
- **Price parsing & filtering:** Converts `price` with `pd.to_numeric(..., errors='coerce')` and drops rows where `price` is `NaN`.
- **Brand extraction & cleaning:** Converts `description` to string (`str`), extracts the first word after `' by '` via `get_brand()` (defaulting to `'unknown'`), maps truncated or glued tokens in `brand_raw` (`'New' -> 'New Look'`, `'River' -> 'River Island'`, `'Miss' -> 'Miss Selfridge'`, `'TopshopWelcome' -> 'Topshop'`) into `brand`, and filters `df_clean` to brands with more than 5 listings (`brand_counts > 5`).
- **Stockout rate & exposure calculation:** Splits `size` on commas to count total size entries and counts `'Out of stock'` occurrences to compute `stockout_count`, `stockout_rate` (`0.0` to `1.0`), and `lost_revenue` (`stockout_rate * price`).
- **Segmentation & visualization:** Groups `df_clean` into four quartile tiers (`Budget`, `Mid-Low`, `Mid-High`, `Premium`) using `pd.qcut(..., q=4)` to summarize mean `stockout_rate` and total `lost_revenue`, and builds a scatter plot (`avg_stockout_rate` vs. `avg_price`, sized by `total_lost_revenue`) for brands with over 100 products (`total_products > 100`).

## Data & Method Caveats
- **`lost_revenue` is estimated price exposure, not realized sales:** Multiplying `stockout_rate` by `price` reflects potential exposure tied to out-of-stock size options, since the dataset does not contain actual sales volume or per-size demand.
- **Direct numeric coercion drops unparsed strings:** Using `pd.to_numeric(..., errors='coerce')` followed by `dropna(subset=['price'])` drops rows whose `price` contains non-numeric text (such as sale or range prefixes) rather than stripping text first.
- **First-word extraction after `' by '`:** Grabbing `.split(' by ')[1].split()[0]` only captures the first token after `' by '`, so multi-word brand names require explicit mapping in `brand_map` and listings without `' by '` become `'unknown'`.
- **Volume thresholds:** Filtering to `brand_counts > 5` and `total_products > 100` narrows the brand comparison to higher-volume catalog segments.
