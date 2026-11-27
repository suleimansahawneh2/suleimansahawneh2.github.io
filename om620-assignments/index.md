---
layout: default
---

# OM 620 Assignments

[Back to my portfolio](../) | [Source repository](https://github.com/suleimansahawneh2/om620-assignments)

This page summarizes the repository that holds my assignment work for OM 620, Tools and Technologies for Analytics, at California State University San Marcos (Fall 2026, Professor Majid Karimi). The work is in Python and pandas, written in a Jupyter notebook.

The assignments follow one story: a manufacturer's transaction data, cleaned and prepared so we can calculate safety stock for each product. Safety stock is the extra inventory a company holds so it does not run out when demand or supply changes.

## Status

| Assignment | Topic | Status |
|:--|:--|:--|
| 1 | Cleaning and transforming the transaction data | Complete (group submission, graded 95/100) |
| 2 | Calculating safety stock per SKU (revised after professor feedback) | Complete |

## Repository structure

```text
OM-620-Assignments/
├── README.md
├── data/
│   ├── transaction_data.csv
│   └── meta_data.csv
└── notebooks/
    └── om620_assignments.ipynb
```

- `data/transaction_data.csv` has 728,463 transactions with nine columns. `data/meta_data.csv` describes each column.
- `notebooks/om620_assignments.ipynb` is a single notebook for all the assignments. Part 1 is Assignment 1 as we submitted it. Part 2 is Assignment 2 with the revised cleaning, followed by its references.

## Assignment 1: cleaning the transaction data

The raw file had inconsistent column names, impossible values, and many blanks. We cleaned it with pandas, then pulled out the finished goods that are made to stock, since those are the items safety stock applies to.

### Findings

- **Column names.** Three names did not match the metadata: `sku_numb3r`, `Manufacturing Site` and `Order-Quantity`. We changed them to the metadata names and kept the nine columns in order.
- **Lead time.** Ten rows had lead times of 1,400, 2,100 or 2,800 days. Valid values are 14, 21 and 28, so we assumed two extra zeros were typed and corrected them. The same SKUs show the normal value in their other rows.
- **Prices.** Ten rows had a negative `unit_price`. The same SKUs have the positive price everywhere else, so only the sign was wrong. We made them positive.
- **Zero and negative quantities.** 41,779 rows (5.7%) have an `order_quantity` of 0 or less. Most are negative and form a large, steady share of the table, so we read them as returns and kept them.
- **Duplicates.** 44 rows are identical in all nine columns. There is no transaction ID and a SKU often has several orders on one day, so these may be real repeat orders. We kept them.
- **Missing values.** Five columns had blanks. We dropped the 4,109 rows with no SKU number, because safety stock is calculated per SKU. We filled the other blanks with `"Unknown"`, which left 724,354 rows.
- **Country.** We built a `country` column from the first letters of the manufacturing site. The USA has 183,247 transactions, Japan 168,383, Poland 154,568 and Canada 77,863. The 140,293 rows with an unknown site stay `Unknown`.
- **Finished goods made to stock.** This subset has 267,212 transactions (36.9% of the cleaned rows).

### Answers for the subset

| Question | Answer |
|:--|:--|
| Unique SKUs | 375 |
| Unique manufacturing sites | 18 |
| Unique divisions | 54 |
| Largest order | 208 units, SKU `A4DFE12D`, site `US-1F`, 2024-12-18 |
| Largest sale (price times quantity) | $210,038.65, the same order |
| Smallest quantity | -106 units, SKU `B10F9D77` |
| Smallest sale | -$104,853.70, the same return |

Because we kept the returns, the bottom 10 orders and the bottom 10 sales are all negative. We read them as the largest returns and refunds, not the smallest orders.

### Assumptions

We had no more context on the ambiguous rows, so we kept data whenever we could not show it was wrong, and we wrote each choice down in the notebook. The professor's feedback later said the negative order quantities are most likely sign errors, so Assignment 2 makes them positive and Part 1 stays as submitted.

## Assignment 2: safety stock per SKU

Assignment 2 continues from the cleaned data in Assignment 1, with one change. The professor's feedback on Assignment 1 said the negative order quantities are most likely sign errors, like the negative prices, so we made them positive with `abs()`. That leaves 1,445 zero quantities in the subset, which we kept. The row counts match Assignment 1: 724,354 cleaned rows, 267,212 finished goods made to stock, and 375 SKUs. The assignment answers three questions.

1. **Summary table.** One row per SKU with the minimum, maximum, average, median, variance and standard deviation of order quantity, plus the average lead time. We built it with `groupby` and `agg`. The SKUs fall into two groups. 225 SKUs have a standard deviation of 5.35 to 14.85 units and order about 9 units at a time. 150 SKUs have a standard deviation of 15.09 to 42.14 units and order about 77 units at a time.
2. **Safety stock.** For each SKU we calculated `SS = z * standard deviation of demand * square root of lead time` at 75%, 90% and 95% service levels, using `norm.ppf` for z (0.674, 1.282 and 1.645). The average safety stock is 43.64 units at 75%, 82.92 at 90% and 106.42 at 95%.
3. **Largest, smallest and average at 95%.**

| Question | Answer |
|:--|:--|
| Largest safety stock | SKU `084B19C4`, 353.14 units |
| Smallest safety stock | SKU `FE8A9BBE`, 32.94 units |
| Average across all SKUs | 106.42 units |

The largest SKU has the highest standard deviation of all 375 (42.14 units) and an average lead time of 25.95 days. The smallest has the lowest standard deviation (5.35 units) and the shortest lead time, 14 days. 222 SKUs are below the average because most SKUs sit in the small order group.

We also checked how much the zero quantities matter. Without them the largest is still `084B19C4` (350.63 units), the smallest is still `FE8A9BBE` (31.72) and the average is 105.58, so keeping the zeros does not change the answers.

### Side quest: no normal distribution

The formula assumes demand is normally distributed, but many SKUs are not. We repeated the calculation with empirical quantiles from `mquantiles`. The average 95% safety stock drops from 106.42 to 103.06 units. The empirical method gives a higher number than the formula for 276 SKUs and a lower one for 99.

The gap is largest for SKUs whose order size depends on lead time. SKU `084B19C4` averages 9.72 units on 14 day orders, 23.12 on 21 day orders and 90.78 on 28 day orders. Mixing those inflates its standard deviation, so the empirical method gives 279.63 units instead of 353.14. 87 SKUs were shipped with more than one lead time. Under the empirical method the smallest safety stock moves to SKU `A6AB6A6D` at 33.53 units.

## How to run the notebook

1. Install Python with `pandas`, `numpy` and `scipy`. The notebook was written in VS Code with pandas 3.0.5.
2. Open `notebooks/om620_assignments.ipynb`.
3. Choose **Run All**. The notebook reads `../data/transaction_data.csv` and `../data/meta_data.csv`, so keep the folder layout as it is.

## Skills used

`pd.read_csv`, `reindex`, `describe`, `value_counts`, `replace`, `abs`, `duplicated`, `isna` and `notna`, `fillna` with a dictionary, `str.startswith`, nested `np.where`, `sort_values`, filtering with `&`, the `** 0.5` power operator, `groupby` with `agg`, `norm.ppf` from SciPy, and `mquantiles` from SciPy.

## Author

Suleiman Sahawneh, MS in Business Analytics, California State University San Marcos. Portfolio: [suleimansahawneh2.github.io](https://suleimansahawneh2.github.io)
