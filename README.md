# Insurance Premium Prediction API

A containerized REST API built with **FastAPI** and **scikit-learn** that predicts insurance premium categories based on demographic, financial, and lifestyle features.

## Features

- **Real-time Inference:** Exposes a `/predict` endpoint powered by a serialized scikit-learn pipeline (`scikit-learn==1.6.1`).
- **Automated Feature Engineering:** Computes derived risk indicators (`bmi`, `age_group`, `lifestyle_risk`, and `city_tier`) from raw user inputs via Pydantic schemas.
- **Health & Readiness Probes:** Includes a `/health` endpoint reporting service status, model load state, and active model version.
- **Production-Ready Containerization:** Ships with a slim `python:3.11-slim` Dockerfile for consistent local and cloud deployment.

## Tech Stack

| Category | Technologies |
|---|---|
| Framework | FastAPI, Uvicorn, Pydantic v2 |
| Machine Learning | scikit-learn (1.6.1), pandas, NumPy, joblib |
| Deployment | Docker (`python:3.11-slim`) |

## Project Structure

```text
insurance_premium_prediction/
│
├── config/
│   └── city_tier.py              # City tier classification and mapping
│
├── frontend/
│   ├── Dockerfile                # Frontend container configuration
│   ├── frontend.py               # Frontend application
│   └── requirements.txt          # Frontend dependencies
│
├── model/
│   ├── model.pkl                 # Trained ML model artifact
│   └── predict.py                # Model prediction logic
│
├── schema/
│   ├── prediction_response.py    # Prediction response schema
│   └── user_input.py             # User input validation schema
│
├── app.py                        # FastAPI application and REST endpoints
├── Dockerfile                    # Backend container configuration
├── requirements.txt              # Backend dependencies
└── README.md                     # Project documentation
```


## Quickstart

### Option 1: Run Locally

**1. Clone the repository and navigate to the project directory.**

```bash
git clone <your-repo-url>
cd <your-repo-name>
```

**2. Create and activate a virtual environment.**

```bash
python -m venv .venv
```

On Linux/macOS:

```bash
source .venv/bin/activate
```

On Windows (PowerShell):

```powershell
.venv\Scripts\Activate
```

**3. Install dependencies.**

```bash
pip install --no-cache-dir -r requirements.txt
```

**4. Start the API server.**

```bash
uvicorn app:app --host 0.0.0.0 --port 8000 --reload
```

### Option 2: Run with Docker

**1. Build the Docker image.**

```bash
docker build -t insurance-premium-api .
```

**2. Run the Docker container.**

```bash
docker run -p 8000:8000 insurance-premium-api
```

Once the application is running, access the interactive API documentation at:

- **Swagger UI:** http://localhost:8000/docs
- **ReDoc:** http://localhost:8000/redoc

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Returns a service welcome message. |
| GET | `/health` | Returns API status, model version, and whether the model is loaded. |
| POST | `/predict` | Predicts the insurance premium category from user attributes. |

## API Usage

### 1. Health Check

Check whether the API service and ML model are operational.

**Request:**

```bash
curl http://localhost:8000/health
```

**Response:**

```json
{
  "status": "OK",
  "version": "1.0.0",
  "model_loaded": true
}
```

### 2. Insurance Premium Prediction

Submit demographic, financial, and lifestyle information to predict the insurance premium category.

**Request:**

```bash
curl -X POST http://localhost:8000/predict \
  -H "Content-Type: application/json" \
  -d '{
    "age": 32,
    "weight": 72.5,
    "height": 1.75,
    "income_lpa": 12.5,
    "smoker": false,
    "city": "Mumbai",
    "occupation": "private_job"
  }'
```

> **Note:** Replace the sample payload fields with the exact raw input fields defined in `schema/user_input.py` (e.g., `age`, `weight`, `height`, `income_lpa`, `smoker`, `city`, and `occupation`).

**Response (200 OK):**

```json
{
  "response": {
    "predicted_category": "Medium",
    "confidence": 0.84,
    "class_probabilities": {
      "Low": 0.10,
      "Medium": 0.84,
      "High": 0.06
    }
  }
}
```

## Notes & Compatibility

- **Scikit-Learn Version:** The model artifact is serialized using `scikit-learn==1.6.1`.
- **Version Compatibility:** Keep this version pinned in `requirements.txt` to avoid potential model deserialization and unpickling compatibility issues.

## License

MIT LIcense