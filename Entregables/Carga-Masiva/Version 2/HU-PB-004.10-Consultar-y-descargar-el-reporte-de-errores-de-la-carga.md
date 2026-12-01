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
| Versión             | 1.0 |
| Fecha de Versión    | 2026-11-06 |
| Aprobado por         | Pendiente |
| Fecha de Aprobación | Pendiente |

## Historial de Cambios

| Versión | Motivo del Cambio | Realizado por | Fecha |
| -------- | ----------------- | ------------- | ----- |
| 1.0 | Generación inicial (propuesta para revisión) como división de HU-PB-004, a partir de las secciones de Registro de unidad del prototipo v8; pendientes visibles | user-story-analyst | 2026-11-06 |

---

# Historia de Usuario

| Campo                       | Valor |
| --------------------------- | ----- |
| Enlace Jira/Azure DevOps    | Pendiente |
| Resumen                     | Consultar y descargar el reporte de errores de la carga masiva |
| Título de la Historia      | US004.10_26057_MX_Returns Module_Consultar y descargar el reporte de errores de la carga masiva |
| Requerimiento Funcional     | CMP000-RF002 |
| Estimación                 | Pendiente; no definida en el backlog |
| Sprint                      | Pendiente; no definido |
| Nivel de Impacto de Negocio | Pendiente; no definido |

---

# Descripción

Cuando el archivo presenta al menos un error, el sistema rechaza toda la carga y muestra el resultado. El prototipo v8 presenta la ventana "No se pudo cargar el archivo" con resumen de errores, detalle y descarga.

**Hechos confirmados:** se reportan todos los errores del archivo por renglón y columna (backlog definitivo); el sistema no carga el archivo si existe un error (sesión MVP, 1:22:05); la pantalla de error muestra "no se pudo cargar el archivo, se encontraron N errores, corrige las líneas indicadas y vuelve a cargarlo" y permite descargar el reporte (sesión MVP, 1:17:53).

**Propuestas del prototipo v8 (no aprobadas):**
- Resumen "Se encontraron N errores" (o "Se encontró 1 error"), con la aclaración de cuántas líneas sin error no se registraron.
- Lista "Línea X, columna Y: mensaje", limitada a 200 elementos en pantalla con el aviso "Mostrando 200 de N. Descarga el reporte para ver todos."
- Vista agrupada por tipo de error (columna, mensaje y líneas afectadas) y vista por línea; filtros por columna con contador; indicador de líneas afectadas.
- Descarga de un archivo CSV "errores-carga-masiva.csv" con las columnas Línea, Columna y Mensaje.
- Acciones "Descargar plantilla" y "Cargar otro archivo".

**Pendientes:** formato del reporte descargable (CSV propuesto vs. Excel), si incluye el valor capturado y el nombre del archivo; textos finales de los mensajes; conservación del reporte.

**Dependencias:** HU-PB-004.02 a HU-PB-004.09 (generan los errores).

**Estado de la propuesta:** HU propuesta para revisión del analista; no aprobada ni validada mientras existan los pendientes indicados. Subdivide el alcance de HU-PB-004 sin modificarlo.

Trazabilidad: [backlog definitivo (Historias de usuario)](../../Insumos/Backlog%20definitivo%20Remarketing%2003112026%20%281%29.xlsx); [definiciones de negocio MVP (sesión de validación)](../../Insumos/MX%20Vehicles%20Returns%20Module%20–%20Validación%20de%20Definiciones%20de%20Negocio%20para%20MVP%20%281%29.docx); [respuestas a dudas](../../Insumos/Remarketing%20Tool%20-%20Devoluciones%20-%20Dudas%20%281%29.docx); [prototipo Flujo Ejecutivo_v8 (pantallas Registro de unidad y Devoluciones/Carga masiva)](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html); [HU-PB-003](../HU-PB-003-Registrar-solicitud-de-devolucion-de-unidad.md); [HU-PB-004 (original, sin modificar)](../HU-PB-004-Registrar-masivamente-solicitudes-de-devolucion-de-unidades.md); [propuesta de layout](../../Area%20de%20Trabajo/Propuesta%20de%20Layout%20-%20Carga%20Masiva%20de%20Solicitudes.md).

## Historia

**Como** Agente de EOL

**Quiero** ver todos los errores del archivo por línea y columna y descargar el reporte

**Para** corregir el archivo de una sola vez y volver a cargarlo.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL | Prepara y carga el archivo; corrige y vuelve a cargar cuando el sistema reporta errores; confirma la carga, conforme a su perfil. |
| Sistema | Valida el archivo y cada renglón con las mismas reglas del registro individual, reporta errores y registra las solicitudes solo si todo el archivo es válido. |

---

# Criterios de Aceptación

## CA01 — Resultado con errores

**Dado que** el archivo presenta uno o más errores de estructura o de contenido

**Cuando** el sistema termina la validación

**Entonces** el sistema muestra "No se pudo cargar el archivo" con el total de errores encontrados, indica que debe corregir las líneas señaladas y volver a cargarlo, y no registra ninguna solicitud.

---

## CA02 — Todos los errores por línea y columna

