<<<<<<< HEAD

# ds_akash - Data Science Assignment Report

## Overview
This report details an exploratory data analysis focused on understanding the relationship between trader behavior (profitability, risk, volume, leverage) and market sentiment (Fear vs Greed).

## Project Structure
- `ds_akash/csv_files/`: Contains raw and cleaned CSV data, including `raw_historical_data.csv`, `raw_fear_greed_index.csv`, `cleaned_trades.csv`, `daily_sentiment.csv`, `daily_metrics_merged.csv`, `account_daily_metrics.csv`, and `rolling_7day.csv`.
- `ds_akash/outputs/`: Stores generated plots in PNG format.
- `ds_akash/ds_report.pdf`: The final PDF report summarizing the analysis.

## Data Loading and Preparation
- **Trades Data**: Loaded from `historical_data.csv`, processed to extract `timestamp_dt`, `side_norm`, `closedPnL_num`, `size_num`, and `leverage_num`.
- **Fear/Greed Index Data**: Loaded from `fear_greed_index.csv`, processed to create `daily_sentiment` with a `sentiment_bin` (0=Fear, 1=Greed) based on the 'value' column.
- **Daily Metrics**: `merged` DataFrame combines daily aggregated trade data (n_trades, total_volume, total_closed_pnl, etc.) with `daily_sentiment`.
- **Per-Account Metrics**: `acct` DataFrame aggregates per-account daily performance and merges with `daily_sentiment`.

## Exploratory Data Analysis & Visualizations
Three key plots were generated and saved:
1.  **Daily closedPnL vs Fear/Greed binary (time series)**: Visualizes the trend of total daily PnL against the daily sentiment bin.
2.  **Per-account PnL distribution by sentiment**: A box plot showing the distribution of per-account total PnL during 'fear' vs. 'greed' days.
3.  **Correlation matrix (daily metrics + sentiment)**: A heatmap illustrating the correlations between various daily trading metrics and the sentiment bin.

## Statistical Tests & Signals
- A t-test was performed to compare `total_closed_pnl` between 'greed' and 'fear' days. The result (t= -1.137, p= 0.259) suggests no statistically significant difference at common alpha levels.
- A 7-day rolling average of PnL and sentiment was computed to observe smoothed trends.

## Summary and Conclusion
- All data loading, cleaning, merging, and plotting steps were successfully executed and issues with `KeyError` and `AttributeError` were resolved.
- The analysis pipeline is robust, now incorporating actual sentiment data to explore its impact on trading performance.
- The generated PDF report (`ds_report.pdf`) consolidates key findings and visualizations, offering a comprehensive overview of the analysis.

Further analysis could involve exploring different sentiment binning strategies, incorporating other market indicators, or building predictive models based on these features.
=======
# DS_akash_u_k_TRADE_ANALYSIS
>>>>>>> c8168c3040e915077c8ab226b9a574319e28b5ef
