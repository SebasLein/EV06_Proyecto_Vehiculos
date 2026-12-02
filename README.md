# Mantenimiento Predictivo y Consumo Energético en Flotas de Vehículos Eléctricos Urbanos

**Autor:** Sebastian Lein Castro Grajales — Tecnología en Análisis y Desarrollo de Software (ADSO), Ficha 3223873 (SENA CTMA)  
**Instructor:** Carlos Navia  
**Versión final:** `v1.0.0` (Integración EV05, EV06, EV07 y EV09)

## Descripción y Pregunta Analítica

Proyecto individual de ciencia de datos que recorre el ciclo completo de analítica —desde el diagnóstico de calidad y la preparación reproducible en Pandas hasta el análisis descriptivo, visual y la elaboración de un informe analítico con apoyo documentado de inteligencia artificial— aplicado a la gestión de baterías de litio y estaciones de carga eléctrica en ciudades de Colombia.

> **Pregunta analítica:** ¿Cuáles son las variables operativas y ambientales que con mayor probabilidad predicen la degradación acelerada de la batería y el incremento anómalo del consumo energético en vehículos eléctricos de uso urbano?

## Resumen de Resultados Clave

* **Salud de la flota ($n = 1{,}000$ baterías):** El estado de salud (SOH) promedio es **85,19 %** (mediana **85,64 %**, $DE = 8{,}73\%$). El **51,4 %** (514) se clasifica como *Saludable*, el **31,4 %** (314) en *Alerta* y el **17,2 %** (172) en estado *Crítico* ($< 75\%$). Además, el **24,7 %** (247) presenta alerta térmica ($> 40\ ^\circ\text{C}$).
* **Relación con variables operativas:** Las correlaciones lineales de `ciclos_carga` ($r = 0{,}044$), `temp_max_celda_C` ($r = -0{,}024$) y `c_rate` ($r = 0{,}015$) frente al SOH son cercanas a cero, lo que confirma la independencia estadística de las variables en este dataset simulado y sustenta la necesidad de integrar telemetría real antes de entrenar modelos predictivos.
* **Consumo energético urbano ($n = 500$ reportes, ene 2026 – may 2027):** El consumo promedio mensual es de **2.649,76 kWh** ($DE = 1.295{,}46\ \text{kWh}$). **Barranquilla** lidera el consumo promedio (**2.879,22 kWh/mes**) y **E-Mobility** encabeza los operadores (**2.782,47 kWh/mes**), con picos mensuales superiores a **3.100 kWh** en enero de 2026 y abril de 2027.

### Visualizaciones Destacadas

![Relación entre Ciclos de Carga y Estado de Salud](reports/figures/cycles_vs_soh_scatter.png)

![Consumo Energético Promedio Mensual por Municipio](reports/figures/kwh_by_municipality_bar.png)

## Documentación Principal y Bitácora de IA

* **Informe analítico completo (Markdown):** [`reports/analytical_report.md`](reports/analytical_report.md)
* **Informe analítico completo (PDF, APA 7.ª):** [`reports/analytical_report.pdf`](reports/analytical_report.pdf)
* **Bitácora de prompts y reflexión sobre uso de IA:** [`prompts.md`](prompts.md)
* **Notebook de análisis y visualizaciones:** [`notebooks/analytical_report.ipynb`](notebooks/analytical_report.ipynb)

## Estructura del Repositorio

```text
EV06_Proyecto_Vehiculos/
├── README.md
├── prompts.md                           # Bitácora de prompts (11 apartados + reflexión, EV09)
├── .gitignore
├── requirements.txt
├── generador_datos.py
├── data/
│   ├── raw/                             # Datasets originales sin modificar
│   │   ├── ev_battery_kaggle.csv
│   │   └── estaciones_carga_colombia.csv
│   └── processed/                       # Datasets limpios y estructurados (EV07)
│       ├── ev_battery_processed.csv
│       ├── estaciones_carga_processed.csv
│       └── resumen_kpis_flota.csv
├── notebooks/
│   ├── diagnostico_calidad.ipynb        # Diagnóstico de calidad (EV05/EV06)
│   ├── data_preparation.ipynb           # Limpieza y estructuración con Pandas (EV07)
│   └── analytical_report.ipynb          # Análisis univariado, bivariado y figuras (EV09)
└── reports/
    ├── informe_diagnostico.md           # Informe de calidad previo
    ├── analytical_report.md             # Informe analítico final (EV09)
    ├── analytical_report.pdf            # Informe analítico en PDF (APA 7.ª, EV09)
    └── figures/                         # 6 visualizaciones exportadas (5 tipos distintos)
        ├── soh_distribution.png
        ├── battery_health_status.png
        ├── cycles_vs_soh_scatter.png
        ├── soh_by_crate_boxplot.png
        ├── kwh_by_municipality_bar.png
        └── kwh_monthly_trend_line.png
```

## Cómo Reproducir el Análisis

1. Clona el repositorio y ubica la terminal en la carpeta raíz:
   ```bash
   git clone https://github.com/SebasLein/EV06_Proyecto_Vehiculos.git
   cd EV06_Proyecto_Vehiculos
   ```
2. Crea y activa el entorno virtual:
   ```bash
   python -m venv .venv
   # En Windows (PowerShell):
   .venv\Scripts\Activate.ps1
   ```
3. Instala las dependencias exactas del proyecto:
   ```bash
   pip install -r requirements.txt
   ```
4. Inicia JupyterLab y ejecuta los cuadernos en orden (`Kernel -> Restart Kernel and Run All Cells`):
   ```bash
   jupyter lab
   ```
   * `notebooks/data_preparation.ipynb` (regenera `data/processed/`)
   * `notebooks/analytical_report.ipynb` (ejecuta análisis y exporta las 6 gráficas a `reports/figures/`)
