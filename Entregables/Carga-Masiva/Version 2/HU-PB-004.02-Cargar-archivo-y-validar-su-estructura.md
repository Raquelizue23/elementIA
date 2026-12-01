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
| Resumen                     | Cargar el archivo de solicitudes y validar su estructura |
| Título de la Historia      | US004.02_26057_MX_Returns Module_Cargar el archivo de solicitudes y validar su estructura |
| Requerimiento Funcional     | CMP000-RF002 |
| Estimación                 | Pendiente; no definida en el backlog |
| Sprint                      | Pendiente; no definido |
| Nivel de Impacto de Negocio | Pendiente; no definido |

---

# Descripción

Cubre la selección del archivo en la ventana Carga masiva y las validaciones **a nivel de archivo** del backlog definitivo: estructura, archivo sin solicitudes, más de 1000 solicitudes y duplicidad de unidades en el mismo archivo. Las validaciones de contenido por renglón se cubren en HU-PB-004.03 a HU-PB-004.09.

**Hechos confirmados:** límite de 1000 solicitudes por archivo; rechazo de todo el archivo si algún registro presenta error (backlog definitivo; backlog consolidado RN-003; respuestas a dudas, punto 2; sesión MVP 1:22:05); validación de archivo vacío y de duplicidad de VIN en el archivo.

**Propuestas del prototipo v8 (no aprobadas):** formatos .xlsx, .xls y .csv; tamaño máximo 10 MB; mensajes "Formato no válido. Sube un archivo .xlsx, .xls o .csv." y "El archivo supera el máximo de 10 MB."; selección por arrastre o explorador; estado "Validando…" con el botón deshabilitado; posibilidad de quitar el archivo; mensaje de duplicado "VIN duplicado; ya aparece en la línea N."; la primera línea de datos se reporta como línea 2 (la línea 1 es el encabezado).

**Contradicciones / pendientes:**
- El backlog definitivo habla de 1000 *solicitudes*; el backlog consolidado de 1000 *unidades*. Se interpreta como una solicitud por renglón; confirmar si el cómputo excluye el encabezado.
- El backlog consolidado (RN-006) prohíbe cargar a solicitudes que ya tengan unidades, lo que presupone una solicitud con lista de unidades; el backlog definitivo registra una solicitud por unidad. Confirmar que RN-006 no aplica a este modelo.
- Si la estructura es inválida (encabezados faltantes o distintos), ¿se omiten las validaciones por renglón? Se propone que sí, por no poder interpretarse el archivo.
- Formatos y tamaño máximo definitivos.

**Dependencias:** HU-PB-004.01 (layout); mecanismo existente de carga masiva.

**Estado de la propuesta:** HU propuesta para revisión del analista; no aprobada ni validada mientras existan los pendientes indicados. Subdivide el alcance de HU-PB-004 sin modificarlo.

Trazabilidad: [backlog definitivo (Historias de usuario)](../../Insumos/Backlog%20definitivo%20Remarketing%2003112026%20%281%29.xlsx); [definiciones de negocio MVP (sesión de validación)](../../Insumos/MX%20Vehicles%20Returns%20Module%20–%20Validación%20de%20Definiciones%20de%20Negocio%20para%20MVP%20%281%29.docx); [respuestas a dudas](../../Insumos/Remarketing%20Tool%20-%20Devoluciones%20-%20Dudas%20%281%29.docx); [prototipo Flujo Ejecutivo_v8 (pantallas Registro de unidad y Devoluciones/Carga masiva)](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html); [HU-PB-003](../HU-PB-003-Registrar-solicitud-de-devolucion-de-unidad.md); [HU-PB-004 (original, sin modificar)](../HU-PB-004-Registrar-masivamente-solicitudes-de-devolucion-de-unidades.md); [propuesta de layout](../../Area%20de%20Trabajo/Propuesta%20de%20Layout%20-%20Carga%20Masiva%20de%20Solicitudes.md).

## Historia

**Como** Agente de EOL

**Quiero** seleccionar un archivo con varias solicitudes y que el sistema valide su estructura y consistencia general antes de revisar cada renglón

**Para** detectar de inmediato archivos inválidos, vacíos, demasiado grandes o con unidades repetidas, sin registrar nada parcialmente.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL | Prepara y carga el archivo; corrige y vuelve a cargar cuando el sistema reporta errores; confirma la carga, conforme a su perfil. |
| Sistema | Valida el archivo y cada renglón con las mismas reglas del registro individual, reporta errores y registra las solicitudes solo si todo el archivo es válido. |

---

# Criterios de Aceptación

## CA01 — Selección de archivo válido

**Dado que** la ventana Carga masiva está abierta

**Cuando** el Agente de EOL arrastra o selecciona un archivo con un formato y tamaño admitidos

**Entonces** el sistema muestra el nombre y tamaño del archivo, permite quitarlo y habilita el botón "Cargar archivo". [Formatos y tamaño: PROPUESTA del prototipo, pendiente de validar.]

---

## CA02 — Formato no admitido

**Dado que** el Agente de EOL selecciona un archivo con un formato no admitido

**Cuando** el sistema lo evalúa

