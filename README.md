# 🍷 Wine Quality Prediction

A machine learning project that predicts red wine quality (score 3–8) from 11 physicochemical properties, with an interactive Streamlit app for exploring the data and making predictions.

## What's inside

| Path | Purpose |
|---|---|
| `notebooks/model_training.ipynb` | Data exploration, preprocessing, model training and comparison |
| `notebooks/model.pkl`, `notebooks/scaler.pkl` | Trained Random Forest model and fitted `StandardScaler` |
| `app.py` | Streamlit app |
| `data/WineQT.csv` | Wine Quality dataset |

## Models

Features are scaled with `StandardScaler`, using an 80/20 train/test split.

| Model | Test accuracy |
|---|---|
| **Random Forest** (used in the app) | **0.70** |
| Logistic Regression | 0.63 |

The rare quality classes (4 and 8) have very few samples, so the model mostly predicts scores 5–7 well.

## Streamlit app

- **Data Exploration**: dataset shape, types and summary statistics
- **Visualisations**: distributions and feature correlations
- **Model Prediction**: enter feature values and get a predicted quality score
- **Model Performance**: accuracy, classification report and confusion matrix

## Run locally

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Tech

Python · pandas · NumPy · scikit-learn · Matplotlib · Seaborn · Streamlit
