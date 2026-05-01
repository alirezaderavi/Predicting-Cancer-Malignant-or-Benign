# 🎗️ Predicting Cancer: Malignant or Benign

A binary classification machine learning project to predict whether a tumor is **malignant** or **benign**, built with Python in a Jupyter Notebook environment.

---

## 📌 Overview

Early and accurate cancer diagnosis can be life-saving. This project applies supervised machine learning to classify tumors as malignant (cancerous) or benign (non-cancerous) based on cell nucleus measurements extracted from digitized images of fine needle aspirate (FNA) biopsies.

The goal is to build a reliable, interpretable model that could assist in early-stage diagnostic support — making this one of the most impactful applications of machine learning in healthcare.

---

## 🚀 Features

- Exploratory Data Analysis (EDA) with visual insights
- Feature correlation analysis and selection
- Data preprocessing and normalization
- Binary classification model training and evaluation
- Performance metrics focused on minimizing false negatives (missed malignancies)
- Confusion matrix, ROC curve, and classification report

---

## 🧪 Dataset

This project uses the **Wisconsin Breast Cancer Dataset (WBCD)** — one of the most widely used medical ML benchmarks — available via the UCI Machine Learning Repository or `sklearn.datasets`.

**Features include measurements computed from cell nuclei:**

| Feature | Description |
|--------|-------------|
| Radius | Mean distance from center to perimeter |
| Texture | Standard deviation of gray-scale values |
| Perimeter | Perimeter of the nucleus |
| Area | Area of the nucleus |
| Smoothness | Local variation in radius lengths |
| Compactness | Perimeter² / Area − 1.0 |
| Concavity | Severity of concave portions of the contour |
| Symmetry | Symmetry of the nucleus |
| Fractal dimension | Coastline approximation − 1 |

Each feature is reported as **mean**, **standard error**, and **worst (largest)** value — giving 30 features in total.

**Target:** `M` = Malignant · `B` = Benign

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core programming language |
| Jupyter Notebook | Interactive development environment |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical computation |
| Scikit-learn | ML models, preprocessing & evaluation |
| Matplotlib / Seaborn | Data visualization |

---

## 📁 Project Structure

```
Predicting-Cancer-Malignant-or-Benign/
│
├── predicting-cancer-malignant-or-benign-project.ipynb   # Main notebook
└── README.md
```

---

## ⚙️ Getting Started

### Prerequisites

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

### Run the Notebook

```bash
git clone https://github.com/alirezaderavi/Predicting-Cancer-Malignant-or-Benign.git
cd Predicting-Cancer-Malignant-or-Benign
jupyter notebook predicting-cancer-malignant-or-benign-project.ipynb
```

---

## 📊 Workflow

1. **Data Loading** — Import and inspect the dataset (569 samples, 30 features)
2. **EDA** — Visualize distributions, class balance, and feature correlations
3. **Preprocessing** — Handle missing values, encode labels, scale features
4. **Modeling** — Train binary classifiers (Logistic Regression, SVM, Random Forest, etc.)
5. **Evaluation** — Focus on **recall** to minimize false negatives in malignant cases
6. **Insights** — Identify the most predictive cell nucleus features

---

## 🔍 Key Considerations

> In medical classification tasks, **false negatives are more dangerous than false positives** — missing a malignant tumor is far more harmful than a false alarm. Model evaluation therefore emphasizes **recall** for the malignant class alongside overall accuracy.

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to open a pull request or issue.

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

## 👤 Author

**Alireza Deravi**  
[GitHub](https://github.com/alirezaderavi)
