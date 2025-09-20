# Detección de Fraude con Ensemble y Balanceo

Este proyecto implementa un sistema de detección de fraude utilizando técnicas de aprendizaje automático, específicamente modelos ensemble y métodos de balanceo de clases. El objetivo principal es identificar transacciones fraudulentas maximizando el recall (sensibilidad) para la clase de fraude, ajustando el umbral de decisión y generando métricas y gráficas completas para su análisis y reporte.

## Características principales

- **Preprocesamiento automático** de variables numéricas y categóricas.
- **Balanceo de clases** mediante submuestreo o SMOTE.
- **Modelos ensemble**: combinación de Random Forest, Gradient Boosting y Regresión Logística, junto con EasyEnsemble.
- **Ajuste automático del umbral** para alcanzar un recall objetivo configurable.
- **Generación de métricas clave**: ROC-AUC, PR AUC, Balanced Accuracy, MCC, entre otras.
- **Visualización automática**: matrices de confusión, curvas ROC y PR, distribución de scores, curva KS, etc.
- **Salida organizada**: todas las gráficas y métricas se guardan en una carpeta de salida con timestamp.

## Uso

1. Coloca tu archivo de datos (por ejemplo, `Variant_III.csv`) en el mismo directorio.
2. Ejecuta el script principal:

   ```sh
   python fd_faster.py

## Link de datos
https://www.kaggle.com/datasets/sgpjesus/bank-account-fraud-dataset-neurips-2022?resource=download&select=Base.csv
