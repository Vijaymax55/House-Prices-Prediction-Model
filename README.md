# House Prices Prediction

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Vijaymax55/House-Prices-Prediction-Model/blob/main/house_prices.ipynb)

**Predict house sale prices in Ames, Iowa from 79 features of each home.**

Built for the Kaggle competition [House Prices: Advanced Regression Techniques](https://www.kaggle.com/competitions/house-prices-advanced-regression-techniques).

- Author: [Vijay Prakash](https://github.com/Vijaymax55)

## Results

5-fold cross-validation on the 1,460 training houses. The score is the competition metric, RMSE of log price, so lower is better.

| Model | CV RMSE |
|---|---|
| Baseline (always predicts the mean) | 0.4000 |
| Ridge regression | 0.1456 |
| **Gradient boosting** | **0.1202** |

Half of the gradient boosting predictions are within 5.6% of the actual price. An earlier version of this project scored 0.12173 in the competition.

## How it works

1. Explore prices, correlations and missing values
2. Add features: total area, bathrooms, house age and years since remodel
3. Fill gaps, scale and encode inside a pipeline, so no information leaks between folds
4. Compare models with cross-validation
5. Predict the 1,459 test houses and save `submission.csv`

## Run it

Click the Colab badge, then **Runtime > Run all**. Or run it on your computer:

```bash
git clone https://github.com/Vijaymax55/House-Prices-Prediction-Model.git
cd House-Prices-Prediction-Model
pip install -r requirements.txt
jupyter notebook house_prices.ipynb
```

## Files

| File | Contents |
|---|---|
| `house_prices.ipynb` | The full analysis, with outputs |
| `train.csv`, `test.csv` | Competition data |
| `data_description.txt` | What each column means |
| `sample_submission.csv` | Kaggle's example submission |
| `submission_regression1.csv`, `submission_regression2.csv` | Earlier submissions |

## Credit

The Ames Housing dataset was compiled by Dean De Cock for use in data science education.
