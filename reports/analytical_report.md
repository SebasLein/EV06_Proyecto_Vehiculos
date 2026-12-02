# Informe Analítico: Mantenimiento Predictivo y Consumo Energético en Flotas de Vehículos Eléctricos Urbanos

---

## 1. Portada

* **Nombre del proyecto:** Mantenimiento Predictivo y Consumo Energético en Flotas de Vehículos Eléctricos Urbanos
* **Aprendiz:** Sebastian Lein Castro Grajales
* **Programa:** Tecnología en Análisis y Desarrollo de Software (ADSO) — Centro de Tecnología de la Manufactura Avanzada (CTMA), SENA
* **Ficha:** 3223873
* **Código de la evidencia:** GA1-220501094-01-AA1-EV09
* **Instructor:** Carlos Navia
* **Fecha:** 2 de diciembre de 2026
* **Repositorio:** [https://github.com/SebasLein/EV06_Proyecto_Vehiculos](https://github.com/SebasLein/EV06_Proyecto_Vehiculos)

---

## 2. Resumen Ejecutivo

El presente informe responde a la pregunta analítica: *¿Cuáles son las variables operativas y ambientales que con mayor probabilidad predicen la degradación acelerada de la batería y el incremento anómalo del consumo energético en vehículos eléctricos de uso urbano?* Para ello se ejecutó un análisis descriptivo y diagnóstico en Python (Pandas, Matplotlib y Seaborn) sobre dos conjuntos de datos procesados: telemetría de baterías de litio ($n = 1{,}000$) y reportes de estaciones de carga urbanas en Colombia ($n = 500$, periodo enero de 2026 a mayo de 2027).

Los resultados evidencian que el **48,6 %** de las baterías se encuentra fuera del rango saludable (**31,4 %** en estado de *Alerta* y **17,2 %** en estado *Crítico*), con un estado de salud (SOH) promedio de **85,19 %** y **24,7 %** de unidades operando bajo alerta térmica ($> 40\ ^\circ\text{C}$). No obstante, las correlaciones lineales entre `ciclos_carga` ($r = 0{,}044$), `temp_max_celda_C` ($r = -0{,}024$) y `c_rate` ($r = 0{,}015$) frente al `soh_porcentaje` son cercanas a cero, lo que demuestra que en este conjunto de datos simulado dichas variables operan de forma estadísticamente independiente y no bastan por sí solas para predecir la degradación linealmente. En infraestructura urbana, el consumo promedio mensual es de **2.649,76 kWh** ($DE = 1.295{,}46\ \text{kWh}$), encabezado por **Barranquilla** (**2.879,22 kWh/mes**) y el operador **E-Mobility** (**2.782,47 kWh/mes**), con variaciones mensuales de hasta **+46,8 %** entre noviembre de 2026 (**2.123,36 kWh**) y abril de 2027 (**3.117,07 kWh**). Se recomienda priorizar la inspección de las 172 baterías críticas, corregir anomalías de captura de datos (como el registro tipográfico `Medelín` y el 10,2 % de operadores sin identificar) e incorporar telemetría real en serie temporal con variables de conducción y clima antes de entrenar modelos predictivos.

---

## 3. Contexto y Pregunta Analítica

La transición hacia flotas de vehículos eléctricos (VE) en ciudades colombianas exige gestionar dos riesgos operativos directos: la pérdida prematura de capacidad útil de las baterías de ion-litio (medida por el *State of Health* o SOH) y los picos inesperados de demanda en estaciones de carga urbana. Sin una lectura cuantitativa de estos indicadores, los operadores de flota enfrentan reemplazos imprevistos de alto costo y saturación de la infraestructura eléctrica.

* **Propósito del estudio:** Evaluar descriptiva y diagnósticamente el comportamiento de la salud de las baterías y del consumo mensual de las estaciones de carga para fundamentar decisiones de mantenimiento preventivo y planificación energética.
* **Tipo de análisis:** Descriptivo y diagnóstico (insumo exploratorio previo a una futura fase predictiva).
* **Pregunta analítica principal (EV02):** ¿Cuáles son las variables operativas y ambientales que con mayor probabilidad predicen la degradación acelerada de la batería y el incremento anómalo del consumo energético en vehículos eléctricos de uso urbano?

### Subpreguntas analíticas
1. **SP1:** ¿Cómo se distribuyen el estado de salud (`soh_porcentaje`), los ciclos de carga (`ciclos_carga`), la temperatura máxima de celda (`temp_max_celda_C`) y el consumo mensual de las estaciones (`kwh_entregados_mes`)?
2. **SP2:** ¿Qué relación existe entre los ciclos de carga, la velocidad de carga (`c_rate`) y la temperatura máxima de celda frente a la degradación de la batería (`soh_porcentaje`)?
3. **SP3:** ¿Qué municipios y operadores concentran el mayor consumo promedio mensual y los picos de demanda energética (`kwh_entregados_mes`)?
4. **SP4:** ¿Cómo evoluciona el consumo energético promedio mensual en las estaciones de carga a lo largo del periodo reportado (`fecha_reporte`)?

---

## 4. Datos

### Fuentes y confiabilidad
El proyecto emplea dos archivos estructurados en `data/raw/` e inspirados en esquemas públicos de telemetría de baterías (Kaggle) y reportes de infraestructura de carga en Colombia, generados de forma reproducible mediante `generador_datos.py` para el laboratorio académico:

1. `ev_battery_kaggle.csv` → procesado en `data/processed/ev_battery_processed.csv` (1.000 registros × 9 variables).
2. `estaciones_carga_colombia.csv` → procesado en `data/processed/estaciones_carga_processed.csv` (500 registros × 8 variables; ventana temporal del `2026-01-01` al `2027-05-15`).

Respecto a su confiabilidad, al tratarse de datasets sintéticos construidos con fines formativos, resultan óptimos para validar pipelines de limpieza, análisis estadístico y visualización reproducible, pero **no representan mediciones físicas reales**; por ello, las conclusiones operativas deben interpretarse con cautela y contrastarse posteriormente con telemetría real de vehículos en circulación.

### Diccionario de datos

**Tabla 1.** *Diccionario de datos del conjunto procesado de baterías (`ev_battery_processed.csv`).*

| Variable | Descripción | Tipo en Pandas | Tipo estadístico | Unidad |
|---|---|---|---|---|
| `bateria_id` | Identificador único de la batería | `string` / `str` | Cualitativa nominal | ID |
| `ciclos_carga` | Ciclos completos de carga/descarga acumulados | `int64` | Cuantitativa discreta | Ciclos |
| `temp_max_celda_C` | Temperatura máxima registrada en celda | `float64` | Cuantitativa continua (intervalo) | °C |
| `c_rate` | Tasa o velocidad de carga aplicada | `float64` | Cuantitativa continua (razón) | C |
| `soh_porcentaje` | Estado de salud remanente de la batería | `float64` | Cuantitativa continua (razón) | % |
| `degradacion_total_pct` | Pérdida acumulada de capacidad (`100 - SOH`) | `float64` | Cuantitativa continua (razón) | % |
| `degradacion_por_100_ciclos` | Tasa de degradación por cada 100 ciclos | `float64` | Cuantitativa continua (razón) | % / 100 ciclos |
| `estado_salud` | Clasificación ordinal (`Critico`, `Alerta`, `Saludable`) | `category` | Cualitativa ordinal | Categoría |
| `alerta_termica` | Indicador binario de temperatura $> 40\ ^\circ\text{C}$ | `int64` | Cualitativa nominal dicotómica | 0 / 1 |

**Tabla 2.** *Diccionario de datos del conjunto procesado de estaciones (`estaciones_carga_processed.csv`).*

| Variable | Descripción | Tipo en Pandas | Tipo estadístico | Unidad |
|---|---|---|---|---|
| `estacion_id` | Identificador único de la estación de carga | `string` / `str` | Cualitativa nominal | ID |
| `municipio` | Municipio urbano donde opera la estación | `category` | Cualitativa nominal | Texto |
| `operador` | Empresa operadora de la estación | `category` | Cualitativa nominal | Texto |
| `kwh_entregados_mes` | Energía total entregada en el mes | `float64` | Cuantitativa continua (razón) | kWh |
| `fecha_reporte` | Fecha del reporte operativo | `datetime64[ns]` | Cuantitativa continua (temporal) | AAAA-MM-DD |
| `anio` | Año calendario extraído de la fecha | `int64` | Cuantitativa discreta | Año |
| `mes` | Mes calendario extraído de la fecha | `int64` | Cuantitativa discreta | Mes (1–12) |
| `nivel_demanda` | Nivel de consumo por terciles (`Baja`, `Media`, `Alta`) | `category` | Cualitativa ordinal | Categoría |

### Resumen de preparación y limpieza (EV05 a EV07)
En las evidencias previas (`notebooks/diagnostico_calidad.ipynb` y `notebooks/data_preparation.ipynb`) se implementó un pipeline modular con `.pipe()` que ejecutó: (a) eliminación de duplicados por identificador; (b) conversión de formatos textuales (`2.0C` → `2.0`, `86.86%` → `86.86`); (c) normalización de espacios y formato título en textos; (d) imputación de nulos numéricos con mediana y de operadores ausentes con `'Desconocido'` (51 registros, 10,2 %); (e) creación de variables analíticas (`degradacion_total_pct`, `estado_salud`, `alerta_termica`, `nivel_demanda`); y (f) validaciones con `assert` garantizando **0 valores nulos** en ambos datasets. Como auditoría adicional en esta EV09 se detectó una inconsistencia tipográfica residual en `municipio`: 1 registro etiquetado como `'Medelín'` (1.461,64 kWh) separado de `'Medellín'` (104 registros), hallazgo documentado en la sección de limitaciones. Asimismo, no se efectuó un `merge()` artificial entre ambos datasets porque operan a distinta granularidad (batería individual vs. estación municipal) y carecen de llave foránea común.

---

## 5. Metodología

El análisis se desarrolló en `notebooks/analytical_report.ipynb` empleando **Python 3.13**, **Pandas 3.1.1**, **NumPy 2.5.4**, **Matplotlib 3.11.2** y **Seaborn 0.13.2**. La secuencia metodológica abarcó cuatro etapas:

1. **Validación estructural:** Carga desde rutas relativas (`data/processed/`), tipificación de categorías ordinales y fechas, y verificación de dimensiones, tipos (`dtypes`, `info()`) y ausencia de nulos (`assert`).
2. **Análisis univariado:** Cálculo de medidas de tendencia central (media y mediana), dispersión (desviación estándar, rango y rango intercuartílico IQR) para variables cuantitativas, y tablas de frecuencias absolutas y relativas para cualitativas.
3. **Análisis bivariado, segmentación y atípicos:** Matriz de correlación de Pearson entre variables numéricas de batería, segmentación mediante `groupby()` y `agg()` por `c_rate`, `alerta_termica`, `municipio`, `operador` y `anio_mes`, tablas dinámicas (`pivot_table()`) y evaluación de atípicos bajo la regla $1{,}5 \times \text{IQR}$.
4. **Visualización y apoyo con inteligencia artificial:** Selección de seis gráficas de cinco tipos distintos (histograma, barras verticales, dispersión, diagrama de caja y bigotes, barras horizontales y líneas) siguiendo la matriz de correspondencia de la EV08 (Few, 2012; Wilke, 2019). Se empleó **Google Gemini** como asistente de ingeniería de prompts a lo largo de los 11 apartados documentados en `prompts.md`, aplicando técnicas como rol, contexto estructurado, delimitadores XML, restricciones, formato de salida, refinamiento iterativo y autoverificación. Todas las cifras y scripts fueron ejecutados y contrastados localmente contra las salidas reales del notebook.

---

## 6. Resultados

### 6.1 Análisis univariado (SP1)

**Tabla 3.** *Estadísticos descriptivos de las variables cuantitativas de baterías ($n = 1{,}000$) y estaciones ($n = 500$).*

| Variable | n | Media | Mediana | DE | Mín. | Q1 (25 %) | Q3 (75 %) | Máx. |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `ciclos_carga` (ciclos) | 1.000 | 1.040,47 | 1.061,00 | 552,30 | 11,00 | 596,75 | 1.506,00 | 1.996,00 |
| `temp_max_celda_C` (°C) | 1.000 | 35,24 | 35,60 | 5,63 | 25,00 | 30,61 | 39,96 | 44,99 |
| `c_rate` (C) | 1.000 | 1,10 | 1,00 | 0,53 | 0,50 | 1,00 | 1,00 | 2,00 |
| `soh_porcentaje` (%) | 1.000 | 85,19 | 85,64 | 8,73 | 70,01 | 77,60 | 92,80 | 99,99 |
| `degradacion_total_pct` (%) | 1.000 | 14,81 | 14,36 | 8,73 | 0,01 | 7,20 | 22,40 | 29,99 |
| `kwh_entregados_mes` (kWh) | 500 | 2.649,76 | 2.576,89 | 1.295,46 | 506,06 | 1.506,89 | 3.802,50 | 4.989,30 |

En las variables cuantitativas la proximidad entre media y mediana indica distribuciones equilibradas y sin sesgos pronunciados. Asimismo, la evaluación de valores atípicos mediante el criterio $1{,}5 \times \text{IQR}$ confirmó **0 valores atípicos** en las cuatro variables continuas principales (`soh_porcentaje`, `temp_max_celda_C`, `ciclos_carga` y `kwh_entregados_mes`).

![Distribución del Estado de Salud (SOH) de la Flota de Baterías](figures/soh_distribution.png)

*Figura 1.* Distribución del estado de salud (`soh_porcentaje`) de las 1.000 baterías evaluadas. Se observa una distribución amplia y relativamente uniforme entre 70,01 % y 99,99 %, con media de 85,19 % y mediana de 85,64 %, lo que refleja una flota heterogénea sin concentración extrema en un único nivel de desgaste.

![Distribución de Baterías según Categoría de Estado de Salud](figures/battery_health_status.png)

*Figura 2.* Frecuencia absoluta y relativa de baterías por categoría de `estado_salud`. Del total de 1.000 unidades, **514 (51,4 %)** son *Saludables* ($> 85\%$), **314 (31,4 %)** están en *Alerta* ($75\text{--}85\%$) y **172 (17,2 %)** se ubican en nivel *Crítico* ($< 75\%$). En paralelo, **247 baterías (24,7 %)** registran `alerta_termica` ($> 40\ ^\circ\text{C}$) frente a **753 (75,3 %)** en rango térmico normal.

### 6.2 Análisis bivariado de degradación de baterías (SP2)

Al examinar la matriz de correlación de Pearson entre variables operativas y `soh_porcentaje`, se obtuvieron coeficientes prácticamente nulos:
* `ciclos_carga` vs. `soh_porcentaje`: $r = 0{,}044$
* `temp_max_celda_C` vs. `soh_porcentaje`: $r = -0{,}024$
* `c_rate` vs. `soh_porcentaje`: $r = 0{,}015$

**Tabla 4.** *Desempeño promedio de baterías segmentado por velocidad de carga (`c_rate`) y condición térmica.*

| Segmento | Variable / Nivel | n | SOH Media (%) | Temp. Media (°C) | Alerta Térmica (%) |
|---|---|---:|---:|---:|---:|
| Velocidad de carga | `0.5C` | — | 84,90 | 35,03 | 22,0 % |
| Velocidad de carga | `1.0C` | — | 85,26 | 35,29 | 26,0 % |
| Velocidad de carga | `2.0C` | — | 85,33 | 35,34 | 26,0 % |
| Alerta térmica | `0` ($\le 40\ ^\circ\text{C}$) | 753 | 85,03 (Med. 85,20) | — | 0,0 % |
| Alerta térmica | `1` ($> 40\ ^\circ\text{C}$) | 247 | 85,67 (Med. 86,64) | — | 100,0 % |

![Relación entre Ciclos de Carga y Estado de Salud](figures/cycles_vs_soh_scatter.png)

*Figura 3.* Diagrama de dispersión entre `ciclos_carga` y `soh_porcentaje` diferenciado por condición térmica ($r = 0{,}044$). La nube de puntos se distribuye homogéneamente en todo el plano sin pendiente descendente marcada ni separación clara entre unidades con y sin alerta térmica, confirmando ausencia de asociación lineal en los datos actuales.

![Distribución del Estado de Salud (SOH) según Velocidad de Carga](figures/soh_by_crate_boxplot.png)

*Figura 4.* Diagrama de caja y bigotes de `soh_porcentaje` por nivel de `c_rate` (`0.5C`, `1.0C`, `2.0C`). Las medianas (en torno al 85 %) y los rangos intercuartílicos son prácticamente equivalentes entre las tres velocidades de carga, con una variación media inferior a 0,43 puntos porcentuales y sin presencia de valores atípicos.

### 6.3 Consumo energético por municipio, operador y evolución temporal (SP3 y SP4)

**Tabla 5.** *Consumo energético mensual (kWh) por municipio y por operador ($n = 500$).*

| Dimensión | Categoría | Registros | Media (kWh) | Mediana (kWh) | Máximo (kWh) |
|---|---|---:|---:|---:|---:|
| Municipio | Barranquilla | 85 | 2.879,22 | 2.980,08 | 4.974,87 |
| Municipio | Envigado | 103 | 2.647,43 | 2.500,38 | 4.989,30 |
| Municipio | Bogotá | 101 | 2.638,08 | 2.672,21 | 4.961,54 |
| Municipio | Medellín | 104 | 2.622,53 | 2.524,40 | 4.986,09 |
| Municipio | Cali | 106 | 2.517,08 | 2.201,45 | 4.953,90 |
| Municipio | Medelín *(error tipográfico)* | 1 | 1.461,64 | 1.461,64 | 1.461,64 |
| Operador | E-Mobility | 122 | 2.782,47 | — | 4.961,54 |
| Operador | Celsia | 101 | 2.648,32 | — | 4.962,63 |
| Operador | Desconocido | 51 | 2.643,16 | — | 4.774,55 |
| Operador | Enel | 124 | 2.591,09 | — | 4.989,30 |
| Operador | Epm | 102 | 2.567,09 | — | 4.760,40 |

![Consumo Energético Promedio Mensual por Municipio](figures/kwh_by_municipality_bar.png)

*Figura 5.* Consumo energético promedio mensual por municipio. Entre las cinco ciudades principales, **Barranquilla** lidera con **2.879,22 kWh/mes** (+14,4 % por encima de **Cali**, que promedia **2.517,08 kWh/mes**). El gráfico hace visible además el registro aislado `Medelín` (1.461,64 kWh), evidencia directa de un error de escritura pendiente de homologación.

![Evolución Temporal del Consumo Energético Promedio en Estaciones](figures/kwh_monthly_trend_line.png)

*Figura 6.* Evolución mensual del consumo promedio entre enero de 2026 y mayo de 2027. La serie oscila sin una tendencia monotónica sostenida, alcanzando sus valores máximos en **abril de 2027 (3.117,07 kWh)** y **enero de 2026 (3.103,68 kWh)**, y su punto mínimo en **noviembre de 2026 (2.123,36 kWh)**, lo que representa una amplitud relativa de **+46,8 %** entre el valle y el pico.

---

## 7. Respuesta a la Pregunta Analítica y Hallazgos Clave

### Respuesta a la pregunta analítica
Con base en la evidencia cuantitativa obtenida, **ninguna de las variables operativas disponibles (`ciclos_carga`, `temp_max_celda_C`, `c_rate`) actúa como predictor lineal significativo de la degradación de la batería (`soh_porcentaje`) en el conjunto de datos analizado**, dado que todas exhiben correlaciones de Pearson cercanas a cero ($|r| \le 0{,}044$) y promedios de SOH casi idénticos entre niveles de `c_rate` (84,90 % a 85,33 %) y entre grupos con y sin alerta térmica (85,67 % vs. 85,03 %). En cuanto al consumo energético urbano, **la ubicación municipal, el operador y la variabilidad mensual explican las mayores diferencias observables**, sobresaliendo Barranquilla (2.879,22 kWh/mes), el operador E-Mobility (2.782,47 kWh/mes) y picos mensuales superiores a 3.100 kWh en enero de 2026 y abril de 2027. Este diagnóstico demuestra que, antes de construir un modelo predictivo en producción, es indispensable capturar telemetría física real que incorpore variables ausentes (profundidad de descarga, pendiente topográfica, temperatura ambiente y edad calendario de la celda).

### Hallazgos clave
1. **Alta exposición de la flota a mantenimiento preventivo:** El **48,6 %** de las baterías (486 de 1.000) presenta un SOH igual o inferior al 85 %, incluyendo **172 unidades críticas** ($< 75\%$), lo que implica una carga inmediata de inspección y planificación de reemplazos.
2. **Estrés térmico frecuente pero desacoplado linealmente en el dataset:** Casi una cuarta parte de la flota (**24,7 %**, 247 unidades) supera el umbral de alerta térmica ($> 40\ ^\circ\text{C}$), con una ligera subida de incidencia al pasar de carga lenta `0.5C` (22 %) a carga rápida `1.0C`/`2.0C` (26 %); sin embargo, su correlación lineal con el SOH es casi nula ($r = -0{,}024$), confirmando el comportamiento independiente propio de los datos sintéticos.
3. **Diferencias regionales y por operador en la demanda eléctrica:** Barranquilla registra el mayor promedio mensual (**2.879,22 kWh/mes**, mediana **2.980,08 kWh**), superando en 362,14 kWh/mes a Cali (2.517,08 kWh/mes), mientras que E-Mobility lidera entre operadores con **2.782,47 kWh/mes** y Envigado (Enel) registra el pico individual más alto (**4.989,30 kWh**).
4. **Fuerte fluctuación intermensual sin tendencia lineal fija:** El promedio mensual de consumo varía en casi 1.000 kWh entre el mínimo de noviembre de 2026 (**2.123,36 kWh**) y el máximo de abril de 2027 (**3.117,07 kWh**), evidenciando picos estacionales o de demanda que requieren holgura operativa.
5. **Brechas residuales de calidad de datos detectadas por el análisis visual:** El **10,2 %** de los registros de estaciones carece de operador original (`Desconocido`, 51 registros) y persiste 1 registro tipográfico (`Medelín`) que distorsiona el análisis municipal si no se homologa mediante catálogos controlados.

---

## 8. Recomendaciones

1. **Priorizar un plan escalonado de inspección de baterías:** Auditar inmediatamente las **172 baterías en estado Crítico ($< 75\%$ SOH)** para reemplazo o reasignación a rutas cortas, y activar monitoreo quincenal sobre las **314 unidades en Alerta** y las **247 unidades que superan los 40 °C**, priorizando aquellas en carga rápida (`1.0C` y `2.0C`).
2. **Dimensionar capacidad de red y mantenimiento en nodos de alta demanda:** Reforzar la disponibilidad eléctrica y los contratos de mantenimiento en **Barranquilla** (mayor consumo promedio) y en las estaciones de **Envigado** y **Medellín** que rozan los 5.000 kWh/mes, planificando reservas de capacidad de al menos +20 % para absorber meses pico superiores a 3.100 kWh.
3. **Implementar validaciones estrictas de calidad en la ingesta de datos:** Incorporar listas cerradas (catálogos oficiales DANE de municipios y catálogo único de operadores) en la captura y en el pipeline de `data_preparation.ipynb` para eliminar errores tipográficos como `Medelín` y reducir a menos del 1 % la proporción de operadores `Desconocido`.
4. **Capturar telemetría real vinculada por vehículo y estación antes del modelado predictivo:** Integrar una clave común (`vehiculo_id` / `bateria_id` asociado a sesiones de carga en `estacion_id`) junto con variables físicas clave (profundidad de descarga DoD, kilómetros recorridos, pendiente topográfica y temperatura ambiente) para habilitar modelos de Machine Learning con poder predictivo real.

---

## 9. Limitaciones y Próximos Pasos

### Limitaciones
* **Naturaleza sintética de los datos:** Los registros fueron generados de forma independiente para el entorno formativo (`generador_datos.py`), lo que explica las correlaciones cercanas a cero ($|r| < 0{,}05$) y limita la extrapolación directa a baterías físicas reales.
* **Ausencia de llave relacional entre dominios:** No existe un identificador común que vincule cada batería con las sesiones de carga en una estación específica, impidiendo cruzar consumo por estación con degradación de una misma unidad.
* **Cobertura temporal y calidad residual:** El último mes de la serie (`2027-05`) es parcial (15 registros frente a 28–31 en los demás meses), el 10,2 % de las estaciones carece de operador identificado y persiste el error tipográfico `'Medelín'` (1 registro).
* **Variables explicativas faltantes:** No se cuenta con profundidad de descarga (DoD), edad en meses de la batería, kilometraje acumulado, topografía ni temperatura ambiente externa.

### Próximos pasos
1. Corregir la regla de normalización municipal (`Medelín` → `Medellín`) en el pipeline de `data_preparation.ipynb` y reejecutar los reportes.
2. Sustituir los datasets simulados por telemetría real de una flota piloto o un conjunto longitudinal de degradación de baterías (por ejemplo, ciclos reales de laboratorio NASA/CALCE o Datos Abiertos Colombia).
3. Entrenar y evaluar modelos predictivos (regresión lineal regularizada, Random Forest y XGBoost) para pronosticar el SOH remanente y detectar anomalías de consumo energético.

---

## 10. Referencias

American Psychological Association. (2020). *Publication manual of the American Psychological Association* (7th ed.). https://doi.org/10.1037/0000165-000

Few, S. (2012). *Show me the numbers: Designing tables and graphs to enlighten* (2nd ed.). Analytics Press.

Google. (2026). *Gemini* (versión Web, diciembre de 2026) [Modelo de lenguaje de gran tamaño]. https://gemini.google.com

Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. *Computing in Science & Engineering*, 9(3), 90–95. https://doi.org/10.1109/MCSE.2007.55

Knaflic, C. N. (2015). *Storytelling with data: A data visualization guide for business professionals*. John Wiley & Sons.

McKinney, W. (2022). *Python for data analysis: Data wrangling with pandas, NumPy, and Jupyter* (3rd ed.). O'Reilly Media.

The pandas development team. (2026). *pandas documentation*. https://pandas.pydata.org/docs/

Triola, M. F. (2018). *Estadística* (12.ª ed.). Pearson Educación.

Waskom, M. L. (2021). seaborn: Statistical data visualization. *Journal of Open Source Software*, 6(60), 3021. https://doi.org/10.21105/joss.03021

Wilke, C. O. (2019). *Fundamentals of data visualization: A primer on making informative and compelling figures*. O'Reilly Media.
