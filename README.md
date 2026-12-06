 🏥 Proyecto de Predicción de Enfermedades Cardíacas (UCI)

Este proyecto implementa un flujo de trabajo completo de Machine Learning enfocado en la salud cardiovascular. A través del análisis exploratorio de datos (EDA), preprocesamiento automatizado, ingeniería de variables y modelado predictivo, analizamos el conjunto de datos de enfermedades cardíacas de la **UCI (University of California, Irvine)** para clasificar el riesgo cardíaco y estimar valores fisiológicos continuos como el colesterol.

---

## 📋 Estructura y Flujo del Proyecto

### 1. Conexión e Importación de Datos
* **Entorno de Trabajo:** Google Colab integrado con Google Drive para la ingesta del archivo `heart_disease_uci.csv`.
* **Librerías Clave:** `pandas`, `numpy`, `matplotlib`, `seaborn`, `ipywidgets` y `scikit-learn`.
* **Dataset:** 920 registros clínicos y 16 columnas con historial de variables médicas críticas.

### 2. Análisis Exploratorio de Datos (EDA) y Visualizaciones Clínicas
* **Auditoría de Datos:** Inspección estructural mediante `info()`, estadística descriptiva con `describe()` y confirmación de la ausencia de registros duplicados.
* **Variable Objetivo (`num` y `enfermo`):**
  * Redefinición del diagnóstico original (`num`, escala 0-4) a una variable binaria (`enfermo`: `1` si presenta riesgo cardíaco, `0` si es normal) para priorizar la prevención médica.
* **Auditoría de Vacíos:** Identificación gráfica y cuantitativa de valores faltantes (principalmente en variables como `ca`, `thal` y `slope`).
* **Distribución y Correlación:** Análisis del perfil de edad de los pacientes y mapas de calor con las correlaciones estadísticas de las variables numéricas.

### 3. Preprocesamiento Automatizado e Ingeniería de Variables
* **Pipeline de Datos:** Construcción de pipelines con `ColumnTransformer` para imputar numéricas (media) y categóricas (moda), acompañado de escalado estándar y codificación One-Hot.
* **Preprocesamiento Manual Optimizado:** Creación de variables dummy mediante `get_dummies` sobre factores determinantes (`sex`, `cp`) y normalización MinMax de variables continuas (`age`, `trestbps`, `chol`).

### 4. División de Datos (Split)
* Partición robusta utilizando un **80% de datos para entrenamiento** (736 registros) y **20% para evaluación final** (184 registros) para evitar el sobreajustamiento.

### 5. Clasificación Predictiva (Riesgo Cardíaco)
* **Algoritmo:** Regresión Logística.
* **Ajuste Clínico del Umbral:** Se optimizó el umbral de decisión a **47%** para balancear de forma efectiva la precisión y la sensibilidad (*recall*), logrando identificar adecuadamente a los pacientes con riesgo cardíaco.
* **Evaluación:** Visualización del desempeño a través de matrices de confusión dinámicas y reportes completos de clasificación.

### 6. Modelado de Regresión Lineal (Estimación de Colesterol)
* **Algoritmo:** Regresión Lineal Multivariable.
* **Objetivo:** Predecir los niveles de colesterol (`chol`) como variable continua utilizando factores explicativos clínicos.
* **Métricas de Evaluación Obtenidas:**
  * **MAE (Error Absoluto Medio):** **0.14** (indicando un ajuste sumamente cercano en el espacio normalizado).
  * **MSE (Error Cuadrático Medio):** **0.0315**.
  * **$R^2$ Score:** **0.0314**.

### 7. Herramientas de Simulación Interactiva
* **Simulador de Regresión:** Widget dinámico para experimentar visualmente con la pendiente ($a$) y el intercepto ($b$) calculando el MSE en tiempo real.
* **Simulador KNN:** Panel visual interactivo en dos dimensiones (Edad vs. Presión Arterial) para clasificar el perfil de nuevos pacientes simulados utilizando el algoritmo de K-Vecinos Cercanos con visualización de distancias.
