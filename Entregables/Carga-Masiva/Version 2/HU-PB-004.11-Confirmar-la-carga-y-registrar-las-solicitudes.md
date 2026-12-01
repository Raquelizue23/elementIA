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
| Resumen                     | Confirmar la carga y registrar las solicitudes de devolución del archivo |
| Título de la Historia      | US004.11_26057_MX_Returns Module_Confirmar la carga y registrar las solicitudes de devolución del archivo |
| Requerimiento Funcional     | CMP000-RF002 |
| Estimación                 | Pendiente; no definida en el backlog |
| Sprint                      | Pendiente; no definido |
| Nivel de Impacto de Negocio | Pendiente; no definido |

---

# Descripción

Cuando todos los renglones son válidos, el sistema registra **una solicitud por renglón**, equivalente a la que generaría el formulario individual (HU-PB-003), incluido su folio.

**Hechos confirmados:** el usuario confirma la carga después de la validación y antes de proceder (backlog consolidado RN-004; HU-PB-004 CA04); se registran todas las solicitudes del archivo o ninguna (backlog definitivo); límite de 1000.

**Propuestas del prototipo v8 / HU-PB-003 (no aprobadas):** folio con prefijo "E" (entrega directa) o "R" (recolección) más correlativo; mensaje de éxito "Archivo cargado correctamente. Se validaron y registraron N devolución(es) de <archivo>."; botón "Cerrar".

**Contradicción detectada:** el prototipo v8 valida y registra en un solo paso al seleccionar "Cargar archivo", sin pantalla de confirmación; el backlog consolidado y HU-PB-004 exigen confirmación explícita. Esta HU incluye la confirmación como propuesta; falta decidir si el diseño del prototipo se ajusta.

**Pendientes:**
- Revalidación al confirmar: entre la validación y la confirmación un VIN puede dejar de ser elegible.
- Orden y asignación de folios (se propone el orden del archivo) y estatus inicial de la solicitud (según HU-PB-003/HU-PB-001).
- Si la carga masiva debe quedar identificada en la solicitud (origen "carga masiva") y en bitácora.
- Comportamiento ante falla técnica durante el registro (se propone no registrar ninguna).
- Notificaciones a usuarios o proveedores posteriores al registro.

**Dependencias:** HU-PB-003 (reglas y estructura de la solicitud); HU-PB-004.02 a HU-PB-004.10; HU-PB-001 (listado, para ver las solicitudes creadas).

**Estado de la propuesta:** HU propuesta para revisión del analista; no aprobada ni validada mientras existan los pendientes indicados. Subdivide el alcance de HU-PB-004 sin modificarlo.

Trazabilidad: [backlog definitivo (Historias de usuario)](../../Insumos/Backlog%20definitivo%20Remarketing%2003112026%20%281%29.xlsx); [definiciones de negocio MVP (sesión de validación)](../../Insumos/MX%20Vehicles%20Returns%20Module%20–%20Validación%20de%20Definiciones%20de%20Negocio%20para%20MVP%20%281%29.docx); [respuestas a dudas](../../Insumos/Remarketing%20Tool%20-%20Devoluciones%20-%20Dudas%20%281%29.docx); [prototipo Flujo Ejecutivo_v8 (pantallas Registro de unidad y Devoluciones/Carga masiva)](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html); [HU-PB-003](../HU-PB-003-Registrar-solicitud-de-devolucion-de-unidad.md); [HU-PB-004 (original, sin modificar)](../HU-PB-004-Registrar-masivamente-solicitudes-de-devolucion-de-unidades.md); [propuesta de layout](../../Area%20de%20Trabajo/Propuesta%20de%20Layout%20-%20Carga%20Masiva%20de%20Solicitudes.md).

## Historia

**Como** Agente de EOL

**Quiero** confirmar la carga de un archivo sin errores y que el sistema registre una solicitud por cada renglón

**Para** tener en una sola operación las mismas solicitudes que habría creado una por una con el formulario individual.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL | Prepara y carga el archivo; corrige y vuelve a cargar cuando el sistema reporta errores; confirma la carga, conforme a su perfil. |
| Sistema | Valida el archivo y cada renglón con las mismas reglas del registro individual, reporta errores y registra las solicitudes solo si todo el archivo es válido. |

---

# Criterios de Aceptación

## CA01 — Confirmación previa al registro [PROPUESTA]

**Dado que** el archivo pasó todas las validaciones sin errores

**Cuando** el sistema termina la validación

**Entonces** el sistema informa cuántas solicitudes se registrarán y solicita al Agente de EOL confirmar la carga antes de registrarlas. [Confirmación exigida por backlog consolidado RN-004 y HU-PB-004; el prototipo no la muestra.]

---

## CA02 — Registro de todas las solicitudes

**Dado que** el Agente de EOL confirma la carga de un archivo válido

