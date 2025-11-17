# 🏥 Health Monitoring App MVP (AI-Driven)

A mobile-first MVP solution designed to help patients monitor chronic conditions such as **blood sugar**, **blood pressure**, and **heart rate**, while enabling intelligent risk predictions using **machine learning**.

---

## 👤 Project Owner

- **Name:** Mnyamezeli Atwell Voyi
- **Email:** m.voyi@outlook.com
- **Phone:** 064 030 7021
- **GitHub:** https://github.com/Mnyamezeli
- **Live Project Link:** https://smart-vitals.lovable.app
- **Pitch Deck Link:** https://vitals-storyteller.lovable.app

---

## 🚀 Project Features

### Patient-Facing App

- Record daily health metrics
- Real-time insights and chart visualizations
- Alerts for abnormal health readings

### AI-Powered Analytics

- Predict high-risk glucose events
- Personalized recommendations
- Continuous model improvement

### Healthcare Provider Dashboard _(Future Roadmap)_

- Remote patient monitoring
- Automated risk reports

---

## 🧠 Machine Learning Model

| Feature   | Description                                              |
| --------- | -------------------------------------------------------- |
| Algorithm | Random Forest Classifier                                 |
| Dataset   | Synthetic health readings (sample CSV included)          |
| Predicts  | Risk of high blood sugar (classification: High / Normal) |

Model file: `blood_sugar_predictor.pkl`

---

## 🧩 Project Components

| Component                | File                                |
| ------------------------ | ----------------------------------- |
| Roadmap PDF              | `Health_Monitoring_App_Roadmap.pdf` |
| Sample Dataset           | `health_data.csv`                   |
| AI Training Notebook     | `Health_Monitoring_AI_Model.ipynb`  |
| FastAPI Backend Notebook | `FastAPI_Model_API.ipynb`           |

---

## 🛠️ Tech Stack

| Layer                 | Technology                               |
| --------------------- | ---------------------------------------- |
| Frontend              | React Native _(Prototype planned)_       |
| Backend API           | FastAPI + Uvicorn                        |
| ML & Data             | Python, scikit-learn, pandas, matplotlib |
| Deployment _(future)_ | Docker, Cloud Run / Azure Web Apps       |

---

## 🔌 API Endpoints

| Method | Endpoint   | Description                                 |
| ------ | ---------- | ------------------------------------------- |
| POST   | `/predict` | Submit health data + return risk prediction |

Example request:

```json
{
  "blood_sugar": 145,
  "blood_pressure": 130,
  "heart_rate": 95,
  "age": 45
}
```

# July-Cohort-2025-Final-Project.
