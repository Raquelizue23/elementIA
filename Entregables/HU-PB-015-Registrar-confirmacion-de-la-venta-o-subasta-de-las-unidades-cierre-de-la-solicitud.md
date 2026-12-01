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
| Resumen                     | Registrar confirmación de la venta o subasta de las unidades (cierre de la solicitud) |
| Título de la Historia      | US015_26057_MX_Returns Module_Registrar confirmación de la venta o subasta de las unidades (cierre de la solicitud) |
| Requerimiento Funcional     | CMP000-RF009 |
| Estimación                 | Pendiente; no definida en el backlog |
| Sprint                      | Pendiente; no definido |
| Nivel de Impacto de Negocio | Pendiente; no definido |

---

# Descripción

El backlog definitivo define tipo (venta/subasta), fecha, importe, comprador/adjudicatario, referencia y observaciones; el importe debe ser mayor que cero. La unidad se marca Vendida/Subastada y la solicitud se cierra cuando todas sus unidades alcanzan estado final. La respuesta de dudas también solicita notificar al cliente cuando se venda el activo.

Dependencias: US014 para paso al canal comercial y US013 para la OT cerrada; la solicitud y unidades asociadas deben existir.

Análisis: propuesta para revisión; no aprobada. Definir evidencia requerida, datos obligatorios por venta/subasta, estado final para excepciones, destinatario y plantilla de aviso al cliente. El objetivo de ciclo completo de 45 días naturales no establece fecha inicial, cálculo ni tratamiento de demora.

Trazabilidad: [backlog definitivo (Historias de usuario)](../Insumos/Backlog%20definitivo%20Remarketing%2003112026%20%281%29.xlsx); [definiciones de negocio MVP](../Insumos/MX%20Vehicles%20Returns%20Module%20%E2%80%93%20Validaci%C3%B3n%20de%20Definiciones%20de%20Negocio%20para%20MVP%20%281%29.docx); [respuestas a dudas](../Insumos/Remarketing%20Tool%20-%20Devoluciones%20-%20Dudas%20%281%29.docx); [prototipo](../Insumos/Flujo%20Ejecutivo_v5_2%201.html).

## Historia

**Como** Agente de EOL

**Quiero** registrar la venta o adjudicación de una unidad y cerrar su solicitud cuando corresponda

**Para** completar el ciclo de devolución con los datos y la evidencia del resultado comercial.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL | Ejecuta o consulta la capacidad descrita en la historia, conforme a su perfil. |
| Sistema | Valida, persiste y presenta el resultado conforme a las reglas indicadas. |

---

# Criterios de Aceptación

## CA01

**Dado que** la unidad completó los procesos operativos previos

**Cuando** el Agente de EOL registra venta o subasta con fecha, importe, comprador/adjudicatario y folio si aplica

**Entonces** el sistema valida que el importe sea mayor que cero, guarda observaciones/evidencias y actualiza la unidad a “Vendida” o “Subastada”.

---

## CA02

**Dado que** se registra el cierre comercial de una unidad

**Cuando** el sistema persiste la operación

**Entonces** la bitácora registra usuario, fecha/hora, estado anterior/nuevo e importe.

---

## CA03

**Dado que** no todas las unidades de la solicitud tienen estado final de venta/subasta

**Cuando** se confirma una unidad

**Entonces** se cierra esa unidad, pero la solicitud permanece abierta.

---

## CA04

**Dado que** todas las unidades asociadas tienen estado final

**Cuando** se registra la última confirmación

**Entonces** el sistema cierra la solicitud y guarda su fecha de cierre.

---

## CA05

**Dado que** se registra una venta del activo

**Cuando** se confirma el cierre

**Entonces** se notifica al cliente con precio, fecha de ingreso, fecha de venta y, cuando aplique, renta complementaria, penalidad por terminación anticipada, kilometraje y condiciones de retorno; destinatario/plantilla pendientes.

---

# Fuera de Alcance

- Registrar el paso inicial al canal comercial (US014), completar OT/baja de placas (US012/US013), determinar reglas de venta/subasta y calcular cargos no definidos.

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01 | Datos de cierre | Se identifica Venta/Subasta y se registran fecha de venta/adjudicación, importe, comprador/adjudicatario, referencia si aplica y observaciones. |
| RN02 | Importe positivo | El importe de venta debe ser mayor que cero. |
| RN03 | Estado de unidad | La confirmación comercial actualiza la unidad a “Vendida” o “Subastada”. |
| RN04 | Cierre de solicitud | La solicitud solo se cierra cuando todas sus unidades están en estado final de venta o subasta. |
| RN05 | Notificación de venta | La respuesta de dudas pide notificar al cliente con datos de venta/ingreso y cargos/condiciones aplicables; plantilla y destinatario pendientes. |
| RN06 | Ciclo comercial | Se menciona un objetivo de 45 días naturales para ciclo de venta completo; inicio, fin y consecuencias no están definidos. |

---

# Diseños de Pantallas

## Pantalla Principal

Diseño o maqueta de la pantalla principal relacionada con la funcionalidad.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — No se presenta pantalla de cierre comercial en el prototipo. La Vista Detalle de Solicitud es referencia pendiente de diseño.

---

## Vista de Detalle

Diseño o maqueta que muestra el detalle de la información.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — Vista Detalle de Solicitud como referencia visual; no se muestra captura de cierre comercial.

---

## Ventanas Modales

Representación de ventanas emergentes, confirmaciones o formularios secundarios.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — No se define modal de cierre.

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
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — No se define estado sin unidades para cerrar.

---

## Mensajes de Error y Validaciones

Diseño de mensajes de error, advertencias y validaciones del sistema.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — El backlog exige validar importe positivo; diseño de error no definido.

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

Mecanismo existente de correo para aviso al cliente, si se confirma; contrato de destinatario/plantilla no definido.

### Modelo de Datos

Solicitud, unidad, disposición, fecha, importe, comprador/adjudicatario, folio, evidencia, cierre y bitácora. Se reutilizan las entidades y repositorios del dominio de Remarketing; esquema definitivo pendiente.

### Seguridad

Reutilizar autenticación, perfilamiento y controles existentes de acceso a datos/documentos (RNF-002); no se crean roles. La matriz concreta de permisos para la operación está pendiente.

### Supuestos

El estado final de cada unidad depende del tipo de operación y la solicitud cierra solo al completarse todas las unidades.

### Riesgos

Falta información sobre aviso al cliente, evidencia, ventas/subastas parciales y métrica de 45 días; no calcular cargos ni cerrar incompletamente.