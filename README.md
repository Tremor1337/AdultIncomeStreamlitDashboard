# Adult Income Streamlit Dashboard

An interactive Streamlit dashboard for exploring binary income classification models trained on Adult Census-style features. It supports single-record prediction, batch CSV scoring, configurable decision thresholds, review bands, model selection, and local SHAP explanations.

## Features

- Preset demographic/work-history profiles for quick exploration
- Multiple Logistic Regression, Random Forest, and XGBoost pipelines
- Sensitive-feature-aware model selection, including a no-sensitive-feature champion model
- Adjustable positive threshold and review band
- Batch CSV scoring with downloadable predictions
- Local SHAP explainability for an individual prediction
- CPU-safe XGBoost loading configuration

## Run locally

```bash
python -m pip install -r requirements.txt
streamlit run app.py
```

The app expects compatible `.pkl` pipelines in `models/`. The largest experimental Random Forest artifact is excluded because it exceeds GitHub's regular file-size limit; the smaller pipelines included here are suitable for local exploration.

## Responsible use

Income predictions can encode historical and societal bias. Use this dashboard for education and model analysis only—not for employment, lending, benefits, or other high-impact decisions. Review sensitive-feature handling, calibration, and fairness metrics before any real-world use, and do not upload personal data.

## Author

Redwan Ibney Hasan
