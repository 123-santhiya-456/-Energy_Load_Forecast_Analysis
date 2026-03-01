# ⚡ Energy Load Forecast Dashboard

An industry-grade Streamlit dashboard for 2-day ahead energy load forecasting with risk management analytics.

---

## 📸 Features

| Section | Details |
|---------|---------|
| **Dashboard** | Actual vs Predicted with 95% CI, error distributions, hourly MAE profile |
| **Backtest Metrics** | MAE · RMSE · MAPE · Bias · P95 error — overall, peak & off-peak |
| **Risk Strategy** | Bias positioning, quantile dispatch, penalty comparison table |
| **Documentation** | Model approach, feature engineering, validation, leakage controls |
| **Data Preview** | Filterable table + summary statistics |

---

## 🚀 Quick Start

### 1. Clone the repository
```bash
git clone https://github.com/<your-username>/Decodex.git
cd Decodex
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```

### 3. Add your data files
Place these files in the project root (they are excluded from git due to size):
```
energy_model.pkl   ← trained LightGBM model
features.pkl       ← feature name list
results.csv        ← prediction results (columns: DATETIME, actual, predicted)
```

> **Note:** Update the file paths at the top of `app.py` if your files are in a different location.

### 4. Run the dashboard
```bash
streamlit run app.py
```

---

## 📁 Project Structure

```
Decodex/
├── app.py                  ← Main Streamlit dashboard
├── requirements.txt        ← Python dependencies
├── .gitignore              ← Excludes large binary/data files
├── README.md               ← This file
├── DASHBOARD_DOCUMENTATION.md
├── QUICK_START_GUIDE.md
└── REQUIREMENTS_COMPLETION.md
```

---

## 🛠️ Tech Stack

- **Frontend:** Streamlit, Plotly
- **ML Model:** LightGBM (Gradient Boosted Trees)
- **Data Processing:** Pandas, NumPy
- **Serialisation:** Joblib

---

## 📊 Results CSV Format

Your `results.csv` must have at minimum:

| Column | Description |
|--------|-------------|
| `DATETIME` | Timestamp at 15-min intervals |
| `actual` | Actual observed load (kW) |
| `predicted` | Model forecast (kW) |

---

## 📄 License

MIT License — free to use and modify.
