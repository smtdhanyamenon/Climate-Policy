# Climate Policy AI

**Analyzing Global Climate Policies with IMF Climate Data + Fine-tuned ClimateBERT**

An end-to-end AI system that ingests IMF climate-related economic data, classifies climate policies using a fine-tuned ClimateBERT model, and delivers interactive visualizations and live dashboards.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Transformers](https://img.shields.io/badge/🤗_Transformers-FF6600?style=for-the-badge)
![Plotly](https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/smtdhanyamenon/climate-policy-ai)

---

## 🌍 About the Project

This project combines **economic climate data from the IMF** with **state-of-the-art NLP** to automatically classify climate policies and generate actionable insights. 

It features:
- Automated ingestion of IMF climate and fiscal indicators
- Fine-tuned **ClimateBERT** for multi-label policy classification
- Rich interactive visualizations
- Live climate policy dashboard
- Integrated AI insights panel

---

## ✨ Key Features

- **Data Pipeline**: Clean, structured IMF climate and economic datasets
- **ML Model**: Fine-tuned ClimateBERT (policy classification: Mitigation, Adaptation, Finance, Carbon Pricing, etc.)
- **Visualizations**: Time series, geospatial maps, policy heatmaps, and trend analysis
- **Interactive Dashboards**: Live policy explorer and AI-powered insights
- **Reproducible Notebooks**: Full end-to-end workflows in Google Colab

---

## 🛠️ Tech Stack

- **Language**: Python 3.10+
- **ML/NLP**: Hugging Face Transformers, Datasets, PEFT (LoRA)
- **Data**: pandas, NumPy, IMF API / datasets
- **Visualization**: Plotly, Matplotlib, Seaborn, Folium
- **Dashboard**: Plotly Dash / Streamlit (in progress)
- **Environment**: Google Colab, Jupyter Notebooks
- **Version Control**: Git + GitHub

---

## 📁 Project Structure

```bash
climate-policy-ai/
├── notebooks/                  # Main Google Colab notebooks
│   ├── 01_data_ingestion_imf.ipynb
│   ├── 02_climatebert_finetuning.ipynb
│   ├── 03_model_evaluation.ipynb
│   ├── 04_visualizations.ipynb
│   ├── 05_policy_classifier_demo.ipynb
│   └── 06_dashboard_prototype.ipynb
├── src/                        # Reusable Python modules
├── data/                       # Sample / processed datasets (small files only)
├── models/                     # Model checkpoints (via Hugging Face Hub)
├── outputs/                    # Figures and evaluation results
├── requirements.txt
└── README.md
