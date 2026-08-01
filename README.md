# Sales Analysis Project

A data analysis project that explores and visualizes sales data to uncover trends and provide actionable business insights.

## Author

**Maddur Vignesh**

## Overview

This project analyzes a sales dataset (`Sales.csv`) covering sales transactions across multiple states over a three-month period (October–December 2020). Using Python and Jupyter Notebook, the analysis explores patterns by month, state, customer group, and time of day, and provides business recommendations based on the findings.

## Files

- `sales_analysis.ipynb` — Jupyter Notebook with the full analysis and visualizations
- `Sales.csv` — Raw sales dataset (7,560 records, 6 columns)

## Dataset

| Column | Description |
|--------|-------------|
| `Date` | Transaction date (Oct–Dec 2020) |
| `Time` | Time of day (Morning / Afternoon / Evening) |
| `State` | State where the sale occurred |
| `Group` | Customer group (Kids / Men / Women / Seniors) |
| `Unit` | Number of units sold |
| `Sales` | Total sales amount |

## Analysis Performed

- Data loading, inspection, and missing-value checks
- Date conversion and normalization (MinMaxScaler)
- Daily sales and unit trends over time
- Monthly performance comparison (October, November, December)
- Statistical summaries and boxplot distributions
- Statewise, groupwise, and time-of-day analysis with bar charts

## Key Insights

1. Sales gradually increased from October to December.
2. December recorded the highest sales among all months.
3. Some states contributed significantly more revenue.
4. Women and Men groups generated the highest sales.
5. Evening time showed higher sales compared to other times.

## Business Recommendations

- Increase inventory before December to meet high demand.
- Focus marketing on high-performing states.
- Offer promotions during peak time periods.
- Expand popular product categories to increase revenue.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- scikit-learn
- Jupyter Notebook

## How to Run

1. Install the required libraries:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```
2. Launch Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
3. Open `sales_analysis.ipynb` and run all cells.

## License

This project is for educational and analytical purposes.
