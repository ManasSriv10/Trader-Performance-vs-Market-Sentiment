# Trader Behavior Analysis Using Market Sentiment

## Overview

This project analyzes the relationship between trader behavior and market sentiment using historical trading data and the Fear & Greed Index. The objective is to understand how sentiment influences profitability, risk-taking behavior, and trading decisions.

## Dataset

1. Historical Trader Data

   * Trade-level transaction records
   * Position information
   * PnL and trade size metrics

2. Fear & Greed Index Data

   * Daily market sentiment classification
   * Sentiment values ranging from Fear to Greed

## Project Objectives

* Analyze trader performance across different sentiment regimes.
* Study behavioral changes in trading activity, leverage, and position sizing.
* Segment traders based on trading characteristics.
* Generate actionable trading recommendations.
* Build a simple predictive model for trade profitability.

## Methodology

1. Data Cleaning and Preparation

   * Removed duplicates and checked missing values.
   * Converted timestamps into daily dates.
   * Merged sentiment and trade datasets on date.

2. Feature Engineering

   * Daily PnL
   * Win Rate
   * Average Trade Size
   * Long/Short Ratio
   * Leverage Proxy

3. Behavioral Analysis

   * Fear vs Greed performance comparison.
   * Trade frequency and risk-taking analysis.
   * Trader segmentation.

4. Predictive Modeling

   * Random Forest classifier used to predict profitable trades.

## How to Run

### Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### Execute Notebook

Open:

```bash
Trader_Behavior_Analysis.ipynb
```

Run all cells sequentially.

## Project Structure

├── data/
│   ├── historical_data.csv
│   └── fear_greed_index.csv
│
├── notebooks/
│   └── Trader_Behavior_Analysis.ipynb
│
├── outputs/
│   ├── charts/
│   └── tables/
│
└── README.md

## Key Deliverables

* Data Cleaning & Preparation
* Sentiment-Based Analysis
* Trader Segmentation
* Actionable Recommendations
* Predictive Model
