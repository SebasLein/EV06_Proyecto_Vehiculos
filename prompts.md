# Bitácora de prompts – Proyecto final de ciencia de datos

**Evidencia:** GA1-220501094-01-AA1-EV09 – Proyecto final: informe analítico de la idea de proyecto de ciencia de datos

> **Instrucciones para el aprendiz**
>
> En este proyecto final debes usar asistentes de inteligencia artificial (ChatGPT, Claude, Gemini, Copilot u otros) para apoyar **cada apartado** del desarrollo. Esta bitácora es la evidencia de ese uso. Guárdala como `prompts.md` en la raíz de tu repositorio y actualízala mientras avanzas, no al final.

---

## Ficha del proyecto

| Campo | Registro |
|---|---|
| Aprendiz | Sebastian Lein Castro Grajales |
| Ficha | 3223873 |
| Nombre del proyecto | Mantenimiento Predictivo y Consumo Energético en Flotas de Vehículos Eléctricos Urbanos |
| Pregunta analítica | ¿Cuáles son las variables operativas y ambientales que con mayor probabilidad predicen la degradación acelerada de la batería y el incremento anómalo del consumo energético en vehículos eléctricos de uso urbano? |
| URL del repositorio | https://github.com/SebasLein/EV06_Proyecto_Vehiculos |
| Asistentes de IA usados (nombre y versión o modelo) | Google Gemini (Gemini Web, diciembre de 2026) |

---

## Índice

