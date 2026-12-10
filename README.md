#Proyecto 7: Análisis de una empresa de telecomunicaciones

## 1. Objetivo del proyecto

Analizar el comportamiento de los clientes de ConnectaTel en México y Colombia mediante la exploración, limpieza e integración de información sobre usuarios, planes contratados y uso de servicios móviles.

El objetivo es identificar patrones de consumo de llamadas y mensajes, detectar valores atípicos y segmentar a los clientes según sus características demográficas y niveles de uso, con el propósito de obtener información que permita identificar oportunidades de mejora en la oferta comercial y la experiencia del usuario.

## 2. Datasets utilizados

Para realizar el análisis se utilizaron tres fuentes de información:

- **`plans.csv`**: contiene información de los planes disponibles, precios, minutos y beneficios incluidos, así como costos por consumo adicional.
- **`users_latam.csv`**: contiene información de los clientes, como edad, ciudad, país, fecha de registro, plan contratado y fecha de cancelación del servicio.
- **`usage.csv`**: contiene los registros de actividad de los usuarios, incluyendo llamadas, duración y longitud de los mensajes.

Los tres datasets se complementan para analizar el comportamiento de consumo y su relación con las características de los clientes y los planes contratados.

## 3. Etapas del análisis

El proyecto se desarrolló mediante las siguientes etapas:

1. **Carga y exploración de datos:** importación de los tres datasets y revisión de su estructura, dimensiones y tipos de datos.

2. **Identificación de problemas de calidad:** revisión de valores ausentes, inconsistencias, valores atípicos y posibles registros incorrectos.

3. **Limpieza y preparación de datos:** tratamiento de valores ausentes, estandarización de tipos de datos y validación de la información.

4. **Análisis estadístico:** cálculo de medidas descriptivas para conocer la distribución y el comportamiento de las variables numéricas y categóricas.

5. **Visualización y detección de valores atípicos:** elaboración de histogramas y diagramas de caja (boxplots) para identificar distribuciones, dispersión y posibles comportamientos inusuales.

6. **Segmentación de clientes:** clasificación de usuarios considerando características como edad y comportamiento de uso de llamadas y mensajes.

7. **Análisis de resultados:** interpretación de los hallazgos para identificar patrones de consumo y posibles oportunidades comerciales.

## 4. Herramientas utilizadas

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn

## 5. Cómo ejecutar el notebook

El proyecto puede ejecutarse desde Jupyter Notebook o Google Colab.

**Opción 1. Google Colab**

1. Descargar el notebook del proyecto (`.ipynb`).
2. Abrir [Google Colab](https://colab.research.google.com/).
3. Seleccionar la opción para subir un notebook.
4. Cargar el archivo del proyecto.
5. Subir los tres datasets (`plans.csv`, `users_latam.csv` y `usage.csv`) al entorno de trabajo.
6. Ejecutar las celdas en orden, desde el inicio hasta el final.

**Opción 2. Jupyter Notebook**

1. Descargar el notebook y los tres archivos CSV.
2. Guardar los archivos en el directorio de trabajo.
3. Instalar las bibliotecas necesarias, si aún no están disponibles:

   ```bash
   pip install pandas numpy matplotlib seaborn jupyter
   ```

4. Abrir Jupyter Notebook y cargar el archivo `.ipynb`.
5. Verificar las rutas de acceso a los datasets.
6. Ejecutar las celdas en orden.

## 6. Guía de reproducción

Para reproducir el análisis:

1. Obtener los tres datasets originales.
2. Abrir el notebook en Google Colab o Jupyter Notebook.
3. Verificar que los archivos CSV estén disponibles en las rutas utilizadas en el código.
4. Ejecutar las celdas en el orden establecido.
5. Revisar los resultados de la exploración, limpieza, análisis estadístico y visualizaciones.
6. Consultar las conclusiones para conocer los principales patrones de comportamiento identificados.

**Nota:** Los resultados pueden variar si se modifican los datasets originales o los criterios de limpieza y análisis utilizados.
