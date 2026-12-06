# What Really Drives Airbnb Prices? Testing the Elastic Net on Pricing Data

ECS 171 Final Project. Arnay Bisht, Saket Gupta, Kevin Zhen.

Paper: Zou, H. and Hastie, T. (2005). Regularization and variable selection via the elastic net. Journal of the Royal Statistical Society: Series B, 67(2), 301-320.

## About

The paper says the elastic net keeps correlated features together, while the lasso keeps one and drops the rest. We test this on Airbnb listings, where guests, bedrooms, beds and bathrooms are highly correlated. We compare three models (lasso, ridge and elastic net) and add a stability experiment that the paper did not do.

## Files

- `ECS171FinalCode_Airbnb_Elastic_Net.ipynb`: all the code (cleaning, EDA, features, training, tuning, evaluation, experiments, prediction and the web demo)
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

## Notebook sections

1. Setup
2. Download the data
3. Clean the data
4. Explore the data (EDA)
5. Build features
6. Train and tune the models (10-fold cross-validation)
7. Evaluate and compare the models
8. Paper simulations (grouping effect and rescaling)
9. Small-sample comparison
10. Stability experiment
11. Predict a price
12. Save results
13. Web demo

## Main results (NYC)

| | |
|---|---|
| Listings (all four cities) | 93,505 raw, 71,908 after cleaning |
| NYC listings and features | 19,088 listings, 152 features |
| Test RMSE (log price) | 0.414 for lasso, elastic net and ridge |
| Test R² | 0.735 for all three |
| Features kept (lasso and elastic net) | 142 of 152 |
| Top price drivers | minimum nights (−), number of amenities (+), shared bathroom (−), private room (−), guests (+) |

With all the NYC data, the three models tie. Cross-validation picks a very small penalty, so the elastic net's grouping effect barely matters.

With small samples, the elastic net keeps the correlated size features more often. In the fair stability test (both models keep exactly 20 features, 50 runs per size):

| Training listings | Jaccard (lasso / elastic net) | Size features kept, of 4 (lasso / elastic net) | Test RMSE (lasso / elastic net) |
|---|---|---|---|
| 100 | 0.239 / 0.255 | 2.16 / 2.30 | 0.535 / 0.542 |
| 200 | 0.342 / 0.373 | 2.32 / 2.50 | 0.515 / 0.523 |
| 500 | 0.462 / 0.491 | 2.26 / 2.46 | 0.502 / 0.510 |
| 2,000 | 0.750 / 0.746 | 2.42 / 2.60 | 0.494 / 0.500 |

The elastic net picks slightly more similar features from run to run (up to 500 listings) and keeps more of the correlated size features, at a small cost in error.

To reproduce: run the notebook. All settings (price range, 80/20 split with seed 42, 10-fold CV, penalty grids) are in the code, and every table is saved to `results/`.

## Scope and limitations

- All models use New York City. The other three cities are used in the data cleaning and EDA.
- Our original plan also included separate models for each city, tree-based models such as random forests, and 100 resamples per sample size. After the models tied on the full NYC data, we focused on the small-sample and stability experiments (50 resamples per size), since they test the paper's main claim most directly. Extending them to all four cities is future work.
- Prices are listed prices from one day, not what guests actually paid.
- Amenities are reported by hosts, so some may be missing.
- Model weights show association, not cause.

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
