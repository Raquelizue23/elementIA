# Plantilla de Historia de Usuario

## Índice

1. Control de Cambios
2. Historia de Usuario
3. Descripción
4. Roles Involucrados
5. Criterios de Aceptación
6. Fuera de Alcance
7. Reglas de Negocio
8. Diseños de Pantallas
9. Documento de Solución Técnica

---

# Control de Cambios

## Información General

| Campo                | Valor |
| -------------------- | ----- |
| Proyecto             | 26057_MX_Returns Module |
| Autor                | user-story-analyst |
| Versión             | 2.0 |
| Fecha de Versión    | 2026-11-09 |
| Aprobado por         | Pendiente |
| Fecha de Aprobación | Pendiente |

## Historial de Cambios

| Versión | Motivo del Cambio | Realizado por | Fecha |
| -------- | ----------------- | ------------- | ----- |
| 1.0 | Generación inicial como HU-PB-004.10 dentro de la división de 11 historias | user-story-analyst | 2026-11-06 |
| 2.0 | Reestructuración como HU-PB-004.03 dentro del backlog vertical de 4 HU. Se resuelven huecos funcionales: estructura detallada del archivo descargable de errores (Línea, VIN, Columna, Valor ingresado, Inconsistencia y Sugerencia de corrección), paginación y filtros en interfaz gráfica (con tope de renderizado en UI de 200 registros pero descarga completa al 100%), persistencia de sesión del reporte y aclaración explícita al usuario de las líneas válidas que no fueron registradas debido a la regla de atomicidad. | user-story-analyst | 2026-11-09 |

---

# Historia de Usuario

| Campo                       | Valor |
| --------------------------- | ----- |
| Enlace Jira/Azure DevOps    | Pendiente |
| Resumen                     | Consultar en pantalla y descargar el reporte de errores e inconsistencias de la carga masiva |
| Título de la Historia      | US004.03_26057_MX_Returns Module_Consultar en pantalla y descargar el reporte de errores e inconsistencias de la carga masiva |
| Requerimiento Funcional     | CMP000-RF002 |
| Estimación                 | Pendiente; no definida en el backlog |
| Sprint                      | Pendiente; no definido |
| Nivel de Impacto de Negocio | Alto |

---

# Descripción

Cuando un archivo cargado contiene una o más inconsistencias frente a las reglas de negocio o de estructura, el sistema rechaza de forma atómica la totalidad del lote y presenta de inmediato un diagnóstico comprensible y accionable para el Agente de EOL.

Esta historia cubre la visualización interactiva del resumen y detalle de inconsistencias en pantalla (con agrupación, filtros y paginación), así como la generación y descarga de un archivo de reporte (`.xlsx` o `.csv`) que especifica exactamente la fila, columna, valor capturado, mensaje de error y acción sugerida para que el usuario pueda corregir su archivo fuente de manera integral y reintentar la carga en un solo ciclo de trabajo.

**Hechos confirmados (fuentes):**
- Se deben reportar todos los errores del archivo por renglón y columna (backlog definitivo; respuestas a dudas, punto 2).
- El sistema no carga el archivo si existe al menos un error (sesión MVP, 1:22:05).
- La pantalla de error muestra: *"No se pudo cargar el archivo, se encontraron N errores, corrige las líneas indicadas y vuelve a cargarlo"* y permite descargar el reporte de errores (sesión MVP, 1:17:53).
- El prototipo v8 implementa una vista modal con resumen ("Se encontraron N errores", indicador de líneas no registradas) y opciones de visualización agrupada o por línea.

