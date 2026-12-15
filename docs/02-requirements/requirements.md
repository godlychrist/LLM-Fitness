# Requerimientos del proyecto

## 1. Requerimientos funcionales (RF)

Los requerimientos funcionales establecen las funcionalidades y los procesos que deberá realizar el sistema para cumplir con los objetivos del proyecto.

### 1.1. Gestión de datos

| ID | Requerimiento |
|---|---|
| RF-01 | El sistema deberá permitir la importación de los registros históricos de entrenamiento. |
| RF-02 | El sistema deberá permitir la actualización de los datos mediante la incorporación de nuevos entrenamientos. |
| RF-03 | El sistema deberá identificar registros duplicados, incompletos o inconsistentes. |
| RF-04 | El sistema deberá estandarizar las unidades de medida utilizadas en los entrenamientos. |

### 1.2. Análisis y visualización de datos

| ID | Requerimiento |
|---|---|
| RF-05 | El sistema deberá permitir la consulta del historial de entrenamientos. |
| RF-06 | El sistema deberá permitir el análisis de métricas como peso, volumen, series, repeticiones y frecuencia de entrenamiento. |
| RF-07 | El sistema deberá permitir filtrar la información por fecha, rutina, ejercicio y grupo muscular. |
| RF-08 | El sistema deberá permitir la comparación de métricas por periodos semanales, mensuales, trimestrales, semestrales y anuales. |
| RF-09 | El sistema deberá permitir la comparación del rendimiento entre ejercicios, rutinas y sesiones de entrenamiento. |
| RF-10 | El sistema deberá identificar los récords personales alcanzados en cada ejercicio. |
| RF-11 | El sistema deberá permitir identificar incrementos, disminuciones y posibles estancamientos en el rendimiento. |
| RF-12 | El sistema deberá presentar los indicadores mediante dashboards interactivos en Excel y Power BI. |

### 1.3. Inteligencia artificial

| ID | Requerimiento |
|---|---|
| RF-13 | El sistema deberá generar predicciones relacionadas con el rendimiento deportivo, cuya variable objetivo se definirá posteriormente. |
| RF-14 | El sistema deberá permitir comparar los resultados predichos con los resultados reales obtenidos. |
| RF-15 | El sistema deberá permitir el reentrenamiento de los modelos mediante la incorporación de nuevos datos históricos. |
| RF-16 | El sistema deberá proporcionar una interfaz gráfica local que permita ingresar las variables requeridas por los modelos predictivos, ejecutar predicciones y visualizar los resultados obtenidos. |

## 2. Requerimientos no funcionales (RNF)

Los requerimientos no funcionales establecen las características de calidad, rendimiento, seguridad y condiciones de funcionamiento que deberá cumplir el sistema.

| ID | Categoría | Requerimiento |
|---|---|---|
| RNF-01 | Rendimiento | Las consultas y visualizaciones de datos deberán responder en menos de cinco segundos bajo las condiciones de prueba establecidas. |
| RNF-02 | Integridad | La actualización de datos deberá conservar los registros históricos sin generar duplicados. |
| RNF-03 | Privacidad | Los datos personales de entrenamiento y las credenciales deberán mantenerse fuera del repositorio público. |
| RNF-04 | Usabilidad | Los dashboards deberán presentar información comprensible mediante títulos, etiquetas, unidades de medida y filtros claramente identificados. |
| RNF-05 | Mantenibilidad | Los componentes del sistema deberán estar organizados modularmente y contar con documentación técnica. |
| RNF-06 | Reproducibilidad | El sistema deberá poder ejecutarse en otro equipo compatible siguiendo las instrucciones de instalación y utilizando datos de ejemplo. |
| RNF-07 | Trazabilidad | Los procesos ETL deberán registrar la fecha, duración, cantidad de registros procesados y errores de cada ejecución. |
| RNF-08 | Confiabilidad | Los modelos predictivos deberán evaluarse mediante métricas apropiadas y datos que no hayan sido utilizados durante su entrenamiento. |
| RNF-09 | Independencia | El sistema deberá permitir el análisis de los datos almacenados y la ejecución de predicciones sin conexión a Internet. |

## 3. Consideraciones

Los siguientes requerimientos estarán sujetos a una definición más detallada durante las etapas de análisis exploratorio de datos y desarrollo de los modelos predictivos.

- **RF-11:** Se deberán establecer los criterios estadísticos y matemáticos que permitan determinar cuándo existe una mejora, disminución o estancamiento del rendimiento deportivo.
- **RF-13:** La variable objetivo de los modelos predictivos se determinará según la disponibilidad, calidad y cantidad de los datos históricos.
- **RNF-01:** Se deberán establecer las condiciones de prueba bajo las cuales se evaluará el tiempo de respuesta del sistema.
- **RNF-08:** Las métricas de evaluación se seleccionarán de acuerdo con el tipo de problema predictivo y los algoritmos implementados.