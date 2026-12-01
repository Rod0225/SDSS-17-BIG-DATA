# Módulo de Big Data: Comparativa entre Pandas y Apache PySpark

Este documento explica el funcionamiento técnico del módulo de comparación entre **Pandas** y **Apache PySpark** implementado en la plataforma, su justificación arquitectónica dentro del ciclo de vida de **Big Data**, y la interpretación científica de los resultados obtenidos sobre el dataset **Stellar Classification Dataset - SDSS17**.

---

## 1. ¿Por qué incluimos este módulo en la plataforma?

En un proyecto de Ciencia de Datos y Big Data, elegir el motor de procesamiento adecuado depende directamente del **volumen, velocidad y escalabilidad** de los datos:

- **Pandas** es el estándar de facto para análisis tabular en memoria (*single-node, in-memory*). Es extremadamente rápido en conjuntos de datos pequeños y medianos que caben cómodamente en la memoria RAM de una sola máquina.
- **Apache Spark (PySpark)** es un motor de procesamiento distribuido diseñado para clústeres multinodo. Permite procesar terabytes o petabytes de información dividiendo los datos en particiones y ejecutando transformaciones en paralelo.

El módulo de comparativa no simula procesamiento distribuido: **ejecuta ambos motores de forma real** sobre los 100,000 registros astronómicos del SDSS-17 para demostrar empíricamente sus diferencias de arquitectura, tiempos de ejecución y consistencia matemática.

---

## 2. Funcionamiento Interno del Módulo

El flujo de comparación está implementado en [`backend/app/etl/spark_bench.py`](../backend/app/etl/spark_bench.py) y se expone a través del endpoint `/api/v1/etl/benchmark` hacia la vista [`ETLView.tsx`](../frontend/src/views/ETLView.tsx).

Cuando se ejecuta el benchmark, ambos motores realizan exactamente la misma carga de trabajo:

1. **Lectura (Extract):**
   - **Pandas:** `pd.read_csv(...)` carga todo el archivo CSV (`15.98 MB`, `100,000` filas, `18` columnas) directamente en memoria RAM.
   - **PySpark:** Inicializa una `SparkSession` en modo local (`local[*]`, usando todos los núcleos del CPU disponibles) y lee el CSV con inferencia de esquema (`spark.read.csv(..., header=True, inferSchema=True)`).
2. **Transformación y Agregación (Transform):**
   - Filtrado de registros con errores de sensor (`-9999.0` en bandas fotométricas).
   - Cálculo de índices de color astronómicos (`u - g`, `g - r`, `r - i`, `i - z`).
   - Agrupación por clase astronómica (`STAR`, `GALAXY`, `QSO`) calculando conteo, media y desviación estándar del `redshift`.
3. **Medición de Métricas:**
   - Tiempo de carga (`load_time_seconds`).
   - Tiempo de transformación y agregación (`transform_and_agg_time_seconds`).
   - Tiempo total de ejecución (`total_time_seconds`).
   - Verificación de **consistencia matemática**: ambos motores deben producir exactamente las mismas medias y desviaciones estándar por clase.

---

## 3. Interpretación de Resultados: ¿Por qué Pandas es más rápido aquí?

En el entorno local con **100,000 registros (~16 MB)**, Pandas completa todo el proceso en décimas de segundo, mientras que PySpark tarda varios segundos. Esto se debe a razones arquitectónicas reales:

1. **Costo de inicialización de la JVM:** PySpark se ejecuta sobre la Máquina Virtual de Java (JVM). Levantar el *SparkContext*, asignar memoria al *driver* y coordinar los *executors* locales tiene un costo fijo inicial de ~3 a 5 segundos que Pandas no tiene.
2. **Serialización y planificación (Catalyst Optimizer):** PySpark construye un grafo acíclico dirigido (DAG) de ejecución y optimiza las consultas antes de ejecutarlas (*Lazy Evaluation*). Para 16 MB, el tiempo de planificación supera al tiempo de cómputo puro en C/NumPy que hace Pandas.
3. **Punto de inflexión (Big Data real):**
   - **< 1–2 GB (ej. SDSS-17 actual):** Pandas domina en velocidad y simplicidad porque todo cabe en RAM.
   - **> 10 millones de filas / > 50–100 GB:** Pandas sufre degradación severa o errores de falta de memoria (*Out of Memory - OOM*). En ese escenario, **PySpark escala horizontalmente** repartiendo las particiones entre múltiples nodos de un clúster y mantiene un rendimiento estable.

---

## 4. Rol del Formato Parquet y el Pipeline ETL

Además del motor de cómputo, la arquitectura Big Data de la plataforma utiliza **Apache Parquet** con compresión **Snappy** en [`backend/app/etl/pipeline.py`](../backend/app/etl/pipeline.py):

- **Almacenamiento columnar:** A diferencia de CSV (orientado a filas), Parquet almacena los datos por columnas. Si una consulta solo necesita `redshift` y `class`, Spark o PyArrow leen únicamente esas columnas del disco, reduciendo drásticamente la E/S.
- **Compresión eficiente:** Snappy ofrece un equilibrio óptimo entre tasa de compresión y velocidad de descompresión en tiempo real.
- **Preparado para la nube / Data Lake:** Los archivos `.parquet` generados en `data/processed/sdss_cleaned.parquet` son directamente compatibles con arquitecturas distribuidas como **HDFS**, **Amazon S3**, **Databricks** o **Google BigQuery**.
