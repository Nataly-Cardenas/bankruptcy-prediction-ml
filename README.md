# Predicción de bancarrota empresarial · Modelado

<details>
<summary><b>🇬🇧 Read in English</b></summary>
<br>

**Corporate Bankruptcy Prediction · Modeling**


<p align="center">
  <a href="https://nataly-cardenas.github.io/bankruptcy-prediction-ml/"><img src="https://raw.githubusercontent.com/Nataly-Cardenas/Nataly-Cardenas/main/assets/proyectos/bankruptcy-prediction-ml-en.svg" width="100%" alt="Corporate bankruptcy prediction"/></a>
</p>

<p align="center">
  <a href="https://nataly-cardenas.github.io/bankruptcy-prediction-ml/"><img src="https://img.shields.io/badge/Read%20the%20book-0601AB?style=for-the-badge" alt="Read the book"/></a>
  <a href="https://github.com/Nataly-Cardenas/bankruptcy-dashboard-dash"><img src="https://img.shields.io/badge/Dashboard-2044FA?style=for-the-badge" alt="Dashboard"/></a>
  <a href="https://archive.ics.uci.edu/dataset/572/taiwanese+bankruptcy+prediction"><img src="https://img.shields.io/badge/UCI%20data-776EFE?style=for-the-badge" alt="UCI data"/></a>
  <img src="https://img.shields.io/badge/Python%20%C2%B7%20scikit--learn-0601AB?style=for-the-badge" alt="Python and scikit-learn"/>
</p>

Binary classification model that estimates a company's bankruptcy risk from its financial statements. It uses the *Taiwanese Bankruptcy Prediction* dataset: **6,819 companies** listed on the Taiwan Stock Exchange (1999–2009) and **95 financial ratios**. Only 3.23% went bankrupt, so the challenge is finding the minority without ignoring it.

*The notebooks and the book are in Spanish.*

## Results

Logistic regression with balanced classes, measured on 1,364 test companies (44 bankrupt):

| Decision threshold | Bankruptcies detected | Recall | Precision | False alarms |
|---|:---:|:---:|:---:|:---:|
| 0.5 (default) | 39 of 44 | 0.886 | 0.210 | 147 |
| **0.328 (chosen)** | **40 of 44** | **0.909** | 0.154 | 219 |

**ROC AUC: 0.948** · **Average Precision: 0.424** (a random classifier would score about 0.032).

The lower threshold was chosen because the costliest error is failing to flag a company that will go bankrupt. In exchange, false alarms increase. A GridSearchCV search (24 combinations, 5 folds) did not improve on this model.

## Methodology

**Steps:** 6,819 companies and 95 ratios → stratified 80/20 split → EDA on train only → winsorizing (1st and 99th percentiles) → scaling → balanced logistic regression → threshold tuning.

- **No data leakage:** limits and scalers are computed on the training data only.
- **Extreme values:** capped at the 1st and 99th percentiles (1.88% of the cells).
- **Hybrid scaling:** `RobustScaler` for 88 variables and `StandardScaler` for 5 with inconsistent scales.
- **Imbalance:** `class_weight='balanced'` gives more weight to bankrupt companies.

## Limitations

- The threshold was chosen on the test set curve, so its result may be somewhat optimistic.
- Some ratios are near duplicates (such as the ROA versions), which makes some coefficients unstable.
- Precision is low: it works as an early warning, not as a verdict.

## Contents

| File | What it contains |
|---|---|
| `EDA.ipynb` | Data quality, distributions, extreme values and relationship with bankruptcy |
| `PREPROCESAMIENTO.ipynb` | Preparation, logistic regression, curves, coefficients, threshold and pipeline |
| `train_test_split.pkl` | Train/test split used for modeling |
| `index.md`, `_config.yml`, `_toc.yml` | Jupyter Book cover and configuration |

## How to run it

Python 3.10 or later is required.

```bash
git clone https://github.com/Nataly-Cardenas/bankruptcy-prediction-ml.git
cd bankruptcy-prediction-ml
pip install -r requirements.txt        # to build the book
jupyter-book build .
```

