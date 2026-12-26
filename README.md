# FireForest: Forest-Fire Brightness Estimation for Türkiye

An end-to-end machine-learning pipeline on NASA satellite fire detections over Türkiye (2000–2021). The models predict the **brightness temperature** of a detected fire pixel from its location, detection confidence, the 31 µm channel brightness (`bright_t31`) and the **fire radiative power** (`frp`).

## Dataset

NASA FIRMS **MODIS Collection 6.1** fire archive for Türkiye, 2000–2021 (`2000-2021 SINGLE TURKEY FIRE_M-C61_214067.csv`, 211 309 detections). The archive can be requested from [NASA FIRMS](https://firms.modaps.eosdis.nasa.gov/download/).

The dataset is **not included** in this repository. Place the CSV under `data/`.

## Methods

- Exploratory analysis of fire activity (temporal and spatial distributions, treemaps)
- Outlier removal for `frp` with the IQR rule and selection of numeric predictors
- Regression models: Linear Regression, Random Forest, XGBoost, LightGBM, CatBoost and a Keras neural network
- Evaluation: MAE, MSE / RMSE and R², with a model comparison chart

## How to run

```bash
pip install numpy pandas matplotlib seaborn squarify scikit-learn xgboost lightgbm catboost tensorflow jupyter
jupyter notebook FireForest.ipynb
```
