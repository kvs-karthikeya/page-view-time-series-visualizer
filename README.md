# Page View Time Series Visualizer

A freeCodeCamp Data Analysis with Python project.

## What it does

Visualizes time series data of freeCodeCamp.org forum page views from May 2016 to December 2019 using three different chart types.

## Charts Generated

### 1. Line Plot
Shows daily page views as a line chart to visualize overall growth trend over time.

### 2. Bar Chart
Shows average daily page views for each month grouped by year. Useful for spotting yearly and monthly growth patterns.

### 3. Box Plots
Two side-by-side box plots:
- **Year-wise** — shows distribution of page views per year (trend)
- **Month-wise** — shows distribution of page views per month (seasonality)

## How to run

```bash
pip install pandas matplotlib seaborn
python main.py
```

## Output Files

Running the code generates three image files:
- `line_plot.png`
- `bar_plot.png`
- `box_plot.png`

## Dataset

`fcc-forum-pageviews.csv` — daily page view counts on the freeCodeCamp forum.  
Data range: 2016-05-09 to 2019-12-03

## Data Cleaning

Days where page views were in the top 2.5% or bottom 2.5% of the dataset were removed to eliminate outliers.

## Built with

- Python
- Pandas
- Matplotlib
- Seaborn
