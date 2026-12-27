# LumiQuality AI — Injection Moulding Quality Prediction

A machine-learning web application that **predicts the quality class of plastic parts produced by injection moulding** from the process parameters recorded on the machine.

The model (Random Forest, scikit-learn) reaches an **F1-score of 0.98** on the test set and is served through a FastAPI service used by a full-stack web application.

---

## Architecture

```
React dashboard  ──REST──▶  Node.js / Express API  ──▶  FastAPI ML service (scikit-learn model)
                                 │ MongoDB (predictions, audit log, users)
                 Keycloak (OIDC authentication, roles)
```

| Service | Folder | Stack |
|---|---|---|
| Frontend | `front_Keycloak/` | React, Vite, Tailwind CSS, Recharts, Keycloak JS |
| API | `backend_keycloak/` | Node.js, Express, MongoDB / Mongoose, keycloak-connect |
| ML service | `FastApi_ML/` | Python, FastAPI, scikit-learn, pandas, NumPy, joblib |

## Features

- **Single prediction** from a form with the 13 process parameters
- **Batch prediction** by uploading a CSV file (`POST /predict/batch`)
- **Dashboard and statistics** with charts (Recharts)
- **Prediction history** per user
- **Admin area**: user management and **audit log** of all actions
- Authentication and roles with **Keycloak**
- `docker-compose.yml` and Keycloak realm export included

## Input features

Melt temperature, mould temperature, time to fill, plasticizing time, cycle time, closing force, clamping force peak, torque peak and mean values, specific back pressure peak, specific injection pressure peak, screw position at the end of hold pressure, shot volume.

## Model

- Training script: `FastApi_ML/train_model.py` (dataset: `data.csv`)
- Stratified train/test split and cross-validation
- Random Forest classifier compared with Gradient Boosting
- Result: **F1-score 0.98**

## ML service endpoints

| Method | Route | Description |
|---|---|---|
| GET | `/health` | Service health check |
| POST | `/predict` | Predict the quality class of one part (with probabilities) |
| POST | `/predict/batch` | Predict a whole CSV file |

## Run locally

```bash
# ML service
cd FastApi_ML
pip install -r requirements.txt
uvicorn main:app --reload --port 8000

# API
cd backend_keycloak
npm install
npm start

# Frontend
cd front_Keycloak
npm install
npm run dev
```

The project specification is available in `Cahier_des_charges_LumiQuality_AI.pdf`.

---

Author: **Fouad BANAN** — [Portfolio](https://fouad-banan.vercel.app) · [GitHub](https://github.com/Fouad-devv)
