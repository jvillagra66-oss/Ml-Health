 🏥 Proyecto de Predicción de Enfermedades Cardíacas (UCI)

Este proyecto implementa un flujo de trabajo completo de Machine Learning enfocado en la salud cardiovascular. A través del análisis exploratorio de datos (EDA), preprocesamiento automatizado, ingeniería de variables y modelado predictivo de clasificación y regresión, analizamos el conjunto de datos de enfermedades cardíacas de la **UCI (University of California, Irvine)** para estimar riesgos clínicos.

---

## 📋 Estructura y Flujo del Proyecto Actualizado

### 1. Conexión e Importación de Datos
* **Entorno de Trabajo:** Google Colab integrado con Google Drive para la ingesta del archivo `heart_disease_uci.csv`.
* **Librerías Clave:** `pandas`, `numpy`, `matplotlib`, `seaborn`, `ipywidgets` y `scikit-learn`.
* **Dataset:** 920 registros clínicos y 16 columnas con historial de variables médicas críticas.

### 2. Análisis Exploratorio de Datos (EDA) y Visualizaciones Clínicas
* **Auditoría de Datos:** Inspección estructural mediante `info()`, estadística descriptiva con `describe()` y confirmación de la ausencia de registros duplicados.
* **Variable Objetivo (`num` y `enfermo`):** Redefinición del diagnóstico original a una variable binaria (`enfermo`: `1` si presenta riesgo cardíaco, `0` si es normal) para priorizar la prevención médica.
* **Auditoría de Vacíos:** Identificación gráfica y cuantitativa de valores faltantes (principalmente en variables como `ca`, `thal` y `slope`).
* **Distribución y Correlación:** Análisis del perfil de edad de los pacientes y mapas de calor con las correlaciones estadísticas de las variables numéricas.

### 3. Preprocesamiento Automatizado e Ingeniería de Variables
* **Pipeline de Datos:** Construcción de pipelines con `ColumnTransformer` para imputar numéricas (media) y categóricas (moda), acompañado de escalado estándar y codificación One-Hot.
* **Preprocesamiento Manual Optimizado:** Creación de variables dummy mediante `get_dummies` sobre factores determinantes (`sex`, `cp`) y normalización MinMax de variables continuas (`age`, `trestbps`, `chol`).

### 4. División de Datos (Split)
* Partición robusta utilizando un **80% de datos para entrenamiento** (736 registros) y **20% para evaluación final** (184 registros) para asegurar la validez de los resultados de prueba.

### 5. Clasificación Predictiva (Riesgo Cardíaco)
* **Regresión Logística:** Clasificación con ajuste clínico del umbral de decisión a **47%** para balancear de forma efectiva la precisión y la sensibilidad (*recall*), obteniendo un balance de sensibilidad alto para proteger la salud de los pacientes.
* **K-Nearest Neighbors (KNN):** Clasificación basada en distancia utilizando la edad y presión arterial sistólica del paciente, alcanzando una exactitud global del **64%**.

### 6. Modelado de Regresión Lineal (Estimación de Colesterol)
* **Algoritmo:** Regresión Lineal Multivariable.
* **Objetivo:** Predecir los niveles de colesterol (`chol`) utilizando factores explicativos clínicos.
* **Métricas de Evaluación Obtenidas:**
  * **MAE (Error Absoluto Medio):** **0.14**
  * **MSE (Error Cuadrático Medio):** **0.0315**
  * **$R^2$ Score:** **0.0314**

### 7. Simuladores Interactivos
* **Simulador de Regresión:** Widget dinámico para experimentar visualmente con la pendiente ($a$) y el intercepto ($b$) calculando el MSE en tiempo real.
* **Simulador KNN:** Panel visual interactivo en dos dimensiones (Edad vs. Presión Arterial) para clasificar perfiles interactivos.

### 8. Clasificación con Árboles de Decisión y Control de Sobreajuste (¡Completado!)
* **Árbol Completo (Sin Podar):** Demostración empírica de Overfitting con una exactitud de entrenamiento del **82.7%** frente a una exactitud de evaluación (Test) de tan solo **58.2%**.
* **Árbol Podado (Poda Controlada):** Implementación exitosa con profundidad controlada (`max_depth=3`). Corregimos las variables del espacio de trabajo de visualización, logrando mitigar la memorización del árbol y mejorando la capacidad de generalización en el conjunto de pruebas:
  * **Exactitud en Entrenamiento (Train):** **63.9%**
  * **Exactitud en Est (Test):** **66.3%**
  * **Resultado:** El modelo generaliza de forma balanceada y proporciona una estructura clínica clara y explicable para la toma de decisiones.

### 9. Bosques Aleatorios e Inspección del Modelo (¡Comenzado!)
* **Objetivo:** Entrenar un clasificador robusto ensamble de tipo `RandomForestClassifier` e inspeccionar cuáles variables clínicas son más determinantes para el diagnóstico médico a través de técnicas avanzadas como *Feature Importance* y *Permutation Importance*. Hemos iniciado con la comparación del árbol de decisión inicial frente al ensamble de árboles.