**Huecos funcionales resueltos en esta versión 2.0:**
1. **Estructura estandarizada del archivo de reporte descargable:** Se definen las columnas exactas del reporte descargable (`Línea`, `VIN`, `Columna / Campo`, `Valor Capturado`, `Código de Regla`, `Descripción del Error`, `Acción Sugerida`), eliminando la ambigüedad sobre si incluía el valor capturado.
2. **Paginación y optimización de UI:** En pantalla se renderiza un máximo de 200 errores por página con aviso explícito (*"Mostrando 200 de N errores. Descarga el reporte para ver todos"*), garantizando fluidez en el navegador cuando existan miles de inconsistencias.
3. **Filtros interactivos en pantalla:** Posibilidad de filtrar los errores visualizados por columna afectada o buscar por número de línea/VIN.
4. **Claridad sobre líneas no afectadas:** El mensaje visual aclara explícitamente cuántas líneas válidas NO se registraron debido a la política atómica de Element, evitando confusiones sobre registros parciales.
5. **Persistencia temporal del reporte:** El reporte permanece disponible para descarga mientras el usuario mantenga abierta la sesión o hasta que cargue un nuevo archivo.

**Dependencias:** [HU-PB-004.02](./HU-PB-004.02-Cargar-archivo-y-validar-consistencia-y-reglas-de-negocio.md) (motor de validación que compila los errores); [HU-PB-004.01](./HU-PB-004.01-Acceder-a-la-carga-masiva-y-descargar-el-layout.md).

Trazabilidad: [backlog definitivo (Historias de usuario)](../../Insumos/Backlog%20definitivo%20Remarketing%2003112026%20%281%29.xlsx); [definiciones de negocio MVP](../../Insumos/MX%20Vehicles%20Returns%20Module%20–%20Validación%20de%20Definiciones%20de%20Negocio%20para%20MVP%20%281%29.docx); [respuestas a dudas](../../Insumos/Remarketing%20Tool%20-%20Devoluciones%20-%20Dudas%20%281%29.docx); [prototipo Flujo Ejecutivo_v8](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html).

## Historia

**Como** Agente de EOL

**Quiero** consultar en pantalla el detalle de los errores encontrados y descargar un reporte estructurado de inconsistencias

**Para** identificar exactamente qué celdas corregir en mi archivo original y cargarlo nuevamente de forma exitosa sin tener que adivinar las causas del rechazo.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL | Revisa el resumen y la lista de errores en pantalla, descarga el reporte de inconsistencias y corrige el archivo fuente. |
| Sistema | Agrupa, formatea y pagina los errores encontrados; genera el archivo de reporte descargable en formato Excel/CSV; provee acciones de reintento. |

---

# Criterios de Aceptación

## CA01 — Despliegue de la pantalla de rechazo por errores

**Dado que** el motor de validación de [HU-PB-004.02](./HU-PB-004.02-Cargar-archivo-y-validar-consistencia-y-reglas-de-negocio.md) detectó al menos una inconsistencia en el archivo cargado

**Cuando** finaliza el procesamiento

**Entonces** el sistema muestra la ventana modal "No se pudo cargar el archivo" con:
1. Icono de advertencia/error visual.
2. Encabezado: `"No se pudo cargar el archivo"`.
3. Mensaje principal: `"Se encontraron {N} errores en {M} líneas de tu archivo. Por política de integridad, las {V} líneas válidas tampoco fueron registradas. Corrige las líneas indicadas y vuelve a cargarlo."`.
4. Botón destacado: `"Descargar reporte de errores"`.
5. Botón secundario: `"Cargar otro archivo"`.
6. Enlace de apoyo: `"Descargar plantilla oficial"`.

---

## CA02 — Visualización de la lista de errores en pantalla

**Dado que** la ventana de rechazo está visible

**Cuando** el usuario visualiza el detalle de inconsistencias en pantalla

**Entonces** el sistema presenta una tabla interactiva con las siguientes columnas:
- **Línea:** Número de renglón del archivo Excel donde ocurrió el error (la primera línea de datos es la Línea 2).
- **VIN:** Identificador del vehículo correspondiente a la fila (o "N/A" si es error de estructura).
- **Columna / Campo:** Nombre exacto de la columna afectada.
- **Mensaje de Error:** Explicación clara de la regla de negocio no cumplida.
Si el total de errores excede 200, el sistema muestra los primeros 200 registros y despliega una barra informativa: `"Mostrando 200 de {N} errores. Descarga el reporte completo para consultar todos."` junto con controles de paginación.

