# Refinery Wastewater Treatment Effluent Quality Predictor

## What this project does
BOD laboratory analyses take 4 to 24 hours. During that time, dosing decisions are made
on the previous result. If the load has changed significantly, the effluent can violate
FEPA limits before the lab result arrives.

This multi-output XGBoost model predicts final effluent BOD, COD, and TSS in real time
from influent quality and process parameters.

## Results
BOD MAE = 3.1 mg/L. COD MAE = 7.8 mg/L. TSS MAE = 4.3 mg/L.
All R2 > 0.90. SRT and HRT are the strongest predictors.

## Tech stack
Python 3.10, XGBoost 2.0, scikit-learn, Pandas, Matplotlib, MLflow

## How to run
```
conda activate mlenv
pip install xgboost scikit-learn pandas matplotlib mlflow
python main.py
```

## FEPA compliance integration
df['BOD_compliant'] = df['BOD_out_pred'] < 30  # FEPA limit
When the flag turns False, alert the dosing system to increase flocculant or aeration.

## Dataset
3500 synthetic samples from activated sludge process equations.
Inputs: BOD_in, COD_in, TSS_in, pH, HRT (6-24 hr), SRT (5-20 days), temperature.

## Author
Joshua Alagoa
