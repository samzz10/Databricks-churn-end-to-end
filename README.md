# Predicción de Churn en E-commerce — Pipeline End-to-End en Databricks

Proyecto **End-to-End** de **Data Engineering + Machine Learning (MLOps)** construido en **Databricks** utilizando arquitectura **Medallion (Bronze, Silver, Gold)**, **Delta Lake**, **MLflow** y **Unity Catalog** sobre el dataset histórico **Online Retail II**.

---

## Arquitectura del Pipeline

```text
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
