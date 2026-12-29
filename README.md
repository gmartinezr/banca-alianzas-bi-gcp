# Analítica de Alianzas y Marketplace Bancario (GCP • Python • SQL • Looker Studio • Power BI)

Proyecto end-to-end de analítica comercial diseñado para monitorear el desempeño de alianzas estratégicas (**Cencosud, Terpel, PriceSmart y Marketplace Davivienda**), combinando ingeniería de datos en **Python**, modelamiento en **Google BigQuery (SQL)** y visualización dual en **Looker Studio** (monitoreo en vivo) y **Power BI** (vista ejecutiva de rentabilidad).

## Arquitectura del Proyecto
`Python (Generación ETL - 20.000 transacciones)` → `GCP BigQuery (raw_transacciones → vw_alianzas_kpis)` → **`Looker Studio`** (Live Cloud Dashboard) + **`Power BI`** (Executive ROI View)

## Enlaces del Portafolio
* **Tablero en vivo (Looker Studio):** [Ver tablero aquí]((https://datastudio.google.com/reporting/1c7fbcd5-c87a-4517-ac14-60fe7a2a0db0))
* **Vista Ejecutiva (Power BI):** Ver captura `powerbi_dashboard.png` en este repositorio.

## Stack Tecnológico & Qué Incluye
* **Python (`pandas`, `numpy`):** Generación de dataset sintético realista de 20.000 transacciones (12 meses, COP, regiones de Colombia, tipos de tarjeta, descuentos y uso de app).
* **SQL en Google BigQuery:**
  * Creación de vista analítica `vw_alianzas_kpis` usando **CTEs** y **Window Functions** (`DENSE_RANK()` para ranking de categorías por aliado).
  * Consulta de crecimiento **MoM (Month-over-Month)** utilizando `LAG()`.
* **Looker Studio:** 2 páginas con filtros cruzados (`aliado`, `region`, `tipo_tarjeta`), 5 KPIs ejecutivos (`GMV Bruto`, `Transacciones`, `Ticket Promedio`, `% Descuento sobre GMV`, `% Uso App`) y tendencia mensual suavizada por aliado.
* **Power BI:** Medidas DAX y análisis de volumen bruto vs. costo de descuentos por aliado y categoría.
