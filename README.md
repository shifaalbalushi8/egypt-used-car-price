# Used Car Price Prediction in Egypt

This project predicts the advertised price of used cars in Egypt (in EGP). It was made for COMP 30044 Mining and Predictive Analytics, Middle East College, and follows the CRISP-DM process.

## Dataset

- Source: [Egyptian Used Cars Dataset on Kaggle](https://www.kaggle.com/datasets/ziadmahran/egypt-used-cars)
- Size: 35,394 rows and 15 columns
- Target: `price`

The CSV file is not stored in this repository. Download it from Kaggle.

## Steps

1. Load and explore the data (graphs, Pearson correlation, p-values)
2. Remove columns that are not useful, duplicates and outliers
3. Fill unknown body types, encode text columns and scale the features
4. Train Linear Regression and Random Forest (80% train, 20% test)
5. Tune the Random Forest with RandomizedSearchCV
6. Compare the models with MAE, RMSE and R²
7. Predict a price with a simple app

## Results

| Model | MAE (EGP) | RMSE (EGP) | R² |
| --- | --- | --- | --- |
| Linear Regression | 558,187 | 1,089,233 | 0.336 |
| Random Forest (default) | 133,036 | 359,528 | 0.928 |
| **Random Forest (tuned)** | **132,475** | **357,434** | **0.929** |

## How to run

1. Open `used_car_price_prediction.ipynb` in Kaggle.
2. Click **Add Input** and add the dataset above.
3. Click **Run All**.
4. In the app near the end, choose a car and click **Predict price**.

Libraries: pandas, numpy, matplotlib, seaborn, scipy, scikit-learn (1.4 or newer), ipywidgets.

## Use of AI

Claude (Anthropic) helped to write and improve the code. The last two code cells show the results of the initial and refined prompts.
