# Agriculture Raw Material Analysis

## About the Project

In this project I did an exploratory data analysis (EDA) on monthly prices of 12 agricultural raw materials from 1990 to 2020. I chose this dataset because commodity prices affect a lot of industries, from clothing to furniture, and I wanted to see how these prices actually behaved over 30 years.

The main questions I wanted to answer were:

* Which commodities grew the most and which ones fell?
* Which commodities are the riskiest, meaning their prices swing the most?
* Do these commodity prices move together or independently?
* When did most commodities hit their highest and lowest prices?

## Dataset

The dataset is from Kaggle and is saved as `agricultural_raw_material.csv`.

* 361 rows of monthly data, from April 1990 to April 2020
* 25 columns: the month, plus a price column and a % change column for each commodity
* Commodities covered: coarse wool, fine wool, copra, cotton, hard log, hard sawnwood, hide, plywood, rubber, softlog, soft sawnwood and wood pulp

## Requirements

To run this project you need:

* Python 3
* Jupyter Notebook (or a Kaggle notebook)
* The libraries below, which you can install with:

```
pip install pandas matplotlib seaborn jupyter
```

## Tools and Technologies

* **Python** for the whole analysis
* **pandas** for loading, cleaning and analysing the data
* **matplotlib** for line charts and bar charts
* **seaborn** for the correlation heatmaps
* **Jupyter Notebook / Kaggle** to write and run the code
* **GitHub** to share the project

## Process

### 1. Data Cleaning

The data was fairly clean, but it still needed some work before I could analyse it:

* Changed the column names to lowercase with underscores so they were easier to use
* Converted the month column (like "Apr 90") into proper dates
* Removed the commas from prices like "1,071.63" and converted them to numbers
* Dropped the original % change columns, because I calculated the returns myself from the prices
* Checked for exact duplicate rows and removed them (there were none)
* Checked that no month was missing in the series (none were)
* Checked for zero or negative prices (none found)

Some commodities had missing values, but they were all at the end of the data. Coarse wool, fine wool, hide, softlog and both sawnwoods stop in June 2017, and copra stops in June 2018. I decided not to fill these in, because filling three years of prices would basically be making up data.

While checking the data I also noticed that wood pulp stays at exactly 875 for its last 72 months, which looks like a repeated value in the source data.

### 2. Analysis

After cleaning, I worked through these steps:

* **Price trends:** calculated the first price, last price and total growth for each commodity. For the trend chart I converted each price into an index starting at 100, because the prices are on very different scales.
* **Risk and return:** calculated average monthly return, volatility (standard deviation of returns), best and worst month, and how many months went up or down.
* **Descriptive statistics:** used the coefficient of variation (CV) to compare how much each price varies compared to its average.
* **Highest and lowest prices:** found when each commodity hit its peak and its low.
* **Correlation:** first checked the correlation between prices, and then between monthly returns to see if the relationship actually holds month to month.
* **12 month moving average:** used on copra to smooth out short term swings and see the trend more clearly.

## Insights

* Copra grew the most, by about 164%, followed by coarse wool at about 121%.
* Hide and cotton were the only commodities that fell, by about 32% and 23%.
* Copra also had the best average monthly return, so it was the strongest performer overall.
* Soft sawnwood, copra and rubber were the most volatile, while plywood and hard sawnwood were the most stable at around 3.3% monthly volatility.
* Rubber had the highest variation relative to its average price (CV about 61%), and soft sawnwood had the lowest (under 12%).
* Six commodities peaked in 2011 or 2012, which lines up with the big commodity price spike around that time. Hard log, plywood and softlog peaked much earlier, in 1993.
* Most of the lowest prices happened in the late 1990s and early 2000s.
* The correlation result surprised me the most. Prices look strongly correlated, for example 0.89 between coarse and fine wool. But when I looked at monthly returns, most correlations dropped close to zero. Only coarse and fine wool, and hard log and plywood, still moved together (around 0.6). This means a lot of the price correlation is just all commodities rising over time.

## Recommendations

Based on what I found:

* Businesses using copra, rubber or soft sawnwood should plan for big price swings, for example with fixed price contracts.
* Plywood and hard sawnwood were the most stable, so they're easier to budget for.
* Buying a mix of commodities can lower risk, since most of them don't move together month to month (but the two wools do).
* Very high prices like the 2011 peaks didn't last, so it's risky to plan around them.

Things I'd improve in this project:

* Find the units for each commodity so prices can be compared properly
* Find more complete data for the series that end in 2017 and 2018
* Check why wood pulp stays flat for so long
* Adjust prices for inflation
* Try some simple forecasting

## How to Run

1. Clone or download this repository.
2. Install the libraries listed under Requirements.
3. Open `EDA_Agriculture_Raw_Material_Analysis.ipynb` in Jupyter Notebook.
4. In the first code cell, make sure the path in `pd.read_csv()` points to `agricultural_raw_material.csv`.
5. Run all the cells from top to bottom.

## Author

**Manisha Mali**

LinkedIn: [linkedin.com/in/manisha-mali-970b44129](https://www.linkedin.com/in/manisha-mali-970b44129/)
