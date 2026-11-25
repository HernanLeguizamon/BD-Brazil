# Predicción de Ocurrencia y Severidad de Accidentes de Tránsito en Brasil (2017–2023)

## 1. Descripción del proyecto

Este repositorio contiene el código fuente desarrollado para una investigación académica enfocada en el análisis y la predicción de accidentes de tránsito en Brasil durante el período 2017–2023.

El proyecto utiliza técnicas de aprendizaje automático (*Machine Learning*) para estudiar dos problemas de clasificación:

* **Predicción de ocurrencia:** análisis y clasificación de la ocurrencia de accidentes de tránsito a partir de las variables disponibles en el conjunto de datos.
* **Predicción de severidad:** clasificación de los accidentes según su nivel de gravedad, considerando las categorías leve, grave y fatal.

Para el desarrollo de los modelos se utilizaron los algoritmos XGBoost y LightGBM.

Asimismo, se incorporaron técnicas de inteligencia artificial explicable mediante SHAP (*SHapley Additive exPlanations*) para analizar la contribución de las variables utilizadas en las predicciones.

## 2. Conjunto de datos

La investigación utiliza registros de accidentes de tránsito ocurridos en Brasil entre los años 2017 y 2023.

**Archivo utilizado:**

`accidents_2017_to_2023_english.csv`

