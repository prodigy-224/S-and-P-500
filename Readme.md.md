# S&P 500 Stock Market Performance & Business Intelligence Dashboard



## 1. Project overview

This project analyses historical daily stock-price data for 505 stock
symbols over the 2014--2017 period.

The work focuses on preparing and validating the dataset, engineering
analytical features, investigating historical stock performance,
comparing selected stocks, and presenting the results through an
interactive four-page dashboard built with Plotly and Dash.

The intended users are financial researchers, market analysts and other
stakeholders who need to explore historical stock-price movements,
compare selected companies, and understand differences in returns,
volatility and trading activity.



## 2. Business problem

Reviewing hundreds of stock symbols across several years can make it
difficult to identify meaningful patterns and compare companies
consistently. Looking only at share prices can also lead to misleading
conclusions: a higher nominal share price does not necessarily mean a
stronger investment return, and share volume is not the same as monetary
trading value.

This project provides a structured analytical workflow and interactive
dashboard to help users:

-   explore historical stock prices and trading activity;
-   compare the performance of selected stocks using percentage returns;
-   examine daily return variability as a measure of historical
    volatility;
-   investigate price and volume trends over time; and
-   use validated metrics and visualisations to support further
    research.

## 3. Project objectives

1.  Inspect and validate the supplied historical stock dataset.
2.  Prepare the data for analysis while documenting data-quality issues
    and treatment decisions.
3.  Create useful time-based and financial features.
4.  Analyse historical closing prices, percentage returns, volatility
    and trading volume.
5.  Compare at least five selected stocks using consistent measures.
6.  Build an interactive dashboard with filters for stock symbols and
    years.
7.  Communicate evidence-based findings, recommendations and
    limitations.

## 4. Dataset

**File:** `S&P 500 Stock Prices 2014-2017.csv`

The source dataset contains daily observations for individual stock
symbols.

  Attribute                Description
  ------------------------ --------------------------
  Records                  497,472
  Columns                  7
  Unique symbols           505
  Distinct trading dates   1,007
  Date coverage            2014-01-02 to 2017-12-29
  Frequency                Daily stock observations

### Dataset fields

  Column     Description
  ---------- ------------------------------------------------
  `symbol`   Stock ticker symbol
  `date`     Date of the stock observation
  `open`     Opening price for the trading day
  `high`     Highest recorded price during the trading day
  `low`      Lowest recorded price during the trading day
  `close`    Closing price for the trading day
  `volume`   Number of shares traded during the trading day



## 5. Tools and technologies

### Notebook analysis

-   Python
-   Jupyter Notebook
-   Pandas
-   NumPy
-   Matplotlib
-   Seaborn
-   Plotly
-   Dash





## 6. Methodology

The analysis follows these main stages.

### 6.1 Data loading and inspection

The CSV is loaded into a Pandas DataFrame. The notebook examines:

-   dataset dimensions and column names;
-   data types and descriptive statistics;
-   unique stock symbols;
-   date coverage and number of distinct trading dates;
-   missing values;
-   duplicate records and duplicate stock-date observations;
-   zero-volume records; and
-   symbols with incomplete trading histories.

### 6.2 Data preparation and quality decisions

The date field is converted to a date format, and year and month fields
are extracted for time-based analysis. Records are sorted by stock
symbol and date before calculating stock-level changes.

Missing values are identified in the `open`, `high` and `low`
fields, and checks zero-volume observations. Missing OHLC values are
retained rather than automatically replaced with zero. This preserves
available closing-price observations for closing-price and return
analysis; some OHLC visualisations may consequently contain gaps.

No duplicate records and identifies 26 symbols with fewer than the full 1,007 trading dates.

### 6.3 Feature engineering

The following fields are created separately for each stock
symbol:

  -----------------------------------------------------------------------
  Feature                             Method
  ----------------------------------- -----------------------------------
  `year`                              Year extracted from `date`

  `month`                             Month extracted from `date`

  `daily_price_change`                Difference between consecutive
                                      closing prices

  `daily_pct_return`                  Percentage change between
                                      consecutive closing prices

  `daily_range`                       `high - low`

  `ma_20`                             20-observation rolling mean of
                                      closing price

  `ma_50`                             50-observation rolling mean of
                                      closing price
  -----------------------------------------------------------------------

The daily percentage return is calculated as:

``` python
daily_pct_return = close.pct_change() * 100
```

The calculations are grouped by ticker and ordered chronologically so
that one stock's values do not flow into another stock's calculations.

### 6.4 Historical and comparative analysis

The following is investigated:

-   highest and lowest closing prices by symbol;
-   strongest and weakest cumulative percentage returns;
-   historical volatility, measured as the standard deviation of daily
    percentage returns;
-   trading-volume patterns;
-   annual average closing prices;
-   largest daily price increases and decreases; and
-   comparative performance of five selected stocks.

The selected comparison set is:

`AAPL`, `NVDA`, `BAC`, `NFLX` and `CHK`.

The comparison includes closing-price trends, cumulative percentage
returns, daily-return volatility, average daily volume, price extremes
and moving-average information.

### 6.5 Dashboard development

The final interactive dashboard presents the analysis in four pages:

1.  **Market Overview** -- high-level dataset and market KPIs, top
    gainer and monthly average closing-price view.
2.  **Stock Price Performance** -- selected-stock price movement, price
    extremes, daily changes and moving averages, with symbol and year
    filters.
3.  **Returns & Volatility** -- daily percentage returns and return
    statistics for a selected stock, with filters.
4.  **Trading Volume Analysis** -- total, average and peak trading
    volume and monthly volume patterns for a selected stock.



## 7. Key findings

The  analysis reports the following historical results:

-   NVDA recorded the strongest cumulative price return in the
    full-symbol analysis at approximately **+1,120.05%**.
-   Other strong performers included AVGO (+387.94%), EA (+360.18%),
    ALGN (+290.08%) and NFLX (+270.35%).
-   CHK recorded approximately **-85.12%**, among the weakest cumulative
    returns in the dataset.
-   In the selected five-stock comparison, cumulative returns were
    approximately NVDA +1,120.05%, NFLX +270.35%, AAPL +114.17%, BAC
    +83.35% and CHK -85.12%.
-   Among those five selected stocks, CHK had the highest daily-return
    volatility (approximately 4.55%), while AAPL had the lowest
    (approximately 1.43%).
-   BAC had the highest average daily share volume in the selected
    comparison (approximately 89.36 million shares), followed by AAPL
    (45.17 million), CHK (27.89 million), NFLX (14.37 million) and NVDA
    (10.76 million).



## 8. Business recommendations

Based on the historical findings, the project proposes that financial
research teams:

1.  **Prioritise further fundamental research on historically strong
    performers.** Use the high historical returns identified in the
    analysis to shortlist companies for deeper review of revenue,
    profitability, competitive position, valuation and other
    fundamentals. Historical returns alone should not trigger an
    investment decision.
2.  **Assess historical return and volatility together.** Include
    variability of daily returns when comparing stocks so that
    decision-makers can consider the level of historical price
    fluctuation alongside performance.
3.  **Investigate sustained underperformance before considering
    exposure.** Review the business and industry factors that may help
    explain the weak historical performance of stocks such as CHK and
    other major decliners.
4.  **Use trading activity as supporting context.** Consider volume
    patterns when studying market participation and potential liquidity,
    while recognising that share volume is not dollar turnover or
    company revenue.
5.  **Expand the evidence base for investment research.** Combine
    price-based analysis with financial statements, valuation measures,
    corporate-action information and more recent market data before
    reaching investment conclusions.



