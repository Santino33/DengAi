# Preprocesamiento de Datos para Clustering de Casos de Dengue mediante PCA y K-Means

## Resumen Ejecutivo

Este documento presenta la metodología completa de preprocesamiento aplicada al conjunto de datos del desafío DengAi para la predicción de brotes de dengue. El objetivo principal fue transformar las variables climáticas originales en un conjunto optimizado de características que permitieran aplicar el algoritmo de clustering K-Means de manera efectiva. Se documentan cada una de las etapas del pipeline de preprocesamiento, desde la carga inicial de datos hasta la validación del modelo final, incluyendo los resultados cuantitativos obtenidos en cada fase.

---

## 1. Introducción y Contexto

### 1.1 Planteamiento del Problema

El dengue es una enfermedad transmitida por mosquitos que representa una amenaza significativa para la salud pública en regiones tropicales y subtropicales alrededor del mundo. La capacidad de predecir cuándo y dónde podrían ocurrir brotes de dengue permitiría a las autoridades de salud tomar medidas preventivas oportunas, optimizando la distribución de recursos médicos y implementando campañas de control de mosquitos de manera más eficiente.

En este contexto, el desafío DengAi (competencia de Kaggle) propone desarrollar modelos predictivos utilizando datos climáticos y demográficos para estimar el número de casos de dengue en dos ciudades: San Juan (Puerto Rico) e Iquitos (Perú). El presente trabajo aborda el problema desde una perspectiva no supervisada, aplicando técnicas de clustering para identificar patrones temporales que caractericen diferentes niveles de incidencia de la enfermedad.

### 1.2 Enfoque Metodológico

La metodología propuesta se fundamenta en la combinación de Análisis de Componentes Principales (PCA) con el algoritmo de clustering K-Means. Esta aproximación fue seleccionada por las siguientes razones:

1. **Naturaleza no supervisada del problema**: Dado que K-Means es un algoritmo de aprendizaje no supervisado, no requiere etiquetas de clase. Esto es particularmente útil en datos epidemiológicos donde definir "étiquetas" de outbreak sería arbitrario.

2. **Reducción de dimensionalidad**: Las variables climáticas originales presentan alta correlación entre sí, lo que genera redundancia informativa. PCA permite comprimir esta información en un número menor de componentes ortogonales.

3. **Interpretación de clusters**: Los componentes principales resultantes del PCA pueden interpretarse como "modos de variación" del sistema climatico, facilitando la comprensión de qué características definen cada cluster.

---

## 2. Carga y Exploración Inicial de Datos

### 2.1 Fuentes de Datos

El conjunto de datos utilizado proviene de dos archivos CSV proporcionados por la competencia:

- **dengue_features_train.csv**: Contiene 22 variables predictoras climáticas y demográficas para cada ciudad y semana del año.
- **dengue_labels_train.csv**: Contiene la variable objetivo `total_cases` (número total de casos de dengue reportados por semana).

### 2.2 Estructura del Dataset

Após la fusión de ambos archivos por las claves `city`, `year` y `weekofyear`, el dataset presenta las siguientes características:

| Atributo                | Valor                  |
| ----------------------- | ---------------------- |
| Número de observaciones | 1456                   |
| Número de variables     | 25                     |
| Período temporal        | Años varies por ciudad |
| Ciudades incluidas      | San Juan, Iquitos      |

### 2.3 Variables Disponibles

Las variables climáticas presentes en el dataset incluyen:

**Variables de Vegetación (NDVI)**

- `ndvi_ne`, `ndvi_nw`, `ndvi_se`, `ndvi_sw`: Índices de vegetación en diferentes regiones geográficas

**Variables de Precipitación**

- `precipitation_amt_mm`: Cantidad de precipitación
- `reanalysis_precip_amt_kg_per_m2`: Precipitación reanalizada
- `reanalysis_sat_precip_amt_mm`: Precipitación satelital
- `station_precip_mm`: Precipitación medida en estación

**Variables de Temperatura**

- `reanalysis_air_temp_k`: Temperatura del aire (Kelvin)
- `reanalysis_avg_temp_k`: Temperatura promedio
- `reanalysis_dew_point_temp_k`: Punto de rocío
- `reanalysis_max_air_temp_k`: Temperatura máxima
- `reanalysis_min_air_temp_k`: Temperatura mínima
- `station_avg_temp_c`: Temperatura promedio (Celsius)
- `station_diur_temp_rng_c`: Rango de temperatura diurna
- `station_max_temp_c`: Temperatura máxima
- `station_min_temp_c`: Temperatura mínima

