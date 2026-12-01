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
| Resumen                     | Validar el tipo de ingreso, la recolección y los contactos de cada renglón |
| Título de la Historia      | US004.08_26057_MX_Returns Module_Validar el tipo de ingreso, la recolección y los contactos de cada renglón |
| Requerimiento Funcional     | CMP000-RF002 |
| Estimación                 | Pendiente; no definida en el backlog |
| Sprint                      | Pendiente; no definido |
| Nivel de Impacto de Negocio | Pendiente; no definido |

---

# Descripción

Equivale a la sección 6 "Ingreso" del formulario v8.

**Columnas involucradas (propuesta de layout):** Tipo de ingreso; Fecha de recolección; Horario de recolección; Contacto 1, 2 y 3 (Nombre, Teléfono, Correo).

**Hechos confirmados:** se debe registrar si es entrega directa o recolección; para recolección, fecha, horario y contacto con nombre y teléfono (HU-PB-003 / US003 AC023-AC024; respuestas a dudas, punto 3).

**Propuestas del prototipo v8 (no aprobadas):** fecha de recolección a partir de mañana y de lunes a viernes ("La fecha debe ser a partir de mañana.", "Elige un día entre lunes y viernes."); horarios 8:00 a 10:00 am, 10:00 a 12:00 pm, 12:00 a 2:00 pm y 2:00 a 4:00 pm; hasta 3 contactos con teléfono de 10 dígitos y correo opcional con formato válido; contacto 2 y 3 opcionales pero, si se capturan, requieren nombre y teléfono.

**Contradicciones / pendientes:**
- Las respuestas a dudas indican contacto (persona y teléfono) como obligatorio en general; el formulario v8 solo lo solicita en Recolección. Decidir si en Entrega directa se exige contacto.
- Formato de fecha en el archivo (se propone AAAA-MM-DD) y manejo de días festivos.
- Fecha "a partir de mañana" se evalúa respecto de la fecha de validación o de la fecha de confirmación (pueden diferir).
- Prefijo del folio según el tipo de ingreso (ver HU-PB-004.11).

**Dependencias:** HU-PB-003.

**Estado de la propuesta:** HU propuesta para revisión del analista; no aprobada ni validada mientras existan los pendientes indicados. Subdivide el alcance de HU-PB-004 sin modificarlo.

Trazabilidad: [backlog definitivo (Historias de usuario)](../../Insumos/Backlog%20definitivo%20Remarketing%2003112026%20%281%29.xlsx); [definiciones de negocio MVP (sesión de validación)](../../Insumos/MX%20Vehicles%20Returns%20Module%20–%20Validación%20de%20Definiciones%20de%20Negocio%20para%20MVP%20%281%29.docx); [respuestas a dudas](../../Insumos/Remarketing%20Tool%20-%20Devoluciones%20-%20Dudas%20%281%29.docx); [prototipo Flujo Ejecutivo_v8 (pantallas Registro de unidad y Devoluciones/Carga masiva)](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html); [HU-PB-003](../HU-PB-003-Registrar-solicitud-de-devolucion-de-unidad.md); [HU-PB-004 (original, sin modificar)](../HU-PB-004-Registrar-masivamente-solicitudes-de-devolucion-de-unidades.md); [propuesta de layout](../../Area%20de%20Trabajo/Propuesta%20de%20Layout%20-%20Carga%20Masiva%20de%20Solicitudes.md).

## Historia

**Como** Agente de EOL

**Quiero** que el sistema valide el tipo de ingreso y, para recolección, la fecha, el horario y los contactos de cada renglón

**Para** registrar solicitudes cuya entrega directa o recolección pueda coordinarse sin información incompleta.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL | Prepara y carga el archivo; corrige y vuelve a cargar cuando el sistema reporta errores; confirma la carga, conforme a su perfil. |
| Sistema | Valida el archivo y cada renglón con las mismas reglas del registro individual, reporta errores y registra las solicitudes solo si todo el archivo es válido. |

---

# Criterios de Aceptación

## CA01 — Tipo de ingreso obligatorio

**Dado que** el renglón no indica tipo de ingreso o su valor no es Entrega directa ni Recolección

**Cuando** el sistema valida el renglón

**Entonces** el sistema reporta el error "Selecciona el tipo de ingreso." (texto equivalente; final por validar) con línea y columna.

---

## CA02 — Fecha de recolección válida [PROPUESTA]

**Dado que** el tipo de ingreso es Recolección y la fecha está vacía, es anterior a mañana o cae en sábado o domingo

**Cuando** el sistema valida el renglón

