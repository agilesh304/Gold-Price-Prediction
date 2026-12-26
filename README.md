# Gold Price Prediction

A random forest that estimates the price of GLD, a gold fund, from the S&P 500, oil, silver and the euro–dollar rate.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/gold-dark.webp">
  <img src="images/gold-light.webp" width="640" alt="Actual GLD price as a line and the model's predictions as dots, 2008 to 2018. The dots follow the line closely.">
</picture>

**Test R² 0.989**, with an average miss of $1.32 on 458 days the model had not seen.

Test days were picked at random from the same years as the training days, so this shows how well the model fits. It is not a forecast of future prices.

## How it works

1. **Data:** 2,290 trading days from January 2008 to May 2018, with no missing values.
2. **Explore:** silver moves with gold most closely (correlation 0.87). The others have little direct link.
3. **Train:** `RandomForestRegressor` with 100 trees on 80% of the rows.
4. **Test:** R² on the remaining 20%, then actual against predicted prices.

## Run it

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
jupyter notebook "Gold Price Prediction.ipynb"
```

The data is in `gld_price_data.csv`.

Made during the Microsoft internship with Edunet Foundation and AICTE, April to May 2025.

[See it on my portfolio](https://agilesh-portfolio.pages.dev/#ml-lab)