**Cuando** el sistema procesa la confirmación

**Entonces** el sistema registra una solicitud por cada renglón del archivo, con los mismos datos, reglas y estructura que una solicitud individual, y no excede el límite de 1000.

---

## CA03 — Folio por solicitud [PROPUESTA]

**Dado que** el sistema registra las solicitudes del archivo

**Cuando** genera el folio de cada una

**Entonces** cada solicitud recibe su folio con prefijo "E" si el tipo de ingreso es Entrega directa o "R" si es Recolección, seguido del correlativo. [Regla del prototipo y HU-PB-003; pendiente de validar.]

---

## CA04 — Resultado de la carga

**Dado que** el registro de las solicitudes terminó correctamente

**Cuando** el sistema muestra el resultado

**Entonces** el sistema informa "Archivo cargado correctamente" con el número de solicitudes registradas y el nombre del archivo, y permite cerrar la ventana. [Texto del prototipo; final por validar.]

---

## CA05 — Solicitudes visibles en el listado

**Dado que** las solicitudes fueron registradas por carga masiva

**Cuando** el Agente de EOL consulta el listado de Devoluciones

**Entonces** las solicitudes creadas aparecen igual que las creadas de forma individual.

---

## CA06 — Cancelar en la confirmación

**Dado que** el sistema solicita confirmar la carga

**Cuando** el Agente de EOL cancela

**Entonces** el sistema no registra ninguna solicitud y permite cargar otro archivo.

---

## CA07 — Falla durante el registro

**Dado que** ocurre un error técnico mientras se registran las solicitudes

**Cuando** el sistema no puede completar el registro

**Entonces** el sistema no deja registros parciales (se registran todas o ninguna) e informa que la carga no se completó. [Comportamiento propuesto; pendiente de validar.]

---

## CA08 — Cambio de elegibilidad entre validación y confirmación [PENDIENTE]

**Dado que** un VIN dejó de ser elegible después de la validación y antes de la confirmación

**Cuando** el Agente de EOL confirma la carga

**Entonces** el sistema aplica la regla definida por negocio para este caso (por ejemplo, revalidar y rechazar toda la carga). [Decisión pendiente.]

---

# Fuera de Alcance

- Modificación posterior de las solicitudes registradas (HU-PB-006).
- Validación de contenido por renglón (HU-PB-004.03 a HU-PB-004.09).
- Confirmación de proveedor, calendarización y envío de correo (HU-PB-007 a HU-PB-009).
- Carga parcial de renglones válidos.
- Registro individual de una solicitud (HU-PB-003); integración con Xcelerate y registro por el cliente (fuera del primer alcance según la sesión de definiciones MVP).

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01 | Confirmación del usuario | La carga se registra solo después de que el usuario confirma. Confirmado en backlog consolidado RN-004 y HU-PB-004; el prototipo no lo muestra. |
| RN02 | Atomicidad | Se registran todas las solicitudes del archivo o ninguna. Confirmado. |
| RN03 | Paridad con el registro individual | Cada renglón genera una solicitud equivalente a la individual (mismos datos, reglas, folio y estatus inicial). |
| RN04 | Folio | Prefijo "E" (entrega directa) o "R" (recolección) más correlativo. PROPUESTA del prototipo/HU-PB-003; pendiente. |
| RN05 | Límite de carga | Máximo 1000 solicitudes por archivo. Confirmado. |
| RN06 | Revalidación al confirmar | Pendiente de decisión. |

---

# Diseños de Pantallas

## Pantalla Principal

Diseño o maqueta de la pantalla principal relacionada con la funcionalidad.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v8 (1).html](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html) — pantalla Devoluciones, ventana modal Carga masiva; escenarios "Carga exitosa" y "Archivo seleccionado".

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
* Archivo: [Flujo Ejecutivo_v8 (1).html](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html) — pantalla Devoluciones, ventana modal Carga masiva: escenario "Carga exitosa" ("Archivo cargado correctamente"). La pantalla de confirmación previa al registro no existe en el prototipo.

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
* Archivo: No se define.

---

## Mensajes de Error y Validaciones

Diseño de mensajes de error, advertencias y validaciones del sistema.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: No se define para esta historia.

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

Mecanismo existente de carga masiva; registro transaccional de hasta 1000 solicitudes y generación de folios. Contratos pendientes.

### Modelo de Datos

Solicitudes (HU-PB-003) y, en su caso, referencia al archivo/lote de origen; esquema pendiente.

### Seguridad

Reutilizar autenticación, perfilamiento y controles existentes (RNF-002); no se crean roles. La matriz de permisos para la carga masiva está pendiente.

### Supuestos

Una transacción por archivo; folios correlativos por orden de renglón.

### Riesgos

Registro transaccional de 1000 solicitudes puede bloquear la generación de folios de otros usuarios; la elegibilidad puede cambiar entre validar y confirmar.
