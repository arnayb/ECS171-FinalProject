# What Really Drives Airbnb Prices? Testing the Elastic Net on Pricing Data

ECS 171 Final Project: Arnay Bisht, Saket Gupta, Kevin Zhen.

Paper: Zou, H. and Hastie, T. (2005). Regularization and variable selection via the elastic net. Journal of the Royal Statistical Society: Series B, 67(2), 301-320.

## About

The paper says the elastic net keeps correlated features together, while the lasso keeps one and drops the rest. We test this on Airbnb listings, where guests, bedrooms, beds and bathrooms are highly correlated. We compare three models (lasso, ridge and elastic net) and add a stability experiment that the paper did not do.

## Files

- `ECS171FinalCode_Airbnb_Elastic_Net.ipynb`: all the code (cleaning, EDA, features, training, tuning, evaluation, experiments, prediction and the web demo)
- `requirements.txt`: Python packages
- `figures/`: every chart made by the notebook
- `results/`: every result table made by the notebook (CSV and JSON)

## Data

Inside Airbnb (https://insideairbnb.com/get-the-data/), September 2026 listings for New York City, Los Angeles, Chicago and Austin. The notebook downloads them automatically. As a note, the models use NYC only.

## How to run

In Google Colab:
1. File → Open notebook → GitHub, and paste this repo's link.
2. Runtime → Run all. 
3. Section 12 downloads all figures and result tables as zip files.
4. The last cell prints a link to the web demo.

On your own computer:
```
pip install -r requirements.txt
jupyter notebook ECS171FinalCode_Airbnb_Elastic_Net.ipynb
```
Then run all cells.

## Pipeline

| Step | Notebook section | What it does |
|---|---|---|
| 1. Data | 2 | Downloads listings for four cities |
| 2. Cleaning | 3 | Parses prices, removes extreme prices, fills missing values, parses bathrooms and amenities |
| 3. EDA and visualization | 4 | Price distributions, room types, neighborhoods, correlations, amenity bundles |
| 4. Feature engineering | 5 | Log transforms, one-hot encoding, 80/20 split, standardization (152 NYC features) |
| 5. Training and tuning | 6 | Lasso, ridge and elastic net with 10-fold cross-validation |
| 6. Evaluation | 7 | Test RMSE, R², error in dollars, top price drivers |
| 7. Paper simulations | 8 | Grouping effect and rescaling |
| 8. Experiments | 9 and 10 | Small-sample comparison and stability experiment |
| 9. Inference | 11 | Predicts a price for a new listing |
| 10. Web demo | 13 | Gradio app (predict a price, compare lasso and elastic net) |

## Main results (NYC)

| Model | Test RMSE (log $) | Test R² | Features kept |
|---|---|---|---|
| Lasso | 0.414 | 0.735 | 142 / 152 |
| Elastic net | 0.414 | 0.735 | 142 / 152 |
| Ridge | 0.414 | 0.735 | 152 / 152 |

On the full data the three models tie, because cross-validation picks a very small penalty. On small samples, the elastic net keeps the correlated size features more often and picks slightly more stable features (see `results/stability_summary.csv` and the report).

## Scope and limitations

- All models use New York City. The other three cities are used in the data cleaning and EDA.
- Our original plan also included models for each city, tree-based models such as random forests, and 100 resamples per size. After the models tied on the full data, we focused on the small-sample and stability experiments (50 resamples per size), which test the paper's main claim most directly. The rest is future work.
- Prices are listed prices from one day. Model weights show association, not cause.

## Web demo

- Predict a price: pick a room type, guests, bedrooms, bathrooms and amenities to get a predicted nightly price and see what each choice adds or takes away.
- Lasso vs. elastic net: see how often each model keeps the size features when trained on 100 to 2,000 listings, and compare both models on all of the NYC data.

## Team

- Arnay Bisht (team lead): project coordination, data pipeline, feature engineering, experiments (small-sample and stability), paper theory
- Saket Gupta: data preprocessing (price cleaning, amenity parsing), EDA and data visualization, literature review and research, presented the paper background and conclusions
- Kevin Zhen: model development, hyperparameter tuning, evaluation, web demo development and recording

## References

- Zou, H. and Hastie, T. (2005). Regularization and variable selection via the elastic net. JRSS-B, 67(2), 301-320.
- Tibshirani, R. (1996). Regression shrinkage and selection via the lasso. JRSS-B, 58(1), 267-288.
- Hoerl, A. E. and Kennard, R. W. (1970). Ridge regression: Biased estimation for nonorthogonal problems. Technometrics, 12(1), 55-67.
- Inside Airbnb. https://insideairbnb.com
