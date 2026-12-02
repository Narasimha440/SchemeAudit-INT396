# Raw CSV preprocessing and anomaly analysis

The backend now expects raw project rows at `POST /api/analyze`. It applies the fitted `StandardScaler` and `OneHotEncoder` pipeline, then returns every row with the consensus label, each model's flag, model scores, and selected original project fields.

## Required raw feature columns

Numeric fields:

`mp_allocated_limit_inr`, `project_age_days`, `sanctioned_amount_inr`, `funds_released_inr`, `funds_utilized_inr`, `unspent_balance_inr`, `utilization_pct_of_sanction`, `utilization_pct_of_release`, `completion_pct`, `days_since_last_release`, `vendor_concentration_pct`, `contractor_projects_in_constituency_12m`, `same_vendor_project_share_12m_pct`, `project_cost_vs_category_median_multiple`, `sanction_to_release_days`, `quarter_end_release_flag`, `sanction_year`, `sanction_month`.

Categorical fields: `state`, `project_category`, `procurement_method`.

Optional display metadata: `project_id`, `project_title`, `district`, `constituency`, `mp_name`. The API also returns amounts and completion fields from the raw input for the dashboard table.

## Fit and save the pipeline

Use raw training data with all required feature columns. The training script fits the scaler and encoder on the training split, saves `models/preprocessor.joblib`, transforms the data, retrains the four models, and saves the matching model artifacts and feature names:

```powershell
python train.py --data path\to\raw_funds.csv
```

Do not use `SchemeAudit_Preprocessed_Unlabelled.csv` as the raw upload. It is already encoded and scaled, so it cannot be transformed consistently by the saved raw-input pipeline. Retraining writes updated model artifacts under `models/`.

## Endpoint contract

Send a raw CSV as multipart field `file` to `POST /api/analyze` with the `X-API-Key` header. Each result has `metadata`, `votes` keyed by model name, `flag_count`, `is_anomaly`, `label` (`Anomaly` or `Non-anomaly`), `scores`, and model-based `explanations` when a reference vector is available. Explanations estimate field impact by replacing one input field with the training reference profile and rescoring; they are not causal findings. Overall anomaly classification uses at least two model flags; a single-model `/api/predict/{model}` response uses that model's individual flag.

## Render deployment

This repository root contains `app/`, `models/`, `requirements.txt`, and `train.py`; leave Render's Root Directory empty (repository root). Use build command `pip install -r requirements.txt` and start command `uvicorn app.main:app --host 0.0.0.0 --port $PORT`. Set `PYTHON_VERSION=3.11.11`, `API_KEY`, and `FRONTEND_ORIGIN=https://schemeaudit.vercel.app` in the Render service environment. Additional allowed origins can be set as a comma-separated `FRONTEND_ORIGINS` value. The Python and ML package pins must match the environment used to create the saved model files.
