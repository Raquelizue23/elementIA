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
| Versión             | 1.1 |
| Fecha de Versión    | 2026-11-04 |
| Aprobado por         | Pendiente |
| Fecha de Aprobación | Pendiente |

## Historial de Cambios

| Versión | Motivo del Cambio | Realizado por | Fecha |
| -------- | ----------------- | ------------- | ----- |
| 1.0 | Generación inicial a partir del product backlog consolidado | user-story-analyst | 2026-10-22 |
| 1.1 | Alineación con backlog definitivo, respuestas de dudas, definiciones MVP y prototipo; pendientes visibles | user-story-analyst | 2026-11-04 |

---

# Historia de Usuario

| Campo                       | Valor |
| --------------------------- | ----- |
| Enlace Jira/Azure DevOps    | Pendiente |
| Resumen                     | Registrar confirmación de llegada a patio |
| Título de la Historia      | US011_26057_MX_Returns Module_Registrar confirmación de llegada a patio |
| Requerimiento Funcional     | CMP000-RF005 (vinculación funcional por confirmar) |
| Estimación                 | Pendiente; no definida en el backlog |
| Sprint                      | Pendiente; no definido |
| Nivel de Impacto de Negocio | Pendiente; no definido |

---

# Descripción

La historia del backlog definitivo requiere registrar fecha/hora, patio, observaciones opcionales y evidencias; al confirmar, actualiza el estado de unidad a “Recibida en Patio” y registra la transición en bitácora. El alcance funcional previo no tiene un RF separado para esta confirmación.

Dependencias: Solicitud/unidad existente y patio de recepción asignado. US012 requiere llegada confirmada antes de solicitar/relacionar la OT.

Análisis: propuesta para revisión; no aprobada. Confirmar RF asociado, quién registra la recepción, zona horaria, si se valida fecha frente a programación y evidencias obligatorias. La regla de una sola confirmación por unidad proviene del backlog definitivo.

Trazabilidad: [backlog definitivo (Historias de usuario)](../Insumos/Backlog%20definitivo%20Remarketing%2003112026%20%281%29.xlsx); [definiciones de negocio MVP](../Insumos/MX%20Vehicles%20Returns%20Module%20%E2%80%93%20Validaci%C3%B3n%20de%20Definiciones%20de%20Negocio%20para%20MVP%20%281%29.docx); [respuestas a dudas](../Insumos/Remarketing%20Tool%20-%20Devoluciones%20-%20Dudas%20%281%29.docx); [prototipo](../Insumos/Flujo%20Ejecutivo_v5_2%201.html).

## Historia

**Como** Agente de EOL

**Quiero** registrar la llegada de una unidad al patio de recepción

**Para** dar trazabilidad al ingreso del activo y habilitar las actividades posteriores del proceso.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL | Ejecuta o consulta la capacidad descrita en la historia, conforme a su perfil. |
| Sistema | Valida, persiste y presenta el resultado conforme a las reglas indicadas. |

---

# Criterios de Aceptación

## CA01

**Dado que** la unidad aún no tiene confirmación de llegada

**Cuando** el Agente de EOL registra fecha/hora, patio y observaciones opcionales y confirma

**Entonces** el sistema guarda el ingreso, actualiza el estado a “Recibida en Patio” y muestra confirmación.

---

## CA02

**Dado que** ya existe una confirmación de llegada para la unidad

**Cuando** el usuario intenta registrar otra

**Entonces** el sistema impide duplicar la confirmación.

---

## CA03

**Dado que** la confirmación se registra correctamente

**Cuando** el sistema persiste el movimiento

**Entonces** la bitácora guarda usuario, fecha/hora, estado anterior y nuevo estado; las evidencias adjuntas quedan asociadas.

---

## CA04

**Dado que** la información requerida está incompleta

**Cuando** el usuario confirma el registro

**Entonces** el sistema informa los campos faltantes y no registra una llegada incompleta.

---

# Fuera de Alcance

- Programar pickup, asignar proveedor/patio, generar o monitorear OT y cerrar la venta/subasta.

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01 | Una llegada por unidad | No se registra una segunda confirmación de llegada para la misma unidad. |
| RN02 | Estado de recepción | Al confirmar la llegada, la unidad cambia a “Recibida en Patio”. |
| RN03 | Datos de recepción | Se registra fecha, hora, patio receptor y observaciones opcionales; se permiten evidencias fotográficas/documentales. |
| RN04 | Prerequisito OT | La llegada confirmada a patio habilita la solicitud/relación de OT conforme a US012. |

---

# Diseños de Pantallas

## Pantalla Principal

Diseño o maqueta de la pantalla principal relacionada con la funcionalidad.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — No se muestra pantalla específica de llegada en el prototipo. Vista Detalle de Solicitud puede tomarse como referencia visual no aprobada.

---

## Vista de Detalle

Diseño o maqueta que muestra el detalle de la información.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — Vista Detalle de Solicitud como referencia visual, sin diseño específico de recepción.

---

## Ventanas Modales

Representación de ventanas emergentes, confirmaciones o formularios secundarios.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — No se define modal específico.

---

## Exportaciones

Ejemplo de salida esperada para archivos exportados (Excel, PDF, CSV, etc.).

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — No se define exportación específica.

---

## Estado Sin Información

Diseño que se mostrará cuando no existan datos disponibles.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — No se define estado sin información.

---

## Mensajes de Error y Validaciones

Diseño de mensajes de error, advertencias y validaciones del sistema.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — No se muestran errores de recepción en el prototipo.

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

Reutilizar los templates y la arquitectura existentes de Front-End y Back-End (RNF-001); detalle técnico pendiente.

### APIs e Integraciones

No se identifica integración externa específica para registrar llegada; se reutilizan persistencia y bitácora existentes.

### Modelo de Datos

Unidad, solicitud, patio receptor, fecha/hora de llegada, observaciones, evidencias y transición de estado. Se reutilizan las entidades y repositorios del dominio de Remarketing; esquema definitivo pendiente.

### Seguridad

Reutilizar autenticación, perfilamiento y controles existentes de acceso a datos/documentos (RNF-002); no se crean roles. La matriz concreta de permisos para la operación está pendiente.

### Supuestos

La llegada es registrada por un usuario de Agente EOL; catálogo de usuarios/perfiles existente.

### Riesgos

El RF, actor operativo y reglas de consistencia temporal con la cita no están definidos en el alcance funcional anterior.