**Entonces** el sistema reporta el error correspondiente ("Selecciona la fecha de recolección.", "La fecha debe ser a partir de mañana." o "Elige un día entre lunes y viernes.") en la columna Fecha de recolección. [Reglas de fecha: PROPUESTA del prototipo, pendiente de validar.]

---

## CA03 — Horario de recolección

**Dado que** el tipo de ingreso es Recolección y el horario está vacío o no es uno de los horarios del catálogo

**Cuando** el sistema valida el renglón

**Entonces** el sistema reporta el error "Selecciona un horario." (texto equivalente) en la columna Horario de recolección.

---

## CA04 — Contacto principal obligatorio

**Dado que** el tipo de ingreso es Recolección y falta el nombre del contacto 1 o su teléfono, o el teléfono no tiene 10 dígitos

**Cuando** el sistema valida el renglón

**Entonces** el sistema reporta el error por cada dato faltante o inválido ("Captura el nombre del contacto.", "Captura el teléfono.", "El teléfono debe tener 10 dígitos."), con línea y columna.

---

## CA05 — Contactos adicionales [PROPUESTA]

**Dado que** el renglón captura algún dato del contacto 2 o del contacto 3

**Cuando** el sistema valida el renglón

**Entonces** el sistema exige nombre y teléfono de 10 dígitos de ese contacto y valida el formato del correo si se captura; admite como máximo 3 contactos.

---

## CA06 — Correo de contacto con formato inválido

**Dado que** el correo de un contacto está capturado y no tiene formato válido

**Cuando** el sistema valida el renglón

**Entonces** el sistema reporta el error "Revisa el formato del correo." (texto equivalente) en la columna de ese contacto.

---

## CA07 — Entrega directa

**Dado que** el tipo de ingreso es Entrega directa

**Cuando** el sistema valida el renglón

**Entonces** el sistema no exige fecha, horario ni contactos de recolección. [Pendiente: si se exige al menos un contacto, según las respuestas a dudas.]

---

# Fuera de Alcance

- Programación, calendarización y asignación de proveedor o patio (HU-PB-007, HU-PB-008).
- Envío de correo al proveedor (HU-PB-009).
- Generación del folio (HU-PB-004.11).
- Registro individual de una solicitud (HU-PB-003); integración con Xcelerate y registro por el cliente (fuera del primer alcance según la sesión de definiciones MVP).

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01 | Tipo de ingreso obligatorio | Entrega directa o Recolección. Confirmado. |
| RN02 | Datos de recolección | Fecha, horario y contacto con nombre y teléfono son obligatorios para Recolección. Confirmado. |
| RN03 | Fecha de recolección | A partir de mañana y de lunes a viernes. PROPUESTA del prototipo, pendiente de validar. |
| RN04 | Horarios | Cuatro franjas definidas en el prototipo; catálogo oficial pendiente. |
| RN05 | Contactos | Máximo 3; teléfono de 10 dígitos; correo opcional con formato válido. PROPUESTA del prototipo, pendiente de validar. |
| RN06 | Contacto en entrega directa | Contradicción entre respuestas a dudas y formulario v8. Pendiente. |

---

# Diseños de Pantallas

## Pantalla Principal

Diseño o maqueta de la pantalla principal relacionada con la funcionalidad.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v8 (1).html](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html) — pantalla Registro de unidad (crear solicitud), sección 6 "Ingreso" como referencia de reglas.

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
* Archivo: [Flujo Ejecutivo_v8 (1).html](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html) — Registro de unidad (crear solicitud): escenario "Recolección · contactos y daños".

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
* Archivo: [Flujo Ejecutivo_v8 (1).html](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html) — Registro de unidad (crear solicitud): mensajes de fecha, horario y contacto; el reporte por renglón se describe en HU-PB-004.10.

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

Catálogo de horarios; calendario de días hábiles/festivos si se define. Contratos pendientes.

### Modelo de Datos

Archivo de carga, filas, errores por renglón/columna y solicitudes; esquema pendiente. Se reutilizan las entidades del registro individual (HU-PB-003).

### Seguridad

Reutilizar autenticación, perfilamiento y controles existentes (RNF-002); no se crean roles. La matriz de permisos para la carga masiva está pendiente.

### Supuestos

Cada renglón del archivo equivale a una solicitud individual de devolución (una unidad/VIN por solicitud).

### Riesgos

Una fecha válida al momento de validar puede dejar de serlo al confirmar si hay demora; sin definición de zona horaria/día hábil habrá rechazos inconsistentes con el formulario.
