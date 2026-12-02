# Semana 14: Riesgo país, flujos de capital y escenarios macrofinancieros

**Curso:** Tópicos de Finanzas Avanzadas (ECON-421, UPAO 2026-20)
**Mapeo CFA:** CFA L2 · Equity: *Return Concepts* (country risk premium) · Economics: *Currency Exchange Rates* (flujos de capital) · Damodaran (2025), *Country Risk*, como apoyo

## Objetivos de aprendizaje

- Explicar las fuentes del riesgo país y medirlo con el EMBIG, los CDS y las calificaciones.
- Incorporar la prima por riesgo país en el costo del patrimonio y en el WACC (spread soberano, volatilidad relativa y exposición), en dólares y en soles.
- Explicar la relación entre riesgo país, flujos de capital, tipo de cambio y bolsa.
- Construir escenarios macrofinancieros coherentes (base, estrés y optimista) y reportar valor esperado y rango.

## Práctica en Python

EMBIG del Perú y de la región (2006 a 2026, BCRPData), componente regional y global del riesgo país, relación con el sol y la bolsa, prima por riesgo país con distintos métodos y escenarios de estrés calibrados con 2008 y 2020. Requiere `git pull`: se agrega la sección "Semana 14" de `utils/finanzas.py`. Si BCRPData no responde, `utils/bcrp.py` usa el respaldo de `data/`. *Semana con sesión de reforzamiento.*

## Evaluación de la semana

Esta semana no tiene tarea semanal (desde la semana 13 y hasta el final del curso no hay tareas).

## Contenido de la carpeta

| Archivo | Descripción |
|---|---|
| `clase14_teoria.pdf` | Diapositivas de la clase (Beamer) |
| `clase14_apuntes.ipynb` | Apuntes: conceptos clave de la semana, con ejemplos ejecutables e ítems resueltos |
| `clase14_practica.ipynb` | Notebook desarrollado en la sesión práctica (BCRPData y FRED) |
