# 🌸 Iris ML Flask App

This project is an **end-to-end Machine Learning API** built with Flask to:
1. **Classify Iris species** using Logistic Regression
2. **Cluster flowers** into groups using KMeans

The app is containerized with Docker and deployable to **Google Cloud Run** (or any container-based service).

---

## 📂 Project Structure
```
iris-ml-flask/
│
├── notebooks/
│   ├── eda.ipynb              # Exploratory Data Analysis
│   ├── train_logistic.ipynb   # Train Logistic Regression, save logistic_model.pkl
│   └── train_kmeans.ipynb     # Train KMeans, save kmeans_model.pkl (+ scaler)
│
├── models/
│   ├── logistic_model.pkl
│   ├── kmeans_model.pkl
│   ├── scaler.pkl
│
├── app.py                     # Flask API for predictions
├── requirements.txt           # Dependencies
├── Dockerfile                 # For container deployment
├── .dockerignore              # Ignore unnecessary files in Docker build
├── README.md                  # This file
└── .gitignore                 # Ignore venv, cache, etc.
```

---

## 🧠 Models Used
- **Logistic Regression** – Predicts the species of the Iris flower.
- **KMeans Clustering** – Groups flowers into 3 clusters (unsupervised).
- **StandardScaler** – Ensures features are standardized for KMeans.

---

## ⚙️ Setup Instructions

### 1️⃣ Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/iris-ml-flask.git
cd iris-ml-flask
```

### 2️⃣ Create and activate a virtual environment
```bash
python -m venv .venv
source .venv/bin/activate   # Mac/Linux
.venv\Scripts\activate      # Windows
```

### 3️⃣ Install dependencies
```bash
pip install -r requirements.txt
```

### 4️⃣ Train models (optional – models are pre-trained)
Run the notebooks in the `notebooks/` folder:
- `train_logistic.ipynb`
- `train_kmeans.ipynb`

The trained models will be saved in the `models/` folder.

---

## 🚀 Run the Flask App Locally
```bash
python app.py
```

The API will be available at:
```
http://127.0.0.1:5000/predict
```

**Example Request (POST in Postman):**
```json
{
    "model_type": "logreg",
    "features": [5.1, 3.5, 1.4, 0.2]
}
```

---

## 🐳 Docker Deployment

### Build Docker Image
```bash
docker build -t iris-ml-flask .
```

### Run Docker Container
```bash
docker run -p 5000:5000 iris-ml-flask
```

---

## ☁️ Deploy to Google Cloud Run
1. **Authenticate**:
```bash
gcloud auth login
gcloud config set project YOUR_PROJECT_ID
```
2. **Build and push image**:
```bash
gcloud builds submit --tag gcr.io/YOUR_PROJECT_ID/iris-ml-flask
```
3. **Deploy to Cloud Run**:
```bash
gcloud run deploy iris-ml-flask --image gcr.io/YOUR_PROJECT_ID/iris-ml-flask --platform managed
```
4. **Test using Cloud URL**:
```
https://iris-ml-flask-xxxxx.a.run.app/predict
```

---

## 📜 License
This project is licensed under the MIT License.
