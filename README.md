<div align="center">

# 🤖 AI & Machine Learning Portfolio

### Built with Python · NumPy · Pandas · Scikit-Learn · Matplotlib · Seaborn

[![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.3-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)

*A curated collection of hands-on notebooks covering the complete AI/ML fundamentals stack — from array computing to binary classification.*

</div>

---

## 👩‍💻 About

Hi! I'm **Nidhi Gupta**, a data science enthusiast building a solid foundation in AI and machine learning. This portfolio documents my learning journey through practical, well-commented Jupyter notebooks — each one exploring a core concept with real datasets, visualisations, and clear explanations.

---

## 📁 Repository Structure

```
ai-ml-portfolio/
│
├── 📂 NumPy/
│   └── numpy_fundamentals.ipynb       ← Array computing & linear algebra
│
├── 📂 Pandas_EDA/
│   └── pandas_eda.ipynb               ← Data wrangling & exploratory analysis
│
├── 📂 ML_Basics/
│   └── ml_basics.ipynb                ← Classification & regression with sklearn
│
├── 📂 Logistic_Regression/
│   └── logistic_regression.ipynb      ← Deep-dive: from scratch to production
│
└── README.md
```

---

## 📓 Notebooks

### 🔢 1 · NumPy Fundamentals
> *The backbone of all numerical computing in Python*

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/ai-ml-portfolio/blob/main/NumPy/numpy_fundamentals.ipynb)

| Topic | Description |
|---|---|
| Array creation | `zeros`, `ones`, `arange`, `linspace`, `random` |
| Indexing & slicing | Multi-dim indexing, boolean masking |
| Reshaping & stacking | `reshape`, `vstack`, `hstack` |
| Broadcasting | Implicit shape alignment across dimensions |
| Aggregations | `mean`, `std`, `percentile`, `median` |
| Linear algebra | Inverse, determinant, eigenvalues, `linalg.solve` |
| Performance | NumPy vs pure Python — up to **50×** speedup |

**Dataset:** Synthetic arrays  
**Key skill:** Writing vectorised code without Python loops

---

### 🐼 2 · Pandas + Exploratory Data Analysis
> *Transform raw data into actionable insight*

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/ai-ml-portfolio/blob/main/Pandas_EDA/pandas_eda.ipynb)

| Topic | Description |
|---|---|
| Data loading & inspection | `head`, `info`, `describe` |
| Missing value analysis | Heatmaps, per-column audit |
| Data cleaning | Median imputation, mode fill, column drops |
| Feature engineering | Family size, age bins, fare-per-person |
| Univariate analysis | Histograms, pie charts, count plots |
| Bivariate analysis | Bar plots, box plots by survival |
| Correlation heatmap | Pearson lower-triangle heatmap |
| Grouped insights | Survival by age group × sex |

**Dataset:** Titanic (seaborn built-in, 891 passengers)  
**Key finding:** Women survived at **74%** vs men at **19%**; 1st-class passengers had **3× higher** survival than 3rd class

---

### 🤖 3 · Machine Learning Basics
> *End-to-end ML workflow: classification and regression*

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/ai-ml-portfolio/blob/main/ML_Basics/ml_basics.ipynb)

| Topic | Description |
|---|---|
| ML workflow | Data → EDA → Preprocess → Split → Train → Evaluate → Tune |
| Classifiers compared | KNN, Decision Tree, Random Forest, SVM, Gradient Boosting |
| Cross-validation | Stratified 5-fold CV scores |
| Regression models | Linear, Ridge, Lasso — RMSE + R² comparison |
| Hyperparameter tuning | `GridSearchCV` with 5-fold CV |
| Evaluation | Confusion matrix, classification report, actual vs predicted |

**Datasets:** Iris (150 samples, 3 classes) · California Housing (20,640 samples)  
**Best classifier:** Random Forest / Gradient Boosting (~97% accuracy on Iris)  
**Best regression R²:** Ridge Regression ≈ 0.60 on California Housing

---

### 📈 4 · Logistic Regression — From Scratch to Production
> *Deep-dive: implementing and evaluating binary classification*

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/ai-ml-portfolio/blob/main/Logistic_Regression/logistic_regression.ipynb)

| Topic | Description |
|---|---|
| Sigmoid & log-loss | Visual + mathematical intuition |
| From-scratch implementation | NumPy gradient descent, learning curve |
| Scikit-learn comparison | Validates scratch implementation |
| Confusion matrix | TP / FP / TN / FN breakdown |
| ROC Curve & AUC | Threshold-independent performance |
| Precision-Recall Curve | Especially useful for imbalanced data |
| Threshold tuning | Precision vs Recall trade-off visualised |
| Feature coefficients | Signed importance of all 30 features |
| Stratified CV | 5-fold ROC-AUC cross-validation |

**Dataset:** Breast Cancer Wisconsin (569 samples, 30 features, binary)  
**Result:** ROC-AUC ≈ **0.997** · Accuracy ≈ **98%** · Recall (malignant) ≈ **97%**

---

## 🚀 How to Run

### Option A — Google Colab (Recommended, zero setup)
Click any **"Open in Colab"** badge above ☝️

### Option B — Run Locally
```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/ai-ml-portfolio.git
cd ai-ml-portfolio

# 2. Create a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Launch Jupyter
jupyter notebook
```

### Option C — VS Code
Open the repo folder in VS Code, install the **Jupyter** extension, and run notebooks directly.

---

## 📦 Requirements

```
numpy>=1.24
pandas>=2.0
matplotlib>=3.7
seaborn>=0.12
scikit-learn>=1.3
jupyter>=1.0
notebook>=7.0
```

---

## 🗺️ Learning Roadmap

```
✅ NumPy Fundamentals          →  Array computing foundations
✅ Pandas + EDA                →  Data wrangling & storytelling
✅ ML Basics                   →  Multi-algorithm workflow
✅ Logistic Regression         →  Deep-dive binary classification
🔜 Neural Networks (NumPy)    →  Backprop from scratch
🔜 CNNs with TensorFlow        →  Image classification
🔜 NLP & Text Classification   →  Sentiment analysis
🔜 Time Series Forecasting     →  ARIMA + Prophet
```

---

## 📊 Skills Demonstrated

| Skill | Tools |
|---|---|
| Array computing | NumPy |
| Data manipulation | Pandas |
| Data visualisation | Matplotlib, Seaborn |
| ML — Supervised learning | Scikit-Learn |
| Model evaluation | ROC-AUC, F1, RMSE, R² |
| ML from scratch | NumPy (gradient descent) |
| Statistical analysis | Correlation, EDA, hypothesis |

---

## 📄 License

This project is licensed under the **MIT License** — see [LICENSE](LICENSE) for details.

---

<div align="center">

⭐ If you found this helpful, please **star** the repository!

*Made with ❤️ by Nidhi Gupta*

</div>