**Variables de Humedad**

- `reanalysis_relative_humidity_percent`: Humedad relativa
- `reanalysis_specific_humidity_g_per_kg`: Humedad específica
- `reanalysis_tdtr_k`: Rango de temperatura del punto de rocío

---

## 3. Tratamiento de Valores Faltantes

### 3.1 Diagnóstico Inicial

El análisis inicial reveló que 20 de las 22 variables presentaban valores faltantes en mayor o menor grado. Esta situación es común en datos climáticos, donde los instrumentos de medición pueden fallar o los datos satelitales pueden no estar disponibles para ciertas fechas.

### 3.2 Estrategia de Imputación

Se implementó una estrategia de imputación basada en la mediana, aplicada agrupando por ciudad. El rationale de esta aproximación es:

1. **Mediana vs. Media**: La mediana es más robusta ante valores atípicos (outliers), que son frecuentes en datos climáticos durante eventos extremos (tormentas, olas de calor, etc.).

2. **Agrupación por Ciudad**: Las distribuciones climáticas difieren significativamente entre San Juan (clima marítimo tropical) e Iquitos (clima tropical de selva). Por tanto, utilizar estadísticas separadas para cada ciudad preserva estas diferencias regionales.

### 3.3 Resultado del Tratamiento

Após la imputación, el dataset quedó libre de valores faltantes (0 valores NA), permitiendo continuar con las etapas subsiguientes sin pérdida de observaciones.

---

## 4. Selección y Preparación de Features

### 4.1 Análisis de Correlación

Se construyó una matriz de correlación de Pearson para las 20 variables climáticas numéricas. Este análisis permite identificar:

- Variables con alta correlación positiva (r → 1): Información redundante
- Variables con alta correlación negativa (r → -1): Información redundante con signo opuesto
- Variables con correlación cercana a cero (r → 0): Información independiente

### 4.2 Eliminación de Variables Redundantes

Para evitar la multicolinealidad que podría afectar el PCA, se eliminaron variables con correlación absoluta superior a 0.95. Este umbral es estándar en la literatura estadística y garantiza que las variables retenidas aporten información suficientemente independiente.

**Variables eliminadas (2):**

- `reanalysis_sat_precip_amt_mm` (correlacionada con precipitation_amt_mm)
- `reanalysis_specific_humidity_g_per_kg` (correlacionada con reanalysis_relative_humidity_percent)

**Variables seleccionadas (18):**
Las 18 variables resultantes constituyen el conjunto base de features climáticas para el análisis.

### 4.3 Estandarización

Dado que las variables climáticas tienen diferentes unidades y escalas (temperatura en Kelvin, precipitación en mm, NDVI como índice adimensional), es necesario estandarizarlas antes de aplicar PCA.

Se aplicó **StandardScaler** de scikit-learn, que transforma cada variable para tener media 0 y desviación estándar 1:

$$z = \frac{x - \mu}{\sigma}$$

Esta transformación es esencial para PCA porque:

1. Evita que variables con magnitudes mayores dominen los componentes principales
2. Facilita la interpretación de los loadings
3. Garantiza que las distancias euclidianas en el espacio transformado sean significativas

---

## 5. Análisis de Componentes Principales (PCA)

### 5.1 Fundamento Teórico

El Análisis de Componentes Principales es una técnica de reducción de dimensionalidad que transforma un conjunto de variables correlacionadas en un conjunto menor de variables no correlacionadas llamadas componentes principales. Cada componente principal es una combinación lineal de las variables originales, y los componentes se ordenan por la cantidad de varianza que explican.

Matemáticamente, si X es una matriz de n observaciones × p variables estandarizadas, PCA encuentra los eigenvectores de la matriz de covarianza $X^TX$. El i-ésimo componente principal maximiza la varianza subject a ortogonalidad con los componentes anteriores.

### 5.2 Varianza Explicada por Componente

El análisis de los 18 componentes principales arrojó los siguientes resultados:

| Componente | Varianza Explicada (%) | Varianza Acumulada (%) |
| ---------- | ---------------------- | ---------------------- |
| PC1        | 38.13                  | 38.13                  |
| PC2        | 24.60                  | 62.73                  |
| PC3        | 12.49                  | 75.22                  |
| PC4        | 6.26                   | 81.48                  |
| PC5        | 4.50                   | 85.98                  |
| PC6        | 3.16                   | 89.14                  |
| PC7        | 2.49                   | 91.62                  |
| PC8        | 2.40                   | 94.02                  |
| PC9        | 1.58                   | 95.60                  |
| PC10       | 1.28                   | 96.88                  |

