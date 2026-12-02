# data/

Datasets pequeños de **respaldo** para trabajar sin conexión o cuando una API falle en clase.

Regla del curso: los notebooks descargan todo **por API** (reproducibilidad). Fuentes:

| Fuente | Qué usamos | Acceso |
|---|---|---|
| BCRPData (BCRP) | Tipo de cambio, IGBVL/S&P BVL, tasas, inflación | `utils/bcrp.py` |
| FRED (FED St. Louis) | Treasuries, fed funds, CPI | `utils/fred.py` |
| Yahoo Finance | Acciones, ETF, futuros (cobre HG=F) | `yfinance` |
| Biblioteca de Kenneth French | Factores Fama-French (3 y 5), *momentum*, mercados emergentes | `utils/french.py` |
| SBS / MEF | Curvas soberanas del Perú | descarga manual  CSV aquí |

Los CSV de respaldo se nombran `fuente_serie_frecuencia.csv` (p. ej. `bcrp_tc_mensual.csv`).

## Archivos

| Archivo | Contenido | Lo usa |
|---|---|---|
| `bcrp_igbvl_tc_cobre_mensual.csv` | IGBVL (PN01142MM) y tipo de cambio promedio (PN01207PM) de BCRPData, cobre de Yahoo (HG=F, cierre de mes) y sus variaciones; mensual, diciembre de 2014 a octubre de 2026, sin meses faltantes | Práctica 11, sección 6 |
| `bcrp_respaldo_series_diarias.csv` | Tasa de referencia (PD12301MD), tipo de cambio interbancario (PD04638PD), bono soberano a 10 años en soles (PD31893DD), IGBVL diario (PD38026MD) y EMBIG Perú (PD04709XD); diario, enero de 2010 al 24/11/2026 | `utils/bcrp.py` lo lee solo si BCRPData no responde (práctica y ejercicio de la semana 13) |
| `bcrp_respaldo_series_mensuales.csv` | EMBIG mensual de Perú, Argentina, Brasil, Chile, Colombia, Ecuador, México, Venezuela, Latinoamérica y emergentes (PN01129XM a PN01138XM), IGBVL (PN01142MM) y tipo de cambio (PN01207PM); enero de 2006 a noviembre de 2026 (EMBIG hasta septiembre de 2026) | `utils/bcrp.py` lo lee solo si BCRPData no responde (prácticas de las semanas 14 y 15) |
