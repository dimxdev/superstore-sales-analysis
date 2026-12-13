**English** | [Bahasa Indonesia](README.id.md)

# Superstore Sales Analysis

A retail sales data project that compares two ways of working with the same data: descriptive analysis in the Data Analyst style (exploratory data analysis, or EDA) and predictive modeling in the Data Science style (a Decision Tree classifier). Everything is done in one Jupyter Notebook with Python.

The dataset is the [Superstore Sales Dataset](https://www.kaggle.com/datasets/rohitsahoo/sales-forecasting) from Kaggle: 9,800 global retail transactions with customer, product, location, and sales information. The project is a practice exercise for learning the difference between the two approaches.

## Screenshots

<p align="center">
  <img src="docs/screenshots/superstore-sales-analysis-1.webp" width="100%" alt="Superstore Sales Analysis" />
</p>
<p align="center">
  <img src="docs/screenshots/superstore-sales-analysis-2.webp" width="49%" alt="Superstore Sales Analysis" />
  <img src="docs/screenshots/superstore-sales-analysis-3.webp" width="49%" alt="Superstore Sales Analysis" />
</p>

## What the notebook does

1. **Exploratory data analysis.** Checks the shape and columns, summarizes the data, plots the Sales distribution, and compares total sales by product category and by region.
2. **Decision Tree classification.** Labels each transaction as High if its Sales is above the median and Low otherwise. Region, Category, and Segment are label-encoded as features, the data is split 80% for training and 20% for testing, and a Decision Tree (`max_depth=4`, `random_state=42`) is trained and evaluated. Feature importance shows which input matters most.

## Key findings

- The Sales distribution is right-skewed: most transactions are small, with a few large ones up to $22,638 that pull the mean ($230.77) well above the median ($54.49).
- Technology is the category with the highest sales ($827,456), followed by Furniture ($728,659) and Office Supplies ($705,422).
- The West region has the highest sales ($710,220) and the South the lowest ($389,151), about 45% less than West.
- The Decision Tree reaches 69.18% accuracy using three simple features. Category is by far the dominant factor (98.5% of importance), ahead of Region (1.1%) and Segment (0.4%).

## Tech stack

- Python
- Pandas for data manipulation and aggregation
- Matplotlib and Seaborn for charts
- Scikit-learn for label encoding, train-test split, the Decision Tree classifier, and evaluation
- Jupyter Notebook

## Project structure

```
superstore-sales-analysis/
├── train.csv                  # raw dataset (9,800 rows, 18 columns)
├── analisis_penjualan.ipynb   # full analysis notebook
└── docs/screenshots/          # images used in this README
```

## Getting started

```bash
git clone https://github.com/dimxdev/superstore-sales-analysis.git
cd superstore-sales-analysis
pip install pandas matplotlib seaborn scikit-learn jupyter
jupyter notebook analisis_penjualan.ipynb
```

You can also open the notebook in VS Code. Run the cells in order from top to bottom. The notebook reads `train.csv` from the same folder, so start it from the repository root.

## Context

Personal learning project, made as part of a transition from a Software Engineering background toward Data Analyst work. The notebook commentary is written in Indonesian.
