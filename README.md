# 🏥 Proyecto de Predicción de Enfermedades Cardíacas (UCI)

Este repositorio contiene un flujo de trabajo completo para el análisis exploratorio de datos (EDA), la limpieza, el preprocesamiento, la simulación interactiva y el entrenamiento de un modelo predictivo sobre un conjunto de datos de enfermedades cardíacas de la **UCI (University of California, Irvine)**.

El objetivo de este proyecto es estructurar de manera óptima las variables clínicas y demográficas para clasificar de forma temprana la presencia de afecciones cardíacas en los pacientes.

---

## 📋 Estructura y Flujo del Proyecto

### 1. Conexión e Importación de Datos
* **Entorno:** Google Colab con montaje en Google Drive para la gestión del archivo `heart_disease_uci.csv`.
* **Librerías principales:** `pandas`, `numpy`, `matplotlib`, `seaborn`, `ipywidgets` y `scikit-learn`.
* **Conjunto de datos:** 920 registros clínicos y 16 columnas iniciales.

### 2. Análisis Exploratorio de Datos (EDA) y Visualizaciones Clínicas
* **Auditoría de Datos:** Inspección de tipos de datos (`df.info()`), distribución estadística (`df.describe()`) y valores duplicados.
* **Visualización de la Variable Objetivo:**
  * **Original (`num`):** Distribución del diagnóstico de `0` (ausente) a `4` (gravedad máxima).
  * **Binaria (`enfermo`):** Transformación a clasificación binaria (`1` si presenta enfermedad cardíaca, `0` si no) para facilitar la prevención médica.
* **Análisis de Valores Faltantes:** Gráfico de barras ordenado para identificar variables con mayor necesidad de imputación (como `ca`, `thal` y `slope`).
* **Estudio de Distribución y Relaciones:**
  * **Distribución de Edad:** Gráfico de frecuencias que revela que la mayor parte de la población de estudio se concentra entre los 50 y 65 años.
  * **Mapa de Calor de Correlaciones:** Análisis de interdependencia clínica que evidencia que factores como el número de vasos coloreados (`ca`) y el electrocardiograma de esfuerzo (`oldpeak`) son fuertes predictores de una afección cardíaca (`enfermo`).

### 3. Preprocesamiento Automatizado (Pipelines)
* Estructura de transformación mediante `ColumnTransformer`:
  * **Numéricas:** Imputación por la media y escalado estándar (`StandardScaler`).
  * **Categóricas:** Imputación por moda (`most_frequent`) y codificación con `OneHotEncoder`.
  * *Corrección de nombres:* Ajuste del descriptor de `'trestbs'` a `'trestbps'` (presión arterial en reposo).

### 4. Normalización Manual e Ingeniería de Características
Flujo personalizado sobre un DataFrame `df_model` para alimentar de forma óptima el modelo final:
* **Imputación de Nulos:** Reemplazo de valores faltantes en `'trestbps'` y `'chol'` utilizando su mediana para evitar sesgos por valores extremos.
* **Escalado MinMax:** Normalización de `'age'`, `'trestbps'` y `'chol'` para acotar sus valores estrictamente en el rango `[0, 1]`.
* **Codificación de Categóricas:** Aplicación manual de variables dummy (`pd.get_dummies`) sobre `'sex'` y `'cp'` (tipo de dolor de pecho).

### 5. Consolidación y Limpieza Final
* Unión de características preprocesadas (`x`) y etiqueta objetivo (`y`), aplicando un descarte global de filas con vacíos residuales (`dropna()`) para garantizar datos 100% limpios.

### 6. División de Datos
* Partición aleatoria bajo una proporción **80% entrenamiento** (`x_train`, `y_train`) y **20% evaluación** (`x_test`, `y_test`), utilizando una semilla de reproducibilidad (`random_state=42`).

### 7. Entrenamiento, Evaluación y Ajuste de Umbral
* **Algoritmo:** Regresión Logística (`modelo_surf`).
* **Métricas con Umbral Estándar (50%):** Rendimiento general equilibrado con un **79% de exactitud (Accuracy)** en el conjunto de prueba.
* **Optimización de Umbral de Decisión (47%):** Ajuste fino del umbral para priorizar la sensibilidad clínica en la identificación de pacientes en riesgo, logrando una detección oportuna de casos reales de afecciones cardíacas.

### 8. Simulación Interactiva de Regresión Lineal
* Implementación de un simulador visual con `ipywidgets` para entender el impacto del ajuste de la pendiente (`a`) e intercepto (`b`) en el Error Cuadrático Medio (MSE) utilizando variables reales de nuestro conjunto de datos.
