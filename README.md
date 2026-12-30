<h1 align="center">
  🍽️ Restaurant Demand Forecasting
</h1>

<h3 align="center">
  AI-Powered Restaurant Demand Forecasting and Inventory Optimization System
</h3>

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,fastapi,sklearn,sqlite,postgres" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.11-blue?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/FastAPI-Backend-009688?style=for-the-badge&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/Streamlit-Dashboard-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" />
  <img src="https://img.shields.io/badge/AI-Demand%20Forecasting-purple?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Status-In%20Development-orange?style=for-the-badge" />
</p>

<hr>
---

## 📌 Project Information

| Field | Details |
|---|---|
| Project ID | MP-18.4 |
| Base Project | Hierarchical Forecasting That Reconciles |
| Academic Year | 2026–2027 |
| Domain | Artificial Intelligence & Data Science |
| Project Type | Mini Project |
| Status | Planning & Development |

---

## 📖 About the Project

The AI-Powered Restaurant Demand Forecasting and Inventory
Optimization System is designed to help restaurants predict
customer demand using historical sales data and machine learning.

The system forecasts demand at three different levels:

- Individual food items
- Food categories
- Overall restaurant demand

It also recommends inventory purchase quantities to help reduce
food waste, control costs and prevent ingredient shortages.

This project is a proposed restaurant-focused application of
hierarchical time-series forecasting.

---

## 🎯 Problem Statement

Restaurants often purchase ingredients based on experience
or rough estimates rather than accurate demand forecasts.

Customer demand changes because of weekends, seasonal patterns,
festivals and special events.

Incorrect demand estimation can cause:

- Excess inventory
- Food wastage
- Ingredient shortages
- Increased operational costs
- Missed sales opportunities

This project aims to develop an intelligent forecasting system
that analyzes historical sales data, predicts future demand
and recommends suitable inventory purchase quantities.

---

## 🚀 Project Objectives

- Analyze historical restaurant sales data.
- Predict future food demand.
- Implement hierarchical forecasting techniques.
- Compare different forecasting methods.
- Optimize ingredient purchasing decisions.
- Reduce food wastage and shortages.
- Develop an interactive management dashboard.

---

## ✨ Proposed Features

- Daily restaurant demand forecasting
- Item-wise demand prediction
- Category-wise demand prediction
- Restaurant-level demand forecasting
- Inventory purchase recommendations
- Low-stock alerts
- Interactive charts and reports
- Forecast accuracy comparison
- Historical sales analysis

---

## 🏗️ System Architecture

```mermaid
flowchart TD

    A[POS Sales Data / Public Dataset]
    B[Data Preprocessing]
    C[Demand Hierarchy Construction]
    D[Forecasting Engine]
    E[Hierarchical Reconciliation]
    F[Model Evaluation]
    G[Inventory Optimization]
    H[FastAPI Backend]
    I[Streamlit Dashboard]
    J[(SQLite Database)]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> I
    J <--> H
```

---

## 🛠️ Technology Stack

### Programming Language

<img src="https://skillicons.dev/icons?i=python" height="55"/>

- Python

### Data Science & Machine Learning

<img src="https://skillicons.dev/icons?i=sklearn" height="55"/>

![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn)
![LightGBM](https://img.shields.io/badge/LightGBM-228B22?style=for-the-badge)

### Forecasting

![StatsForecast](https://img.shields.io/badge/StatsForecast-00599C?style=for-the-badge)
![HierarchicalForecast](https://img.shields.io/badge/HierarchicalForecast-008080?style=for-the-badge)
![ARIMA](https://img.shields.io/badge/ARIMA-Forecasting-orange?style=for-the-badge)
![ETS](https://img.shields.io/badge/ETS-Forecasting-blue?style=for-the-badge)

### Backend

<img src="https://skillicons.dev/icons?i=fastapi" height="55"/>

- FastAPI

### Frontend & Dashboard

<img src="https://skillicons.dev/icons?i=html,css" height="55"/>

![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)

### Database

<img src="https://skillicons.dev/icons?i=sqlite,postgres" height="55"/>

- SQLite
- PostgreSQL (Optional)

### Data Visualization

![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly)

### Development Tools

<img src="https://skillicons.dev/icons?i=vscode,git,github" height="55"/>

![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
---

## 📊 Forecasting Techniques

The project will compare the following hierarchical
forecasting methods:

1. Bottom-Up Forecasting
2. Top-Down Forecasting
3. Middle-Out Forecasting
4. MinT Reconciliation

### Evaluation Metrics

- MAE — Mean Absolute Error
- RMSE — Root Mean Squared Error
- WAPE — Weighted Absolute Percentage Error

---

## 📂 Proposed Project Structure

```text
restaurant-demand-forecasting/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│
├── src/
│   ├── preprocessing.py
│   ├── forecasting.py
│   ├── evaluation.py
│   └── inventory.py
│
├── app/
│   └── dashboard.py
│
├── backend/
│   └── main.py
│
├── docs/
│   └── project_proposal.pdf
│
├── results/
│
├── requirements.txt
├── .gitignore
└── README.md
```

---

## 🗓️ Development Roadmap

| Phase | Task | Status |
|---|---|---|
| Phase 1 | Problem Identification | Planned |
| Phase 2 | Data Collection | Planned |
| Phase 3 | Data Preprocessing | Planned |
| Phase 4 | Forecasting Model Development | Planned |
| Phase 5 | Inventory Optimization | Planned |
| Phase 6 | Dashboard Development | Planned |
| Phase 7 | Testing & Evaluation | Planned |
| Phase 8 | Final Documentation | Planned |

---

## 🔮 Future Enhancements

- Real-time POS integration
- Weather-based demand prediction
- Festival and holiday forecasting
- Multi-branch restaurant support
- Automated supplier ordering
- Ingredient expiry tracking
- Cloud-based deployment

---

## 👨‍💻 Author

**Tanishq Ghadge**

- Sanjivani University
- Artificial Intelligence & Data Science

GitHub: [@TanishqGhadge10](https://github.com/TanishqGhadge10)

---

## 📜 License

This project currently has no open-source license.

---

⭐ If you find this project interesting, consider starring
the repository!