El archivo puede descargarse del conjunto [Car Accidents in Brazil (2017–2023), publicado por mlippo en Kaggle](https://www.kaggle.com/datasets/mlippo/car-accidents-in-brazil-2017-2023). La publicación se basa en registros de accidentes de tránsito de la Polícia Rodoviária Federal (PRF) de Brasil. El CSV no está incluido en este repositorio; para reproducir los cuadernos se debe descargar de esa fuente y ajustar su ruta local.

El conjunto de datos incluye información relacionada con:

* Fecha y hora de los accidentes.
* Ubicación geográfica.
* Condiciones meteorológicas.
* Características de las vías.
* Causas y tipos de accidentes.
* Personas involucradas.
* Víctimas y consecuencias de los accidentes.
* Vehículos involucrados.

Durante el preprocesamiento se realizaron operaciones de limpieza, selección de variables, transformación de datos y preparación de los conjuntos de entrenamiento y prueba.

## 3. Estructura del repositorio

El repositorio contiene los siguientes archivos principales:

**BD_Brazil_Ocurrencia_Accidentes.ipynb**

Cuaderno de Jupyter Notebook destinado al análisis de ocurrencia de accidentes de tránsito.

Incluye:

* Exploración y limpieza de datos.
* Transformación y preparación de variables.
* División de datos para entrenamiento y evaluación.
* Implementación de modelos XGBoost y LightGBM.
* Experimentos con diferentes configuraciones de los modelos.
* Evaluación mediante métricas de clasificación.
* Generación de matrices de confusión y curvas ROC.
* Interpretación de resultados mediante SHAP.
* Comparación de resultados experimentales.

**BD_Brazil_Severidad_Accidentes.ipynb**

Cuaderno de Jupyter Notebook destinado a la clasificación de severidad de accidentes de tránsito.

Incluye:

* Limpieza y preparación de datos.
* Definición de las categorías de severidad.
* Transformación de variables.
* División de datos para entrenamiento y prueba.
* Implementación de modelos XGBoost y LightGBM.
* Evaluación del rendimiento mediante métricas de clasificación.
* Generación y visualización de matrices de confusión.
* Análisis de importancia de variables mediante SHAP.
* Visualizaciones estadísticas y geográficas.

**requirements.txt**

Versiones registradas de las bibliotecas principales y de las herramientas para ejecutar los cuadernos.

## 4. Tecnologías utilizadas

**Lenguaje de programación:**

* Python.

**Entorno de desarrollo:**

* Jupyter Notebook.

**Bibliotecas principales:**

* Pandas: manipulación y análisis de datos.
* NumPy: operaciones numéricas.
* Scikit-learn: preparación de datos y evaluación de modelos.
* XGBoost: implementación de modelos de aprendizaje automático.
* LightGBM: implementación de modelos de aprendizaje automático.
* SHAP: interpretación de las predicciones.
* Matplotlib: generación de gráficos.
* Seaborn: visualización estadística.
* Folium: visualización geográfica.

## 5. Metodología

El desarrollo experimental comprende las siguientes etapas:

**Etapa 1. Exploración de datos**

Análisis inicial del conjunto de datos para identificar sus características, variables y distribución.

**Etapa 2. Preprocesamiento**

Aplicación de procedimientos de limpieza, transformación, selección y codificación de variables.

**Etapa 3. Preparación de datos**

Construcción de los conjuntos de entrenamiento y prueba para los experimentos de clasificación.

**Etapa 4. Entrenamiento de modelos**

Implementación y entrenamiento de los algoritmos XGBoost y LightGBM para los problemas de ocurrencia y severidad.

**Etapa 5. Evaluación**

Análisis del rendimiento de los modelos mediante métricas de clasificación, matrices de confusión y otras visualizaciones de evaluación.

**Etapa 6. Interpretabilidad**

Aplicación de SHAP para identificar las variables que influyen en las predicciones y analizar su contribución a los resultados.

## 6. Requisitos para la ejecución

Las versiones registradas por los autores en su entorno de Jupyter son las siguientes:

| Componente | Versión |
| --- | --- |
| Sistema operativo | Windows 11 (compilación 10.0.26300) |
| Python | 3.13.9 |
| pandas | 2.3.3 |
| NumPy | 2.3.5 |
| scikit-learn | 1.7.2 |
| XGBoost | 3.2.0 |
| LightGBM | 4.6.0 |
| SHAP | 0.51.0 |
| Matplotlib | 3.10.6 |
| seaborn | 0.13.2 |
| Folium | 0.20.0 |
| Jupyter Notebook | 7.4.5 |
| ipykernel | 6.31.0 |

Con Python 3.13.9 instalado, se pueden instalar las versiones registradas mediante:

```bash
python -m pip install -r requirements.txt
```

El archivo `requirements.txt` fija las dependencias principales registradas en el entorno consultado. También es necesario disponer del CSV descrito en la sección 2.

## 7. Instrucciones de ejecución

**Paso 1. Obtener el repositorio**

Clonar o descargar el repositorio desde GitHub.

**Paso 2. Instalar las dependencias**

Instalar Python 3.13.9 y ejecutar el comando de la sección 6 desde la carpeta del repositorio.

**Paso 3. Preparar el conjunto de datos**

Descargar de [Kaggle](https://www.kaggle.com/datasets/mlippo/car-accidents-in-brazil-2017-2023) el archivo:

`accidents_2017_to_2023_english.csv`

Los notebooks originales utilizan una ruta local de Windows para cargar este archivo. Por lo tanto, es necesario modificar la ruta en la instrucción `pd.read_csv()` para que coincida con la ubicación del archivo en el equipo donde se ejecutarán los experimentos.

**Paso 4. Iniciar Jupyter Notebook**

Ejecutar el siguiente comando:

```bash
python -m notebook
```

**Paso 5. Abrir los cuadernos**

Seleccionar uno de los siguientes archivos:

* `BD_Brazil_Ocurrencia_Accidentes.ipynb`
* `BD_Brazil_Severidad_Accidentes.ipynb`

**Paso 6. Ejecutar los experimentos**

Ejecutar las celdas correspondientes en el orden establecido y revisar los resultados generados.

Los cuadernos incluyen diferentes pruebas y configuraciones experimentales. Para reproducir un experimento específico, deben ejecutarse las celdas correspondientes y verificarse las dependencias entre variables y modelos.

## 8. Resultados y visualizaciones

Los cuadernos permiten generar y analizar:

* Métricas de clasificación.
* Matrices de confusión.
* Curvas ROC para los experimentos correspondientes.
* Gráficos de importancia de variables.
* Visualizaciones SHAP de importancia global.
* Gráficos SHAP tipo beeswarm.
* Gráficos de dependencia de variables.
* Explicaciones individuales mediante gráficos waterfall.
* Visualizaciones estadísticas y geográficas.

Estos resultados permiten comparar el comportamiento de XGBoost y LightGBM y examinar los factores que influyen en las predicciones.

## 9. Consideraciones sobre reproducibilidad

Los cuadernos contienen pruebas exploratorias, simulaciones y experimentos utilizados durante el desarrollo de la investigación.

Para reproducir los resultados es necesario utilizar el mismo conjunto de datos, conservar las configuraciones de entrenamiento y respetar los procedimientos de preprocesamiento y evaluación implementados. Las versiones de las dependencias principales registradas en el entorno consultado se indican en la sección 6 y en `requirements.txt`.

El registro de versiones describe el entorno consultado, pero no verifica retrospectivamente que todos los experimentos exploratorios hayan sido ejecutados con esas mismas versiones. La reproducción numérica exacta puede depender también de las semillas, la generación de observaciones negativas, la partición de datos, el orden de ejecución de las celdas y las versiones de dependencias indirectas.

## 10. Finalidad académica

Este repositorio tiene fines exclusivamente académicos y forma parte de una investigación sobre la aplicación de técnicas de aprendizaje automático para la predicción de ocurrencia y severidad de accidentes de tránsito.

El código fuente se proporciona como material complementario para facilitar la consulta de la metodología, los experimentos y los resultados desarrollados durante la investigación.