The book is written to `_build/html/index.html` and uses the saved outputs. To run the notebooks, also install `pandas`, `scikit-learn`, `matplotlib` and `seaborn`. `PREPROCESAMIENTO.ipynb` starts from `train_test_split.pkl`; for `EDA.ipynb`, download the [UCI data](https://archive.ics.uci.edu/dataset/572/taiwanese+bankruptcy+prediction) and change the `read_csv()` path.

## The full project

| Stage | Repository |
|---|---|
| EDA in Python | [bankruptcy-eda-python](https://github.com/Nataly-Cardenas/bankruptcy-eda-python) |
| EDA in R | [bankruptcy-eda-r](https://github.com/Nataly-Cardenas/bankruptcy-eda-r) |
| **Modeling** | this repository |
| Dashboard | [bankruptcy-dashboard-dash](https://github.com/Nataly-Cardenas/bankruptcy-dashboard-dash) |

## Authors

- **Laura Rivera** · [GitHub](https://github.com/lauraformore)
- **Natalý Cárdenas** · [GitHub](https://github.com/Nataly-Cardenas)

Department of Mathematics, Physics and Data Science, Universidad del Norte. Course: Data Visualization and Machine Learning. Originally published at [lauraformore/BancarrotaEmpresarial_ML](https://github.com/lauraformore/BancarrotaEmpresarial_ML).

Distributed under the [MIT license](LICENSE).

</details>

<details open>
<summary><b>🇪🇸 Español</b></summary>
<br>

<p align="center">
  <a href="https://nataly-cardenas.github.io/bankruptcy-prediction-ml/"><img src="https://raw.githubusercontent.com/Nataly-Cardenas/Nataly-Cardenas/main/assets/proyectos/bankruptcy-prediction-ml.svg" width="100%" alt="Predicción de bancarrota empresarial"/></a>
</p>

<p align="center">
  <a href="https://nataly-cardenas.github.io/bankruptcy-prediction-ml/"><img src="https://img.shields.io/badge/Leer%20el%20libro-0601AB?style=for-the-badge" alt="Leer el libro"/></a>
  <a href="https://github.com/Nataly-Cardenas/bankruptcy-dashboard-dash"><img src="https://img.shields.io/badge/Dashboard-2044FA?style=for-the-badge" alt="Dashboard"/></a>
  <a href="https://archive.ics.uci.edu/dataset/572/taiwanese+bankruptcy+prediction"><img src="https://img.shields.io/badge/Datos%20UCI-776EFE?style=for-the-badge" alt="Datos UCI"/></a>
  <img src="https://img.shields.io/badge/Python%20%C2%B7%20scikit--learn-0601AB?style=for-the-badge" alt="Python y scikit-learn"/>
</p>

Modelo de clasificación binaria que estima el riesgo de quiebra de una empresa a partir de sus estados financieros. Usa el dataset *Taiwanese Bankruptcy Prediction*: **6.819 empresas** de la Bolsa de Taiwán (1999–2009) y **95 ratios financieros**. Solo el 3,23 % quebró, así que el reto es encontrar la minoría sin ignorarla.

## Resultados

Regresión logística con clases balanceadas, medida en 1.364 empresas de prueba (44 en quiebra):

| Umbral de decisión | Quiebras detectadas | Recall | Precisión | Falsas alarmas |
|---|:---:|:---:|:---:|:---:|
| 0,5 (por defecto) | 39 de 44 | 0,886 | 0,210 | 147 |
| **0,328 (elegido)** | **40 de 44** | **0,909** | 0,154 | 219 |

**AUC-ROC: 0,948** · **Average Precision: 0,424** (un clasificador aleatorio obtendría cerca de 0,032).

Se eligió el umbral más bajo porque el error más costoso es no advertir a una empresa que va a quebrar. A cambio, aumentan las falsas alarmas. Una búsqueda con GridSearchCV (24 combinaciones, 5 folds) no mejoró este modelo.

## Metodología

```mermaid
flowchart LR
    A[6.819 empresas<br/>95 ratios] --> B[División 80/20<br/>estratificada]
    B --> C[EDA solo<br/>con train]
    C --> D[Winsorizing<br/>percentiles 1 y 99]
    D --> E[Escalado]
    E --> F[Regresión logística<br/>balanceada]
    F --> G[Ajuste del<br/>umbral]
```

- **Sin fuga de información:** los límites y escaladores se calculan solo con los datos de entrenamiento.
- **Valores extremos:** se recortan a los percentiles 1 y 99 (1,88 % de las celdas).
- **Escalado híbrido:** `RobustScaler` para 88 variables y `StandardScaler` para 5 con escalas inconsistentes.
- **Desbalance:** `class_weight='balanced'` da más peso a las empresas en quiebra.

## Limitaciones

- El umbral se eligió con la curva del conjunto de prueba, por lo que su resultado puede ser algo optimista.
- Hay ratios casi duplicados (como las versiones del ROA), y eso vuelve inestables algunos coeficientes.
- La precisión es baja: sirve como alerta temprana, no como veredicto.

## Contenido

| Archivo | Qué contiene |
|---|---|
| `EDA.ipynb` | Calidad de los datos, distribuciones, valores extremos y relación con la quiebra |
| `PREPROCESAMIENTO.ipynb` | Preparación, regresión logística, curvas, coeficientes, umbral y pipeline |
| `train_test_split.pkl` | División de entrenamiento y prueba usada en el modelado |
| `index.md`, `_config.yml`, `_toc.yml` | Portada y configuración del Jupyter Book |

## Cómo ejecutarlo

Requiere Python 3.10 o superior.

```bash
git clone https://github.com/Nataly-Cardenas/bankruptcy-prediction-ml.git
cd bankruptcy-prediction-ml
pip install -r requirements.txt        # para construir el libro
jupyter-book build .
```

El libro queda en `_build/html/index.html` y usa las salidas guardadas. Para ejecutar los notebooks instala también `pandas`, `scikit-learn`, `matplotlib` y `seaborn`. `PREPROCESAMIENTO.ipynb` parte de `train_test_split.pkl`; para `EDA.ipynb`, descarga los [datos de UCI](https://archive.ics.uci.edu/dataset/572/taiwanese+bankruptcy+prediction) y cambia la ruta de `read_csv()`.

## El proyecto completo

| Etapa | Repositorio |
|---|---|
| EDA en Python | [bankruptcy-eda-python](https://github.com/Nataly-Cardenas/bankruptcy-eda-python) |
| EDA en R | [bankruptcy-eda-r](https://github.com/Nataly-Cardenas/bankruptcy-eda-r) |
| **Modelado** | este repositorio |
| Dashboard | [bankruptcy-dashboard-dash](https://github.com/Nataly-Cardenas/bankruptcy-dashboard-dash) |

## Autoras

- **Laura Rivera** · [GitHub](https://github.com/lauraformore)
- **Natalý Cárdenas** · [GitHub](https://github.com/Nataly-Cardenas)

Departamento de Matemáticas, Física y Ciencia de Datos, Universidad del Norte. Asignatura: Visualización de Datos y Machine Learning. Publicado originalmente en [lauraformore/BancarrotaEmpresarial_ML](https://github.com/lauraformore/BancarrotaEmpresarial_ML).

Distribuido bajo la [licencia MIT](LICENSE).

</details>
