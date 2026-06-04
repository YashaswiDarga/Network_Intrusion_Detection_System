# 🛡️ SentinelNet — AI-Powered Network Intrusion Detection System

> An AI-driven Network Intrusion Detection System (NIDS) that classifies network traffic as **normal or malicious** using machine learning, with an interactive Streamlit dashboard for real-time inference.

---

## 📌 Overview

SentinelNet is a machine learning–based NIDS capable of detecting cyber-attacks and anomalous network behavior. It supports two well-known benchmark datasets and provides both binary and multi-class classification, powered by a clean web-based dashboard for uploading traffic data and visualizing results.

---

## ✨ Features

- 🔍 **Dual Dataset Support** — works with both **NSL-KDD** and **CICIDS 2017** datasets
- 🤖 **Multiple ML Models** — dynamically loads trained classifiers from a models directory
- 🎯 **Binary & Multi-Class Classification** — detect intrusions broadly or identify specific attack types
- ⚙️ **Flexible Preprocessing** — One-Hot Encoding (OHE) and Target Encoding (TE) for NSL-KDD; PCA-based pipeline for CICIDS
- 📊 **Interactive Dashboard** — built with Streamlit and Plotly for real-time metrics and visualizations
- 📈 **Evaluation Metrics** — Accuracy, Precision, Recall, F1 Score, Confusion Matrix, and ROC Curve
- 📁 **CSV-Based Inference** — upload any compatible CSV to get instant predictions

---

## 🗂️ Repository Structure

```
Network_Intrusion_Detection_System/
│
├── models/                     # Trained ML model files (.pkl)
│   ├── nsl_kdd/
│   │   ├── binary/
│   │   │   ├── ohe/            # OHE-encoded models + preprocessors
│   │   │   └── te/             # Target-encoded models + preprocessors
│   │   └── multiclass/
│   └── cicids/
│       ├── binary/
│       │   ├── models/
│       │   └── preprocess/
│       └── multiclass/
│
├── results/                    # Output results and evaluation reports
│
├── app.py                      # Streamlit dashboard (main application)
├── main.ipynb                  # Primary model training notebook
├── main2.ipynb                 # Additional experiments notebook
├── ml_models.ipynb             # ML model comparison notebook
├── preprocessing.ipynb         # Data preprocessing pipeline
├── cicids2017.ipynb            # CICIDS 2017 dataset analysis
├── nsl_kdd.ipynb               # NSL-KDD dataset analysis
├── basic_pd.ipynb              # Basic EDA with Pandas
│
├── sample_input_cicids.csv     # Sample input for CICIDS inference
├── sample_input_nsl-kdd.csv    # Sample input for NSL-KDD inference
│
├── LICENSE                     # MIT License
└── README.md
```

---

## 📦 Datasets

| Dataset | Description |
|---|---|
| **NSL-KDD** | Improved version of the KDD Cup 1999 dataset. Contains 4 attack categories: DoS, Probe, R2L, U2R |
| **CICIDS 2017** | Canadian Institute for Cybersecurity dataset with modern attack simulations including Brute Force, DDoS, Infiltration, and more |

---

## 🚀 Getting Started

### Prerequisites

- Python 3.8+
- pip

### Installation

```bash
git clone https://github.com/YashaswiDarga/Network_Intrusion_Detection_System.git
cd Network_Intrusion_Detection_System
pip install -r requirements.txt
```

> **Note:** A `requirements.txt` is not included in the repo. Install the dependencies listed below manually.

### Core Dependencies

```bash
pip install streamlit pandas numpy scikit-learn plotly joblib
```

---

## 🖥️ Running the Dashboard

```bash
streamlit run app.py
```

Then open your browser at `http://localhost:8501`.

> ⚠️ **Important:** Update the `BASE` path in `app.py` to point to your local `models/` directory before running.
>
> ```python
> BASE = "path/to/your/models"
> ```

---

## 🧭 Using the Dashboard

1. **Select Dataset** — choose NSL-KDD or CICIDS from the sidebar
2. **Select Task Type** — Binary (Normal vs. Attack) or Multi-Class (specific attack types)
3. **Select Encoding** — OHE or Target Encoding (NSL-KDD only; CICIDS uses PCA automatically)
4. **Choose a Model** — pick from available trained classifiers
5. **Upload a CSV** — use the sample CSVs provided or your own compatible data
6. **View Results** — predictions, metrics, confusion matrix, and ROC curve are displayed automatically

---

## 📊 Model Evaluation

The dashboard computes the following metrics when ground-truth labels are present in the uploaded CSV:

| Metric | Description |
|---|---|
| **Accuracy** | Overall correctness of predictions |
| **Precision** | True positives out of all predicted positives |
| **Recall** | True positives out of all actual positives |
| **F1 Score** | Harmonic mean of Precision and Recall |
| **Confusion Matrix** | Visual breakdown of prediction outcomes |
| **ROC Curve** | AUC score for binary classification tasks |

---

## 🧪 Notebooks

| Notebook | Purpose |
|---|---|
| `main.ipynb` | End-to-end training pipeline |
| `main2.ipynb` | Extended experiments and comparisons |
| `ml_models.ipynb` | Training and evaluating multiple ML classifiers |
| `preprocessing.ipynb` | Feature engineering and data preprocessing |
| `cicids2017.ipynb` | EDA and model building for CICIDS 2017 |
| `nsl_kdd.ipynb` | EDA and model building for NSL-KDD |
| `basic_pd.ipynb` | Basic exploratory data analysis |

---

## 🤝 Contributing

Contributions are welcome! Feel free to open an issue or submit a pull request for bug fixes, new models, or feature improvements.

1. Fork the repository
2. Create a new branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add your feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

*Part of the SentinelNet Oct Batch — AI-powered network security research project.*