### 5.3 Selección del Número de Componentes

Se estableció un umbral del 90% de varianza explicada como criterio de selección. Este umbral es ampliamente utilizado en la literatura porque:

1. Retiene la mayor parte de la información original (>90%)
2. Reduce significativamente la dimensionalidad (de 18 a 7 componentes)
3. Elimina el "ruido" capturado en componentes de menor varianza

**Resultado**: Se seleccionaron **7 componentes principales**, que en conjunto explican el **91.62%** de la varianza total de los datos.

### 5.4 Interpretación de los Componentes

El análisis de loadings (pesos de cada variable en cada componente) permite interpretar qué representa cada componente principal:
Met
**PC1 (38.13% de varianza) - Variabilidad Térmica**

- Variables con mayor contribución positiva:
  - `reanalysis_tdtr_k`: +0.340
  - `station_diur_temp_rng_c`: +0.337
  - `reanalysis_max_air_temp_k`: +0.330
  - `ndvi_ne`: +0.324
- _Interpretación_: Este componente captura la variabilidad del rango de temperatura y la vegetación. Puede interpretarse como un indicador de "condiciones climáticas variables".

**PC2 (24.60% de varianza) - Temperatura Absoluta**

- Variables con mayor contribución positiva:
  - `station_avg_temp_c`: +0.414
  - `reanalysis_avg_temp_k`: +0.414
  - `reanalysis_dew_point_temp_k`: +0.410
  - `reanalysis_air_temp_k`: +0.394
- _Interpretación_: Este componente representa la temperatura absoluta promedio, el factor más directo relacionado con la actividad de los mosquitos.

**PC3 (12.49% de varianza) - Humedad y Precipitación**

- Variables con mayor contribución positiva:
  - `reanalysis_precip_amt_kg_per_m2`: +0.463
  - `reanalysis_relative_humidity_percent`: +0.428
  - `precipitation_amt_mm`: +0.396
- _Interpretación_: Este componente captura las condiciones de humedad y lluvia, factores críticos para la reproducción de mosquitos.

**PC4 (6.26% de varianza) - Vegetación Regional**

- Variables con mayor contribución positiva:
  - `ndvi_se`: +0.578
  - `ndvi_sw`: +0.497
- _Interpretación_: Representa la vegetación en las regiones sur, que puede indicar disponibilidad de hábitat para mosquitos.

**PC5 (4.50% de varianza) - Precipitación Estacional**

- Variables con mayor contribución positiva:
  - `station_precip_mm`: +0.643
  - `precipitation_amt_mm`: +0.393
- _Interpretación_: Captura la precipitación medida en estaciones terrestres, independientemente de los datos reanalizados.

---

## 6. Ingeniería de Features Derivadas

### 6.1 Rationale

Aunque el PCA con features originales permitió obtener resultados razonables, se exploró si la ingeniería de features podría mejorar la clusterización. Se generaron features derivadas basándose en el conocimiento del dominio sobre epidemiología del dengue.

### 6.2 Tipos de Features Creadas

**6.2.1 Variables Lag (4 semanas)**

Se crearon retardos temporales de las tres variables climáticas más relevantes:

- `reanalysis_avg_temp_k_lag1` a `lag4`
- `reanalysis_relative_humidity_percent_lag1` a `lag4`
- `precipitation_amt_mm_lag1` a `lag4`

_Justificación_: Los mosquitos necesitan tiempo para reproducirse y transmitir el virus. El efecto de las condiciones climáticas sobre los casos de dengue puede manifestarse con un retraso de varias semanas.

**6.2.2 Tasas de Cambio**

Se calcularon las diferencias temporales (derivadas discretas):

- `temp_change`: Cambio en temperatura
- `humidity_change`: Cambio en humedad
- `precip_change`: Cambio en precipitación

_Justificación_: Los cambios abruptos en las condiciones climáticas pueden ser más relevantes que los valores absolutos para la proliferación de mosquitos.

**6.2.3 Términos de Interacción**

Se crearon productos entre variables:

- `temp_x_humidity`: Temperatura × Humedad
- `temp_x_precip`: Temperatura × Precipitación