---

## CA03 — Filtros y búsqueda interactiva en la tabla de errores

**Dado que** existen múltiples errores desplegados en pantalla

**When** el usuario interactúa con la barra de herramientas de la tabla

**Entonces** el sistema permite:
1. *Filtro por Columna:* Selector desplegable que lista las columnas con fallas y la cantidad de errores en cada una (ej. `Placas (15)`, `Código Postal (8)`, `VIN (4)`).
2. *Búsqueda:* Campo de texto para buscar por número de línea específica o por VIN.
3. Al aplicar filtros, la tabla actualiza dinámicamente las filas mostradas sin recargar la página.

---

## CA04 — Descarga del archivo de reporte de inconsistencias

**Dado que** el usuario hace clic en el botón "Descargar reporte de errores"

**Cuando** el sistema genera el archivo de exportación

**Entonces** descarga de inmediato un archivo con nombre `Reporte_Errores_Carga_Masiva_{FechaHora}.xlsx` (o `.csv` según preferencia configurada) que incluye **la totalidad de los errores encontrados sin truncamiento**, con las siguientes columnas:
1. `Línea` (número entero de fila en el archivo original).
2. `VIN` (identificador capturado en esa fila).
3. `Columna` (nombre del encabezado de la columna).
4. `Valor Capturado` (el texto o número exacto que ingresó el usuario en la celda).
5. `Código de Regla` (identificador de la regla, ej. `RN-VIN-001`, `RN-PLA-002`).
6. `Mensaje de Inconsistencia` (descripción comprensible del error).
7. `Acción Sugerida` (indicación de cómo subsanar la falla, ej. "Capture una placa de 6 a 8 caracteres sin guiones", "Verifique que el CP tenga 5 dígitos y corresponda al estado").

---

## CA05 — Acción de cargar otro archivo tras corregir

**Dado que** el Agente de EOL revisó los errores o descargó el reporte

**Cuando** hace clic en el botón "Cargar otro archivo"

**Entonces** el sistema reinicia el estado de la ventana modal a la vista inicial de selección de archivo ([HU-PB-004.01](./HU-PB-004.01-Acceder-a-la-carga-masiva-y-descargar-el-layout.md)), permitiendo arrastrar o explorar el nuevo archivo corregido sin necesidad de salir del módulo.

---

## CA06 — Cierre de la ventana de errores

**Dado que** el usuario se encuentra en la ventana de reporte de errores

**Cuando** hace clic en "Cerrar" o en el icono de cerrar (X)

**Entonces** la ventana modal se cierra, el sistema regresa a la pantalla principal de Devoluciones y el listado de solicitudes no presenta ningún registro nuevo del archivo rechazado.

---

# Fuera de Alcance

- Corrección o edición de celdas erróneas en línea dentro de la interfaz web (la corrección se realiza en el archivo fuente Excel y se vuelve a subir).
- Proceso de validación lógica de campos (cubierto en [HU-PB-004.02](./HU-PB-004.02-Cargar-archivo-y-validar-consistencia-y-reglas-de-negocio.md)).
- Registro de solicitudes válidas (cubierto en [HU-PB-004.04](./HU-PB-004.04-Confirmar-carga-masiva-y-registrar-solicitudes.md)).

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01 | Exhaustividad del Reporte | El reporte descargable debe contener el 100% de los errores encontrados en el lote; bajo ninguna circunstancia se truncan errores en el archivo exportado. |
| RN02 | Identificación Precisa de Coordenadas | Todo error reportado debe indicar obligatoriamente la Línea exacta (base 1, considerando fila 1 como encabezado) y el Nombre de la Columna para ubicación inmediata en Excel. |
| RN03 | Transparencia de Integridad Atómica | La interfaz debe comunicar claramente que ninguna solicitud fue registrada, indicando el número de líneas válidas descartadas temporalmente debido a las líneas fallidas. |
| RN04 | Inclusión del Valor Capturado | El reporte de errores debe reflejar el valor original ingresado por el usuario para facilitar la comparación contra el valor esperado. |
| RN05 | Trazabilidad del Nombre de Archivo | El reporte generado debe incluir como metadato o en su nombre el nombre del archivo fuente original procesado. |

