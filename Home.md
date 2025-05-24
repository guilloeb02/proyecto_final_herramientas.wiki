# Informe Final - Proyecto Herramientas de IA
# Autor: Guillermo Santiago Escobar Bonilla

## 1. Introducción
Este proyecto tiene como propósito aplicar herramientas y técnicas para la recolección, análisis y presentación de datos relacionados con la Inteligencia Artificial, para lo cual vamos a construir un sistema que permita identificar qué Norma de Control Interno (NCI) de la CGE esta relacionada con una observación registrada en lenguaje natural. El sistema fue desarrollado en Google Colab y utiliza modelos de lenguaje preentrenados para encontrar las similitudes semánticas más relevantes con las descripciones de las NCI.

## 2. Marco teórico de las tecnologías/librerías usadas

- **Google Colab**: Plataforma de ejecución remota para notebooks Jupyter, ideal para entornos educativos.
- **Pandas**: Librería para manejo y análisis de datos tabulares.
- **SQLAlchemy**: Toolkit SQL de alto nivel para conectarse y manipular bases de datos PostgreSQL.
- **Sentence-Transformers**: Modelos de lenguaje basados en Transformers entrenados para comparación semántica y tareas de NLP.
- **Matplotlib**: Biblioteca de visualización de gráficos estáticos.
- **ipywidgets**: Librería para crear interfaces interactivas dentro de notebooks.
- **Render.com**: Plataforma usada para alojar la base de datos PostgreSQL accesible desde Colab.

## 3. Descripción del dataset usado

- `nci_titulos`: Base de datos PostgreSQL con los códigos y títulos de cada NCI. Se cargó desde un archivo `.sql`.
- `nci_descripciones.csv`: Archivo CSV que contiene las descripciones normativas de cada NCI, extraídas de un documento PDF oficial.
- Ambos datasets fueron combinados para formar una base de conocimiento que permite calcular similitudes semánticas con observaciones del usuario.

## 4. Descripción de los pasos realizados en el proyecto

1. Instalación de librerías necesarias en Google Colab.
2. Carga del CSV con descripciones normativas.
3. Conexión a PostgreSQL en Render para extraer los títulos de las NCIs.
4. Combinación de los dos datasets en un DataFrame único.
5. Ingreso de observaciones por pantalla mediante widgets interactivos (`ipywidgets`).
6. Cálculo de similitud semántica entre la observación y las NCIs usando un modelo `sentence-transformers`.
7. Visualización gráfica de las cinco NCIs más similares a la observación ingresada.

### 4.1. Breve descripción de las visualizaciones generadas

Se generó un gráfico de barras horizontales que muestra los códigos de las cinco NCIs con mayor similitud respecto a la observación, junto con el valor de similitud obtenido. Esta visualización permite interpretar rápidamente cuál es la norma posiblemente incumplida.

## 5. Conclusión

Aunque el modelo muestra valores de similitudes bajas en algunos casos, se debe a la falta de explicación o texto ingresado de la observación y la diferencia entre lenguaje natural y normativo. Sin embargo, el sistema funciona correctamente y sería factible mejorar el rendimiento semántico aplicando técnicas de expansión léxica, clasificación temática o finetuning en etapas futuras.

## 6. Bibliografía

- Sentence-Transformers - https://www.sbert.net/
- Pandas - https://pandas.pydata.org/
- Matplotlib - https://matplotlib.org/
- SQLAlchemy - https://docs.sqlalchemy.org/
- PostgreSQL Render - https://render.com/docs/databases
- HuggingFace Models - https://huggingface.co/models

