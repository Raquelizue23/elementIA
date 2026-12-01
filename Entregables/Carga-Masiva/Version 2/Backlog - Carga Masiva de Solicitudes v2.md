# Backlog Consolidado — Carga Masiva de Solicitudes de Devolución (Versión 2.0)

| Campo | Valor |
| --- | --- |
| Proyecto | 26057_MX_Returns Module |
| Autor | user-story-analyst |
| Versión | 2.0 (Backlog Vertical Consolidado) |
| Fecha | 2026-11-09 |
| Requerimiento funcional | CMP000-RF002 |
| Origen del alcance | Reestructuración de [HU-PB-004](../HU-PB-004-Registrar-masivamente-solicitudes-de-devolucion-de-unidades.md) y de la versión 1.0 (11 historias horizontales) |
| Ubicación de las HUs v2 | [Entregables/Carga-Masiva/Version 2/](./) |
| Documentos complementarios | [Propuesta de Layout](../../Area%20de%20Trabajo/Propuesta%20de%20Layout%20-%20Carga%20Masiva%20de%20Solicitudes.md) y [Layout CSV](../../Area%20de%20Trabajo/propuesta-layout-carga-masiva.csv) |

---

## 1. Justificación del Ajuste y Principios Ágiles Aplicados

En la versión 1.0 ([Area de Trabajo/Backlog - Carga Masiva de Solicitudes.md](../../Area%20de%20Trabajo/Backlog%20-%20Carga%20Masiva%20de%20Solicitudes.md)), la funcionalidad se dividió en 11 historias que fragmentaban las validaciones de campos del archivo Excel por secciones del formulario de registro individual.

Aunque analíticamente exhaustiva, esa división horizontal violaba principios clave de **INVEST** y **Vertical Slicing**:
- Las validaciones individuales (`004.03` a `004.09`) no entregaban valor funcional de forma autónoma (**I** y **V** de INVEST).
- Generaba dependencias en cascada y sobrecarga de gestión en Jira/Azure DevOps (11 historias para un solo caso de uso).
- Dificultaba la definición de un incremento potencialmente desplegable y las pruebas de extremo a extremo de QA.

En esta **Versión 2.0**, se consolida la funcionalidad en **4 Historias de Usuario Verticales** alineadas con el viaje del usuario (*User Journey*) y las mejores prácticas ágiles:

```
[Épica: Carga Masiva de Solicitudes de Devolución (CMP000-RF002)]
  │
  ├── HU-PB-004.01: Acceder a la carga masiva y descargar el layout oficial
  │     └── El usuario obtiene la plantilla oficial .xlsx estructurada y con guía de catálogos.
  │
  ├── HU-PB-004.02: Cargar archivo y validar consistencia estructural y reglas de negocio
  │     └── Motor integral que audita el lote completo (estructura + las 7 secciones de datos).
  │
  ├── HU-PB-004.03: Consultar en pantalla y descargar reporte de errores e inconsistencias
  │     └── Presentación interactiva y archivo descargable con el 100% de inconsistencias detectadas.
  │
  └── HU-PB-004.04: Confirmar la carga masiva y registrar solicitudes válidas
        └── Confirmación supervisada y persistencia transaccional atómica con asignación de folios.
```

---

## 2. Matriz de Equivalencia: Versión 1.0 (11 HUs) vs. Versión 2.0 (4 HUs)

