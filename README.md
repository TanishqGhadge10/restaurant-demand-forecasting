# 🍽️ Restaurant Demand Forecasting

### AI-Powered Restaurant Demand Forecasting and Inventory Optimization System

![Python](https://img.shields.io/badge/Python-3.11-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-green)
![Streamlit](https://img.shields.io/badge/Streamlit-Dashboard-red)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Forecasting-orange)
![Status](https://img.shields.io/badge/Status-In%20Development-yellow)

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
- Python

### Data Science & Machine Learning
- Pandas
- NumPy
- Scikit-learn
- LightGBM

### Forecasting
- StatsForecast
- HierarchicalForecast
- ARIMA
- ETS

### Backend
- FastAPI

### Frontend & Dashboard
- Streamlit
- HTML
- CSS

### Database
- SQLite
- PostgreSQL (Optional)

### Data Visualization
- Matplotlib
- Plotly

### Development Tools
- Visual Studio Code
- Jupyter Notebook
- Git
- GitHub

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

## 📥 Installation

### Clone the repository

```bash
git clone https://github.com/TanishqGhadge10/restaurant-demand-forecasting.git
```

### Navigate to the project directory

```bash
cd restaurant-demand-forecasting
```

### Create a virtual environment

```bash
python -m venv venv
```

### Activate the virtual environment

Windows:

```bash
venv\Scripts\activate
```

Linux / macOS:

```bash
source venv/bin/activate
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Run the dashboard

```bash
streamlit run app/dashboard.py
```

> These commands will be available after the application
> and dependency files are implemented.

---

## 📈 Expected Outcomes

- Accurate and consistent demand forecasts across hierarchy levels.
- Reduced food wastage.
- Improved inventory planning.
- Better purchasing decisions.
- Reduced ingredient shortages.
- Interactive restaurant analytics dashboard.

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

## 📄 Project Documentation

The complete project proposal is available in the `docs` folder.

[View Project Proposal](docs/project_proposal.pdf)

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
