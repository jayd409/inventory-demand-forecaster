# Inventory Demand Forecaster

Too much stock ties up cash and too little loses sales. This project forecasts demand for each product, flags items at risk of running out and calculates when and how much to reorder.

**Live case study:** https://jayd409.github.io/projects/inventory-demand-forecaster/

## Business question
How much stock should be held for each product, and which items need reordering now?

## Approach
- Generates 48 weeks of demand for 25 SKUs across five categories, with category-specific seasonality.
- Forecasts the next eight weeks per SKU with an exponentially weighted level plus recent trend.
- Flags any SKU with less than three weeks of forecast demand in stock and ranks them by coverage.

## Key results
- 25 SKUs analysed; 21 have less than three weeks of cover.
- The most urgent item is FOOD-005, with about half a week of stock left.

## Data
Simulated with a fixed random seed, so every run produces identical results.

## How to run
Requires Python 3.9 or newer.

```bash
git clone https://github.com/jayd409/inventory-demand-forecaster.git
cd inventory-demand-forecaster
pip install -r requirements.txt
python main.py
```

Then open `outputs/inventory_dashboard.html` in a browser.

## Outputs
- `outputs/inventory_dashboard.html`
- `outputs/reorder_report.csv`
- `outputs/data.db` (SQLite database)

## Project structure
```
.gitignore
config.json
main.py
requirements.txt
src/charts.py
src/config.py
src/data.py
src/database.py
src/forecast.py
src/utils.py
```

## Tech stack
Python, pandas, NumPy, SQLite, Matplotlib, Seaborn

## Author
Jay Desai · [desai.p.jay@gmail.com](mailto:desai.p.jay@gmail.com) · [Portfolio](https://jayd409.github.io) · [GitHub](https://github.com/jayd409)
