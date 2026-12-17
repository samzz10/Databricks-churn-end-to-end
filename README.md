# Predicción de Churn en E-commerce — Pipeline End-to-End en Databricks

Proyecto **End-to-End** de **Data Engineering + Machine Learning (MLOps)** construido en **Databricks** utilizando arquitectura **Medallion (Bronze, Silver, Gold)**, **Delta Lake**, **MLflow** y **Unity Catalog** sobre el dataset histórico **Online Retail II**.

---

## Arquitectura del Pipeline

online_retail_II.csv (Unity Catalog Managed Volume)
        │
        ▼
  [BRONZE] bronze_online_retail
        │  Ingesta cruda a Delta Lake + columna de auditoría (fecha_ingesta)
        ▼
  [SILVER] Datos limpios y consistentes
        │  Limpieza de nulos, cancelaciones y deduplicación (CTEs + ROW_NUMBER)
        ▼
   [GOLD] gold_clientes_churn
        │  Feature Engineering: frecuencia, monto_total, prom_dias_compra -> es_churn
        ▼
  [MLflow Experiments]
        │  Evaluación justa: RandomForest_Baseline vs. XGBoost_v1
        ▼
  [Unity Catalog Model Registry]
        │  workspace.default.modelo_churn (Version 1, con infer_signature)
        ▼
  [BATCH INFERENCE] gold_predicciones_churn (Delta Lake)
           Consumo desde Registry + validación SQL de aciertos, FP y FN

---

## Estructura del Proyecto

* **`notebooks/01_ingesta_bronze.ipynb`** — Ingesta del archivo crudo `online_retail_II.csv` desde el Managed Volume (`/Volumes/workspace/default/raw_data/online_retail_II.csv`) hacia **Delta Lake** (`bronze_online_retail`), añadiendo la columna de auditoría `fecha_ingesta` con `current_timestamp()`.
* **`notebooks/02_limpieza_silver.ipynb`** — Auditoría de calidad (nulos en `customer_id`, facturas canceladas `LIKE 'C%'`, cantidades/precios inválidos) y deduplicación de registros en SQL utilizando **CTEs (`WITH`)** y **Window Functions (`ROW_NUMBER()`)**.
* **`notebooks/03_feature_engineering_gold.ipynb`** — Construcción de variables predictivas agregadas por cliente (`frecuencia`, `monto_total`, `prom_dias_compra`) y etiquetado de la variable objetivo `es_churn` en `gold_clientes_churn`.
* **`notebooks/04_entrenamiento_mlflow.ipynb`** — División `train_test_split` (80/20, `random_state=42`), entrenamiento y comparación en **MLflow**, registro del modelo ganador con `infer_signature` e `input_example` en **Unity Catalog**, inferencia batch y validación SQL sobre `gold_predicciones_churn`.

---

## Comparativa de Modelos (MLflow Experiments)

Ambos modelos fueron evaluados sobre exactamente los **mismos 1,176 clientes de prueba (`X_test`, `y_test`)** para garantizar una comparación justa:

| Modelo | Accuracy | F1-Score | ROC-AUC |
| :--- | :---: | :---: | :---: |
| `RandomForest_Baseline` | `0.720` | `0.730` | `0.780` |
| **`XGBoost_v1` (Ganador)** | **`0.729`** | **`0.739`** | **`0.797`** |

### Decisión Técnica y de Negocio
Se seleccionó **`XGBoost_v1`** como modelo de producción y se registró en Unity Catalog como **`workspace.default.modelo_churn` (Version 1)** por superar al baseline en las tres métricas y lograr una mejor separación del riesgo (**ROC-AUC ~80%**).

---

## Validación SQL de Inferencia Batch (`gold_predicciones_churn`)

Al cargar el modelo directamente desde el registro (`models:/workspace.default.modelo_churn/1`) y evaluar el conjunto de prueba en Delta Lake:

| Métrica | Resultado |
| :--- | :---: |
| **Total de clientes evaluados** | `1,176` |
| **Aciertos totales** | `857` (`72.87%`) |
| **Falsos Positivos (FP)** | `172` |
| **Falsos Negativos (FN)** | `147` |

    SELECT 
        COUNT(*) AS total_clientes,
        SUM(CASE WHEN prediccion_churn = real_churn THEN 1 ELSE 0 END) AS aciertos,
        SUM(CASE WHEN prediccion_churn = 1 AND real_churn = 0 THEN 1 ELSE 0 END) AS falsos_positivos,
        SUM(CASE WHEN prediccion_churn = 0 AND real_churn = 1 THEN 1 ELSE 0 END) AS falsos_negativos,
        ROUND(SUM(CASE WHEN prediccion_churn = real_churn THEN 1 ELSE 0 END) * 100.0 / COUNT(*), 2) AS accuracy_pct
    FROM gold_predicciones_churn;

> **Criterio de negocio:** El modelo se evaluó con un umbral estándar de `0.50`. Si el costo de perder un cliente supera al costo de una campaña de retención (ej. correo o cupón), se recomienda reducir el umbral de probabilidad (ej. `0.35`) para minimizar los **Falsos Negativos** sin afectar el `ROC-AUC`.

---

## Capturas del Proyecto

![MLflow Experiments](images/mlflow_experiments.png)
![Unity Catalog Model](images/unity_catalog_model.png)
![Validación SQL](images/validation_sql.png)

---

## Stack Tecnológico
* **Plataforma:** Databricks (Unity Catalog, Managed Volumes)
* **Almacenamiento:** Delta Lake
* **Procesamiento:** PySpark & Spark SQL (CTEs, Window Functions)
* **Machine Learning & MLOps:** Python, Scikit-learn, XGBoost, MLflow (Tracking, Model Registry, `infer_signature`, Batch Inference)

---

## Mejoras Futuras
* Incorporar nuevas variables en la capa Gold (*Feature Engineering*: gasto de los últimos 90 días, ticket promedio y tendencia de compra) para superar el techo actual de `ROC-AUC ~0.80`.
* Automatizar la ejecución del pipeline completo con **Databricks Workflows**.
