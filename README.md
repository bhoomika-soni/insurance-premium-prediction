# Insurance Premium Prediction

An AI/ML-based Insurance Premium Prediction application that predicts an insurance premium category based on user-related information such as age, BMI, lifestyle risk, income, city tier, and occupation.

## 🚀 Features

- Predicts insurance premium categories using a machine learning model.
- Accepts structured user input through REST APIs.
- Built using FastAPI for efficient API development.
- Input validation using Pydantic.
- Health-check endpoint to monitor API and model status.
- Modular project structure for better maintainability.

## 🛠️ Tech Stack

- **Programming Language:** Python
- **Machine Learning:** Scikit-learn
- **Data Processing:** Pandas, NumPy
- **Backend Framework:** FastAPI
- **Data Validation:** Pydantic
- **Server:** Uvicorn

## 📁 Project Structure

```text
insurance-premium-prediction/
│
├── config/
│   └── Configuration files
│
├── model/
│   └── Model prediction logic
│
├── schema/
│   └── user_input.py
│   └── prediction_response.py
│
├── app.py
├── requirements.txt
└── .gitignore
```

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/bhoomika-soni/insurance-premium-prediction.git
```

### 2. Navigate to the Project Directory

```bash
cd insurance-premium-prediction
```

### 3. Create a Virtual Environment

```bash
python -m venv venv
```

### 4. Activate Virtual Environment

**Windows:**

```bash
venv\Scripts\activate
```

**Linux/macOS:**

```bash
source venv/bin/activate
```

### 5. Install Dependencies

```bash
pip install -r requirements.txt
```

### 6. Run the Application

```bash
uvicorn app:app --reload
```

The API will be available at:

`http://127.0.0.1:8000`

## 🔗 API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Welcome message |
| GET | `/health` | Checks API and model status |
| POST | `/predict` | Predicts insurance premium category |

### Prediction Input Parameters

The prediction API accepts the following parameters:

- `bmi`
- `age_group`
- `lifestyle_risk`
- `city_tier`
- `income_lpa`
- `occupation`

### Example API Response

```json
{
  "predicted_category": "..."
}
```

*The actual predicted category depends on the input data and trained model.*

## 📖 API Documentation

FastAPI automatically generates interactive API documentation.

After starting the application, visit:

- Swagger UI: `http://127.0.0.1:8000/docs`
- ReDoc: `http://127.0.0.1:8000/redoc`

## 🎯 Project Objective

The objective of this project is to use machine learning techniques to estimate insurance premium categories based on customer-related attributes.

It demonstrates the integration of a machine learning model with a REST API using FastAPI.

## 👩‍💻 Author

**Bhoomika Soni**

GitHub: https://github.com/bhoomika-soni

---

⭐ If you find this project interesting, consider giving it a star!
