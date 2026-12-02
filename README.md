# RutaAustral SpA — "El problema no es la lluvia" (BI 2026)

Proyecto de **Evaluación Final Transversal (GAA1104 — Big Data e Inteligencia de Negocios, Duoc UC)** para la Gerencia de Operaciones de **Transportes RutaAustral SpA** (Regiones de Los Lagos y Los Ríos, Chile).

- **Presentación interactiva en vivo (Cloudflare Workers):** https://rutaaustral-bi-2026.wmms.workers.dev
- **Repositorio GitHub:** https://github.com/yisusxat/rutaaustral-bi-2026

## Contenido del repositorio

- `public/index.html` y `presentacion_rutaaustral.html` — Presentación ejecutiva interactiva en HTML5 (8 láminas cronometradas para 10 min, cronómetro en vivo, gráficos SVG interactivos, simulador de impacto 2027, modo oscuro/claro para proyector y guion oral).
- `EVT.ipynb` — Notebook de Python con carga multifuente (CSV, JSON, Excel), diagnóstico de calidad, limpieza, cruce `left join`, exportación del Modelo Estrella y visualizaciones estadísticas.
- `graficos/` — 6 visualizaciones originales generadas desde Python (`01` a `06`).
- `assets_presentacion/` — Imágenes editoriales diseñadas para la presentación.
- `salida_powerbi/Dim_*.csv` — Las 6 tablas de dimensión normalizadas (`Dim_Bodegas`, `Dim_Calendario`, `Dim_Clientes`, `Dim_Conductores`, `Dim_Rutas`, `Dim_Vehiculos`). *(Nota: `Fact_Envios.csv` y `Dataset_Maestro_RutaAustral.csv` superan el límite de 100 MB de GitHub y se regeneran ejecutando `EVT.ipynb`.)*

## Hallazgos principales (500.000 envíos 2026)

| Indicador | Resultado |
| :--- | :--- |
| Envíos únicos auditados | **500.000** (depurados de 600.000 brutos) |
| Facturación total fletes | **$10.074M CLP** ($2.142M expuestos a incidencias) |
| Cumplimiento a tiempo (OTD) | **73,77%** global · **59,80%** en Clientes Clave (SLA 24 h) |
| Causa raíz principal | **Congestión en bodega: 65,8% de todos los retrasos** (73.077 envíos; espera media 27,3 h vs. 2,5 h en tránsito) |
| Clima y barcazas | **9,5%** clima (estacional jun–ago) y **0,26%** barcaza; diciembre colapsa igual (**30,0%**) con solo **0,4%** de clima |
| Flota y conductores | 100% de fallas mecánicas en 13 vehículos ≤2016 (**0,95%** de retrasos); 3 conductores (`COND038`, `COND023`, `COND034`) duplican fallidos y extravíos |

## Deploy en Cloudflare Workers

```bash
cf deploy ./public
```
