# Proceso de limpieza y análisis exploratorio de datos: Dataset de restaurantes

## Tecnologías y herramientas utilizadas

- **Python:** lenguaje de programación utilizado para el procesamiento y análisis de datos.
- **Pandas:** manipulación, limpieza y transformación de datos.
- **NumPy:** operaciones numéricas y tratamiento de datos.
- **Matplotlib:** generación de visualizaciones gráficas.
- **Jupyter Notebook:** entorno de trabajo para desarrollar y documentar el análisis.
- **Yelp API:** obtención de información sobre restaurantes de Dallas.

## 1. Importación y preparación de los datos

Se importan las bibliotecas necesarias, se carga el archivo CSV y se crea una copia del dataset original para trabajar sobre ella, preservando los datos iniciales.

## 2. Exploración inicial y detección de inconsistencias

Se analiza la estructura del dataset, los tipos de datos y las estadísticas descriptivas. Se identifican posibles valores inconsistentes, categorías inesperadas, datos faltantes y registros duplicados.

Esta exploración permite determinar qué aspectos requieren tratamiento antes de comenzar el análisis.

## 3. y 4. Limpieza y tratamiento de los datos

Se realiza la limpieza del dataset mediante la identificación y el tratamiento de valores nulos, duplicados e inconsistencias.

Las decisiones se toman considerando las características y el contexto de cada variable, buscando preservar la calidad de los datos.

El procedimiento aplicado, su justificación y los resultados obtenidos se documentan mediante celdas Markdown dentro del Jupyter Notebook.

## 5. Filtrado por ciudad y análisis exploratorio

Se filtra el dataset para trabajar con los registros correspondientes a la ciudad de Dallas.

Se generan tablas de frecuencia, porcentajes y estadísticas agrupadas para analizar la distribución de las variables y explorar posibles relaciones entre ellas.

## 6. Obtención de datos de restaurantes mediante la API de Yelp

Se utiliza la API de Yelp para obtener información de restaurantes de Dallas, incluyendo:

- Nombre del establecimiento.
- Categorías gastronómicas.
- Calificación promedio.
- Cantidad de reseñas.
- Rango de precios.
- Dirección.

## 7. Preparación y limpieza de los datos de Yelp

Los datos obtenidos se transforman en un DataFrame y se seleccionan las columnas relevantes para el análisis.

Se normalizan las categorías gastronómicas para facilitar su agrupación y comparación. También se identifican valores faltantes y se verifican posibles duplicados e inconsistencias, conservando los registros correspondientes a establecimientos diferentes.

## 8. Análisis de la oferta gastronómica e integración de resultados

Se analiza la frecuencia y el porcentaje de las categorías gastronómicas, así como la distribución de los rangos de precios y las calificaciones promedio.

Finalmente, se comparan estos resultados con las características y preferencias de los clientes de Dallas, con el objetivo de explorar posibles diferencias entre la demanda potencial y la oferta gastronómica disponible.

## 9. Visualización gráfica de los resultados

Se generan gráficos para representar visualmente la distribución de las variables analizadas y facilitar la interpretación de los datos.

Se utilizan diferentes tipos de visualizaciones según el objetivo de cada análisis, permitiendo identificar patrones, diferencias y posibles relaciones entre las características de los clientes, sus preferencias gastronómicas y la oferta de restaurantes de Dallas.

Los gráficos complementan las tablas de frecuencia, porcentajes y estadísticas descriptivas obtenidas durante el análisis exploratorio.

---

# Conclusiones

El proceso de limpieza y análisis exploratorio permitió preparar los datos de clientes para su estudio, identificar posibles inconsistencias y organizar la información relevante para el análisis.

Por otra parte, la obtención y limpieza de datos mediante la API de Yelp permitió caracterizar la oferta gastronómica de Dallas según sus categorías, rangos de precios y calificaciones.

La comparación entre los datos de los clientes y la información de los restaurantes permitió explorar coincidencias y diferencias entre las preferencias de los consumidores y la oferta gastronómica disponible.

Las tablas y visualizaciones generadas facilitan la interpretación de los resultados y constituyen una base para identificar tendencias y formular nuevas preguntas de análisis.
