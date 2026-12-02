# Quant Finance

My coursework for two quantitative finance courses at IIT Mandi. Each course has its own folder with a README, and each assignment folder holds the question paper, the Python code, the generated outputs and a report.

| Folder | Course | What's inside |
|---|---|---|
| [Quant-Finance-Theory-Assignments](Quant-Finance-Theory-Assignments) | MA-546: Introduction to Quantitative Finance | Indian markets: NIFTY 50 concentration over 10 years, a Gold vs Crude Oil correlation study, sector market-cap and volume analysis, support/resistance and chart-pattern detection, and a backtested rule-based strategy |
| [Quant-Finance-Lab-Assignments](Quant-Finance-Lab-Assignments) | MA-653: Computational Finance Modelling | The Spanish IBEX 35: a 15-year constituent and price database adjusted for splits and dividends, return statistics and normality tests, correlations, genetic-algorithm optimisation, efficient frontiers with cardinality constraints, and out-of-sample portfolio comparisons |

## Running the code

```bash
pip install pandas numpy scipy matplotlib yfinance openpyxl
cd Quant-Finance-Theory-Assignments && python Assignment-1/Q1.py
```

See each folder's README for the scripts behind every question.

## License

MIT. See [LICENSE](LICENSE). The two course folders also carry their own copies.
