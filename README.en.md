# Corporate Bankruptcy Prediction · Modeling

[Español](README.md) · **English**

A binary classification model that estimates a company's bankruptcy risk from its financial statements, using the *Taiwanese Bankruptcy Prediction* dataset (6,819 companies and 95 financial ratios, with a very small bankrupt class).

<p align="center">
  <a href="https://lauraformore.github.io/BancarrotaEmpresarial_ML/"><img src="https://img.shields.io/badge/Read%20the%20book-2C5364?style=for-the-badge"/></a>
  <a href="https://dashboardvisualitation.vercel.app"><img src="https://img.shields.io/badge/Dashboard-2C99B8?style=for-the-badge"/></a>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white"/>
</p>

## Description

The project follows an **EDA → preprocessing → model → evaluation** workflow:

- Percentile winsorizing, removal of the constant `Net Income Flag` variable, and standardization
- Class imbalance handled with `class_weight='balanced'`
- Logistic regression evaluated with a confusion matrix, ROC and Precision-Recall curves
- Decision threshold tuning, since the costliest error here is missing a company that will go bankrupt (so **Recall** and **ROC-AUC** are prioritized)

## Getting started

### Prerequisites

Python 3.10 or later.

### Installation

```bash
git clone https://github.com/lauraformore/BancarrotaEmpresarial_ML.git
cd BancarrotaEmpresarial_ML
pip install -r requirements.txt
```

## Usage

Open the `EDA.ipynb` and `PREPROCESAMIENTO.ipynb` notebooks, or build the book:

```bash
jupyter-book build .
```

The output is written to `_build/html/index.html`. A GitHub Actions workflow publishes the book to GitHub Pages on every change. The notebooks and book are in Spanish.

## Full project

| Stage | Repository |
|---|---|
| EDA in Python | [BancarrotaEmpresarial_VIZ](https://github.com/lauraformore/BancarrotaEmpresarial_VIZ) |
| EDA in R | [BancarrotaEmpresarial_R](https://github.com/lauraformore/BancarrotaEmpresarial_R) |
| Modeling | this repository |
| Dashboard | [DASH_VIZ](https://github.com/lauraformore/DASH_VIZ) |

## Authors

Laura Rivera and Natalý Cárdenas · Department of Mathematics, Physics and Data Science, Universidad del Norte. Course: Data Visualization and Machine Learning.

Data: [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/572/taiwanese+bankruptcy+prediction).

## License

Distributed under the MIT License. See [`LICENSE`](LICENSE).
