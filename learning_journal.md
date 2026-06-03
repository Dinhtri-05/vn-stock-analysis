# Learning Journal
## Date 2026-06-03
## Topic: Stock Data Collection with VNStock, GitHub Workflow, and Learning Journal Practice
--


## Learning Objectives

Today's goals were:

* Collect historical stock price data for representative stocks from different sectors in the Vietnamese stock market.
* Learn how to use the VNStock library to download stock data with Python.
* Push project files and datasets to GitHub.
* Practice writing a structured Learning Journal in Markdown.

---

## What I Learned

### 1. Installing and Using VNStock

I learned how to install and use the VNStock library to retrieve Vietnamese stock market data.

Key concepts:

* Install packages using `pip`.
* Import and initialize VNStock in Python.
* Download historical stock price data for selected tickers.

### 2. Working with DataFrames

The downloaded data is stored as a Pandas DataFrame.

I reviewed:

* Viewing DataFrame structure.
* Checking columns and data types.
* Filtering and manipulating rows.
* Saving data into CSV files.

### 3. Handling Date Ranges

When downloading data, the returned dataset sometimes exceeded the desired date range.

To solve this:

* Convert the time column to `datetime`.
* Apply logical filtering conditions to keep only observations within the target period.

This reinforced the importance of understanding data types before performing analysis.

### 4. Git and GitHub Workflow

I learned the basic Git workflow:

```bash
git add .
git commit -m "message"
git push origin main
```

Key concepts:

* `git add` stages files for tracking.
* `git commit` creates a snapshot of project changes.
* `git push` uploads commits to GitHub.

### 5. Using a Batch (.bat) File

I learned how to create a `.bat` file to quickly open my project in Jupyter Notebook.

Benefits:

* Saves time when starting work.
* Avoids repeatedly navigating to project directories.
* Makes daily workflow more efficient.

### 6. Learning Journal in Markdown

I learned how to structure learning notes using Markdown:

* Headings (`#`, `##`, `###`)
* Bullet lists
* Code blocks
* Horizontal separators

This makes notes more organized and easier to review later.

---

## Practice

### Downloading Stock Data

Downloaded historical stock price data for:

* FPT (Technology)
* VCB (Banking)
* HPG (Steel)
* MWG (Retail)
* VNM (Consumer Goods)

Example workflow:

```python
from vnstock.api.quote import Quote

q = Quote(symbol='FPT', source='VCI')
print(df['time'].min())
print(df['time'].max())
print(df.shape)

df["time"] = pd.to_datetime(df["time"])

df = df[
    (df["time"] >= "2020-01-01") &
    (df["time"] <= "2025-12-31")
]
df.to_csv(
    "../data/fpt_2020_2025.csv",
    index=False,
    encoding="utf-8-sig"
)

```

### GitHub Workflow

```bash
git add .
git commit -m "Add stock datasets and data collection notebook"
git push origin main
```

---

## Challenges and Solutions

### Problem 1: Downloaded Data Exceeded Desired Date Range

**Issue**

The dataset contained records outside the intended time period.

**Cause**

The downloaded data was not automatically restricted to the exact desired range.

**Solution**

* Convert the time column to datetime format.
* Apply filtering conditions to select only the required dates.

### Problem 2: Learning Git Commands

**Issue**

Some Git commands were unfamiliar.

**Solution**

* Practiced the add → commit → push workflow repeatedly.
* Learned the purpose of each command instead of memorizing them mechanically.

---

## Key Takeaways

Today I realized that:

* Data collection is often followed by data cleaning and validation.
* Understanding data types is crucial when working with dates and time series.
* GitHub is not just a backup tool but also a way to showcase projects professionally.
* Writing a Learning Journal helps reinforce what I learned and identify knowledge gaps.

---

## Real-World Applications

The collected stock datasets can be used for:

* Exploratory Data Analysis (EDA)
* Stock market visualization
* Financial indicator calculation
* Time-series forecasting
* Machine learning projects
* Power BI dashboards

The GitHub workflow can be applied to all future data science projects.

---

##  Next Steps

### Research & Reading

* Read selected research papers.
* Write summaries in the `paper_notes` folder.

### Data Analysis

* Learn Pandas in greater depth.
* Practice data cleaning and transformation.
* Perform EDA on the downloaded stock datasets.

### Programming

* Review Python fundamentals.
* Review SQL fundamentals.
* Load stock data into Python and SQL databases.

### Project Development

* Improve project documentation.
* Create a professional README.
* Continue maintaining a Learning Journal after each study session.

---

##  Reflection

Today was my first complete workflow from collecting data to pushing a project onto GitHub. Although the tasks were relatively basic, they helped me understand how data projects are organized in practice. I also recognized that documenting what I learn is almost as important as writing code because it helps me track progress and build a stronger portfolio over time.

