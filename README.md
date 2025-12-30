# Trader Behavior and Market Sentiment Analysis

This project analyzes the relationship between trader behavior (specifically for Bitcoin trades) and the broader market sentiment, as measured by the Fear & Greed Index.

## Analysis Summary

The analysis explores the relationship between trading activity (profitability, win rate, volume) and the overall market sentiment. The key insight is that for the traders in this dataset, the most profitable periods and highest win rates occurred during times of **Fear**, while periods of **Extreme Greed** were, on average, unprofitable.

This supports the classic investment aphorism, "Be fearful when others are greedy, and greedy when others are fearful."

For a detailed breakdown of the findings, please see the **[Analysis Report](ds_report.md)**.

## Files in this Project

*   `Trader_Sentiment_Analysis.ipynb`: The main Jupyter Notebook containing the Python code for the analysis.
*   `ds_report.md`: A detailed report summarizing the methodology and key findings of the analysis.
*   `csv_files/`: This directory contains the required datasets.
    *   `fear_greed_index.csv`: Historical data for the Fear & Greed Index.
    *   `historical_data.csv`: Transactional trading data.
*   `README.md`: This file.

## Setup

1.  Place the `fear_greed_index.csv` and `historical_data.csv` files in the `csv_files` directory.
2.  Run the `Trader_Sentiment_Analysis.ipynb` notebook to perform the analysis.

## How to Use

1.  Follow the setup instructions above.
2.  Execute the cells in the `Trader_Sentiment_Analysis.ipynb` notebook sequentially.
3.  Review the generated plots and dataframes within the notebook.
4.  For a consolidated summary of the conclusions, read the `ds_report.md` file.
