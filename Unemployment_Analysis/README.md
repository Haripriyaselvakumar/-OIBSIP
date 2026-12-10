# Unemployment Analysis with Python

An exploratory data analysis project using the Kaggle **Unemployment in India** dataset. The notebook examines regional and monthly unemployment patterns, correlations among employment indicators, and a comparison around the COVID-19 onset date.

## Objectives

- Inspect and clean the source data without discarding useful observations.
- Compare average unemployment rates across regions.
- Explore monthly trends and compare three selected regions.
- Identify the ten regions with the highest average unemployment rate.
- Examine correlations between unemployment, employment, and labour participation.
- Compare observations before 1 March 2020 with observations from that date onward.

## Dataset

Download **Unemployment in India** from [Kaggle](https://www.kaggle.com/datasets/gokulrajkmv/unemployment-in-india) and place `Unemployment in India.csv` in the `dataset/` folder.

The CSV is not included in this repository: Kaggle currently lists its license as **“Other (specified in description)”** without linking to specific terms, so redistribution permission is unclear. Download it from the original source and review the terms before use.

The supplied CSV was inspected before analysis. It contains 768 rows and seven columns, with leading spaces in several column names and 28 completely blank rows. The notebook trims the column names and removes only completely empty rows, leaving 740 records. The observed date range is May 2019 through June 2020.

## Technologies

- Python 3
- Pandas and NumPy
- Matplotlib and Seaborn
- Jupyter Notebook and the VS Code Python/Jupyter extensions

## Project structure

```text
Unemployment Analysis/
├── .gitignore
├── dataset/
│   └── .gitkeep
├── outputs/
│   ├── regional_analysis.png
│   ├── monthly_trend.png
│   ├── time_series.png
│   ├── top_10_states.png
│   ├── correlation_heatmap.png
│   └── covid_comparison.png
├── Unemployment_Analysis.ipynb
└── README.md
```

## Installation

Open the project folder in VS Code. In a PowerShell terminal, create and activate a virtual environment if one does not already exist:

```powershell
py -3 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install pandas numpy matplotlib seaborn jupyter ipykernel
python -m ipykernel install --user --name unemployment-analysis --display-name "Python (.venv) Unemployment Analysis"
```

If PowerShell activation is unavailable, install packages directly into the project environment:

```powershell
.\.venv\Scripts\python.exe -m pip install pandas numpy matplotlib seaborn jupyter ipykernel
```

Install or enable Microsoft's **Python** and **Jupyter** extensions in VS Code.

## Run the project

1. Make sure `dataset\Unemployment in India.csv` exists.
2. Open `Unemployment_Analysis.ipynb` in VS Code.
3. Use **Python: Select Interpreter** and choose `.venv\Scripts\python.exe`.
4. In the notebook, select the same `.venv` kernel.
5. Run the code cells from top to bottom with **Shift+Enter**. Each analysis uses variables created by earlier cells.
6. Save the notebook with **Ctrl+S** after execution. Charts are written to `outputs/`.

The COVID comparison uses 1 March 2020 as the cutoff. The later group covers only the dates available through June 2020; it should not be interpreted as a full post-pandemic recovery period. Correlation results describe association and do not establish causation.