**Entonces** el sistema no acepta el archivo, muestra "Formato no válido. Sube un archivo .xlsx, .xls o .csv." y no habilita la carga. [Texto y formatos: PROPUESTA, pendiente de validar.]

---

## CA03 — Tamaño excedido

**Dado que** el Agente de EOL selecciona un archivo mayor al tamaño máximo

**Cuando** el sistema lo evalúa

**Entonces** el sistema no acepta el archivo y muestra "El archivo supera el máximo de 10 MB." [PROPUESTA, pendiente de validar.]

---

## CA04 — Validación en curso

**Dado que** el Agente de EOL seleccionó un archivo

**Cuando** selecciona "Cargar archivo"

**Entonces** el sistema muestra el estado "Validando…", deshabilita el botón y no permite lanzar una segunda validación hasta terminar.

---

## CA05 — Estructura del archivo no corresponde al layout

**Dado que** el archivo no contiene los encabezados/columnas del layout vigente

**Cuando** el sistema valida la estructura

**Entonces** el sistema rechaza el archivo completo, informa que la estructura no corresponde al layout y no registra ninguna solicitud.

---

## CA06 — Archivo sin solicitudes

**Dado que** el archivo no contiene ningún renglón de solicitud

**Cuando** el sistema valida el archivo

**Entonces** el sistema rechaza el archivo, informa que no contiene solicitudes de devolución y no registra nada.

---

## CA07 — Archivo con más de 1000 solicitudes

**Dado que** el archivo contiene más de 1000 solicitudes

**Cuando** el sistema valida el archivo

**Entonces** el sistema rechaza el archivo completo, informa que se excedió el límite de 1000 solicitudes y no registra nada.

---

## CA08 — VIN duplicado dentro del archivo

**Dado que** dos o más renglones del archivo tienen el mismo VIN

**Cuando** el sistema valida el archivo

**Entonces** el sistema reporta el error en cada renglón repetido, indicando línea, columna VIN y la línea donde ya aparece, y el archivo no se registra.

---

# Fuera de Alcance

- Validaciones del contenido de cada columna (HU-PB-004.03 a HU-PB-004.09).
- Presentación y descarga del reporte de errores (HU-PB-004.10).
- Registro de las solicitudes (HU-PB-004.11).
- Carga parcial de renglones válidos.

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01 | Límite de carga | Un archivo incluye hasta 1000 solicitudes; si excede el límite se rechaza completo. Confirmado. |
| RN02 | Rechazo integral | Si el archivo o cualquiera de sus renglones presenta algún error, no se registra ninguna solicitud. Confirmado. |
| RN03 | Archivo sin solicitudes | Un archivo sin renglones de solicitud se rechaza. Confirmado en backlog definitivo. |
| RN04 | Duplicidad de VIN en el archivo | Un VIN solo puede aparecer una vez por archivo; los renglones repetidos se reportan como error. Confirmado en backlog definitivo. |
| RN05 | Formato y tamaño | Formatos .xlsx/.xls/.csv y 10 MB máximo provienen del prototipo; no confirmados. |
| RN06 | Numeración de líneas | Los errores se refieren a la línea del archivo (la línea 1 es el encabezado). Propuesta del prototipo; pendiente de validar. |
| RN07 | Cómputo del límite | Se interpreta como renglones de solicitud sin incluir el encabezado; pendiente de confirmar. |

---

# Diseños de Pantallas

## Pantalla Principal

Diseño o maqueta de la pantalla principal relacionada con la funcionalidad.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v8 (1).html](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html) — pantalla Devoluciones, ventana modal Carga masiva; escenarios "Archivo seleccionado" y "Validando archivo".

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
* Archivo: [Flujo Ejecutivo_v8 (1).html](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html) — pantalla Devoluciones, ventana modal Carga masiva: escenarios "Formato no válido", "Archivo mayor a 10 MB", "Archivo seleccionado" y "Validando archivo".

---

## Exportaciones

Ejemplo de salida esperada para archivos exportados (Excel, PDF, CSV, etc.).

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: No se define.

---

## Estado Sin Información

Diseño que se mostrará cuando no existan datos disponibles.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v8 (1).html](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html) — el rechazo de archivo vacío no tiene diseño en la maqueta; pendiente.

---

## Mensajes de Error y Validaciones

Diseño de mensajes de error, advertencias y validaciones del sistema.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v8 (1).html](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html) — mensajes de formato no válido y archivo mayor a 10 MB; textos finales sujetos a validación.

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

Mecanismo existente de carga masiva para lectura de archivo; sin llamadas externas en esta etapa. Contratos pendientes.

### Modelo de Datos

Archivo de carga (nombre, tamaño, formato, fecha, usuario) y filas leídas en memoria/almacenamiento temporal; sin persistir solicitudes hasta la confirmación.

### Seguridad

Reutilizar autenticación, perfilamiento y controles existentes (RNF-002); no se crean roles. La matriz de permisos para la carga masiva está pendiente.

### Supuestos

Una solicitud por renglón; el tope de 1000 no incluye el encabezado.

### Riesgos

Archivos grandes (hasta 1000 renglones × 36 columnas) pueden afectar el tiempo de validación; el prototipo simula 700 ms. Tiempos objetivo no definidos.