---

# Diseños de Pantallas

## Pantalla Principal

No aplica directamente; la pantalla principal permanece como fondo atenuado (backdrop) detrás de la ventana modal.

---

## Vista de Detalle

Modal con título "No se pudo cargar el archivo", badge con contador total de errores en rojo, barra de herramientas con selector de filtros por columna y botón de descarga de reporte.

**Referencia:**
* Enlace: Prototipo Flujo Ejecutivo v8 - Pantalla "No se pudo cargar el archivo"
* Archivo: `Insumos/Flujo Ejecutivo_v8 (1).html`

---

## Ventanas Modales

Modal con tabla scrollable que muestra filas con error: Tag de línea, Columna, Mensaje explicativo y botón primario inferior "Descargar reporte de errores".

---

## Exportaciones

Archivo descargable `Reporte_Errores_Carga_Masiva_{YYYYMMDD_HHMMSS}.xlsx` con formato de celdas ajustado y filtros automáticos habilitados en la primera fila.

---

## Estado Sin Información

No aplica, ya que esta pantalla solo se invoca cuando existen errores detectados (> 0).

---

## Mensajes de Error y Validaciones

- "Se encontraron {N} errores en {M} líneas."
- "Mostrando 200 de {N} errores. Descarga el reporte para ver todos."
- "El reporte de errores ya no está disponible en memoria. Por favor cargue el archivo nuevamente para revalidar."

---

## Aprobación de Diseño

| Campo                | Valor |
| -------------------- | ----- |
| Aprobado por         | Pendiente |
| Rol                  | UX Designer / Product Owner |
| Fecha de Aprobación | Pendiente |

---

# Documento de Solución Técnica

## Enlace al Documento Técnico

* URL: Pendiente
* Repositorio: `Raquelizue23/elementIA`
* Documento: `docs/Templates/IMI-TSD — Plantilla por Feature _ Technical Solution Design-211026-180942.pdf`

---

## Consideraciones Técnicas

### Arquitectura
- Componente de visualización de errores basado en tabla virtualizada (ej. React Virtualized o TanStack Table) para renderizar grandes volúmenes de registros con alta performance.
- Servicio de exportación en backend que genera el stream de bytes `.xlsx` / `.csv` a partir del array de errores almacenado en la sesión/caché temporal.

### APIs e Integraciones
- `GET /api/v1/remarketing/devoluciones/carga-masiva/{batch_id}/reporte-errores`: Descarga el archivo de errores formateado.
- `GET /api/v1/remarketing/devoluciones/carga-masiva/{batch_id}/errores?page=1&limit=200&columna={col}`: Endpoint paginado para alimentar la tabla de la interfaz.

### Modelo de Datos
- Estructura DTO de error:
  ```json
  {
    "batchId": "uuid",
    "totalErrores": 15,
    "lineasAfectadas": 8,
    "lineasValidasDescartadas": 120,
    "errores": [
      {
        "linea": 14,
        "vin": "3E1FA123456789012",
        "columna": "Código postal",
        "valorCapturado": "0100",
        "codigoRegla": "RN-GEO-001",
        "mensaje": "El código postal debe tener 5 dígitos numéricos.",
        "sugerencia": "Verifique el código postal e ingrese 5 dígitos."
      }
    ]
  }
  ```

### Seguridad
- Los valores capturados mostrados en la tabla y en el reporte deben ser sanitizados contra ataques XSS (Cross-Site Scripting) en caso de que el archivo contenga scripts o caracteres de escape maliciosos.

### Supuestos
- El usuario descarga el reporte y trabaja localmente en su aplicación ofimática habitual para realizar las correcciones.

### Riesgos
- Descargas de archivos de error extremadamente grandes (ej. 10,000 errores en un archivo mal estructurado). Mitigado limitando el reporte al tope de registros auditados (1,000 renglones).
