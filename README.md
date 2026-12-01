# Proyecto: Analítica para Vehículos Eléctricos (EV06 y EV07)

**Autor:** Sebastian Lein Castro Grajales - Análisis y Desarrollo de Software (SENA)

## Descripción

Proyecto de ciencia de datos orientado a predecir la degradación de baterías de litio y evaluar el consumo energético en estaciones de carga eléctrica urbanas.

- **EV06 — Diagnóstico de calidad de datos:** Exploración inicial, auditoría de nulos, duplicados, tipos de datos e informe técnico de hallazgos.
- **EV07 — Preparación, limpieza y estructuración con Pandas:** Pipeline de limpieza reproducible, filtrado, agrupación con indicadores analíticos y estructuración de datasets listos para modelado.

**Pregunta analítica:** ¿Cuáles son las variables operativas y ambientales que con mayor probabilidad predicen la degradación acelerada de la batería y el incremento anómalo del consumo energético en vehículos eléctricos de uso urbano?

## Fuentes de Datos (`data/raw/`)

- `ev_battery_kaggle.csv`: Registros de telemetría de baterías (`bateria_id`, `ciclos_carga`, `temp_max_celda_C`, `c_rate`, `soh_porcentaje`).
- `estaciones_carga_colombia.csv`: Consumo mensual en estaciones de carga urbanas (`estacion_id`, `municipio`, `operador`, `kwh_entregados_mes`, `fecha_reporte`).

## Estructura del Repositorio

- `data/raw/`: Datasets originales (.csv) sin modificaciones.
- `data/processed/`: Datasets limpios, estructurados y tabla resumen de KPIs (`ev_battery_processed.csv`, `estaciones_carga_processed.csv`, `resumen_kpis_flota.csv`).
- `notebooks/`:
  - `diagnostico_calidad.ipynb`: Cuaderno de Jupyter con el diagnóstico inicial de calidad (EV06).
  - `data_preparation.ipynb`: Cuaderno con limpieza, indicadores y estructuración en Pandas (EV07).
- `reports/`: Informe técnico de hallazgos (`informe_diagnostico.md`).
- `generador_datos.py`: Script auxiliar de generación/preparación de datos.
- `requirements.txt`: Dependencias del entorno virtual.

## Transformaciones Realizadas (EV07)

1. **Limpieza y estandarización (Lección 2):** Pipeline modular con `.pipe()`, eliminación de duplicados por identificador, conversión de formatos textuales (`c_rate` y `soh_porcentaje`) a numéricos, normalización de textos (`municipio`, `operador`), parseo de fechas, imputación justificada con medianas y validaciones con `assert`.
2. **Análisis e indicadores (Lección 3):** Filtros con `query()`, `between()` e `isin()`; cálculo de tres indicadores clave (impacto del `c_rate` en el SOH, matriz de riesgo térmico vs. estado de salud, y demanda energética por municipio y operador mediante `groupby()` y tabla dinámica).
3. **Estructuración y exportación (Lección 4):** Creación de variables derivadas (`degradacion_total_pct`, `degradacion_por_100_ciclos`, `alerta_termica`, `nivel_demanda`), justificación técnica para no realizar un `merge()` artificial entre tablas sin llave foránea común, consolidación de KPIs con `pd.concat()` y exportación validada a `data/processed/`.

## Cómo reproducir este proyecto

1. Clona el repositorio.
2. Crea un entorno virtual: `python -m venv .venv`
3. Activa el entorno e instala dependencias: `pip install -r requirements.txt`
4. Ejecuta JupyterLab: `jupyter lab`, abre la carpeta `notebooks/` y ejecuta `diagnostico_calidad.ipynb` (EV06) o `data_preparation.ipynb` (EV07).