| Versión 2.0 (Consolidada) | Historias v1.0 que Integra | Alcance Funcional Integrado |
| :--- | :--- | :--- |
| **[HU-PB-004.01](./HU-PB-004.01-Acceder-a-la-carga-masiva-y-descargar-el-layout.md)**<br>*Acceder a la carga masiva y descargar el layout* | `HU-PB-004.01` | Modal de carga masiva, descarga de plantilla Excel `.xlsx` con tipado de celdas en formato texto (para no truncar ceros en CPs ni VINs), y pestaña de catálogos de referencia e instrucciones. |
| **[HU-PB-004.02](./HU-PB-004.02-Cargar-archivo-y-validar-consistencia-y-reglas-de-negocio.md)**<br>*Cargar archivo y validar consistencia y reglas de negocio* | `HU-PB-004.02`<br>`HU-PB-004.03`<br>`HU-PB-004.04`<br>`HU-PB-004.05`<br>`HU-PB-004.06`<br>`HU-PB-004.07`<br>`HU-PB-004.08`<br>`HU-PB-004.09` | **Motor integral de validación del lote:**<br>• Estructura, formato, tamaño (hasta 10 MB), límite 1-1,000 registros y duplicados de VIN.<br>• Sección 1: VIN (17 chars, elegibilidad en Element/FSP, sin devolución previa ni venta EOL), correo, placas (6-8 chars), entidad y tipo.<br>• Sección 2: Documentación condicional para placas de Carga (revista físico-mecánica y vigencia de tarjeta).<br>• Sección 3: Motivo de devolución contra catálogo y comentarios.<br>• Sección 4: Ubicación geográfica (CP a 5 dígitos, entidad/municipio derivados/validados, calle y números).<br>• Sección 5: Odómetro entero y congruencia telemática.<br>• Sección 6: Tipo de ingreso (Entrega directa con patio vs Recolección con contacto, teléfono 10 dígitos y horario).<br>• Sección 7: Tenencias y declaración de daños.<br>• Dictamen atómico: Si hay 1 error, se rechaza todo; si hay 0 errores, se autoriza confirmación. |
| **[HU-PB-004.03](./HU-PB-004.03-Consultar-y-descargar-reporte-de-errores.md)**<br>*Consultar en pantalla y descargar reporte de errores* | `HU-PB-004.10` | Vista modal cuando el archivo contiene errores. Visualización paginada (máx 200 en UI) con filtros por columna y búsqueda. Descarga del reporte completo al 100% en formato `.xlsx` o `.csv` con Fila, VIN, Columna, Valor Capturado, Error y Acción Sugerida. Claridad sobre líneas válidas descartadas. |
| **[HU-PB-004.04](./HU-PB-004.04-Confirmar-carga-masiva-y-registrar-solicitudes.md)**<br>*Confirmar carga masiva y registrar solicitudes* | `HU-PB-004.11` | Modal de confirmación deliberada con desglose de solicitudes. Persistencia transaccional atómica en BD (rollback total ante cualquier error técnico). Generación de folios institucionales únicos (`E-XXXXXX` / `R-XXXXXX`). Trazabilidad de origen (`CARGA_MASIVA`) y transición al listado general de seguimiento. |

---

## 3. Huecos Funcionales y Contradicciones Detectadas y Resueltas

Durante el proceso de consolidación de las historias de usuario se identificaron y subsanaron los siguientes **huecos funcionales y contradicciones de negocio**:

### 1. Atomicidad de la Auditoría (Non-Blocking Audit)
- **Hueco anterior:** No estaba explícito si el validador se detenía en el primer error (fail-fast) o si auditaba todas las filas.
- **Resolución en v2.0:** Se estableció por criterio de aceptación y regla de negocio (RN02 de `HU-PB-004.02`) que el motor ejecuta una **auditoría completa y no bloqueante** sobre las N filas (hasta 1,000), entregando al usuario la totalidad de inconsistencias en una sola corrida para que corrija su archivo en un solo ciclo de trabajo.

### 2. Saneamiento y Normalización Automática de Datos
- **Hueco anterior:** Se rechazaban archivos por diferencias triviales como espacios en blanco accidentales o minúsculas en identificadores.
- **Resolución en v2.0:** Se incorporó la regla RN03 en `HU-PB-004.02` que aplica limpieza automática de espacios en blanco (`trim`) en todas las celdas de texto y conversión forzosa a mayúsculas para VIN, Placas, Códigos Postales y valores de catálogo antes de ejecutar las validaciones.

