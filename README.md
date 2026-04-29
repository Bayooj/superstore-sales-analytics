# Superstore Sales Analytics Dashboard

End-to-end exploratory data analysis of 4 years of retail sales data (2015–2018, 9,800 transactions). Built in Python using pandas, matplotlib, and seaborn.

This project answers core business performance questions through data: How is revenue trending? Which regions and products drive growth? Where are the seasonal patterns? Who are the top customers?

---

## Key Findings

- **Revenue grew ~50%** from $480K in 2015 to $722K in 2018, with the strongest year being 2017 (+30.6% YoY)
- **Technology** is the leading category at 36.6% of revenue, followed by Furniture (32.2%) and Office Supplies (31.2%)
- **East × Technology is the strongest segment** at $263K — the single best Region × Category combination
- **Strong Q4 seasonality** — November ($67K avg) and December ($62K avg) are peak months; February is the weakest
- **Top customer concentration risk** — Sean Miller alone spent $25K across 5 orders ($5K avg per order)

---

## Strategic Recommendations

1. **Investigate the 2017 inflection point** — identify what drove the +30.6% growth and replicate it
2. **Double down on East × Technology** — strongest revenue cell in the entire dataset
3. **Diagnose South region underperformance** — fewer customers but highest avg order value suggests a coverage problem, not a product problem
4. **Plan inventory and marketing spend around Q4** — Nov/Sep/Dec generate ~2x the revenue of Q1
5. **Build a top-customer retention program** to protect concentration risk

---

## Tools & Libraries

- **Python 3** — Jupyter Notebook environment (Anaconda)
- **pandas** — data manipulation and aggregation
- **NumPy** — numerical operations
- **matplotlib** — line charts, bar charts, pie charts
- **seaborn** — heatmap visualizations

---

## Visualizations Included

| Chart | Purpose |
|-------|---------|
| Annual Sales Trend (line) | Show growth trajectory across 4 years |
| Total Sales by Region (horizontal bar) | Compare regional performance |
| Revenue Share by Category (pie) | Visualize product mix |
| Average Monthly Sales (bar with annual avg line) | Identify seasonal patterns |
| Sales by Region × Category (heatmap) | Surface strongest and weakest segments |

---

## Files

- `01_sales_dashboard.ipynb` — main analysis notebook (executive summary at top)
- `train.csv` — Superstore sales dataset
- `.gitignore` — excludes system and checkpoint files

---

## How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/Bayooj/REPO-NAME.git
   ```
2. Install dependencies:
   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```
3. Launch the notebook:
   ```bash
   jupyter notebook 01_sales_dashboard.ipynb
   ```
4. Run all cells (`Kernel → Restart & Run All`)

---

## Data Source

Superstore Sales Dataset — [Kaggle](https://www.kaggle.com/datasets/rohitsahoo/sales-forecasting)

---

## About This Project

This is the first in a series of data analytics projects exploring real-world business questions with Python. Future projects in this series will cover:

- Customer Segmentation (RFM analysis + K-means clustering)
- Financial Analysis & Forecasting (time-series methods)
- Marketing Analytics (funnel analysis, A/B testing)

---

**Author:** Bayo Ojo
**GitHub:** [@Bayooj](https://github.com/Bayooj)