0. [Catálogo de técnicas de prompting](#0-catálogo-de-técnicas-de-prompting)
1. [Planteamiento: pregunta analítica y subpreguntas](#1-planteamiento-pregunta-analítica-y-subpreguntas)
2. [Diccionario de datos y verificación del dataset](#2-diccionario-de-datos-y-verificación-del-dataset)
3. [Carga y validación de los datos](#3-carga-y-validación-de-los-datos)
4. [Análisis univariado](#4-análisis-univariado)
5. [Análisis bivariado y por segmentos](#5-análisis-bivariado-y-por-segmentos)
6. [Visualización de datos](#6-visualización-de-datos)
7. [Hallazgos, respuesta a la pregunta y recomendaciones](#7-hallazgos-respuesta-a-la-pregunta-y-recomendaciones)
8. [Informe analítico](#8-informe-analítico)
9. [Versionamiento y documentación del repositorio](#9-versionamiento-y-documentación-del-repositorio)
10. [Sustentación](#10-sustentación)
11. [Depuración y corrección de errores](#11-depuración-y-corrección-de-errores)
12. [Resumen y reflexión sobre el uso de la IA](#12-resumen-y-reflexión-sobre-el-uso-de-la-ia)

---

## 0. Catálogo de técnicas de prompting

| Técnica | En qué consiste | Ejemplo breve |
|---|---|---|
| **Zero-shot** | Pedir la tarea directamente, sin ejemplos. | «Explica qué mide la desviación estándar.» |
| **Few-shot** | Dar uno o varios ejemplos del resultado esperado para que la IA siga el patrón. | «Así redacté un hallazgo: […]. Redacta los demás con el mismo formato.» |
| **Rol o persona** | Asignar a la IA un rol experto. | «Actúa como analista de datos senior…» |
| **Contexto estructurado** | Dar la información necesaria: proyecto, pregunta, columnas, tipos de datos, objetivo. | «Mi dataset tiene estas columnas y tipos: […].» |
| **Formato de salida** | Indicar cómo debe ser la respuesta: tabla, lista, código comentado, Markdown, extensión. | «Responde con una tabla de 4 columnas.» |
| **Delimitadores** | Separar con marcas claras las instrucciones de los datos o el código. | «Revisa el código entre ```: […]» |
| **Restricciones** | Poner límites explícitos: librerías permitidas, longitud, lo que no debe hacer. | «Usa solo Pandas y Matplotlib; no uses bucles for.» |
| **Cadena de pensamiento (paso a paso)** | Pedir que razone o explique por etapas antes de concluir. | «Explica paso a paso por qué elegirías ese gráfico.» |
| **Descomposición o encadenamiento de prompts** | Dividir una tarea grande en varios prompts sucesivos, cada uno sobre la salida del anterior. | Prompt 1: subpreguntas → Prompt 2: análisis de cada una. |
| **Refinamiento iterativo** | Corregir o mejorar la respuesta anterior con instrucciones nuevas. | «Bien, pero agrega etiquetas a los ejes y la unidad.» |
| **Autoverificación o crítica** | Pedir que la IA revise su propia respuesta o la tuya y señale errores. | «Revisa si esta interpretación se sostiene con estos resultados.» |
| **Generación de alternativas** | Pedir varias opciones para comparar y elegir. | «Propón 3 formas de visualizar esta relación y sus ventajas.» |

---

## 1. Planteamiento: pregunta analítica y subpreguntas

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Google Gemini (Gemini Web, diciembre de 2026) |
| Técnica(s) de prompting | Rol o persona, Contexto estructurado, Delimitadores, Restricciones, Formato de salida |
| Objetivo del prompt | Descomponer la pregunta analítica de la EV02 en 4 subpreguntas medibles estrictamente con las columnas reales de mis dos datasets procesados |
| Evidencia del resultado | Celda 1 de `notebooks/analytical_report.ipynb` y Sección 3 de `reports/analytical_report.md`, commit `29f0d80` |

```text
<rol>
Actúa como un analista de datos senior especializado en movilidad eléctrica y mantenimiento predictivo.
</rol>
<contexto>
Pregunta analítica (EV02): ¿Cuáles son las variables operativas y ambientales que con mayor probabilidad predicen la degradación acelerada de la batería y el incremento anómalo del consumo energético en vehículos eléctricos de uso urbano?
Dataset 1 (ev_battery_processed.csv): bateria_id, ciclos_carga, temp_max_celda_C, c_rate, soh_porcentaje, degradacion_total_pct, degradacion_por_100_ciclos, estado_salud, alerta_termica.
Dataset 2 (estaciones_carga_processed.csv): estacion_id, municipio, operador, kwh_entregados_mes, fecha_reporte, anio, mes, nivel_demanda.
</contexto>
<restricciones>
Propón exactamente 4 subpreguntas que puedan responderse ÚNICAMENTE con estas columnas. No propongas cruces artificiales entre ambos datasets ni incluyas variables externas como clima o kilometraje.
</restricciones>
<formato>
Lista numerada (SP1 a SP4) indicando para cada subpregunta las columnas a usar y la técnica de análisis.
</formato>
```

**Verificación y ajustes:** Revisé que las cuatro subpreguntas cubrieran tanto el dominio de baterías (SP1 y SP2) como el de estaciones de carga y su serie temporal (SP3 y SP4), sin inventar columnas inexistentes ni exigir un `merge()` entre tablas sin llave común.

---

## 2. Diccionario de datos y verificación del dataset

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Google Gemini (Gemini Web, diciembre de 2026) |
| Técnica(s) de prompting | Contexto estructurado, Delimitadores, Formato de salida, Restricciones |
| Objetivo del prompt | Construir el diccionario de datos en Markdown con los tipos reales en Pandas, clasificación estadística (EV08) y unidades para ambos archivos procesados |
| Evidencia del resultado | Celda 1 de `notebooks/analytical_report.ipynb` y Tablas 1–2 de `reports/analytical_report.md`, commit `29f0d80` |

```text
Con base en la salida real de dtypes de mis dos datasets procesados delimitada entre ###, elabora dos tablas de diccionario de datos en Markdown con las columnas: Variable | Descripción | Tipo en Pandas | Tipo de variable estadística | Unidad.
###
ev_battery_processed.csv (1000, 9): bateria_id (str), ciclos_carga (int64), temp_max_celda_C (float64), c_rate (float64), soh_porcentaje (float64), degradacion_total_pct (float64), degradacion_por_100_ciclos (float64), estado_salud (str -> category ordinal), alerta_termica (int64 binaria 0/1).
estaciones_carga_processed.csv (500, 8): estacion_id (str), municipio (str), operador (str), kwh_entregados_mes (float64), fecha_reporte (str -> datetime), anio (int64), mes (int64), nivel_demanda (str -> category ordinal).
###
Restricción: clasifica las variables siguiendo exactamente la taxonomía de la EV08 (cualitativa nominal/ordinal, cuantitativa discreta/continua).
```

**Verificación y ajustes:** Contrasté cada columna contra la salida de `df.dtypes` en PowerShell. Confirmé que `alerta_termica`, aunque se almacena como `int64`, corresponde estadísticamente a una variable cualitativa nominal dicotómica, y que `estado_salud` y `nivel_demanda` son cualitativas ordinales.

---

## 3. Carga y validación de los datos

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Google Gemini (Gemini Web, diciembre de 2026) |
| Técnica(s) de prompting | Contexto estructurado, Restricciones, Formato de salida |
| Objetivo del prompt | Generar el bloque de código Python para cargar ambos CSV procesados con rutas relativas, ajustar tipos categóricos/fecha y validar integridad con `shape`, `dtypes`, `info()` y `assert` |
| Evidencia del resultado | Celda 2 de `notebooks/analytical_report.ipynb`, commit `29f0d80` |

```text
Escribe una celda de código en Python para Jupyter Notebook que cargue data/processed/ev_battery_processed.csv y data/processed/estaciones_carga_processed.csv (separador ';') usando pathlib con rutas relativas compatibles si se ejecuta desde la raíz o desde notebooks/.
Restricciones:
- Importa pandas, numpy, matplotlib.pyplot y seaborn.
- Convierte estado_salud y nivel_demanda a pd.Categorical ordenado y fecha_reporte a datetime.
- Valida la carga mostrando shape, dtypes, info() y verifica con assert que no existan valores nulos.
Entrega solo código limpio y comentado.
```

**Verificación y ajustes:** Ejecuté la celda en JupyterLab y comprobé que se cargaron exactamente `(1000, 9)` filas/columnas en `bat` y `(500, 8)` en `est`, con 0 nulos y los tipos esperados.

---

## 4. Análisis univariado

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Google Gemini (Gemini Web, diciembre de 2026) |
| Técnica(s) de prompting | Descomposición o encadenamiento de prompts, Contexto estructurado, Restricciones |
| Objetivo del prompt | Calcular medidas de tendencia central, dispersión (DE, rango, cuartiles, IQR) y tablas de frecuencias absolutas y relativas para responder SP1 |
| Evidencia del resultado | Celdas 3–5 de `notebooks/analytical_report.ipynb`, commit `422d827` |

```text
Continuando con los DataFrames `bat` y `est` cargados en la celda anterior, genera el código para el análisis univariado (SP1):
1. Para las variables cuantitativas (ciclos_carga, temp_max_celda_C, c_rate, soh_porcentaje, degradacion_total_pct y kwh_entregados_mes), construye una tabla resumen con count, mean, mediana, std, min, 25%, 75%, max, rango e IQR redondeado a 2 decimales.
2. Para las variables cualitativas (estado_salud, alerta_termica, municipio, operador y nivel_demanda), calcula frecuencias absolutas y relativas en porcentaje usando value_counts() y value_counts(normalize=True).
Usa solo Pandas y muestra los resultados con display().
```

**Verificación y ajustes:** Ejecuté el código y verifiqué cada estadístico en pantalla (`soh_porcentaje` media 85,19 %, mediana 85,64 %; `estado_salud`: 514 Saludable, 314 Alerta, 172 Crítico; `kwh_entregados_mes` media 2.649,76 kWh). Al revisar la tabla de frecuencias de `municipio`, descubrí manualmente un registro con error tipográfico (`Medelín`, 1 registro).

---

## 5. Análisis bivariado y por segmentos

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Google Gemini (Gemini Web, diciembre de 2026) |
| Técnica(s) de prompting | Descomposición o encadenamiento de prompts, Contexto estructurado, Cadena de pensamiento (paso a paso) |
| Objetivo del prompt | Generar el análisis de correlaciones, agrupaciones (`groupby`/`agg`), tabla dinámica (`pivot_table`), serie mensual y detección de atípicos con regla 1.5*IQR para SP2, SP3 y SP4 |
| Evidencia del resultado | Celdas 6–8 de `notebooks/analytical_report.ipynb`, commit `6d9f031` |

```text
Explica brevemente paso a paso qué agrupaciones responden a SP2, SP3 y SP4, y luego entrega el código en Pandas sobre `bat` y `est` para:
- Matriz de correlación de Pearson entre ciclos_carga, temp_max_celda_C, c_rate, soh_porcentaje y degradacion_total_pct.
- Agrupaciones con groupby().agg() por c_rate y por alerta_termica sobre `bat`.
- Agrupación por municipio y tabla dinámica (pivot_table) de municipio vs. operador sobre `kwh_entregados_mes`.
- Serie mensual agregada por anio_mes.
- Detección de valores atípicos mediante el criterio 1.5 * IQR para las 4 variables continuas principales.
```

**Verificación y ajustes:** Al ejecutar las salidas reales verifiqué que las correlaciones en `bat` eran cercanas a cero ($r = 0{,}044$ entre ciclos y SOH; $r = -0{,}024$ entre temperatura y SOH) y que no existían atípicos por $1{,}5 \times \text{IQR}$. Descarté asumir una correlación negativa fuerte en el texto interpretativo para mantener rigor con los datos observados.

---

## 6. Visualización de datos

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Google Gemini (Gemini Web, diciembre de 2026) |
| Técnica(s) de prompting | Generación de alternativas, Contexto estructurado, Restricciones |
| Objetivo del prompt | Seleccionar y generar mínimo 5 visualizaciones de al menos 3 tipos distintos acordes con la EV08 y exportarlas en PNG a `reports/figures/` |
| Evidencia del resultado | Celda 10 de `notebooks/analytical_report.ipynb` y 6 figuras en `reports/figures/`, commit `9c66dec` |

```text
Propón un conjunto de 6 visualizaciones usando al menos 4 tipos de gráfico distintos (histograma, barras, dispersión, boxplot y líneas) coherentes con el tipo de variable de `bat` y `est`.
Genera el código en Matplotlib y Seaborn cumpliendo estas restricciones:
- Cada figura debe incluir título claro, etiquetas de ejes con unidad de medida y leyenda cuando aplique.
- Exporta cada figura con plt.savefig() en reports/figures/ con nombres descriptivos en inglés (soh_distribution.png, battery_health_status.png, cycles_vs_soh_scatter.png, soh_by_crate_boxplot.png, kwh_by_municipality_bar.png y kwh_monthly_trend_line.png) a 150 dpi.
```

**Verificación y ajustes:** Ejecuté la celda, inspeccioné visualmente las 6 gráficas y verifiqué en el explorador de archivos que los 6 archivos `.png` se guardaran en `reports/figures/` sin etiquetas cortadas (`bbox_inches="tight"`) ni advertencias de deprecación de Seaborn (usando `hue` explícito con `legend=False`).

---

## 7. Hallazgos, respuesta a la pregunta y recomendaciones

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Google Gemini (Gemini Web, diciembre de 2026) |
| Técnica(s) de prompting | Few-shot, Contexto estructurado, Delimitadores, Restricciones, Autoverificación o crítica |
| Objetivo del prompt | Redactar la respuesta a la pregunta analítica, 5 hallazgos basados estrictamente en las salidas reales del notebook, recomendaciones accionables y limitaciones |
| Evidencia del resultado | Secciones 7, 8 y 9 de `reports/analytical_report.md` |

```text
<rol>
Actúa como analista de datos y revisor técnico estricto.
</rol>
<datos_reales>
BAT (n=1000): SOH media 85.19%, mediana 85.64%, std 8.73%; estado_salud: Saludable 514, Alerta 314, Critico 172; alerta_termica (>40C): 247 (24.7%). Correlaciones con SOH: ciclos r=0.044, temp r=-0.024, c_rate r=0.015. Por c_rate: 0.5C SOH 84.90% (alerta 22%), 1.0C 85.26% (26%), 2.0C 85.33% (26%).
EST (n=500, 2026-01-01 a 2027-05-15): kWh media 2649.76, mediana 2576.89, std 1295.46, max 4989.30. Municipios: Barranquilla 2879.22 (n=85), Envigado 2647.43 (n=103), Bogotá 2638.08 (n=101), Medellín 2622.53 (n=104), Cali 2517.08 (n=106), Medelín 1461.64 (n=1). Operadores: E-Mobility 2782.47, Celsia 2648.32, Desconocido 2643.16 (n=51), Enel 2591.09, Epm 2567.09. Mes pico: 2027-04 (3117.07 kWh) y 2026-01 (3103.68 kWh); mes valle: 2026-11 (2123.36 kWh).
</datos_reales>
<ejemplo_hallazgo>
Hallazgo ejemplo: El 48,6 % de las baterías (486 de 1.000) está fuera del estado Saludable, con 172 unidades en nivel Crítico (<75 %), lo que exige priorizar inspecciones de reemplazo.
</ejemplo_hallazgo>
<instruccion>
Siguiendo el formato del ejemplo, redacta: (1) respuesta directa a la pregunta analítica en un párrafo, (2) 5 hallazgos clave, (3) 4 recomendaciones accionables y (4) limitaciones honestas.
Restricción crítica: NO inventes correlaciones fuertes ni cifras fuera de <datos_reales>; critica y explica por qué las correlaciones son cercanas a cero y menciona el error tipográfico 'Medelín'.
</instruccion>
```

**Verificación y ajustes:** Contrasté cada número, porcentaje y correlación contra la salida exacta de consola del notebook (`ev_battery_processed.csv` y `estaciones_carga_processed.csv`), verificando que las diferencias porcentuales (como +14,4 % entre Barranquilla y Cali, y +46,8 % entre abril de 2027 y noviembre de 2026) fueran aritméticamente exactas.

---

## 8. Informe analítico

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Google Gemini (Gemini Web, diciembre de 2026) |
| Técnica(s) de prompting | Rol o persona, Contexto estructurado, Formato de salida, Restricciones |
| Objetivo del prompt | Estructurar `reports/analytical_report.md` con los 10 apartados obligatorios en APA 7.ª edición y preparar la exportación a `reports/analytical_report.pdf` con las 6 figuras integradas |
| Evidencia del resultado | `reports/analytical_report.md` y `reports/analytical_report.pdf` |

```text
Actúa como redactor técnico académico en ciencia de datos. Redacta el informe completo en Markdown para reports/analytical_report.md siguiendo exactamente los 10 apartados exigidos en la guía EV09 (Portada, Resumen ejecutivo de máximo media página, Contexto y pregunta analítica, Datos, Metodología, Resultados con las 6 figuras enlazadas de reports/figures/, Respuesta y hallazgos, Recomendaciones, Limitaciones y próximos pasos, y Referencias en APA 7.ª edición).
Restricciones:
- Usa únicamente las cifras verificadas de mi notebook.
- Incluye referencias reales (APA 7.ª, Few, Wilke, Knaflic, Triola, McKinney, documentación de Pandas/Matplotlib/Seaborn y la cita formal de Google Gemini en APA 7.ª).
```

**Verificación y ajustes:** Revisé que los enlaces relativos a las imágenes (`figures/*.png`) funcionaran correctamente desde la carpeta `reports/`, verifiqué cada referencia bibliográfica contra publicaciones reales y generé `reports/analytical_report.pdf` comprobando visualmente que todas las tablas y las 6 gráficas se renderizaran limpias.

---

## 9. Versionamiento y documentación del repositorio

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Google Gemini (Gemini Web, diciembre de 2026) |
| Técnica(s) de prompting | Contexto estructurado, Formato de salida, Restricciones |
| Objetivo del prompt | Actualizar `README.md` con resultados clave, 2 figuras embebidas, estructura final del repositorio, instrucciones de ejecución y enlace a `prompts.md`, además de la secuencia de merge y etiqueta `v1.0.0` |
| Evidencia del resultado | `README.md` e historial de commits en `develop`, `main` y tag `v1.0.0` |

```text
Actualiza mi archivo README.md del repositorio EV06_Proyecto_Vehiculos para reflejar el cierre del proyecto final (EV09).
Debe incluir: descripción y pregunta analítica, resumen de resultados reales con 2 figuras enlazadas desde reports/figures/, estructura actualizada del repositorio (incluyendo prompts.md, analytical_report.ipynb, analytical_report.md y .pdf), instrucciones paso a paso para reproducir en entorno virtual y un enlace directo a prompts.md.
Además, indícame los comandos exactos de Git para fusionar feature/analytical-report en develop, luego develop en main y crear y publicar la etiqueta anotada v1.0.0.
```

**Verificación y ajustes:** Comprobé las rutas de las imágenes embebidas en `README.md`, verifiqué que `requirements.txt` incluyera `matplotlib` y `seaborn`, y validé en GitHub que `main`, `develop` y la etiqueta `v1.0.0` quedaran publicadas.

---

## 10. Sustentación

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Google Gemini (Gemini Web, diciembre de 2026) |
| Técnica(s) de prompting | Rol o persona, Contexto estructurado, Formato de salida, Restricciones |
| Objetivo del prompt | Preparar el guion estructurado de 8 a 10 minutos para la sustentación del 4 de diciembre y anticipar preguntas técnicas del instructor sobre código, cifras y uso de IA |
| Evidencia del resultado | Guion de sustentación y banco de preguntas técnicas de repaso preparados para el 4 de diciembre de 2026 |

```text
<rol>
Actúa como instructor evaluador de Ciencia de Datos en el SENA.
</rol>
<contexto>
Debo sustentar en 8 a 10 minutos mi proyecto final de flotas de vehículos eléctricos (EV09) el 4 de diciembre. Mis hallazgos clave son: 48,6 % de baterías en alerta o estado crítico, correlaciones cercanas a cero (r=0.044) por origen sintético de los datos, Barranquilla liderando consumo con 2.879,22 kWh/mes, y detección del error tipográfico 'Medelín'.
</contexto>
<instruccion>
Diseña una estructura de sustentación de 6 bloques cronometrados (total 9 minutos) indicando qué 3 gráficas mostrar, qué ejemplo de refinamiento de prompt presentar de prompts.md, y formula 5 preguntas técnicas exigentes que me podría hacer el instructor sobre mi código y decisiones, con su respuesta breve fundamentada.
</instruccion>
```

**Verificación y ajustes:** Revisé que las cifras del guion coincidieran exactamente con el notebook y practiqué la explicación de cómo se calculó el criterio $1{,}5 \times \text{IQR}$, la correlación de Pearson y la razón por la cual no se ejecutó un `merge()` entre baterías y estaciones.

---

## 11. Depuración y corrección de errores

**Prompt 1:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Google Gemini (Gemini Web, diciembre de 2026) |
| Técnica(s) de prompting | Contexto estructurado, Delimitadores, Refinamiento iterativo |
| Objetivo del prompt | Diagnosticar el mensaje de caché de fuentes de Matplotlib en JupyterLab que parecía congelar la ejecución de la Celda 2 |
| Evidencia del resultado | Celda 2 de `notebooks/analytical_report.ipynb` ejecutada limpia sin advertencia rosada, commit `29f0d80` |

```text
Al ejecutar la Celda 2 de carga en JupyterLab aparece una franja rosada con el mensaje:
Matplotlib is building the font cache; this may take a moment.
Lleva 5 minutos visible aunque debajo ya imprimió Shape: (1000, 9) y los dtypes. ¿Se quedó bloqueado el kernel o ya terminó? ¿Cómo lo dejo limpio antes de hacer el commit?
```

**Verificación y ajustes:** Verifiqué el indicador `Idle` en la barra inferior de JupyterLab, volví a ejecutar la Celda 2 para confirmar que la caché de fuentes ya estaba construida y que la franja rosada desaparecía completamente antes de guardar y hacer el commit `29f0d80`.

**Prompt 2:**

| Campo | Registro |
|---|---|
| Herramienta y versión | Google Gemini (Gemini Web, diciembre de 2026) |
| Técnica(s) de prompting | Contexto estructurado, Delimitadores, Autoverificación o crítica |
| Objetivo del prompt | Resolver el bloqueo de cambio de rama en Git y la subida de archivos procesados ignorados en `.gitignore` ocurridos en la preparación previa |
| Evidencia del resultado | Historial Git limpio (`7197bed` en `develop` y `52b05c0` en `feature/analytical-report`) |

```text
Al intentar cambiar a la rama develop en PowerShell me salió este error:
error: Your local changes to the following files would be overwritten by checkout:
        notebooks/data_preparation.ipynb
Y además data/processed/ no se incluyó en el commit anterior. ¿Qué comandos exactos debo ejecutar para commitear primero los archivos faltantes sin perder cambios y completar el merge a develop?
```

**Verificación y ajustes:** Ejecuté `git add notebooks/data_preparation.ipynb`, `git add -f data/processed/` y `git commit`, validando luego con `git log --oneline -n 5` que la rama `develop` quedara sincronizada con el remoto antes de abrir `feature/analytical-report`.

---

## 12. Resumen y reflexión sobre el uso de la IA

### 12.1 Técnicas usadas por apartado

| Apartado | Zero-shot | Few-shot | Rol | Contexto | Formato | Delimitadores | Restricciones | Paso a paso | Encadenamiento | Iterativo | Autoverificación | Alternativas |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 1. Planteamiento | | | X | X | X | X | X | | | | | |
| 2. Diccionario de datos | | | | X | X | X | X | | | | | |
| 3. Carga y validación | | | | X | X | | X | | | | | |
| 4. Análisis univariado | | | | X | | | X | | X | | | |
| 5. Análisis bivariado | | | | X | | | | X | X | | | |
| 6. Visualización | | | | X | | | X | | | | | X |
| 7. Hallazgos | | X | X | X | | X | X | | | | X | |
| 8. Informe | | | X | X | X | | X | | | | | |
| 9. Repositorio | | | | X | X | | X | | | | | |
| 10. Sustentación | | | X | X | X | X | | | | | | |
| 11. Depuración | | | | X | | X | | | | X | X | |

*(Total de técnicas distintas aplicadas: **11 técnicas** del catálogo — supera el mínimo de 6).*

### 12.2 Errores de la IA que detectaste

| Apartado | Qué respondió mal la IA | Cómo lo detectaste | Cómo lo corregiste |
|---|---|---|---|
| 4 y 5 (Univariado y Bivariado) | En una redacción exploratoria preliminar se asumió que mayores `c_rate` y temperaturas altas mostrarían una correlación negativa marcada con `soh_porcentaje`. | Al ejecutar `corr()` y `groupby()` en el notebook obtuve correlaciones reales cercanas a cero ($r = 0{,}044$ para ciclos y $r = -0{,}024$ para temperatura). | Suministré las salidas numéricas exactas en el Prompt del apartado 7 con la restricción de no inventar asociaciones, reformulando los hallazgos y las limitaciones con rigor estadístico. |
| 2 y 4 (Calidad de datos) | El pipeline de estandarización de texto sugerido en la etapa anterior (`.str.title()` y `.str.strip()`) asumió que los nombres de municipios quedaban totalmente unificados. | Al revisar la tabla de frecuencias de `municipio` y la Figura 5 observé una categoría separada llamada `'Medelín'` (1 registro, 1.461,64 kWh) aparte de `'Medellín'`. | Documenté el hallazgo explícitamente en el informe (secciones 4, 6.3, 7 y 9) y lo incluí como recomendación de catálogo cerrado y próximo paso de corrección. |
| 3 (Carga y entorno) | Al trabajar en Windows con PowerShell y `.gitignore`, un bloque encadenado sin `-f` omitió inicialmente los CSV de `data/processed/` en un commit previo. | Al leer la salida de consola de Git noté que el commit no registró los archivos procesados antes de cambiar de rama. | Apliqué `git add -f data/processed/` y validé el historial con `git log --oneline` antes de fusionar en `develop`. |

### 12.3 Reflexión final

1. **¿En qué apartados te ayudó más la IA y por qué?**
   La inteligencia artificial aportó mayor valor en la generación estructurada del código de visualización con Matplotlib/Seaborn (apartado 6), la organización del diccionario de datos y las tablas comparativas (apartados 2 y 8) y la depuración rápida de avisos del entorno como la caché de fuentes de Matplotlib y los conflictos de ramas en Git (apartado 11). Esto permitió acelerar tareas repetitivas de sintaxis y dedicar más tiempo a validar resultados e interpretar los indicadores.

2. **¿Qué técnica de prompting te dio mejores resultados? Da un ejemplo de cómo cambió la respuesta al aplicarla.**
   La combinación de **contexto estructurado con delimitadores XML y restricciones explícitas** produjo el mayor salto de calidad. Mientras una petición genérica generaba interpretaciones teóricas sobre baterías de litio que no coincidían con mis archivos, al delimitar `<datos_reales>` con las salidas exactas de Pandas e imponer la restricción de no extrapolar correlaciones inexistentes, la IA redactó hallazgos 100 % verificables y coherentes con las correlaciones reales ($|r| < 0{,}05$) y el error tipográfico `'Medelín'`.

3. **¿Qué decisiones del proyecto tomaste tú y no la IA?**
   Yo definí la pregunta analítica del proyecto de flotas eléctricas, ejecuté y audité localmente todo el código en JupyterLab, decidí no realizar un `merge()` artificial entre baterías y estaciones al comprobar que pertenecen a dominios distintos sin llave foránea común, identifiqué que las correlaciones eran estadísticamente nulas y que existía el registro `'Medelín'`, y asumí el control del versionamiento en Git (`develop`, `feature/analytical-report`, `main` y etiqueta `v1.0.0`).

4. **¿Qué aprendiste sobre la forma de pedirle cosas a un asistente de IA?**
   Aprendí que un asistente de IA solo es tan confiable como el contexto y la verificación que le provee el analista. Dar instrucciones atómicas con rol, columnas exactas, formato de salida y restricciones evita código roto y respuestas genéricas, pero el paso más crítico siempre ocurre después de la respuesta: ejecutar el código, comprobar cada número contra el notebook y cuestionar cualquier afirmación que no esté respaldada por la evidencia real.

### 12.4 Conversaciones completas (opcional)

| Apartado | Enlace o archivo |
|---|---|
| Apartados 1 a 11 | Prompts literales y verificaciones registrados directamente en este documento (`prompts.md`) |

### 12.5 Declaración de uso responsable

Declaro que los prompts registrados en esta bitácora son los que usé realmente. Verifiqué el código, las cifras y las referencias generadas con IA, y puedo explicar cada parte del proyecto durante la sustentación.

**Nombre del aprendiz:** Sebastian Lein Castro Grajales **Fecha:** 2 de diciembre de 2026
