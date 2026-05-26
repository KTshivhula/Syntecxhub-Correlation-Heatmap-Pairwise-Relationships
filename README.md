# Project 3: Correlation Heatmap & Pairwise Relationships

**Author:** Khoro Avhavhoni Tshivhula  
**Date:** May 26, 2026

## Overview
This project computes Pearson correlations between numeric features in the Superstore dataset and visualises them using:
- A correlation heatmap (lower triangle, annotated).
- A pairplot (scatter matrix) with KDE diagonals.

## Strongest Relationships (Summary)
The strongest positive relationship is between sales and shipping_cost (r = 0.768). This indicates that higher‑value orders consistently incur higher shipping fees, which is expected but confirms shipping cost as a proxy for order size. The next strongest positive correlation is between profit and sales (r = 0.486), showing that increasing sales generally raises profit, though the relationship is moderate – some high‑sales orders have low profit due to discounts or costs. The strongest negative relationship is between profit and discount (r = -0.316). This weak‑to‑moderate negative correlation suggests that discounts slightly reduce profit, but the effect is not strong; discounts may still be profitable if they increase volume. Other notable correlations include shipping_cost with profit (r = 0.357) and sales with quantity (r = 0.312). Overall, the analysis confirms that sales and shipping cost move together most closely, while discounts have only a mild negative impact on profit.

## Plots Generated
- `correlation_heatmap.png` – heatmap with correlation values.
- `pairplot_scatter_matrix.png` – scatter matrix of all variable pairs.

## Numeric Variables Analysed
- `sales`, `profit`, `quantity`, `discount`, `shipping_cost`

## Key Correlation Values
- `sales` ↔ `shipping_cost`: **0.768** (strong positive)
- `profit` ↔ `sales`: **0.486** (moderate positive)
- `profit` ↔ `discount`: **-0.316** (weak negative)

## Requirements
- Python 3.11+
- pandas, numpy, matplotlib, seaborn, openpyxl, ipython

## Files
- Notebook: `Project3_Correlation_Analysis.ipynb`
- Charts: `charts/` folder
- Summary: `output/strongest_correlations_summary.txt`