_Justificación_: El efecto de la temperatura sobre los mosquitos puede depender de la humedad. Un ambiente simultáneamente cálido y húmedo es óptimo para la reproducción.

**6.2.4 Variables Umbral (Binarias)**

Se crearon indicadores binarios basados en umbrales clínicos/epidemiológicos:

- `temp_above_25`: Temperatura superior a 25°C (condición óptima para mosquitos)
- `humidity_above_70`: Humedad superior a 70%
- `rainy_week`: Semana con precipitación > 0

_Justificación_: Ciertos umbrales son críticos para la supervivencia y reproducción de los mosquitos vectores.

### 6.3 Resultado

Después de agregar 20 features derivadas, el dataset alcanzó 45 columnas. Tras eliminar redundantes (|r| > 0.95), quedaron **34 features finales**.

Sin embargo, el PCA con features derivadas requirió **15 componentes** para explicar el 90% de la varianza (vs. 7 con features originales), indicando mayor complejidad pero sin mejora en la clusterización.

---

## 7. Validación del Modelo K-Means

### 7.1 El Algoritmo K-Means

K-Means es un algoritmo de clustering partitioning que busca particionar n observaciones en k clusters, minimizando la suma de distancias al cuadrado entre cada observación y el centroide de su cluster asignado. El algoritmo funciona de la siguiente manera:

1. Inicializar k centroides aleatorios
2. Asignar cada observación al cluster del centroide más cercano
3. Recalcular los centroides como la media de las observaciones en cada cluster
4. Repetir pasos 2-3 hasta convergencia

### 7.2 Métricas de Validación

Se utilizaron dos métricas principales para evaluar la calidad del clustering:

**7.2.1 Método del Codo (Elbow Method)**

Consiste en graficar la inercia (suma de cuadrados intra-cluster) contra el número de clusters. El "codo" en la curva indica el punto donde añadir más clusters no reduce significativamente la inercia. Este método es intuitivo pero puede ser subjetivo.

**7.2.2 Coeficiente de Silhouette**

El coeficiente de Silhouette mide qué tan similar es una observación a su propio cluster comparado con otros clusters. Se define como:

$$s = \frac{b - a}{max(a, b)}$$

Donde:

- a = distancia media a otras observaciones en el mismo cluster
- b = distancia media a las observaciones del cluster más cercano

El coeficiente varía entre -1 y 1, donde:

- Valores cercanos a 1: clusters bien separados
- Valores cercanos a 0: clusters overlappados
- Valores negativos: las observaciones pueden haber sido asignadas al cluster incorrecto

### 7.3 Resultados de la Validación

Se evaluó K-Means con k = 2 a 10 para ambos datasets (Original PCA y Derived PCA):

| K   | Silhouette (Original) | Silhouette (Derived) |
| --- | --------------------- | -------------------- |
| 2   | **0.3799**            | **0.2686**           |
| 3   | 0.2987                | 0.2345               |
| 4   | 0.2612                | 0.2098               |
| 5   | 0.2345                | 0.1892               |
| 6   | 0.2156                | 0.1723               |
| 7   | 0.2012                | 0.1654               |
| 8   | 0.1895                | 0.1587               |
| 9   | 0.1789                | 0.1523               |
| 10  | 0.1687                | 0.1465               |

### 7.4 Selección del Modelo Óptimo

Los resultados demuestran que:

1. **El dataset Original PCA supera consistentemente al Derived PCA** en términos de Silhouette Score para todos los valores de K evaluados.

2. **K=2 es óptimo para ambos datasets**, con los valores más altos de Silhouette.

3. **Silhouette Score de 0.3799** para el dataset Original PCA con K=2, indicando una clusterización moderada pero significativa.

**Selección final**:

- Dataset: Original PCA (7 componentes)
- K óptimo: 2 clusters
- Silhouette Score: 0.3799

---

## 8. Análisis de Clusters Resultantes

### 8.1 Distribución de las Observaciones

El modelo K-Means con K=2 distribuye las 1456 observaciones de la siguiente manera:

| Cluster | Número de Observaciones | Porcentaje |
| ------- | ----------------------- | ---------- |
| 0       | 520                     | 35.7%      |
| 1       | 936                     | 64.3%      |

### 8.2 Caracterización por Casos de Dengue

| Estadístico         | Cluster 0 (Bajo) | Cluster 1 (Alto) |
| ------------------- | ---------------- | ---------------- |
| Media               | 7.57             | 34.18            |
| Mediana             | 5.0              | 19.0             |
| Desviación Estándar | 10.77            | 51.38            |
| Mínimo              | 0                | 0                |
| Máximo              | 116              | 461              |

