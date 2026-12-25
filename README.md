# Predicting S&P 500 Stock Moves

Can yesterday's prices tell you whether a stock will close higher than it opened today? This project tests that with two machine learning models and five years of daily S&P 500 data.

**Short answer: not really.** Both models were right about 50% of the time, which is close to a coin flip.

![Python 3](https://img.shields.io/badge/Python-3-blue) ![scikit-learn models](https://img.shields.io/badge/scikit--learn-models-F7931E) ![Pandas data](https://img.shields.io/badge/Pandas-data-150458) ![Jupyter notebook](https://img.shields.io/badge/Jupyter-notebook-F37626)

📄 [Read the full report](https://aidanthepro.github.io/) or open the [notebook](CMSC320Final.ipynb)

## Results

| Model | Accuracy (5-fold cross-validation) |
|---|---|
| Random forest | 50.9% |
| K-nearest neighbors | 50.3% |

This fits what you'd expect. Past prices are public, so any easy pattern in them gets traded away quickly.

## Trying the models as a trading strategy

The chart starts with $100 in one stock (Agilent, ticker A) and compares buying and holding with trading only on days a model predicts a gain.

![Returns of buy and hold, random forest and KNN for one stock](images/strategy_comparison.png)

**The random forest line looks better than it should.** This test covers the same 2013–2018 period the models learned from, including some days they had already seen. With accuracy near 50%, I wouldn't expect it to hold up on new data.

## Exploring the data

**Which stocks grew the most?** NVIDIA led by a wide margin from 2013 to 2018.

![Top 20 stocks by growth, 2013 to 2018](images/top_growth.png)

**Which stocks move together?** Banks do. Bank of America, Citigroup, JPMorgan and Morgan Stanley stand out in red.

![Correlation of daily returns for the 30 most-traded stocks](images/correlation_heatmap.png)

## How it works

1. **Clean:** standardize column names and types, fix swapped high and low prices, and drop bad dates.
2. **Build features:** use 10 inputs from earlier days only, so the models never see the answer. They are the previous day's open, close, high, low and volume, plus five log returns.
3. **Train:** fit a random forest and a KNN model with scikit-learn, and score both with 5-fold cross-validation.
4. **Compare:** turn the predictions into a simple trading strategy and plot it against buy and hold.

## Run it

Open [CMSC320Final.ipynb](CMSC320Final.ipynb) in [Google Colab](https://colab.research.google.com/) or Jupyter and run the cells in order. The notebook downloads its data from Kaggle.

## Next steps

- Test on 2018–2023 data. The notebook loads a later dataset, but the models aren't scored on it yet.
- Add inputs beyond price, such as earnings dates or news.

## Credits

A five-person team project for CMSC320 (Introduction to Data Science) at the University of Maryland, Fall 2025. I built the KNN model, the growth chart, and the log-return features.

Data: [S&P 500 stock data](https://www.kaggle.com/datasets/camnugent/sandp500) and [Yahoo Finance 2018–2023](https://www.kaggle.com/datasets/suruchiarora/yahoo-finance-dataset-2018-2023), both from Kaggle.
