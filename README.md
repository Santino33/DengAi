# DengAi - Predicción de Brotes de Dengue mediante Clustering

![Python](https://img.shields.io/badge/Python-3.11-blue)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebooks-orange)
![scikit-learn](https://img.shields.io/badge/scikit--learn-Clustering-green)

## Descripción del Proyecto

Este proyecto aborda el desafío de predecir brotes de dengue en dos ciudades (San Juan, Puerto Rico e Iquitos, Perú) utilizando técnicas de clustering no supervisado. El enfoque combina análisis de componentes principales (PCA) con K-Means para identificar patrones climáticos asociados a diferentes niveles de incidencia de dengue.

## Estructura del Proyecto

```
DengAi/
├── data/
│   ├── 01_raw/                 # Datos originales de Kaggle
│   │   ├── dengue_features_train.csv
│   │   └── dengue_labels_train.csv
│   └── 02_pca/                # Datos preprocesados con PCA
│       ├── dengue_pca_dataset.csv
│       ├── pca_model.pkl
│       ├── scaler.pkl
│       ├── kmeans_model.pkl
│       └── cluster_centers_original.csv
├── notebooks/
│   ├── 01_exploracion.ipynb           # Análisis exploratorio de datos
│   ├── 02_preprocesamiento.ipynb      # Preprocesamiento inicial
│   ├── 02_preprocesamiento_v2.ipynb   # Preprocesamiento con PCA
│   ├── 02_preprocesamiento_v2_documentacion.md  # Documentación académica
│   ├── 03_evaluacion_clusters.ipynb   # Evaluación de calidad de clusters
│   └── 04_seleccion_k_analisis_centros.ipynb  # Selección de K y análisis de centros
├── plots/                     # Visualizaciones generadas
└── README.md
```

## Metodología

### 1. Preprocesamiento de Datos
- **Manejo de valores faltantes**: Imputación por mediana agrupada por ciudad
- **Selección de features**: Eliminación de variables redundantes (|r| > 0.95)
- **Estandarización**: StandardScaler (media=0, desviación=1)
- **Reducción de dimensionalidad**: PCA con umbral del 90% de varianza explicada

### 2. Clustering con K-Means
- **Componentes PCA**: 7 componentes (91.62% de varianza)
- **K óptimo**: 2 clusters
- **Selección de K**: 
  - Método del Codo (segunda derivada)
  - Coeficiente de Silueta

### 3. Resultados

| Métrica | Valor |
|---------|-------|
| K óptimo | 2 |
| Silhouette Score | 0.38 |
| Varianza explicada (PCA) | 91.62% |

### 4. Interpretación de Clusters

| Cluster | Caracterización | Casos promedio/semana |
|---------|-----------------|------------------------|
| 0 | Condiciones de baja transmisión | ~8 casos |
| 1 | Condiciones de alta transmisión (brotes) | ~34 casos |

Los clusters representan:
- **Cluster 0**: Períodos con condiciones climáticas menos favorables para mosquitos
- **Cluster 1**: Períodos con condiciones cálidas-húmedas que favorecen la transmisión

## Requisitos

```bash
pandas
numpy
matplotlib
seaborn
scikit-learn
joblib
```

## Uso

1. **Exploración de datos**:
   ```bash
   jupyter notebook notebooks/01_exploracion.ipynb
   ```

2. **Preprocesamiento**:
   ```bash
   jupyter notebook notebooks/02_preprocesamiento_v2.ipynb
   ```

3. **Evaluación de clusters**:
   ```bash
   jupyter notebook notebooks/03_evaluacion_clusters.ipynb
   ```

4. **Análisis de centros**:
   ```bash
   jupyter notebook notebooks/04_seleccion_k_analisis_centros.ipynb
   ```

## Archivos Generados

### Modelos
- `pca_model.pkl`: Modelo PCA entrenado
- `scaler.pkl`: Estandarizador
- `kmeans_model.pkl`: Modelo K-Means

### Visualizaciones
- `pca_01_correlation_matrix.png`: Matriz de correlación
- `pca_03_scree_plot.png`: Gráfico de varianza explicada
- `pca_07_kmeans_validation.png`: Curva del codo
- `silhouette_01_comparison.png`: Comparación Codo vs Silueta
- `k_optimal_03_perfil_climatico.png`: Perfil climático por cluster

## Autores

- [Tu Nombre]

## Licencia

Este proyecto es para fines educativos.

## Referencias

- [Dengue Forecasting Challenge - Kaggle](https://www.kaggle.com/c/dengue-forecasting)
- scikit-learn: Machine Learning in Python
- PCA: Principal Component Analysis (Jolliffe, 2002)