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
| Resumen                     | Calendarizar recolección de unidad |
| Título de la Historia      | US008_26057_MX_Returns Module_Calendarizar recolección de unidad |
| Requerimiento Funcional     | CMP000-RF005 |
| Estimación                 | Pendiente; no definida en el backlog |
| Sprint                      | Pendiente; no definido |
| Nivel de Impacto de Negocio | Pendiente; no definido |

---

# Descripción

La historia captura fecha/hora de recolección, proveedor y patio, permite reprogramar y registra usuario, fecha/hora y valores anteriores/nuevos. Las dudas de negocio indican reprogramaciones ilimitadas y objetivo de recolección de dos días hábiles.

Dependencias: US007 debe confirmar proveedor y patio; solicitud/unidad activa; US009 envía el correo al proveedor al confirmarse la programación.

Análisis: propuesta para revisión; no aprobada. Definir ventanas/horarios, calendario hábil, aprobación, estatus, reglas de cancelación del pickup y contenido de notificación. El objetivo de dos días hábiles no define por sí mismo un bloqueo o alerta.

Trazabilidad: [backlog definitivo (Historias de usuario)](../Insumos/Backlog%20definitivo%20Remarketing%2003112026%20%281%29.xlsx); [definiciones de negocio MVP](../Insumos/MX%20Vehicles%20Returns%20Module%20%E2%80%93%20Validaci%C3%B3n%20de%20Definiciones%20de%20Negocio%20para%20MVP%20%281%29.docx); [respuestas a dudas](../Insumos/Remarketing%20Tool%20-%20Devoluciones%20-%20Dudas%20%281%29.docx); [prototipo](../Insumos/Flujo%20Ejecutivo_v5_2%201.html).

## Historia

**Como** Agente de EOL

**Quiero** programar o reprogramar la recolección de una unidad

**Para** coordinar la entrega del activo al patio con fecha, hora, proveedor y destino definidos.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL | Ejecuta o consulta la capacidad descrita en la historia, conforme a su perfil. |
| Sistema | Valida, persiste y presenta el resultado conforme a las reglas indicadas. |

---

# Criterios de Aceptación

## CA01

**Dado que** la unidad pertenece a una solicitud activa y tiene proveedor y patio confirmados

**Cuando** el Agente de EOL registra fecha y hora y confirma

**Entonces** se guarda la programación, se muestra confirmación y se registra usuario, fecha/hora y asignaciones.

---

## CA02

**Dado que** existe una programación previa

**Cuando** el usuario registra una reprogramación

**Entonces** se guardan fecha/hora nuevas y anteriores, usuario y fecha/hora del cambio; no se impone un máximo de reprogramaciones.

---

## CA03

**Dado que** la unidad no tiene proveedor o patio confirmado

**Cuando** el usuario intenta programar la recolección

**Entonces** el sistema no permite guardar la programación.

---

## CA04

**Dado que** se confirma una programación

**Cuando** el sistema completa el registro

**Entonces** se actualiza el estatus que corresponda según la transición aprobada y se dispara el envío de correo definido en US009.

---

# Fuera de Alcance

- Asignación de proveedor/patio (US007), envío/plantilla de correo (US009) y cancelación de la solicitud (US006).

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01 | Proveedor y patio requeridos | No se programa una recolección hasta confirmar proveedor y patio. |
| RN02 | Reprogramaciones | La cantidad de reprogramaciones es indefinida, según respuesta de negocio. |
| RN03 | Trazabilidad | Se registra usuario, fecha/hora de programación o reprogramación y valores anteriores/nuevos. |
| RN04 | SLA de recolección | La respuesta de dudas menciona objetivo de 2 días hábiles; punto inicial, calendario y tratamiento de incumplimiento pendientes. |
| RN05 | Estatus | La programación/reprogramación actualiza estatus; nombre y transiciones concretas pendientes. |
| RN06 | Fecha propuesta en maqueta | La pantalla indica días hábiles a partir de mañana y el prototipo calcula una fecha excluyendo fines de semana; armonizar esta propuesta con el objetivo de 2 días hábiles antes de aprobar la regla. |

---

# Diseños de Pantallas

## Pantalla Principal

Diseño o maqueta de la pantalla principal relacionada con la funcionalidad.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — Vista Detalle de Solicitud; la pantalla/modal para fecha y hora no está definida en el prototipo entregado.

---

## Vista de Detalle

Diseño o maqueta que muestra el detalle de la información.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — Vista Detalle de Solicitud, como referencia de seguimiento de la programación.

---

## Ventanas Modales

Representación de ventanas emergentes, confirmaciones o formularios secundarios.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — No se define modal de calendario; fecha y hora quedan pendientes de diseño.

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
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — No se definen mensajes visuales para conflictos de horario.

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

Mecanismo existente de notificaciones por correo para ejecución en US009; calendario de días hábiles y contratos pendientes.

### Modelo de Datos

Unidad, proveedor, patio, fecha/hora programada, reprogramaciones y bitácora de valores anterior/nuevo. Se reutilizan las entidades y repositorios del dominio de Remarketing; esquema definitivo pendiente.

### Seguridad

Reutilizar autenticación, perfilamiento y controles existentes de acceso a datos/documentos (RNF-002); no se crean roles. La matriz concreta de permisos para la operación está pendiente.

### Supuestos

Las fechas y horas se almacenan con el mecanismo de bitácora existente; no se agregan SLA técnicos sin aprobación.

### Riesgos

Ventanas, calendarios y transiciones sin definir pueden causar citas incompatibles; el límite de 2 días hábiles requiere punto de inicio acordado.