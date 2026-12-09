# ASOS Size Stockout & Price Exposure Analysis

## Overview
Exploratory analysis of the ASOS product catalogue (`products_asos.csv`) in `asos_phantom_revenue.ipynb`, using `pandas`, `matplotlib` and `seaborn`. The notebook measures how often individual sizes are out of stock across product listings, and estimates the price exposure tied to those out-of-stock sizes across brands, price tiers and UK sizes.

## Data
The dataset (`products_asos.csv`, last modified Aug 3, 2023, about 54 MB) is hosted in [Google Drive](https://drive.google.com/file/d/1qsT6tqVoCVf15LUAknFq-EwIphJOh22X/view?usp=drive_link) rather than stored in this repository. To run the notebook, download it and place it in the same folder as the notebook.

| Stage | Listings |
|---|---|
| Raw rows | 30,845 |
| With a usable price | 30,827 |
| After removing duplicate SKUs | 29,971 |
| After keeping brands with more than 5 listings | 29,777 (239 brands) |

## What the Code Does
- **Price parsing & cleaning:** Flags sale prices (text like `Now 22.50`) in `is_sale`, extracts the numeric value, drops rows with no price, and removes duplicate SKUs.
- **Brand extraction:** Reads the brand from the product URL, merges Curve, Petite, Tall and Plus lines into the parent brand, groups all ASOS lines as `asos`, and keeps brands with more than 5 listings (`df_clean`).
- **Stockout & exposure calculation:** `calculate_stockout()` splits the `size` field, counts `Out of stock` entries, and returns `stockout_count` and `stockout_rate` (0.0 to 1.0). `price_exposure = stockout_rate * price`.
- **Analysis:** Price quartile tiers (Budget, Mid-Low, Mid-High, Premium), a brand scatter plot (brands with over 100 listings), a sale vs full-price comparison, and stockout rate by UK size.

## Key Findings
Based on 29,777 unique ASOS listings across 239 brands (a single snapshot, August 2023).

- **Partial stockouts are common.** 55.8% of listings have at least one size out of stock, and on average 27.4% of a listing's sizes are unavailable.
- **Cheaper items run out of sizes more often, but premium items carry the most exposure.**

| Price tier | Price range | Listings | Avg stockout rate | Share of total price exposure |
|---|---|---|---|---|
| Budget | 3 - 21 | 7,586 | 32.2% | 12.0% |
| Mid-Low | 21 - 32 | 7,897 | 29.0% | 20.6% |
| Mid-High | 32 - 49 | 6,992 | 26.3% | 24.3% |
| Premium | 49 - 550 | 7,302 | 21.6% | 43.0% |

  Average exposure per listing is 17.6 for Premium vs 4.7 for Budget.
- **Mid-range sizes sell out most.** UK 14, 16 and 18 are out of stock 33-34% of the time, compared with 24-26% for UK 4-10.

![Stockout rate by UK size](images/stockout_by_size.png)

- **Brands differ a lot.** Among the 57 brands with more than 100 listings, Reclaimed Vintage (41.3%), Pull&Bear (41.0%), New Look (40.8%), Cotton On (40.0%) and Stradivarius (39.3%) have the highest stockout rates. Closet London (11.2%), TFNC (11.6%) and HIIT (11.1%) have the lowest. Among large sportswear brands, Nike (23.2%) and adidas Performance (16.8%) sit well below the catalogue average.

![Brand strategy matrix](images/brand_matrix.png)

- **Sale items are not worse.** Stockout rates for sale-labelled listings (27.6%) and full-price listings (27.2%) are nearly identical.

## Recommendations
1. **Review size-run depth for UK 14-18.** These sizes are the most often unavailable, so extra depth here would reduce the most missing sizes.
2. **Prioritise replenishment by exposure, not just stockout rate.** Ranking listings by `stockout_rate x price` puts high-priced brands such as Tommy Jeans, The North Face and & Other Stories first (about 18-21 exposure per listing), even though their stockout rates (about 26%) are close to the catalogue average.
3. **Investigate the high-stockout brands.** Reclaimed Vintage, Pull&Bear, New Look and Stradivarius run at roughly 39-41%, against 23% for Nike. Check whether this comes from thin size runs, fast turnover or forecasting.
4. **Don't treat this as a clearance problem.** Sale and full-price items have similar stockout rates, so partial size runs are not just leftover markdown stock.
5. **Add sales data next.** With per-size sales or demand, price exposure could be turned into an estimate of real lost revenue.

## Data & Method Caveats
- **Price exposure is not lost revenue.** `stockout_rate x price` estimates how much listed price sits in out-of-stock sizes. The dataset has no sales or demand data, so it cannot measure sales actually lost.
- **Single snapshot.** The data is one point in time (August 2023), so it shows availability on that day, not how long sizes stay out of stock.
- **No fully sold-out items.** Listings with every size out of stock do not appear, so stockout rates are understated.
- **Price handling.** Sale prices are parsed to their numeric value. The dataset does not give original prices, so discount depth is not analysed, and the currency is not stated.
- **Brand comes from the product URL.** Sub-lines (Curve, Petite, Tall, Plus) are merged into the parent brand, and all ASOS lines are grouped as "asos". Brands with 5 or fewer listings are excluded (194 listings).
- **Duplicates.** Rows were de-duplicated by SKU (856 removed from 30,827 priced rows).

## How to Run
1. Download `products_asos.csv` (link above) into the project folder.
2. Install the libraries: `pip install pandas matplotlib seaborn jupyter`
3. Open `asos_phantom_revenue.ipynb` and choose Kernel, then Restart & Run All.`brand_counts > 5` and the scatter plot to `total_products > 100` focuses on higher-volume brands and excludes smaller catalogs.
