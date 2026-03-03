---
title: Heart Failure Prediction API
emoji: ❤️
colorFrom: red
colorTo: pink
sdk: docker
app_port: 7860
---

# Heart Failure Prediction API

A machine learning API that predicts mortality risk in heart failure patients using clinical records. Deployed on Hugging Face Spaces with Docker.

## 📊 Dataset

**Heart Failure Clinical Records** from UCI (via Kaggle)
- **Source**: [Kaggle Dataset](https://www.kaggle.com/datasets/rithikkotha/heart-failure-clinical-records)
- **Records**: 299 patients
- **Features**: 12 clinical features
- **Target**: `DEATH_EVENT` (0 = survived, 1 = died)
- **Quality**: No missing values

### Feature Summary
| Feature | Description | Type |
|---------|-------------|------|
| age | Patient age (years) | float |
| anaemia | Decrease of red blood cells | binary (0/1) |
| creatinine_phosphokinase | CPK enzyme level (mcg/L) | int |
| diabetes | Diabetes status | binary (0/1) |
| ejection_fraction | Percentage of blood leaving heart (%) | int |
| high_blood_pressure | Hypertension status | binary (0/1) |
| platelets | Platelets in blood (kiloplatelets/mL) | float |
| serum_creatinine | Serum creatinine level (mg/dL) | float |
| serum_sodium | Serum sodium level (mEq/L) | int |
| sex | Gender (0=female, 1=male) | binary (0/1) |
| smoking | Smoking status | binary (0/1) |
| time | Follow-up period (days) | int |

## 🤖 Model Training

The model uses **XGBoost Classifier** with feature engineering to achieve high F1 score:

### Feature Engineering
- `age_ejection_interaction`: Age × ejection fraction
- `creatinine_high`: 1 if serum_creatinine > 1.3
- `sodium_low`: 1 if serum_sodium < 130
- `time_short`: 1 if time < 30 days

### Training Script
```bash
# Train the model (creates heart_failure_model.joblib)
python train_model.py
```

The training script includes:
- Train/test split (80/20 with stratification)
- XGBoost hyperparameter tuning
- Feature engineering pipeline
- Model evaluation with classification report
- Saved model artifact

## 🚀 API Endpoints

### Base URL (Live Demo)
```
https://mena04-heart-failure-api.hf.space
```

### 1. Health Check
**GET** `/health`

```bash
curl -X GET https://mena04-heart-failure-api.hf.space/health
```

**Response:**
```json
{"status": "healthy"}
```

### 2. Prediction
**POST** `/predict`

Accepts patient clinical data and returns mortality prediction with probability.

## 🧪 Testing Examples

### Test Files Included
The repository includes two test files:
- `test.json` - Valid patient data
- `invalid.json` - Invalid data (negative age) for testing validation

### Valid Request (using test.json)
```bash
curl -X POST https://mena04-heart-failure-api.hf.space/predict \
  -H "Content-Type: application/json" \
  -d @test.json
```

**Content of test.json:**
```json
{
  "age": 60.5,
  "anaemia": 0,
  "creatinine_phosphokinase": 182,
  "diabetes": 0,
  "ejection_fraction": 38,
  "high_blood_pressure": 0,
  "platelets": 263000.0,
  "serum_creatinine": 1.1,
  "serum_sodium": 137,
  "sex": 1,
  "smoking": 0,
  "time": 4
}
```

**Expected Response:**
```json
{
  "prediction": 1,
  "probability": 0.8805
}
```

### Invalid Request (testing validation)
```bash
curl -X POST https://mena04-heart-failure-api.hf.space/predict \
  -H "Content-Type: application/json" \
  -d @invalid.json
```

**Content of invalid.json:**
```json
{
  "age": -5,
  "anaemia": 0,
  "creatinine_phosphokinase": 182,
  "diabetes": 0,
  "ejection_fraction": 38,
  "high_blood_pressure": 0,
  "platelets": 263000,
  "serum_creatinine": 1.1,
  "serum_sodium": 137,
  "sex": 1,
  "smoking": 0,
  "time": 4
}
```

**Expected Response (422 Unprocessable Entity):**
```json
{
  "detail": [
    {
      "type": "greater_than_equal",
      "loc": ["body", "age"],
      "msg": "Input should be greater than or equal to 0",
      "input": -5
    }
  ]
}
```

## 💻 Local Development

### Prerequisites
- Python 3.9+
- Docker Desktop (optional)

### Setup Without Docker
```bash
# Clone the repository
git clone https://huggingface.co/spaces/mena04/heart-failure-api
cd heart-failure-api

# Install dependencies
pip install -r requirements.txt

# Train the model (if not already present)
python train_model.py

# Run the API locally
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

### Test Local Installation
```bash
# In another terminal, test with the provided files
curl -X GET http://localhost:8000/health
curl -X POST http://localhost:8000/predict -H "Content-Type: application/json" -d @test.json
```

## 🐳 Docker Deployment

### Build and Run Locally with Docker
```bash
# Build the Docker image
docker build -t heart-failure-api .

# Run the container
docker run -p 7860:7860 heart-failure-api

# Test the containerized API
curl -X GET http://localhost:7860/health
curl -X POST http://localhost:7860/predict -H "Content-Type: application/json" -d @test.json
```

### Docker Commands Summary
```bash
docker build -t heart-failure-api .      # Build image
docker run -p 7860:7860 heart-failure-api # Run container
docker ps                                 # List running containers
docker stop <container-id>                # Stop container
```

## ☁️ Hugging Face Deployment

This Space is configured for **Docker deployment** on Hugging Face:

1. **Space SDK**: Docker
2. **Port**: 7860 (configured in Dockerfile)
3. **Auto-builds**: Every push to main branch triggers a rebuild

### Live Demo
The API is publicly available at:
```
https://mena04-heart-failure-api.hf.space
```

## 📁 Project Structure

```
heart-failure-api/
├── main.py                 # FastAPI application
├── schemas.py              # Pydantic models for validation
├── train_model.py          # Model training script with feature engineering
├── heart_failure_model.joblib  # Trained XGBoost model
├── requirements.txt        # Python dependencies (pinned versions)
├── Dockerfile              # Docker configuration
├── README.md               # This file
├── test.json              # Example valid request payload
└── invalid.json            # Example invalid request for testing
```

## ✅ Features Implemented

### Functional Requirements
- ✅ **Environment Setup**: WSL, VS Code, Docker configured
- ✅ **Dataset & Model**: Dataset downloaded, XGBoost trained with feature engineering
- ✅ **FastAPI Service**: `/health` and `/predict` endpoints with Pydantic validation
- ✅ **Logging**: Comprehensive request/error logging
- ✅ **Input Validation**: Pydantic schemas with field validation
- ✅ **Local Testing**: Uvicorn and curl tests documented
- ✅ **Docker**: Working Dockerfile with build/run commands
- ✅ **Deployment**: Hugging Face Docker Space with public URL

### Non-Functional Requirements
- ✅ **Reliability**: Model loaded once at startup
- ✅ **Performance**: Fast predictions (<100ms)
- ✅ **Security**: Input validation, no internal error leakage
- ✅ **Reproducibility**: Pinned requirements, Docker ensures consistency
- ✅ **Observability**: Detailed logs for debugging

## 🔗 Links

- **Live API**: [https://mena04-heart-failure-api.hf.space](https://mena04-heart-failure-api.hf.space)
- **Hugging Face Space**: [https://huggingface.co/spaces/mena04/heart-failure-api](https://huggingface.co/spaces/mena04/heart-failure-api)
- **Dataset Source**: [Kaggle - Heart Failure Clinical Records](https://www.kaggle.com/datasets/rithikkotha/heart-failure-clinical-records)

## 📝 License

This project is licensed under Apache 2.0.

## 🙏 Acknowledgements

- Dataset: UCI Machine Learning Repository
- Framework: FastAPI
- Model: XGBoost
- Deployment: Hugging Face Spaces
```