**Dado que** el archivo tiene errores en distintos renglones y columnas, incluso varios en un mismo renglón

**Cuando** el sistema muestra el detalle

**Entonces** el sistema presenta todos los errores, cada uno con número de línea, columna y mensaje, sin omitir ninguno.

---

## CA03 — Vistas y filtros del detalle [PROPUESTA]

**Dado que** el reporte en pantalla tiene muchos errores

**Cuando** el Agente de EOL cambia entre la vista por tipo de error y la vista por línea, o filtra por columna

**Entonces** el sistema muestra los errores agrupados o filtrados con su conteo de líneas afectadas. [Diseño del prototipo; pendiente de validar.]

---

## CA04 — Límite de visualización en pantalla [PROPUESTA]

**Dado que** el archivo tiene más de 200 errores

**Cuando** el sistema muestra el detalle

**Entonces** el sistema muestra los primeros 200 e informa "Mostrando 200 de N. Descarga el reporte para ver todos."

---

## CA05 — Descarga del reporte

**Dado que** el sistema muestra errores

**Cuando** el Agente de EOL selecciona "Descargar reporte de errores"

**Entonces** el sistema descarga un archivo con todos los errores (no solo los visibles), con línea, columna y mensaje. [Formato: CSV propuesto; pendiente.]

---

## CA06 — Reintentar la carga

**Dado que** el sistema muestra errores

**Cuando** el Agente de EOL selecciona "Cargar otro archivo"

**Entonces** el sistema descarta el archivo rechazado, permite seleccionar uno nuevo y vuelve a iniciar todo el proceso de validación.

---

# Fuera de Alcance

- Corrección automática de errores en el archivo.
- Carga parcial de renglones válidos.
- Historial o auditoría de cargas rechazadas (alcance de bitácora por definir).
- Registro individual de una solicitud (HU-PB-003); integración con Xcelerate y registro por el cliente (fuera del primer alcance según la sesión de definiciones MVP).

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01 | Reporte completo | Se reportan todos los errores del archivo, no solo el primero. Confirmado en backlog definitivo. |
| RN02 | Ubicación del error | Cada error indica línea (renglón) y columna. Confirmado en backlog definitivo. |
| RN03 | Sin registros parciales | Con errores no se registra ninguna solicitud. Confirmado. |
| RN04 | Límite en pantalla | 200 errores visibles; el resto en el reporte descargable. PROPUESTA del prototipo. |
| RN05 | Formato del reporte | CSV con Línea, Columna y Mensaje. PROPUESTA del prototipo; pendiente. |

---

# Diseños de Pantallas

## Pantalla Principal

Diseño o maqueta de la pantalla principal relacionada con la funcionalidad.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v8 (1).html](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html) — pantalla Devoluciones, ventana modal Carga masiva; escenarios "Carga con errores" y "Carga con pocos errores".

---

## Vista de Detalle

Diseño o maqueta que muestra el detalle de la información.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: No se define una vista de detalle específica para esta historia.

---

## Ventanas Modales

Representación de ventanas emergentes, confirmaciones o formularios secundarios.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v8 (1).html](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html) — pantalla Devoluciones, ventana modal Carga masiva: vista "No se pudo cargar el archivo" con resumen, agrupación por tipo/línea y filtros por columna.

---

## Exportaciones

Ejemplo de salida esperada para archivos exportados (Excel, PDF, CSV, etc.).

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v8 (1).html](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html) — botón "Descargar reporte de errores" (errores-carga-masiva.csv con columnas Línea, Columna, Mensaje).

---

## Estado Sin Información

Diseño que se mostrará cuando no existan datos disponibles.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: No se define.

---

## Mensajes de Error y Validaciones

Diseño de mensajes de error, advertencias y validaciones del sistema.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v8 (1).html](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html) — listado "Línea X, columna Y: mensaje"; textos finales sujetos a validación.

---

## Aprobación de Diseño

| Campo                | Valor |
| -------------------- | ----- |
| Aprobado por         |       |
| Rol                  |       |
| Fecha de Aprobación |       |

---

# Documento de Solución Técnica

## Enlace al Documento Técnico

* URL:
* Repositorio:
* Documento:

---

## Consideraciones Técnicas

### Arquitectura

Reutilizar los templates y la arquitectura existentes de Front-End y Back-End y el mecanismo existente de carga masiva (RNF-001, RNF-003); detalle técnico pendiente. Las validaciones de cada renglón deben reutilizar las mismas reglas del registro individual (HU-PB-003) para evitar divergencias.

### APIs e Integraciones

Consultas existentes a Element/catálogos; contratos pendientes.

### Modelo de Datos

Errores por renglón/columna (línea, columna, código y mensaje) generados durante la validación; persistencia opcional pendiente.

### Seguridad

Reutilizar autenticación, perfilamiento y controles existentes (RNF-002); no se crean roles. La matriz de permisos para la carga masiva está pendiente.

### Supuestos

Cada renglón del archivo equivale a una solicitud individual de devolución (una unidad/VIN por solicitud).

### Riesgos

Con 1000 renglones y 36 columnas el volumen de errores puede ser elevado; el prototipo limita la vista a 200.
