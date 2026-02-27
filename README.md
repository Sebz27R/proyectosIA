# 📊 Machine Learning & Time Series Portfolio  
**Sebastián Ruiz**  
Estudiante de Ingeniería de Sistemas | Enfoque en Data Science & Model Engineering  

---

## 📌 Sobre este repositorio

Este repositorio reúne proyectos desarrollados durante el semestre académico enfocados en el diseño, construcción y evaluación de modelos de Machine Learning siguiendo la metodología CRISP-DM.

Incluye problemas de:

- Clasificación
- Regresión
- Agrupamiento (Clustering)
- Sistemas de recomendación
- Series de tiempo (Forecasting)

El enfoque principal es el modelado estructurado del problema, el tratamiento riguroso de datos y la evaluación crítica del desempeño de los modelos.

---

# 🧠 Metodología Aplicada: CRISP-DM

Cada proyecto sigue el ciclo completo:

## 1️⃣ Business Understanding
- Traducción del problema real a un problema de ML.
- Definición clara de variable objetivo.
- Selección de métricas adecuadas.

## 2️⃣ Data Understanding
- Análisis exploratorio (EDA).
- Distribución de variables.
- Identificación de outliers.
- Correlaciones y patrones temporales (cuando aplica).

## 3️⃣ Data Preparation
- Limpieza de datos.
- Imputación de valores faltantes.
- Balanceo de clases.
- Escalado y normalización.
- Feature engineering.
- Transformaciones temporales (lags, rolling windows en series de tiempo).

## 4️⃣ Modeling
- Comparación de múltiples algoritmos.
- Ajuste de hiperparámetros.
- Validación cruzada (o split temporal en forecasting).

## 5️⃣ Evaluation
- Clasificación: Accuracy, Precision, Recall, F1.
- Regresión: RMSE, MAE, R².
- Clustering: Silhouette Score.
- Series de tiempo: MAE, RMSE, validación fuera de muestra.

## 6️⃣ Deployment
- Serialización de modelos con `.pkl`.
- Preparación para inferencia futura.

---

# 📂 Proyectos Incluidos

---

## 🔹 Modelos de Clasificación
- Problemas binarios y multiclase.
- Balanceo de clases.
- Matriz de confusión.
- Análisis de sobreajuste.

Algoritmos utilizados:
- Logistic Regression
- Random Forest
- SVM
- KNN

---

## 🔹 Modelos de Regresión
- Predicción de variables continuas.
- Comparación entre modelos lineales y basados en árboles.
- Análisis de residuos.

Algoritmos utilizados:
- Linear Regression
- Random Forest Regressor

---

## 🔹 Clustering
- Segmentación no supervisada.
- Interpretación de clusters.
- Análisis de centroides.

Algoritmos utilizados:
- K-Means
- Hierarchical Clustering

---

## 🔹 Sistemas de Recomendación
- Matrices usuario-item.
- Cálculo de similitud.
- Enfoque colaborativo o basado en contenido.

---

## 🔹 Series de Tiempo (Forecasting)

- Análisis de tendencia y estacionalidad.
- Separación correcta entrenamiento/prueba respetando el orden temporal.
- Ingeniería de características temporales (lags, rolling statistics).
- Evaluación fuera de muestra.

Modelos utilizados:
- Regresión aplicada a series temporales.
- Modelos especializados de forecasting (si usaste Prophet o ARIMA lo agregas aquí).

---

# ⚙️ Stack Tecnológico

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib / Seaborn
- Pickle (.pkl)

---

# 🧩 Enfoque de Ingeniería

Este portafolio demuestra:

- Aplicación disciplinada de metodología formal.
- Pensamiento estructurado en modelado.
- Capacidad para trabajar con datos imperfectos.
- Evaluación rigurosa de desempeño.
- Separación clara entre entrenamiento e inferencia.
- Comprensión de problemas supervisados y no supervisados.
- Manejo de dependencias temporales en forecasting.

---

# 📈 Próximos Pasos

- Automatización de pipelines.
- Exposición de modelos vía API.
- Integración con arquitecturas más complejas.
- Despliegue en entornos cloud.

---

# 📬 Contacto

Sebastián Ruiz  
Ingeniería de Sistemas  
GitHub: (tu link)