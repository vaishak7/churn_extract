cat > README.md << 'EOF'
# 🧠 User Behavior Feature Engineering Lab
### Datathon Prep — ODSC AI × Zerve

## 🎯 Business Problem
Predict user churn risk from live behavioral signals using feature engineering.

## 📁 Project Structure
| Folder | Purpose |
|--------|---------|
| notebooks/ | All 6 stage Jupyter notebooks |
| data/raw/ | Raw API ingested data |
| data/processed/ | Cleaned & engineered datasets |
| outputs/ | Plots, charts, exports |
| reports/ | Final business insights |

## 🔄 Stages
| # | Stage | Notebook |
|---|-------|---------|
| 1 | Data Ingestion | 01_data_ingestion.ipynb |
| 2 | Data Cleaning | 02_data_cleaning.ipynb |
| 3 | EDA | 03_eda.ipynb |
| 4 | Feature Engineering | 04_feature_engineering.ipynb |
| 5 | Modeling + SHAP | 05_modeling.ipynb |
| 6 | Dashboard | 06_dashboard.ipynb |

## ⚙️ Setup
```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
jupyter notebook
```

## 🛠️ Tech Stack
`pandas` `numpy` `scikit-learn` `xgboost` `shap` `plotly` `dash` `feature-engine`
EOF