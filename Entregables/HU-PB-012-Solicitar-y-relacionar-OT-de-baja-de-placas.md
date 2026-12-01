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
| Resumen                     | Solicitar y relacionar OT de baja de placas |
| Título de la Historia      | US012_26057_MX_Returns Module_Solicitar y relacionar OT de baja de placas |
| Requerimiento Funcional     | CMP000-RF007 |
| Estimación                 | Pendiente; no definida en el backlog |
| Sprint                      | Pendiente; no definido |
| Nivel de Impacto de Negocio | Pendiente; no definido |

---

# Descripción

El backlog definitivo permite solicitar creación de OT, capturar el ID cuando el proveedor la genera y relacionarla con la solicitud. La respuesta de dudas sitúa la generación al llegar la unidad al patio. El alcance funcional menciona API de Collateral, pero R07 del backlog y la historia contemplan captura manual/sin API; debe resolverse la diferencia.

Dependencias: US011 (llegada confirmada a patio), unidad y proveedor asignados; sistema Collateral o proveedor responsable, según decisión pendiente.

Análisis: propuesta para revisión; no aprobada. Resolver si el MVP solicita OT por API Collateral o si el agente registra manualmente el número consultado en Collateral/proveedor; decidir solicitante, datos, respuesta, fallos/reintentos y excepción para OT creada por proveedor. La baja de placas no puede omitirse para habilitar venta según respuesta de dudas.

Trazabilidad: [backlog definitivo (Historias de usuario)](../Insumos/Backlog%20definitivo%20Remarketing%2003112026%20%281%29.xlsx); [definiciones de negocio MVP](../Insumos/MX%20Vehicles%20Returns%20Module%20%E2%80%93%20Validaci%C3%B3n%20de%20Definiciones%20de%20Negocio%20para%20MVP%20%281%29.docx); [respuestas a dudas](../Insumos/Remarketing%20Tool%20-%20Devoluciones%20-%20Dudas%20%281%29.docx); [prototipo](../Insumos/Flujo%20Ejecutivo_v5_2%201.html).

## Historia

**Como** Agente de EOL

**Quiero** solicitar la OT de baja de placas de una unidad o relacionar el identificador generado

**Para** trazar la baja de placas requerida en el flujo de devolución.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL | Ejecuta o consulta la capacidad descrita en la historia, conforme a su perfil. |
| Sistema | Valida, persiste y presenta el resultado conforme a las reglas indicadas. |

---

# Criterios de Aceptación

## CA01

**Dado que** la unidad tiene llegada confirmada a patio

**Cuando** el Agente de EOL solicita una OT

**Entonces** el sistema registra la solicitud de OT y su fecha/hora; la interacción con Collateral se ejecuta conforme al mecanismo que se apruebe.

---

## CA02

**Dado que** un proveedor generó una OT y el usuario captura su identificador

**Cuando** el sistema valida la asociación

**Entonces** relaciona la OT con la solicitud/unidad si no está asociada a otra unidad activa.

---

## CA03

**Dado que** la unidad no tiene llegada confirmada

**Cuando** el usuario intenta solicitar o relacionar una OT

**Entonces** el sistema impide avanzar y explica que la llegada a patio es prerrequisito.

---

## CA04

**Dado que** se registra una solicitud o relación de OT

**Cuando** el sistema persiste el evento

**Entonces** se registran usuario solicitante/registrador y fechas de solicitud/asociación disponibles.

---

# Fuera de Alcance

- Monitoreo de estatus/cierre de OT (US013), ejecución del trámite de baja y gestión de pagos/comprobación dentro de Collateral.

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01 | Prerrequisito de llegada | La solicitud de creación de OT se permite solo después de confirmar llegada a patio. |
| RN02 | Unicidad de OT | Una OT de baja de placas solo se relaciona con una unidad activa dentro del proceso. |
| RN03 | Trazabilidad | Se guardan fecha/hora de solicitud y asociación, así como el usuario que solicita y el que registra la OT. |
| RN04 | Baja requerida para venta | La respuesta de dudas indica que la baja de placas es obligatoria para la venta; no se define excepción para continuar sin ella. |
| RN05 | Mecanismo de OT | API Collateral (alcance funcional) contradice captura manual consultada en Collateral (R07/backlog); decisión pendiente. |
| RN06 | Longitud del identificador | La maqueta muestra un máximo de 10 caracteres para el número de OT; validar formato y longitud con Collateral/proveedor antes de fijarlos. |

---

# Diseños de Pantallas

## Pantalla Principal

Diseño o maqueta de la pantalla principal relacionada con la funcionalidad.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — No se muestra formulario de OT aprobado en el prototipo. Vista Detalle de Solicitud puede servir como referencia, pendiente diseño de captura/solicitud.

---

## Vista de Detalle

Diseño o maqueta que muestra el detalle de la información.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — Vista Detalle de Solicitud como referencia, sin sección OT aprobada.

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
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — No se define estado sin OT.

---

## Mensajes de Error y Validaciones

Diseño de mensajes de error, advertencias y validaciones del sistema.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — Errores de Collateral/duplicidad no están diseñados.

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

Servicio de Collateral para crear OT indicado por el alcance funcional, en conflicto con registro manual de R07; contratos, seguridad y errores pendientes.

### Modelo de Datos

Solicitud, unidad, identificador único de OT, fechas/usuarios de solicitud y asociación, respuesta de Collateral y estado. Se reutilizan las entidades y repositorios del dominio de Remarketing; esquema definitivo pendiente.

### Seguridad

Reutilizar autenticación, perfilamiento y controles existentes de acceso a datos/documentos (RNF-002); no se crean roles. La matriz concreta de permisos para la operación está pendiente.

### Supuestos

La baja de placas se requiere antes de venta; no se presupone que una falla de API habilite una vía manual.

### Riesgos

La decisión API vs captura manual es bloqueante; falta aclarar quién crea OT, estados del trámite y tratamiento de fallos.