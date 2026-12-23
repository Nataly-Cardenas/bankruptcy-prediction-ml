# Predicción de bancarrota empresarial · Modelado

**Español** · [English](README.en.md)

<p align="center">
  <a href="https://nataly-cardenas.github.io/bankruptcy-prediction-ml/"><img src="https://raw.githubusercontent.com/Nataly-Cardenas/Nataly-Cardenas/main/assets/proyectos/bankruptcy-prediction-ml.svg" width="100%" alt="Predicción de bancarrota empresarial"/></a>
</p>

<p align="center">
  <a href="https://nataly-cardenas.github.io/bankruptcy-prediction-ml/"><img src="https://img.shields.io/badge/Leer%20el%20libro-0601AB?style=for-the-badge" alt="Leer el libro"/></a>
  <a href="https://dashboardvisualitation.vercel.app"><img src="https://img.shields.io/badge/Dashboard-2044FA?style=for-the-badge" alt="Dashboard"/></a>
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
| EDA en Python | [BancarrotaEmpresarial_VIZ](https://github.com/lauraformore/BancarrotaEmpresarial_VIZ) |
| EDA en R | [BancarrotaEmpresarial_R](https://github.com/lauraformore/BancarrotaEmpresarial_R) |
| **Modelado** | este repositorio |
| Dashboard | [DASH_VIZ](https://github.com/lauraformore/DASH_VIZ) |

## Autoras

- **Laura Rivera** · [GitHub](https://github.com/lauraformore)
- **Natalý Cárdenas** · [GitHub](https://github.com/Nataly-Cardenas)

Departamento de Matemáticas, Física y Ciencia de Datos, Universidad del Norte. Asignatura: Visualización de Datos y Machine Learning. Publicado originalmente en [lauraformore/BancarrotaEmpresarial_ML](https://github.com/lauraformore/BancarrotaEmpresarial_ML).

Distribuido bajo la [licencia MIT](LICENSE).
