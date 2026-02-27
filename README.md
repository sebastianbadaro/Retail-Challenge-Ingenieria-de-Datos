# Prueba Técnica — Ingeniería de Datos (ADF + Databricks + Power BI)

Este repositorio contiene la **evidencia en video** de una solución para una prueba técnica de ingeniería de datos.  
**No incluye código fuente**: el entregable es un **video explicativo** mostrando el proceso y resultados.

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



---

## Descripción de la solución (alto nivel)

### 1) ADF → Storage Account (Data Lake)
- Se configura ADF y un Storage Account para actuar como data lake.
- Se crea un Linked Service desde ADF hacia el Storage Account.
- Se implementa un pipeline que descarga una fuente desde Kaggle y la persiste como archivos diarios.
- La salida se normaliza en archivos por fecha con convención:
  - `proyecto_yyyy-MM-dd.csv`
- El pipeline se ajusta para ejecución diaria, **reemplazando** archivos existentes de las mismas fechas.
- (Opcional) Se replica la data a un segundo Storage Account.

---

### 2) Databricks → Delta Table (en Storage Account)
- Se crea un workspace de Databricks y se integra con ADF (Linked Service).
- Se monta el Storage Account en Databricks (mount point).
- Se crea una **tabla Delta** con el esquema de la fuente.
- Un notebook descarga los datos vía API y los escribe en Delta.
- Lógica incremental diaria:
  - **delete** de las fechas del batch (para garantizar idempotencia)
  - **write** del nuevo batch

**Orquestación:** ADF ejecuta el notebook y se configura trigger diario 9:00 a.m.

---

### 3) Power BI (lectura desde Storage Account)
- Power BI se conecta al Storage Account para leer la tabla producida por Databricks.
- Se construye una visual/tablas con:
  - **Conteo por fecha** para **últimos 30 días**.

---

## Criterios de aceptación (checklist)
- [ ] Descarga desde Kaggle a Storage Account (ADF).
- [ ] Archivos por fecha con nombre `proyecto_yyyy-MM-dd.csv`.
- [ ] Ejecución diaria que reemplaza fechas existentes (archivos).
- [ ] Databricks: Delta table con esquema de la fuente.
- [ ] Notebook: descarga por API + carga a Delta.
- [ ] Proceso diario: elimina fechas existentes y reingesta.
- [ ] ADF orquesta notebook y tiene trigger diario 9:00 a.m.
- [ ] Power BI muestra conteo por fecha últimos 30 días.

---

## Notas de seguridad (recomendado)
- Evitar secrets hardcodeados (tokens/API keys).
- Preferir Key Vault / Secret Scopes y permisos mínimos necesarios.

---

## Demo
- Video (Google Drive): https://drive.google.com/file/d/1vY66Qq0FBI696hyjYAXo_N2uwsLU44jt/view