### 3. Tratamiento de Documentos Físicos de Placas de Carga (Tarjeta de Circulación)
- **Hueco anterior:** En el formulario individual v8 se adjunta un archivo PDF/JPG de la tarjeta de circulación, pero una hoja de cálculo no admite archivos adjuntos.
- **Resolución en v2.0:** Se resolvió separando la validación del estado booleano de la vigencia de la tarjeta en el layout (`Sí/No`), delegando la carga del documento físico escaneado a la fase documental posterior ([HU-PB-010](../HU-PB-010-Cargar-documentacion-de-la-solicitud.md)).

### 4. Condicionalidad Estricta entre Secciones
- **Hueco anterior:** Había ambigüedad sobre qué sucedía si se llenaban columnas de recolección en una entrega directa o columnas de carga en placas particulares.
- **Resolución en v2.0:** Se formalizaron reglas condicionales claras:
  - Si Tipo de Placas no es `Carga`, las columnas de revista y tarjeta vigente se ignoran.
  - Si Tipo de Ingreso es `Entrega directa`, las columnas de contacto de recolección se vuelven opcionales o se ignoran.

### 5. Contradicción de Confirmación: Prototipo vs. Requerimientos de Negocio (BRD)
- **Hueco/Contradicción anterior:** El prototipo v8 registraba inmediatamente al dar clic en "Cargar archivo"; por el contrario, el BRD y el Backlog consolidado exigían confirmación previa.
- **Resolución en v2.0:** Se implementó en `HU-PB-004.04` una pantalla modal intermedia de revisión y confirmación ("Archivo validado correctamente: {N} solicitudes listas") con desglose por tipo de ingreso (Entrega en patio vs Recolección) y botón explícito "Confirmar y registrar solicitudes", evitando la creación involuntaria masiva de solicitudes.

### 6. Transaccionalidad de Base de Datos y Rollback
- **Hueco anterior:** No estaba definido el comportamiento técnico si el sistema fallaba a mitad de la inserción de 1,000 registros (e.g., falla en el registro 850).
- **Resolución en v2.0:** Se definió transaccionalidad atómica estricta (Unit of Work / ACID): se ejecuta un `ROLLBACK` total en base de datos si ocurre cualquier error, asegurando que no existan solicitudes huérfanas ni lotes parcialmente guardados.

### 7. Formato y Paginación del Reporte de Errores
- **Hueco anterior:** El prototipo solo mencionaba un CSV básico y limitaba la vista a 200 errores sin definir la estructura descargable completa.
- **Resolución en v2.0:** Se detalló en `HU-PB-004.03` la tabla y el archivo descargable oficial (`.xlsx`/`.csv`) con 7 columnas exactas: Fila, VIN, Columna, Valor Capturado, Código de Regla, Inconsistencia y Acción Sugerida. La UI pagina cada 200 errores pero el reporte descargable entrega el 100% de los errores sin truncamiento.

### 8. Exclusión Definitiva de Columnas "Cliente" y "Flota"
- **Hueco anterior:** El layout del prototipo incluía Cliente y Flota, pero en el formulario individual v8 ya no se capturan porque se derivan del VIN en Element/FSP.
- **Resolución en v2.0:** Se excluyeron formalmente del layout de captura; el sistema resuelve Cliente y Flota automáticamente en backend al consultar el VIN, evitando inconsistencias manuales.

---

## 4. Trazabilidad de Historias de Usuario (v2.0)

1. [HU-PB-004.01-Acceder-a-la-carga-masiva-y-descargar-el-layout.md](./HU-PB-004.01-Acceder-a-la-carga-masiva-y-descargar-el-layout.md)
2. [HU-PB-004.02-Cargar-archivo-y-validar-consistencia-y-reglas-de-negocio.md](./HU-PB-004.02-Cargar-archivo-y-validar-consistencia-y-reglas-de-negocio.md)
3. [HU-PB-004.03-Consultar-y-descargar-reporte-de-errores.md](./HU-PB-004.03-Consultar-y-descargar-reporte-de-errores.md)
4. [HU-PB-004.04-Confirmar-carga-masiva-y-registrar-solicitudes.md](./HU-PB-004.04-Confirmar-carga-masiva-y-registrar-solicitudes.md)
