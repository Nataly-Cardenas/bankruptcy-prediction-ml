# Predicción de bancarrota empresarial · Modelado

**Español** · [English](README.en.md)

Modelo de clasificación binaria que estima el riesgo de quiebra de una empresa a partir de sus estados financieros, con el dataset *Taiwanese Bankruptcy Prediction* (6.819 empresas y 95 ratios financieros, con una clase de quiebra muy minoritaria).

<p align="center">
  <a href="https://lauraformore.github.io/BancarrotaEmpresarial_ML/"><img src="https://img.shields.io/badge/Ver%20libro-2C5364?style=for-the-badge"/></a>
  <a href="https://dashboardvisualitation.vercel.app"><img src="https://img.shields.io/badge/Dashboard-2C99B8?style=for-the-badge"/></a>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white"/>
</p>

## Descripción

El proyecto sigue el flujo **EDA → preprocesamiento → modelo → evaluación**:

- Winsorizing por percentiles, eliminación de la variable constante `Net Income Flag` y estandarización
- Manejo del desbalance con `class_weight='balanced'`
- Regresión logística evaluada con matriz de confusión, curvas ROC y Precision-Recall
- Ajuste del umbral de decisión, porque en este problema lo más costoso es no detectar una empresa que va a quebrar (por eso se priorizan **Recall** y **ROC-AUC**)

## Comenzando

### Requisitos

Python 3.10 o superior.

### Instalación

```bash
git clone https://github.com/lauraformore/BancarrotaEmpresarial_ML.git
cd BancarrotaEmpresarial_ML
pip install -r requirements.txt
```

## Uso

Abrir los notebooks `EDA.ipynb` y `PREPROCESAMIENTO.ipynb`, o compilar el libro:

```bash
jupyter-book build .
```

El resultado queda en `_build/html/index.html`. El flujo de GitHub Actions publica el libro en GitHub Pages en cada cambio.

## Proyecto completo

| Etapa | Repositorio |
|---|---|
| EDA en Python | [BancarrotaEmpresarial_VIZ](https://github.com/lauraformore/BancarrotaEmpresarial_VIZ) |
| EDA en R | [BancarrotaEmpresarial_R](https://github.com/lauraformore/BancarrotaEmpresarial_R) |
| Modelado | este repositorio |
| Dashboard | [DASH_VIZ](https://github.com/lauraformore/DASH_VIZ) |

## Autoras

Laura Rivera y Natalý Cárdenas · Departamento de Matemáticas, Física y Ciencia de Datos, Universidad del Norte. Asignatura: Visualización de Datos y Machine Learning.

Datos: [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/572/taiwanese+bankruptcy+prediction).

## Licencia

Distribuido bajo la licencia MIT. Ver [`LICENSE`](LICENSE).
