# ZENVA — AI Customer Churn Prediction Platform

ZENVA is a web-based customer churn analysis and prediction project. It combines a React frontend, a FastAPI backend, a saved machine-learning pipeline, and a database-backed prediction history.

## Dashboard Preview

![ZENVA Dashboard](./image%283%29.webp)

## Features

- **Customer churn prediction:** accepts customer attributes and returns a prediction, churn probability, and Low / Medium / High risk level.
- **Data & Insights:** accepts a compatible CSV file and displays overall churn statistics and breakdowns by subscription type and contract length.
- **Prediction History:** stores and displays recent prediction records using SQLite.
- **Model training notebook:** documents data exploration, preprocessing, model training, evaluation, baseline comparisons, and model saving.

## Technology stack

- **Frontend:** React, Vite, Recharts
- **Backend:** Python, FastAPI, Uvicorn
- **Machine learning:** Pandas, NumPy, scikit-learn, XGBoost, Joblib
- **Database:** SQLite, SQLAlchemy

## Repository structure

```text
ZENVA/
├── backend/                 # FastAPI routes and database models
├── data/                    # Dataset instructions; CSV is not bundled
├── frontend/                # React application
├── ml/
│   ├── churn_model.pkl      # Saved trained pipeline
│   └── churn_training.ipynb # Training and evaluation notebook
├── render.yaml              # Render backend deployment configuration
├── requirements.txt         # Python dependencies
└── README.md
```

## Run locally

### 1. Backend

Use a Python environment compatible with the pinned dependencies in `requirements.txt`. From the repository root:

```bash
python -m venv .venv
```

Activate the environment, then install dependencies and start the API:

```bash
pip install -r requirements.txt
uvicorn backend.main:app --reload
```

The API runs locally at `http://127.0.0.1:8000`. Interactive API documentation is available at `http://127.0.0.1:8000/docs`.

### 2. Frontend

Open a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Open the local URL printed by Vite (normally `http://localhost:5173`). The frontend uses `http://127.0.0.1:8000` as its default API URL. To use another backend URL, create `frontend/.env` with:

```env
VITE_API_BASE_URL=https://your-backend-url
```

Do not commit `.env` files or credentials.

## API endpoints

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/` | API health check |
| POST | `/predict` | Predict churn for one customer and save the result |
| GET | `/history` | Retrieve recent prediction history |
| POST | `/upload-dataset` | Analyze a compatible CSV dataset |

## Dataset note

The original `data/churn.csv` file is intentionally not included in this public-ready package. Its original source, license, privacy status, and permission to redistribute have not been verified. See [`data/README.md`](data/README.md) for the required schema and instructions. Do not publish real customer information or data you do not have permission to share.

The saved model file is included so the prediction API can load the trained pipeline. The notebook requires an authorized dataset at `data/churn.csv` to be present before it can be rerun.

## Model evaluation

The training notebook contains the evaluation code and baseline comparisons. Any reported scores should be interpreted only in the context of the dataset and train/test split used for this project; they are not a guarantee of performance on new or real-world customer populations.

## Important limitations

- Predictions are estimates from the supplied model and should not be treated as certain outcomes or used as the sole basis for business decisions.
- The backend currently uses a local SQLite database by default.
- Before production use, review data protection, authentication, input validation, database configuration, model monitoring, and deployment security.

## License

No license is included because the ownership and redistribution rights for all project components and the dataset have not been confirmed. Obtain the necessary permissions before reusing or redistributing any component.
