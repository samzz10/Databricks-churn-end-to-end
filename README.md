# Predicción de Churn en E-commerce — Pipeline End-to-End en Databricks

> Proyecto **End-to-End** de **Data Engineering y Machine Learning (MLOps)** construido en **Databricks** utilizando Arquitectura **Medallion (Bronze, Silver, Gold)**, **Delta Lake**, **MLflow** y **Unity Catalog** sobre el dataset histórico **Online Retail II**.

---

## Objetivo

Construir un flujo de datos y Machine Learning en la nube que simule un entorno empresarial real: desde la ingesta de datos crudos y su limpieza con SQL avanzado, hasta el entrenamiento, gobernanza e inferencia batch de un modelo capaz de predecir el abandono de clientes (*Churn*).

---

## Arquitectura y Capas Implementadas

### Capa Bronze (`01_ingesta_bronze.ipynb`)
Ingesta de datos crudos sin modificaciones hacia **Delta Lake** para garantizar trazabilidad e inmutabilidad.

- Lectura del archivo `online_retail_II.csv` desde un **Unity Catalog Managed Volume** (`/Volumes/workspace/default/raw_data/online_retail_II.csv`)
- Incorporación de columna de auditoría `fecha_ingesta` con `current_timestamp()`
- Persistencia en tabla Delta: `bronze_online_retail`

### Capa Silver (`02_limpieza_silver.ipynb`)
Auditoría de calidad (*Data Profiling*) y transformación de datos en **Spark SQL**.

- Identificación y limpieza de clientes nulos (`customer_id IS NULL`)
- Filtrado de facturas canceladas (`invoice LIKE 'C%'`) y cantidades/precios inválidos (`<= 0`)
- Deduplicación de registros exactos utilizando **CTEs (`WITH`)** y **Window Functions (`ROW_NUMBER()`)**

### Capa Gold (`03_feature_engineering_gold.ipynb`)
Construcción de la tabla analítica a nivel de cliente lista para Machine Learning (`gold_clientes_churn`).

- Ingeniería de características (*Feature Engineering*):
  - `frecuencia` — número de compras realizadas
  - `monto_total` — gasto acumulado total por cliente
  - `prom_dias_compra` — intervalo promedio de días entre compras
- Etiquetado de la variable objetivo binaria `es_churn` (`1`: abandonó, `0`: activo)

### MLOps e Inferencia Batch (`04_entrenamiento_mlflow.ipynb`)
Entrenamiento comparativo, gobernanza en **Unity Catalog** y predicción batch en Delta Lake.

- División `train_test_split` (80/20, `random_state=42`) reutilizada en ambos modelos para evaluación justa sobre **1,176 clientes de prueba**
- Registro de experimentos en **MLflow Tracking**
- Gobernanza en **Unity Catalog Model Registry** (`workspace.default.modelo_churn`, **Version 1**) usando `infer_signature` e `input_example`
- Consumo directo desde el *Registry* e inserción de resultados en `gold_predicciones_churn`

---

## Resultados y Comparativa de Modelos

| Modelo | Accuracy | F1-Score | ROC-AUC |
| :--- | :---: | :---: | :---: |
| `RandomForest_Baseline` | `0.720` | `0.730` | `0.780` |
| **`XGBoost_v1` (Producción)** | **`0.729`** | **`0.739`** | **`0.797`** |

### Validación SQL de Inferencia Batch (`gold_predicciones_churn`)

| Métrica | Resultado |
| :--- | :---: |
| **Total de clientes evaluados** | `1,176` |
| **Aciertos totales** | `857` (`72.87%`) |
| **Falsos Positivos (FP)** | `172` |
| **Falsos Negativos (FN)** | `147` |

> **Criterio de negocio:** El modelo se evaluó con un umbral estándar de `0.50`. Si el costo de perder un cliente es mayor al de una campaña de retención, se recomienda bajar el umbral (ej. `0.35`) para reducir los **Falsos Negativos** sin afectar el `ROC-AUC`.

---

## Tecnologías

| Tecnología | Uso |
| :--- | :--- |
| **Databricks** | Plataforma Lakehouse y ejecución de notebooks |
| **Delta Lake** | Almacenamiento ACID en capas Bronze, Silver y Gold |
| **Unity Catalog** | Gobernanza de datos, *Managed Volumes* y *Model Registry* |
| **PySpark & Spark SQL** | Ingesta, CTEs y *Window Functions* (`ROW_NUMBER`) |
| **MLflow** | Seguimiento de experimentos, firmas y carga en producción |
| **XGBoost & Scikit-learn** | Entrenamiento y evaluación de modelos de clasificación |

---

## Estructura del proyecto

    Databricks-churn-end-to-end/
    ├── notebooks/
    │   ├── 01_ingesta_bronze.ipynb
    │   ├── 02_limpieza_silver.ipynb
    │   ├── 03_feature_engineering_gold.ipynb
    │   └── 04_entrenamiento_mlflow.ipynb
    ├── images/
    │   ├── mlflow_experiments.png
    │   ├── unity_catalog_model.png
    │   └── validation_sql.png
    ├── .gitignore
    └── README.md

---

## Capturas del proyecto

### MLflow Experiments
![MLflow Experiments](images/mlflow_experiments.png)

### Unity Catalog Model Registry
![Unity Catalog Model](images/unity_catalog_model.png)

### Validación SQL (`gold_predicciones_churn`)
![Validación SQL](images/validation_sql.png)

---

## Mejoras futuras

- Incorporar nuevas variables temporales en la capa Gold (gasto de los últimos 90 días, ticket promedio y tendencia de compra) para superar `ROC-AUC ~0.80`.
- Automatizar la ejecución del pipeline completo con **Databricks Workflows**.

---

## Autor

**Samuel Neira**  
Estudiante de Ingeniería de Sistemas y Ciencia de Datos  
Bogotá, Colombia

---

> *Proyecto desarrollado como parte de mi portafolio de Data Engineering y Machine Learning, implementando arquitectura Medallion, gobernanza y MLOps end-to-end en Databricks.*
