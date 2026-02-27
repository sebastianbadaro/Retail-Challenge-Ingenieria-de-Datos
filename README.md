# Prueba Técnica — Ingeniería de Datos (ADF + Databricks + Power BI)

Este repositorio contiene la **evidencia en video** de una solución para una prueba técnica de ingeniería de datos.  
**No incluye código fuente**: el entregable es un **video explicativo** mostrando el proceso y resultados. *(Ver `docs/solution.mp4`)*

## Objetivo del Challenge
Implementar un flujo end-to-end que:

1) **Azure Data Factory (ADF) + Storage Account (Data Lake)**
- Descargar un dataset desde **Kaggle** y almacenarlo en un **Storage Account** como data lake.
- Generar **1 archivo por fecha** (ya sea por múltiples archivos o dividiendo un archivo único por fecha).
- Renombrar archivos como: `proyecto_yyyy-MM-dd.csv`
- Ejecutar **diariamente** y **reemplazar** los archivos de fechas existentes.
- (Opcional) Copiar a un **segundo Storage Account** y reemplazar la info allí también.

2) **Azure Databricks**
- Descargar datos mediante **API** (Kaggle API) y almacenar en una **tabla Delta**.
- En la ejecución diaria: **eliminar las fechas existentes** y luego **guardar la nueva información**.
- Orquestar el notebook desde **ADF** y programar un **trigger diario a las 9:00 a.m.**

3) **Visualización (Power BI)**
- Conectarse desde Power BI al **Storage Account**.
- Leer la tabla generada por Databricks y mostrar una tabla con el **conteo por fechas de los últimos 30 días**.

> Estos puntos corresponden a los requisitos del challenge (ver `docs/challenge.pdf`).

---

## Entregables en este repositorio
- `docs/solution.mp4` — Video (≤ 5 min) explicando la solución y mostrando resultados.

Estructura sugerida:
