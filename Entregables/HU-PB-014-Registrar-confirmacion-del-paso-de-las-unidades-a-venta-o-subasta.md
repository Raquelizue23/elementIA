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
| Resumen                     | Registrar confirmación del paso de las unidades a venta o subasta |
| Título de la Historia      | US014_26057_MX_Returns Module_Registrar confirmación del paso de las unidades a venta o subasta |
| Requerimiento Funcional     | CMP000-RF009 (vinculación funcional por confirmar) |
| Estimación                 | Pendiente; no definida en el backlog |
| Sprint                      | Pendiente; no definido |
| Nivel de Impacto de Negocio | Pendiente; no definido |

---

# Descripción

El backlog definitivo solicita fecha/hora del movimiento, tipo de disposición (venta o subasta), observaciones opcionales y actualización del estado a “En Proceso de Venta o Subasta”, con bitácora. La regla de destino por tipo de activo/proveedor se compartirá por negocio y no está definida.

Dependencias: Llegada a patio (US011), OT relacionada y baja de placas finalizada conforme a US012/US013.

Análisis: propuesta para revisión; no aprobada. Definir reglas que determinan venta vs subasta, estatus previos que habilitan el paso, quién registra el evento y RF aplicable. La respuesta de dudas dice que las reglas se compartirán por tipo de activo y proveedor.

Trazabilidad: [backlog definitivo (Historias de usuario)](../Insumos/Backlog%20definitivo%20Remarketing%2003112026%20%281%29.xlsx); [definiciones de negocio MVP](../Insumos/MX%20Vehicles%20Returns%20Module%20%E2%80%93%20Validaci%C3%B3n%20de%20Definiciones%20de%20Negocio%20para%20MVP%20%281%29.docx); [respuestas a dudas](../Insumos/Remarketing%20Tool%20-%20Devoluciones%20-%20Dudas%20%281%29.docx); [prototipo](../Insumos/Flujo%20Ejecutivo_v5_2%201.html).

## Historia

**Como** Agente de EOL

**Quiero** registrar que una unidad pasa al proceso de venta o subasta

**Para** dar seguimiento al destino comercial de cada unidad.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL | Ejecuta o consulta la capacidad descrita en la historia, conforme a su perfil. |
| Sistema | Valida, persiste y presenta el resultado conforme a las reglas indicadas. |

---

# Criterios de Aceptación

## CA01

**Dado que** la unidad completó los pasos previos requeridos

**Cuando** el Agente de EOL registra fecha/hora y selecciona venta o subasta

**Entonces** el sistema guarda la confirmación y cambia el estado a “En Proceso de Venta o Subasta”.

---

## CA02

**Dado que** la unidad no cumple los pasos previos aprobados

**Cuando** el usuario intenta registrar el paso

**Entonces** el sistema impide la transición e informa el requisito incumplido.

---

## CA03

**Dado que** se confirma el paso a venta/subasta

**Cuando** el sistema persiste el movimiento

**Entonces** registra usuario, fecha/hora, estado anterior y nuevo estado, y conserva observaciones opcionales.

---

## CA04

**Dado que** se evalúa el destino comercial de una unidad

**Cuando** no existe regla aprobada para su tipo de activo/proveedor

**Entonces** el sistema no selecciona automáticamente venta o subasta; negocio debe definir la regla.

---

# Fuera de Alcance

- Capturar la venta/adjudicación e importe y cerrar solicitud (US015); definir o administrar reglas de disposición.

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01 | Destino comercial | La disposición puede ser Venta o Subasta; reglas por tipo de activo/proveedor pendientes de entrega por negocio. |
| RN02 | Estado al confirmar | Al registrar el paso, la unidad queda en “En Proceso de Venta o Subasta”. |
| RN03 | Trazabilidad | Se guarda usuario, fecha/hora, estado anterior y nuevo estado; observaciones son opcionales. |
| RN04 | Prerequisitos | La venta requiere que hayan concluido los pasos operativos previos; la lista de estados/habilitación exacta debe aprobarse. |

---

# Diseños de Pantallas

## Pantalla Principal

Diseño o maqueta de la pantalla principal relacionada con la funcionalidad.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — No se representa pantalla específica de venta/subasta en el prototipo. Detalle de Solicitud es referencia pendiente de diseño.

---

## Vista de Detalle

Diseño o maqueta que muestra el detalle de la información.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — Vista Detalle de Solicitud como referencia visual; no se define sección de disposición.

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
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — Mensajes de transición no definidos en el prototipo.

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

No se identifica integración de venta/subasta en las fuentes; contrato y automatización pendientes.

### Modelo de Datos

Unidad, tipo de disposición, fecha/hora, observación, estado y movimiento de bitácora. Se reutilizan las entidades y repositorios del dominio de Remarketing; esquema definitivo pendiente.

### Seguridad

Reutilizar autenticación, perfilamiento y controles existentes de acceso a datos/documentos (RNF-002); no se crean roles. La matriz concreta de permisos para la operación está pendiente.

### Supuestos

La selección es registrada por Agente de EOL; no se decide automáticamente venta/subasta sin reglas aprobadas.

### Riesgos

Faltan reglas de disposición y estados previos; no establecerlas podría enviar la unidad al canal comercial incorrecto.