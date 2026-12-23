# Medical Charges Prediction

Predicting patients' medical charges with Linear Regression and Random Forest.

## Overview

This supervised regression project estimates medical charges from patient demographics and lifestyle factors.

## Dataset

1,335 records. The features used are `age`, `sex`, `bmi`, `children`, `smoker` and `region`, and the target is `charges`.

The file also has clinical and provider columns. These are excluded because several appear to be tied directly to `charges` (for example, each procedure falls within a fixed price band), which leaks the answer into the model.

## Workflow

1. **Encoding:** one-hot encoded `sex`, `smoker` and `region`.
2. **Data splitting:** 70% training and 30% testing (`random_state=42`).
3. **Modeling:** trained Linear Regression and Random Forest (100 trees, `random_state=42`).
4. **Evaluation:** compared RMSE and R² on the test set.

## Results

| Model | RMSE | R² |
|---|---|---|
| Linear Regression | 6,449.89 | 0.725 |
| **Random Forest** | **5,461.49** | **0.803** |

## Key Insights

- Smoking is the strongest predictor: about 62% of Random Forest importance and the largest linear coefficient.
- BMI (about 21%) and age (about 13%) come next.
- Random Forest beats Linear Regression (R² 0.803 vs 0.725), which suggests non-linear effects or interactions.

## Limitations

- The dataset is small, and results come from a single train/test split.
- The model has not been validated for real medical or insurance decisions.

## Tech Stack

Python, NumPy, pandas, scikit-learn, Jupyter Notebook

## Getting Started

```bash
git clone https://github.com/omayr-yehia/medical-charges-prediction.git
cd medical-charges-prediction
pip install -r requirements.txt
jupyter notebook model.ipynb
```

## Author

**Omayr Yehia Ahmad** · [GitHub](https://github.com/omayr-yehia)
