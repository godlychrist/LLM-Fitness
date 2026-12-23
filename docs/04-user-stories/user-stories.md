# Fitness Intelligence · Product Backlog

**24 historias · 127 Story Points · 16 requisitos funcionales**

Borrador para refinamiento. Se conservan la numeración, las seis épicas y las estimaciones originales. Las prioridades, las dependencias y los escenarios son propuestas. El estado inicial es pendiente. Los ejemplos usan datos ficticios. Los criterios indican el resultado esperado y aún deben probarse.

## Resumen

| Historia | Título | RF | Épica | Prioridad | SP |
|---|---|---|---|---|---:|
| [HU-01](#hu-01) | Importación histórica | RF-01 | — | Alta | 5 |
| [HU-02](#hu-02) | Actualización de entrenamientos | RF-02 | — | Alta | 3 |
| [HU-03](#hu-03) | Calidad de datos | RF-03 | — | Alta | 5 |
| [HU-04](#hu-04) | Unidades de medida | RF-04 | — | Alta | 5 |
| [HU-05](#hu-05) | Historial de entrenamientos | RF-05 | — | Alta | 3 |
| [HU-06](#hu-06) | Peso por ejercicio | RF-06 | EP-01 | Alta | 5 |
| [HU-07](#hu-07) | Volumen de entrenamiento | RF-06 | EP-01 | Alta | 5 |
| [HU-08](#hu-08) | Series realizadas | RF-06 | EP-01 | Alta | 5 |
| [HU-09](#hu-09) | Repeticiones realizadas | RF-06 | EP-01 | Alta | 5 |
| [HU-10](#hu-10) | Frecuencia de entrenamiento | RF-06 | EP-01 | Alta | 5 |
| [HU-11](#hu-11) | Filtro por fecha | RF-07 | EP-02 | Alta | 3 |
| [HU-12](#hu-12) | Filtro por rutina | RF-07 | EP-02 | Media | 3 |
| [HU-13](#hu-13) | Filtro por ejercicio | RF-07 | EP-02 | Media | 3 |
| [HU-14](#hu-14) | Filtro por grupo muscular | RF-07 | EP-02 | Media | 3 |
| [HU-15](#hu-15) | Comparación temporal | RF-08 | EP-03 | Media | 8 |
| [HU-16](#hu-16) | Comparación del rendimiento | RF-09 | EP-03 | Media | 8 |
| [HU-17](#hu-17) | Récords personales | RF-10 | EP-04 | Media | 3 |
| [HU-18](#hu-18) | Tendencias y estancamientos | RF-11 | EP-04 | Media | 8 |
| [HU-19](#hu-19) | Dashboard en Power BI | RF-12 | EP-05 | Alta | 5 |
| [HU-20](#hu-20) | Dashboard en Excel | RF-12 | EP-05 | Media | 5 |
| [HU-21](#hu-21) | Predicción del rendimiento | RF-13 | EP-06 | Media | 8 |
| [HU-22](#hu-22) | Predicciones y resultados reales | RF-14 | EP-06 | Media | 8 |
| [HU-23](#hu-23) | Reentrenamiento | RF-15 | EP-06 | Media | 8 |
| [HU-24](#hu-24) | Interfaz predictiva local | RF-16 | EP-06 | Media | 8 |

## Decisiones por confirmar antes de aceptar las historias afectadas

| Historias | Decisión pendiente |
|---|---|
| HU-01 a HU-04 | Verificar la estructura de exportación de Hevy, los campos obligatorios, la clave que distingue cada serie, las reglas de calidad y la precisión de conversión. |
| HU-07 a HU-10 | Se propone sumar carga × repeticiones por serie con peso externo y contar sesiones distintas para frecuencia. Definir tratamiento de calentamientos, asistencia y peso corporal. |
| HU-12 a HU-14 | Confirmar la fuente de rutinas y la asociación entre ejercicios y grupos musculares. |
| HU-15 y HU-16 | Acordar el inicio de semana, los límites de los periodos y qué métricas son comparables. |
| HU-17 y HU-18 | El peso máximo es un ejemplo. Acordar qué constituye un récord y definir dirección de mejora, tolerancia, ventana y mínimo de observaciones para cada tendencia. |
| HU-19 y HU-20 | Concretar indicadores y filtros de cada dashboard. Los ejemplos ilustran pruebas con series y sesiones. |
| HU-21 a HU-24 | Elegir objetivo, horizonte, variables, formatos, datos de evaluación y métricas tras explorar el historial. Definir cómo asociar cada predicción con el resultado observado. |
| RNF-01 | Documentar equipo, volumen, consultas, estado de caché y repeticiones antes de medir los cinco segundos. |

Los RNF transversales se verifican en el [DoD](#dod). Una decisión pendiente impide cerrar los criterios que dependen de ella. Los puntos estiman el esfuerzo de cada historia una sola vez.

## Gestión de datos

<a id="hu-01"></a>

### HU-01 — Importación histórica

| Campo | Valor |
|---|---|
| Requerimiento | RF-01 |
| Épica | Sin épica asignada |
| Prioridad propuesta | Alta |
| Story Points | 5 |
| Estado | Pendiente |
| Dependencias previstas | Ninguna identificada |
| RNF específicos | RNF-03, RNF-07 |

Como usuario del sistema, quiero importar mi historial de Hevy para analizar mi rendimiento.

#### Criterios de aceptación

**HU-01 · CA-01 — Carga inicial**

- **Dado que** el archivo contiene 30 series válidas de tres sesiones,
- **cuando** importo el historial,
- **entonces** quedan disponibles las 30 series con sus valores y sesiones originales.

**HU-01 · CA-02 — Archivo vacío**

- **Dado que** el archivo solo contiene encabezados,
- **cuando** intento importarlo,
- **entonces** se informa que no hay registros y el historial permanece intacto.

<a id="hu-02"></a>

### HU-02 — Actualización de entrenamientos

| Campo | Valor |
|---|---|
| Requerimiento | RF-02 |
| Épica | Sin épica asignada |
| Prioridad propuesta | Alta |
| Story Points | 3 |
| Estado | Pendiente |
| Dependencias previstas | HU-01 |
| RNF específicos | RNF-02, RNF-07 |

Como usuario del sistema, quiero incorporar nuevos entrenamientos para seguir mi rendimiento día a día.

#### Criterios de aceptación

**HU-02 · CA-01 — Carga parcial**

- **Dado que** hay diez sesiones y el archivo incluye dos ya cargadas y una nueva,
- **cuando** actualizo el historial,
- **entonces** quedan once sesiones y las diez anteriores conservan sus datos.

**HU-02 · CA-02 — Reejecución**

- **Dado que** la última actualización terminó correctamente,
- **cuando** proceso otra vez el mismo archivo,
- **entonces** se incorporan cero registros y los totales permanecen iguales.

<a id="hu-03"></a>

### HU-03 — Calidad de datos

| Campo | Valor |
|---|---|
| Requerimiento | RF-03 |
| Épica | Sin épica asignada |
| Prioridad propuesta | Alta |
| Story Points | 5 |
| Estado | Pendiente |
| Dependencias previstas | Ninguna identificada |
| RNF específicos | RNF-07 |

Como desarrollador, quiero detectar registros duplicados, incompletos o inconsistentes para garantizar la calidad de los datos.

#### Criterios de aceptación

**HU-03 · CA-01 — Duplicados reales**

- **Dado que** dos filas representan la misma serie y otra serie distinta tiene igual peso y repeticiones,
- **cuando** ejecuto la validación,
- **entonces** se identifica la repetición del registro y se distingue la serie legítima.

**HU-03 · CA-02 — Campos inválidos**

- **Dado que** una fila carece de un campo obligatorio y otra incumple una regla de consistencia,
- **cuando** valido el lote,
- **entonces** se identifican ambas filas y el motivo específico de cada incidencia.

<a id="hu-04"></a>

### HU-04 — Unidades de medida

| Campo | Valor |
|---|---|
| Requerimiento | RF-04 |
| Épica | Sin épica asignada |
| Prioridad propuesta | Alta |
| Story Points | 5 |
| Estado | Pendiente |
| Dependencias previstas | Ninguna identificada |
| RNF específicos | RNF-02, RNF-07 |

Como desarrollador, quiero estandarizar las unidades de entrenamiento para comparar los datos.

#### Criterios de aceptación

**HU-04 · CA-01 — Conversión**

- **Dado que** dos cargas equivalentes están expresadas como 100 lb y 45,359237 kg,
- **cuando** las normalizo a kg,
- **entonces** ambas coinciden dentro de la precisión acordada.

**HU-04 · CA-02 — Unidad de destino**

- **Dado que** una carga de 60 kg ya está en la unidad elegida,
- **cuando** ejecuto la normalización dos veces,
- **entonces** el valor sigue siendo 60 kg.

## Consulta histórica

<a id="hu-05"></a>

### HU-05 — Historial de entrenamientos

| Campo | Valor |
|---|---|
| Requerimiento | RF-05 |
| Épica | Sin épica asignada |
| Prioridad propuesta | Alta |
| Story Points | 3 |
| Estado | Pendiente |
| Dependencias previstas | HU-01 |
| RNF específicos | RNF-01, RNF-09 |

Como usuario del sistema, quiero revisar mis entrenamientos anteriores para comparar resultados.

#### Criterios de aceptación

**HU-05 · CA-01 — Sesiones anteriores**

- **Dado que** hay dos sesiones en fechas distintas,
- **cuando** consulto el historial,
- **entonces** puedo distinguir las fechas y los ejercicios de cada sesión.

**HU-05 · CA-02 — Historial vacío**

- **Dado que** todavía no se importaron entrenamientos,
- **cuando** consulto el historial,
- **entonces** se indica que no hay entrenamientos disponibles.

## EP-01 · Análisis de métricas

<a id="hu-06"></a>

### HU-06 — Peso por ejercicio

| Campo | Valor |
|---|---|
| Requerimiento | RF-06 |
| Épica | EP-01 |
| Prioridad propuesta | Alta |
| Story Points | 5 |
| Estado | Pendiente |
| Dependencias previstas | HU-01, HU-04 |
| RNF específicos | RNF-01, RNF-09 |

Como usuario del sistema, quiero consultar el peso utilizado en cada ejercicio para evaluar mi progresión de fuerza.

#### Criterios de aceptación

**HU-06 · CA-01 — Progresión**

- **Dado que** registré press de banca con 60 kg el lunes y 65 kg el viernes,
- **cuando** consulto el peso de ese ejercicio,
- **entonces** veo cada carga con su fecha y unidad.

**HU-06 · CA-02 — Series diferentes**

- **Dado que** una sesión contiene series de 50 y 55 kg del mismo ejercicio,
- **cuando** reviso sus cargas,
- **entonces** puedo distinguir ambos pesos sin sumarlos.

<a id="hu-07"></a>

### HU-07 — Volumen de entrenamiento

| Campo | Valor |
|---|---|
| Requerimiento | RF-06 |
| Épica | EP-01 |
| Prioridad propuesta | Alta |
| Story Points | 5 |
| Estado | Pendiente |
| Dependencias previstas | HU-01, HU-04 |
| RNF específicos | RNF-01, RNF-09 |

Como usuario del sistema, quiero consultar el volumen de mis entrenamientos para conocer la carga de trabajo realizada.

#### Criterios de aceptación

**HU-07 · CA-01 — Volumen por serie**

- **Dado que** realicé 10 repeticiones con 50 kg y 8 con 60 kg,
- **cuando** consulto el volumen de esas series,
- **entonces** obtengo 980 kg de volumen acumulado.

**HU-07 · CA-02 — Alcance de la sesión**

- **Dado que** otra sesión aporta 200 kg adicionales,
- **cuando** consulto solo la sesión de 980 kg,
- **entonces** el resultado sigue siendo 980 kg.

<a id="hu-08"></a>

### HU-08 — Series realizadas

| Campo | Valor |
|---|---|
| Requerimiento | RF-06 |
| Épica | EP-01 |
| Prioridad propuesta | Alta |
| Story Points | 5 |
| Estado | Pendiente |
| Dependencias previstas | HU-01 |
| RNF específicos | RNF-01, RNF-09 |

Como usuario del sistema, quiero consultar la cantidad de series para evaluar mi carga de entrenamiento.

#### Criterios de aceptación

**HU-08 · CA-01 — Conteo**

- **Dado que** hice tres series de press y dos de remo,
- **cuando** consulto el total de la sesión,
- **entonces** obtengo cinco series.

**HU-08 · CA-02 — Series idénticas**

- **Dado que** dos series distintas tienen el mismo peso y repeticiones,
- **cuando** consulto la cantidad realizada,
- **entonces** ambas cuentan una vez cada una.

<a id="hu-09"></a>

### HU-09 — Repeticiones realizadas

| Campo | Valor |
|---|---|
| Requerimiento | RF-06 |
| Épica | EP-01 |
| Prioridad propuesta | Alta |
| Story Points | 5 |
| Estado | Pendiente |
| Dependencias previstas | HU-01 |
| RNF específicos | RNF-01, RNF-09 |

Como usuario del sistema, quiero consultar las repeticiones para identificar cambios en mi rendimiento.

#### Criterios de aceptación

**HU-09 · CA-01 — Total**

- **Dado que** registré series de 10, 8 y 6 repeticiones,
- **cuando** consulto las repeticiones acumuladas,
- **entonces** obtengo 24 repeticiones.

**HU-09 · CA-02 — Detalle**

- **Dado que** las tres series pertenecen al mismo ejercicio,
- **cuando** consulto el detalle por serie,
- **entonces** veo 10, 8 y 6 en el orden registrado.

<a id="hu-10"></a>

### HU-10 — Frecuencia de entrenamiento

| Campo | Valor |
|---|---|
| Requerimiento | RF-06 |
| Épica | EP-01 |
| Prioridad propuesta | Alta |
| Story Points | 5 |
| Estado | Pendiente |
| Dependencias previstas | HU-01 |
| RNF específicos | RNF-01, RNF-09 |

Como usuario del sistema, quiero consultar mi frecuencia de entrenamiento para conocer la regularidad de mis sesiones.

#### Criterios de aceptación

**HU-10 · CA-01 — Sesiones distintas**

- **Dado que** completé tres sesiones con cinco ejercicios por sesión en una semana,
- **cuando** consulto la frecuencia semanal,
- **entonces** obtengo tres sesiones.

**HU-10 · CA-02 — Dos sesiones diarias**

- **Dado que** entrené por la mañana y por la tarde en sesiones separadas,
- **cuando** consulto la frecuencia de ese día,
- **entonces** obtengo dos sesiones.

## EP-02 · Consulta y filtrado

<a id="hu-11"></a>

### HU-11 — Filtro por fecha

| Campo | Valor |
|---|---|
| Requerimiento | RF-07 |
| Épica | EP-02 |
| Prioridad propuesta | Alta |
| Story Points | 3 |
| Estado | Pendiente |
| Dependencias previstas | HU-05 |
| RNF específicos | RNF-01, RNF-04, RNF-09 |

Como usuario del sistema, quiero filtrar por fecha para consultar sesiones de periodos específicos.

#### Criterios de aceptación

**HU-11 · CA-01 — Límites**

- **Dado que** hay sesiones los días 1, 2, 3 y 4 del mismo mes,
- **cuando** selecciono del 2 al 3 inclusive,
- **entonces** solo aparecen las sesiones de los días 2 y 3.

**HU-11 · CA-02 — Sin coincidencias**

- **Dado que** el periodo no contiene sesiones,
- **cuando** aplico el filtro,
- **entonces** se indica que no hay resultados y desaparecen los valores del periodo anterior.

<a id="hu-12"></a>

### HU-12 — Filtro por rutina

| Campo | Valor |
|---|---|
| Requerimiento | RF-07 |
| Épica | EP-02 |
| Prioridad propuesta | Media |
| Story Points | 3 |
| Estado | Pendiente |
| Dependencias previstas | HU-05 |
| RNF específicos | RNF-01, RNF-04, RNF-09 |

Como usuario del sistema, quiero filtrar por rutina para revisar los resultados de cada planificación.

#### Criterios de aceptación

**HU-12 · CA-01 — Selección**

- **Dado que** hay dos sesiones de torso y una de pierna,
- **cuando** selecciono torso,
- **entonces** solo se muestran las dos de torso y sus métricas.

**HU-12 · CA-02 — Cambio de rutina**

- **Dado que** el filtro de torso está activo,
- **cuando** lo cambio a pierna,
- **entonces** solo queda la sesión de pierna.

<a id="hu-13"></a>

### HU-13 — Filtro por ejercicio

| Campo | Valor |
|---|---|
| Requerimiento | RF-07 |
| Épica | EP-02 |
| Prioridad propuesta | Media |
| Story Points | 3 |
| Estado | Pendiente |
| Dependencias previstas | HU-05 |
| RNF específicos | RNF-01, RNF-04, RNF-09 |

Como usuario del sistema, quiero filtrar por ejercicio para analizar su evolución individual.

#### Criterios de aceptación

**HU-13 · CA-01 — Ejercicio concreto**

- **Dado que** una sesión incluye press plano y press inclinado,
- **cuando** selecciono press plano,
- **entonces** solo aparecen sus series y métricas.

**HU-13 · CA-02 — Restablecimiento**

- **Dado que** solo está activo el filtro por ejercicio,
- **cuando** lo retiro,
- **entonces** vuelven a aparecer ambos ejercicios.

<a id="hu-14"></a>

### HU-14 — Filtro por grupo muscular

| Campo | Valor |
|---|---|
| Requerimiento | RF-07 |
| Épica | EP-02 |
| Prioridad propuesta | Media |
| Story Points | 3 |
| Estado | Pendiente |
| Dependencias previstas | HU-05 |
| RNF específicos | RNF-01, RNF-04, RNF-09 |

Como usuario del sistema, quiero filtrar por grupo muscular para analizar el trabajo de cada zona.

#### Criterios de aceptación

**HU-14 · CA-01 — Clasificación**

- **Dado que** press y aperturas están asociados a pecho y remo únicamente a espalda,
- **cuando** selecciono pecho,
- **entonces** aparecen press y aperturas y se excluye remo.

**HU-14 · CA-02 — Conteo único**

- **Dado que** un ejercicio está asociado a dos grupos,
- **cuando** selecciono uno de esos grupos,
- **entonces** cada serie del ejercicio se contabiliza una sola vez.

## EP-03 · Comparación del rendimiento

<a id="hu-15"></a>

### HU-15 — Comparación temporal

| Campo | Valor |
|---|---|
| Requerimiento | RF-08 |
| Épica | EP-03 |
| Prioridad propuesta | Media |
| Story Points | 8 |
| Estado | Pendiente |
| Dependencias previstas | HU-05 |
| RNF específicos | RNF-01, RNF-09 |

Como usuario del sistema, quiero comparar métricas entre periodos para identificar cambios en mi rendimiento.

#### Criterios de aceptación

**HU-15 · CA-01 — Escalas temporales**

- **Dado que** hay registros en dos periodos de cada escala,
- **cuando** repito la comparación semanal, mensual, trimestral, semestral y anual,
- **entonces** cada periodo muestra sus fechas y el valor calculado solo con sus registros.

**HU-15 · CA-02 — Periodo sin datos**

- **Dado que** solo uno de los periodos tiene registros,
- **cuando** comparo sus valores,
- **entonces** el periodo vacío se identifica como sin datos y el otro conserva su valor.

<a id="hu-16"></a>

### HU-16 — Comparación del rendimiento

| Campo | Valor |
|---|---|
| Requerimiento | RF-09 |
| Épica | EP-03 |
| Prioridad propuesta | Media |
| Story Points | 8 |
| Estado | Pendiente |
| Dependencias previstas | HU-05 |
| RNF específicos | RNF-01, RNF-09 |

Como usuario del sistema, quiero comparar ejercicios, rutinas y sesiones para identificar diferencias en mi progreso.

#### Criterios de aceptación

**HU-16 · CA-01 — Ejercicios**

- **Dado que** press tiene 12 series y remo tiene 8,
- **cuando** comparo ambos por cantidad de series,
- **entonces** veo 12 y 8 con el nombre del ejercicio correspondiente.

**HU-16 · CA-02 — Rutinas y sesiones**

- **Dado que** la rutina A incluye sesiones de 4 y 6 series y la B una de 8,
- **cuando** comparo por rutina y luego por sesión,
- **entonces** veo 10 y 8 por rutina y 4, 6 y 8 por sesión.

## EP-04 · Seguimiento del progreso

<a id="hu-17"></a>

### HU-17 — Récords personales

| Campo | Valor |
|---|---|
| Requerimiento | RF-10 |
| Épica | EP-04 |
| Prioridad propuesta | Media |
| Story Points | 3 |
| Estado | Pendiente |
| Dependencias previstas | HU-06 |
| RNF específicos | RNF-01, RNF-09 |

Como usuario del sistema, quiero identificar mis récords personales por ejercicio para conocer mis mejores resultados.

#### Criterios de aceptación

**HU-17 · CA-01 — Mejor resultado**

- **Dado que** la métrica elegida es peso máximo y registré 60, 65 y 62 kg en press,
- **cuando** consulto el récord de press,
- **entonces** obtengo 65 kg aunque la última carga fuera menor.

**HU-17 · CA-02 — Separación por ejercicio**

- **Dado que** también tengo una sentadilla de 100 kg,
- **cuando** consulto ambos récords,
- **entonces** press conserva 65 kg y sentadilla muestra 100 kg.

<a id="hu-18"></a>

### HU-18 — Tendencias y estancamientos

| Campo | Valor |
|---|---|
| Requerimiento | RF-11 |
| Épica | EP-04 |
| Prioridad propuesta | Media |
| Story Points | 8 |
| Estado | Pendiente |
| Dependencias previstas | HU-05 |
| RNF específicos | RNF-01, RNF-09 |

Como usuario del sistema, quiero identificar incrementos, disminuciones y posibles estancamientos para conocer mi evolución.

#### Criterios de aceptación

**HU-18 · CA-01 — Cambio de dirección**

- **Dado que** hay dos series temporales de prueba que superan el umbral acordado en sentidos opuestos,
- **cuando** aplico la regla definida,
- **entonces** una se clasifica como mejora y la otra como disminución según la métrica.

**HU-18 · CA-02 — Estancamiento**

- **Dado que** una serie se mantiene dentro de la tolerancia durante toda la ventana acordada,
- **cuando** evalúo su tendencia,
- **entonces** se identifica un posible estancamiento.

**HU-18 · CA-03 — Historial insuficiente**

- **Dado que** hay menos observaciones que el mínimo definido,
- **cuando** evalúo la tendencia,
- **entonces** se informa que faltan datos para clasificarla.

## EP-05 · Visualización de indicadores

<a id="hu-19"></a>

### HU-19 — Dashboard en Power BI

| Campo | Valor |
|---|---|
| Requerimiento | RF-12 |
| Épica | EP-05 |
| Prioridad propuesta | Alta |
| Story Points | 5 |
| Estado | Pendiente |
| Dependencias previstas | HU-05 |
| RNF específicos | RNF-01, RNF-04, RNF-09 |

Como usuario del sistema, quiero visualizar mis indicadores en Power BI para analizar mi rendimiento.

#### Criterios de aceptación

**HU-19 · CA-01 — Indicadores**

- **Dado que** el conjunto de prueba contiene dos sesiones de cinco series cada una,
- **cuando** abro el dashboard local,
- **entonces** veo dos sesiones y diez series con títulos y etiquetas identificables.

**HU-19 · CA-02 — Interactividad**

- **Dado que** ambas sesiones corresponden a fechas diferentes,
- **cuando** filtro una sola fecha,
- **entonces** los indicadores vinculados muestran una sesión y cinco series.

<a id="hu-20"></a>

### HU-20 — Dashboard en Excel

| Campo | Valor |
|---|---|
| Requerimiento | RF-12 |
| Épica | EP-05 |
| Prioridad propuesta | Media |
| Story Points | 5 |
| Estado | Pendiente |
| Dependencias previstas | HU-05 |
| RNF específicos | RNF-01, RNF-04, RNF-09 |

Como usuario del sistema, quiero consultar los indicadores en Excel para realizar análisis complementarios.

#### Criterios de aceptación

**HU-20 · CA-01 — Indicadores**

- **Dado que** el conjunto de prueba contiene dos sesiones de cinco series cada una,
- **cuando** abro el dashboard de Excel,
- **entonces** veo dos sesiones y diez series con sus etiquetas.

**HU-20 · CA-02 — Interactividad**

- **Dado que** las sesiones pertenecen a rutinas distintas,
- **cuando** selecciono una rutina y luego retiro el filtro,
- **entonces** el total cambia a cinco series y vuelve a diez.

## EP-06 · Modelos predictivos e inteligencia artificial

<a id="hu-21"></a>

### HU-21 — Predicción del rendimiento

| Campo | Valor |
|---|---|
| Requerimiento | RF-13 |
| Épica | EP-06 |
| Prioridad propuesta | Media |
| Story Points | 8 |
| Estado | Pendiente |
| Dependencias previstas | HU-01, HU-03, HU-04 |
| RNF específicos | RNF-08, RNF-09 |

Como usuario del sistema, quiero generar predicciones de rendimiento deportivo para anticipar mi evolución.

#### Criterios de aceptación

**HU-21 · CA-01 — Inferencia**

- **Dado que** hay un modelo evaluado y una entrada válida de prueba,
- **cuando** ejecuto la predicción,
- **entonces** obtengo una salida del tipo definido con la variable objetivo y el horizonte identificados.

**HU-21 · CA-02 — Entrada incompleta**

- **Dado que** falta una variable obligatoria sin regla de sustitución,
- **cuando** intento predecir,
- **entonces** se identifica la variable faltante y no se presenta una predicción válida.

<a id="hu-22"></a>

### HU-22 — Predicciones y resultados reales

| Campo | Valor |
|---|---|
| Requerimiento | RF-14 |
| Épica | EP-06 |
| Prioridad propuesta | Media |
| Story Points | 8 |
| Estado | Pendiente |
| Dependencias previstas | HU-21 |
| RNF específicos | RNF-01, RNF-09 |

Como usuario del sistema, quiero comparar resultados predichos y reales para evaluar el desempeño del modelo.

#### Criterios de aceptación

**HU-22 · CA-01 — Correspondencia**

- **Dado que** existen una predicción y un resultado real para el mismo ejercicio, objetivo y periodo,
- **cuando** consulto la comparación,
- **entonces** veo los dos valores identificados bajo la misma definición de la métrica.

**HU-22 · CA-02 — Resultado pendiente**

- **Dado que** solo hay un resultado real de otro periodo,
- **cuando** consulto la predicción,
- **entonces** su resultado real figura como pendiente y no se usa el de otro periodo.

<a id="hu-23"></a>

### HU-23 — Reentrenamiento

| Campo | Valor |
|---|---|
| Requerimiento | RF-15 |
| Épica | EP-06 |
| Prioridad propuesta | Media |
| Story Points | 8 |
| Estado | Pendiente |
| Dependencias previstas | HU-21 |
| RNF específicos | RNF-08 |

Como desarrollador, quiero reentrenar los modelos con nuevos datos históricos para actualizar sus predicciones.

#### Criterios de aceptación

**HU-23 · CA-01 — Datos nuevos**

- **Dado que** hay un modelo previo y nuevos registros aptos para entrenamiento,
- **cuando** ejecuto el reentrenamiento,
- **entonces** se obtiene un modelo actualizado y se puede verificar qué registros nuevos participaron.

**HU-23 · CA-02 — Evaluación independiente**

- **Dado que** se reservó un conjunto de evaluación,
- **cuando** evalúo el modelo reentrenado,
- **entonces** se informa la métrica acordada y se comprueba que ningún registro reservado intervino en el ajuste.

<a id="hu-24"></a>

### HU-24 — Interfaz predictiva local

| Campo | Valor |
|---|---|
| Requerimiento | RF-16 |
| Épica | EP-06 |
| Prioridad propuesta | Media |
| Story Points | 8 |
| Estado | Pendiente |
| Dependencias previstas | HU-21 |
| RNF específicos | RNF-09 |

Como usuario del sistema, quiero ingresar variables, ejecutar predicciones y visualizar los resultados desde una interfaz gráfica local para consultar mi rendimiento previsto.

#### Criterios de aceptación

**HU-24 · CA-01 — Flujo completo**

- **Dado que** el modelo está disponible localmente y el equipo no tiene Internet,
- **cuando** ingreso las variables requeridas y ejecuto la predicción desde la interfaz,
- **entonces** veo el resultado con su objetivo y horizonte sin usar la consola.

**HU-24 · CA-02 — Corrección de entradas**

- **Dado que** una entrada incumple el formato definido,
- **cuando** intento ejecutar la predicción,
- **entonces** la interfaz identifica el campo que debo corregir y evita mostrar un resultado anterior como actual.

<a id="dod"></a>

## Definition of Done (DoD) · Fitness Intelligence

Acordar esta lista antes del primer Sprint y aplicarla durante el desarrollo de cada incremento. Marcar cada comprobación con evidencia. Cuando una comprobación específica no aplique, registrar el motivo. Si falla una comprobación aplicable, el trabajo sigue pendiente.

### Comprobaciones generales

- [ ] Los criterios de las historias incluidas pasan con datos de prueba y se registraron los resultados esperados y obtenidos.
- [ ] Los cambios están integrados en Git. El incremento funciona en conjunto y las pruebas de las funcionalidades afectadas siguen pasando.
- [ ] No quedan defectos conocidos que impidan el uso previsto o comprometan la integridad o privacidad de los datos.
- [ ] **RNF-03 · Privacidad.** Se revisaron los archivos y cambios que se publicarán, incluidos notebooks, libros de Excel e informes de Power BI. No contienen datos personales reales ni credenciales.
- [ ] **RNF-05 · Mantenibilidad.** Los componentes modificados tienen responsabilidades identificables y la documentación explica cómo configurarlos, ejecutarlos y probarlos.
- [ ] **RNF-06 · Reproducibilidad.** Se verificó la ejecución en otro equipo compatible con las instrucciones documentadas y datos de ejemplo.

### Según los componentes modificados

- [ ] **RNF-02 · Integridad.** Tras actualizar dos veces con el mismo lote, se conserva el historial y no aparecen duplicados. Se compararon claves, recuentos y valores antes y después.
- [ ] **RNF-07 · Trazabilidad.** Una ejecución de prueba exitosa y otra con error dejan registro de fecha, duración, cantidad de registros procesados y errores, si los hubo.
- [ ] **RNF-01 · Rendimiento.** Cada consulta y visualización evaluada responde en menos de cinco segundos bajo las condiciones acordadas. Se guardaron los tiempos observados.
- [ ] **RNF-04 · Usabilidad.** Se verificaron títulos, etiquetas, unidades y filtros con un caso de resultado conocido en cada dashboard afectado.
- [ ] **RNF-08 · Confiabilidad.** Se documentaron la partición de datos, la métrica elegida, su justificación y el resultado. Los datos de evaluación no se usaron para entrenar ni ajustar el modelo. En predicciones temporales se verificó que las entradas estuvieran disponibles al momento de predecir.
- [ ] **RNF-09 · Independencia.** Se probaron sin Internet las funciones modificadas de análisis sobre datos locales y de predicción, según corresponda.

### Registro de verificación

| Incremento o versión | HU y criterio o RNF | Prueba y datos usados | Resultado esperado | Resultado observado | Evidencia | Estado |
|---|---|---|---|---|---|---|
| — | — | — | — | — | — | Pendiente |