### 8.3 Interpretación Clínica

Los dos clusters resultantes pueden interpretarse como:

**Cluster 0 - Períodos de Baja Incidencia**

- Media de ~8 casos por semana
- Mediana de 5 casos
- Representa el "estado normal" o basal de transmisión de dengue
- Corresponde a aproximadamente 1/3 de las observaciones

**Cluster 1 - Períodos de Alta Incidencia (Brotes/Epidemias)**

- Media de ~34 casos por semana (4.5x mayor que Cluster 0)
- Mediana de 19 casos
- Alta variabilidad (std = 51.38) indicando outbreaks extremos
- Representa períodos эпидемicos que requieren atención
- Corresponde a ~2/3 de las observaciones

Esta separación tiene sentido desde una perspectiva epidemiológica: la mayoría del tiempo los casos保持在 niveles basales, pero periódicamente las condiciones climáticas favorecen la proliferación de mosquitos y terjadi brotes эпидемик.

---

## 9. Conclusiones y Recomendaciones

### 9.1 Hallazgos Principales

1. **PCA efectivo para reducción de dimensionalidad**: Las 18 features climáticas originales se comprimieron effectively en 7 componentes principales que retienen >91% de la varianza.

2. **K=2 óptimo**: El análisis de Silhouette confirma que 2 clusters es la mejor opción, correspondiendo a períodos de baja vs. alta incidencia de dengue.

3. **Features originales superiores a derivadas**: Contra-intuitivamente, las features derivadas (lags, interacciones, umbrales) no mejoraron el clustering. Esto sugiere que el PCA ya captura las relaciones temporales relevantes en los datos originales.

4. **Clusters clínica y epidemiológicamente significativos**: La separación entre períodos de baja y alta incidencia tiene utilidad práctica para la planificación de recursos de salud pública.

### 9.2 Limitaciones

1. **Silhouette moderado (0.38)**: Aunque estadísticamente significativo, el valor de Silhouette indica que los clusters no están perfectamente separados. Existe solapamiento entre períodos de baja y alta incidencia.

2. **No se usa información de ciudad**: El modelo actual trata ambas ciudades como un solo dataset. Las dinámicas climáticas y эпидемик pueden diferir significativamente entre San Juan e Iquitos.

3. **Modelo no predictivo**: K-Means es un método descriptivo, no predictivo. No puede Forecast cuándo ocurrirá un brote, solo describe las condiciones típicas de cada tipo de período.

### 9.3 Recomendaciones para Trabajo Futuro

1. **Modelos por ciudad**: Entrenar K-Means separadamente para cada ciudad para capturar sus características específicas.

2. **Explorar otros algoritmos**: Probar DBSCAN o clustering jerárquico que pueden identificar outliers (brotes extremos) como clusters separados.

3. **Incorporar series temporales**: Utilizar técnicas de clustering temporal como Time Series K-Means o DTW clustering para capturar patrones estacionales.

4. **Combinar con modelos predictivos**: Utilizar los clusters como features adicionales para modelos supervisados de predicción de casos.

---

## 10. Especificaciones Técnicas del Pipeline

### 10.1 Configuración de PCA

- Umbral de varianza: 90%
- Componentes resultantes: 7
- Varianza explicada: 91.62%

### 10.2 Configuración de K-Means

- K evaluado: 2-10
- K óptimo seleccionado: 2
- Silhouette Score: 0.3799
- Semilla aleatoria: 42

### 10.3 Archivos Generados

- Dataset: `data/02_pca/dengue_pca_dataset.csv`
- Modelos: `kmeans_model.pkl`, `scaler.pkl`, `pca_model.pkl`
- Visualizaciones: 8 gráficos en `plots/`

---

## Referencias

1. Jolliffe, I. T. (2002). Principal Component Analysis. Springer Series in Statistics.
2. Kaufman, L., & Rousseeuw, P. J. (2009). Finding Groups in Data: An Introduction to Cluster Analysis. Wiley.
3. McCuen, R. H. (1993). Modeling Hydrologic Change: Statistical Methods. Lewis Publishers.
4. World Health Organization. (2023). Dengue and Severe Dengue. WHO Fact Sheet.
5. Kaggle. (2016). Dengue Forecasting Challenge. Kaggle Competition.
