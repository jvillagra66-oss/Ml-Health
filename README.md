# 🏥 Proyecto de Predicción de Enfermedades Cardíacas (UCI)

Este repositorio contiene un flujo de trabajo completo para el análisis exploratorio de datos (EDA), la limpieza, el preprocesamiento, la simulación interactiva y el entrenamiento de modelos predictivos sobre un conjunto de datos de enfermedades cardíacas de la **UCI (University of California, Irvine)**.

El objetivo de este proyecto es estructurar de manera óptima las variables clínicas y demográficas para clasificar de forma temprana la presencia de afecciones cardíacas en los pacientes, así como explorar la estimación de variables fisiológicas continuas.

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
* **Análisis de Valores Faltantes:** Gráfico de barras ordenado para identificar variables con mayor necesidad de imputación.
* **Estudio de Distribución y Relaciones:**
  * **Distribución de Edad:** Revela concentración entre los 50 y 65 años.
  * **Mapa de Calor de Correlaciones:** Análisis de interdependencia clínica.

### 3. Preprocesamiento Automatizado (Pipelines)
* Estructura de transformación mediante `ColumnTransformer` para variables categóricas y numéricas.

### 4. Normalización Manual e Ingeniería de Características
* **Imputación de Nulos:** Reemplazo de nulos en `'trestbps'` y `'chol'` utilizando su mediana.
* **Escalado MinMax:** Normalización de `'age'`, `'trestbps'` y `'chol'` en el rango `[0, 1]`.
* **Codificación de Categóricas:** Aplicación manual de variables dummy (`pd.get_dummies`) sobre `'sex'` y `'cp'`.

### 5. Consolidación y Limpieza Final
* Unión de características y etiqueta objetivo, con un descarte global de filas con vacíos residuales.

### 6. División de Datos
* Partición aleatoria bajo una proporción **80% entrenamiento** y **20% evaluación**.

### 7. Entrenamiento, Evaluación y Ajuste de Umbral (Clasificación)
* **Algoritmo:** Regresión Logística (`modelo_surf`).
* **Optimización de Umbral de Decisión (47%):** Ajuste para priorizar la sensibilidad clínica en la identificación de pacientes en riesgo.

### 8. Simulación Interactiva de Regresión Lineal
* Simulador visual con `ipywidgets` para sintonizar pendiente (`a`) e intercepto (`b`) analizando el Error Cuadrático Medio (MSE).

### 9. Modelado de Regresión Lineal Predictivo
* **Algoritmo:** Regresión Lineal de Scikit-Learn (`model_lin`).
* **Estrategia:** Predicción del nivel de colesterol (`chol`) como variable continua a partir de variables clínicas como edad (`age`), presión arterial (`trestbps`), tipo de dolor de pecho y sexo del paciente.

### 10. Evaluación del Modelo de Regresión
* **Métrica:** Cálculo del Error Absoluto Medio (MAE) obteniendo un resultado final optimizado de **0.14** sobre el conjunto de prueba.
