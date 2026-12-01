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
| Versión             | 2.0 (propuesta para revisión) |
| Fecha de Versión    | 2026-11-20 |
| Aprobado por         | Pendiente de aprobación |
| Fecha de Aprobación | Pendiente |

## Historial de Cambios

| Versión | Motivo del Cambio | Realizado por | Fecha |
| -------- | ----------------- | ------------- | ----- |
| 1.0 | Creación inicial de la historia de usuario. | user-story-analyst | 2026-11-18 |
| 2.0 | Actualización de criterios, estados y referencias de pantalla con el prototipo Flujo Ejecutivo V12.1. Se aclaran las alternativas de solicitud y captura/validación manual, y se señalan como pendientes las decisiones de integración, formato y reglas no confirmadas por las fuentes. | user-story-analyst | 2026-11-20 |

---

# Historia de Usuario

| Campo                       | Valor |
| --------------------------- | ----- |
| Enlace Jira/Azure DevOps    | Pendiente |
| Resumen                     | Solicitar y relacionar una OT de baja de placas en la Etapa 5; consultar el estado y habilitar el avance cuando esté cerrada, conforme al comportamiento representado en el prototipo. |
| Título de la Historia      | US011_26057_MX_Returns Module_Solicitar y relacionar OT de baja de placas |
| Requerimiento Funcional     | CMP000-RF007 |
| Estimación                 | Pendiente; no definida en las fuentes |
| Sprint                      | Pendiente; no definido |
| Nivel de Impacto de Negocio | Pendiente; no definido |

---

# Descripción

La historia corresponde a la Etapa 5, «Baja de placas», del flujo de la solicitud. El prototipo actualizado muestra un panel para consultar la Orden de Trabajo (OT), solicitar la baja a Collateral o capturar el número de una OT existente y validarlo. El panel representa los estados «Sin OT», «En trámite» y «Cerrada», muestra los hitos de creación y cierre, y mantiene bloqueado el avance a «Venta o Subasta» mientras la OT no esté cerrada.

**Comportamiento representado en el prototipo V12.1:**

- Para una solicitud sin OT, un usuario operativo puede iniciar la solicitud a Collateral o capturar el número de una OT y usar la acción «Validar».
- Una OT aceptada se relaciona con la solicitud y aparece con estado y datos de seguimiento. Mientras está «En trámite», se puede consultar/actualizar el estado.
- Al mostrarse la OT como «Cerrada», el flujo permite continuar a «Venta o Subasta».

**Fuentes y decisiones pendientes:**

- El documento de alcance funcional y el backlog describen el servicio de solicitud de OT de Collateral. Sin embargo, el documento fuente de US011 indica que, por el momento, no habría conexión con Collateral y que el llenado sería manual. El prototipo V12.1 presenta tanto una acción de solicitud a Collateral como una alternativa de captura y validación. El mecanismo disponible en el MVP, sus datos de entrada/salida y su comportamiento ante fallos deben confirmarse con el responsable de Collateral.
- La fuente de US011 solicita registrar manualmente el número alfanumérico y las fechas de solicitud y cierre. El prototipo representa además la validación del número con Collateral y el seguimiento del estado. Deben confirmarse el formato final de OT, las reglas de validación/unicidad y el origen de las fechas y estados.
- El prototipo es una referencia de interacción; sus datos de ejemplo y simulaciones no constituyen contratos de integración ni decisiones aprobadas.

**Dependencias:** la historia se ubica después de las etapas previas del flujo y antes de «Venta o Subasta». La condición exacta de elegibilidad para solicitar o asociar la OT —incluidos los requisitos de llegada a patio y documentación— queda pendiente de confirmación funcional.

**Trazabilidad:**

- [Alcance funcional detallado](../docs/ELEMENT-REMARKETING-AlcanceFuncionalDetallado-V01.00%4020261013-1800HRS%20%281%29.docx) — CMP000-RF007 y servicio de solicitud de OT a Collateral.
- [Product Backlog consolidado](../docs/product-backlog-consolidado-remarketing.md) — CMP000-RF007 / PB-010; contrato, condición de solicitud y tratamiento de errores pendientes.
- [Documento fuente US011](../Insumos/US011_26057_MX_Returns%20Module_Solicitar%20y%20relacionar%20OT%20de%20baja%20de%20placas.docx) — captura manual alfanumérica y registro de fechas de solicitud y cierre; indica que no habría conexión con Collateral por ahora.
- [Prototipo Flujo Ejecutivo V12.1](../Insumos/Flujo%20Ejecutivo_V12_1.html) — panel de baja, solicitud a Collateral, validación de OT, seguimiento de estado y condición de avance.

## Historia

**Como** usuario operativo de Remarketing Tool responsable de la etapa de baja de placas

**Quiero** solicitar la OT a Collateral o capturar y validar el número de una OT existente, relacionarla con la solicitud y consultar su estado

**Para** mantener trazabilidad de la baja de placas y continuar el flujo cuando la OT se encuentre cerrada.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Usuario operativo de Remarketing Tool | Consulta la etapa, inicia la solicitud de OT o captura el número para validarlo y da seguimiento conforme a los permisos que se definan. El nombre y alcance del perfil requieren confirmación. |
| Collateral | Sistema externo al que se solicita la OT y del que se requiere validar/consultar su estado, si el mecanismo de integración está disponible. |
| Returns Module | Presenta las acciones y el estado de la OT, conserva su relación con la solicitud y aplica la condición de avance representada en el prototipo. |

---

# Criterios de Aceptación

## CA01 – Visualización de la etapa sin OT relacionada

**Dado que** el usuario consulta una solicitud en la Etapa 5 («Baja de placas») que aún no tiene una OT relacionada

**Cuando** abre el panel de la etapa

**Entonces** el sistema muestra que no hay una OT relacionada, presenta el campo para capturar el número y la acción «Validar», además de la acción para solicitar la baja a Collateral cuando corresponda al perfil habilitado

**Y** muestra vacíos los hitos de creación y cierre

**Y** no permite avanzar a «Venta o Subasta».

---

## CA02 – Solicitud de OT a Collateral

**Dado que** la solicitud es elegible para solicitar una OT y está disponible el mecanismo de Collateral que se defina

**Cuando** el usuario inicia la solicitud desde el panel

**Entonces** el sistema presenta el resultado de la operación

**Y**, si Collateral confirma la generación, relaciona el número de OT con la solicitud, presenta el estado devuelto y registra la fecha/hora de solicitud o creación disponible

**Y** informa al usuario que la OT fue generada

**Y**, si la solicitud no se completa, conserva la solicitud sin OT relacionada y presenta un resultado de error que permita al usuario entender que la operación no fue confirmada.

El contrato, los datos requeridos, la forma de reintento y el texto final de los mensajes están pendientes de definición con Collateral.

---

## CA03 – Captura y validación de una OT existente

**Dado que** existe una OT generada fuera de la herramienta y aún no relacionada con la solicitud

**Cuando** el usuario captura el identificador alfanumérico y solicita validarlo

**Entonces** el sistema valida el identificador mediante el mecanismo acordado

**Y**, si la validación es satisfactoria, relaciona la OT con la solicitud y muestra el estado y la fecha/hora disponibles

**Y** informa al usuario que la OT fue validada

**Y**, mientras la validación no sea satisfactoria, no crea la relación y permite corregir el identificador.

El formato, longitud, criterio de unicidad y mensajes de validación requieren confirmación; no se fija en esta versión una expresión de formato ni longitud definitiva.

---

## CA04 – Consulta y actualización del estado

**Dado que** una OT está relacionada con la solicitud

**Cuando** el usuario consulta el panel o solicita actualizar el estado

**Entonces** el sistema muestra el estado disponible de la OT («En trámite» o «Cerrada» en el prototipo)

**Y** presenta los hitos «Creada» y «Cerrada» con sus fechas/horas cuando estén disponibles

**Y** ofrece la acción «Actualizar estatus» cuando la OT puede consultarse

**Y** mantiene visible que el seguimiento está pendiente mientras la OT no esté cerrada.

La frecuencia de consulta automática y el comportamiento ante indisponibilidad o falta de respuesta de Collateral están pendientes de definición.

---

## CA05 – Bloqueo del avance mientras la OT no esté cerrada

**Dado que** no existe una OT relacionada o la OT relacionada no tiene estado «Cerrada»

**Cuando** el usuario consulta las acciones de la Etapa 5

**Entonces** el avance a «Venta o Subasta» permanece deshabilitado

**Y** el panel indica que el avance depende del cierre de la OT.

---

## CA06 – Avance después del cierre de la OT

**Dado que** la OT relacionada tiene estado «Cerrada»

**Cuando** el usuario selecciona la acción para continuar

**Entonces** el sistema permite avanzar a la Etapa 6 («Venta o Subasta»)

**Y** conserva visible la información de la OT y las fechas disponibles en el detalle de la solicitud.

---

# Fuera de Alcance

- La ejecución del trámite ante las autoridades, el pago de derechos y la entrega física de placas.
- La asignación de gestores y el flujo interno de trabajo de Collateral.
- Los cambios en los sistemas internos de Collateral y la definición de su contrato, SLA, reintentos y monitoreo de disponibilidad. La invocación desde Returns Module queda sujeta al contrato aprobado.
- La gestión comercial de «Venta o Subasta» posterior al avance de etapa.

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01 | Relación de la OT con la solicitud | El sistema relaciona con la solicitud la OT que haya sido confirmada por el mecanismo aprobado. Los atributos y la persistencia se deben precisar en el diseño técnico. |
| RN02 | Identificador de OT | La fuente de US011 requiere captura alfanumérica. El formato aceptado y su longitud final deben confirmarse con Collateral; el prototipo no fija un contrato definitivo. |
| RN03 | Unicidad de la OT | La regla para impedir que una OT se relacione con más de una unidad/solicitud requiere confirmación funcional y técnica. No se considera cerrada en esta versión. |
| RN04 | Estado requerido para avanzar | El prototipo V12.1 mantiene deshabilitado el avance mientras no haya una OT relacionada en estado «Cerrada» y permite continuar cuando se cumple esa condición. Confirmar esta regla como criterio funcional aprobado. |
| RN05 | Registro de fechas | La fuente solicita registrar fecha de solicitud y fecha de cierre. Deben confirmarse el sistema fuente, el momento de registro y la zona horaria aplicable. |
| RN06 | Acceso a las acciones | El prototipo limita las acciones a un usuario operativo. Los perfiles autorizados para solicitar, capturar, validar y consultar la OT deben confirmarse contra la matriz de acceso existente. |

---

# Diseños de Pantallas

## Pantalla Principal

Panel de la solicitud en la Etapa 5 («Baja de placas»), con acciones para solicitar o capturar/validar una OT, su estado y el control de avance a «Venta o Subasta».

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo V12.1](../Insumos/Flujo%20Ejecutivo_V12_1.html)

---

## Vista de Detalle

El prototipo representa el panel de la OT sin relación, con una OT «En trámite» y con una OT «Cerrada». La pantalla muestra el identificador de OT, estado, hitos de creación/cierre, consulta de estado y la disponibilidad de la acción para continuar.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo V12.1](../Insumos/Flujo%20Ejecutivo_V12_1.html)

---

## Ventanas Modales

El prototipo no define una ventana modal específica para solicitar o validar la OT. Los mensajes de resultado y error deben confirmarse con el contrato de integración.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo V12.1](../Insumos/Flujo%20Ejecutivo_V12_1.html)

---

## Exportaciones

No se identifica una exportación específica de la OT dentro del panel de esta historia.

**Referencia:**

* Enlace: No aplica
* Imagen: No aplica
* Archivo: No aplica

---

## Estado Sin Información

Cuando la solicitud no tiene una OT relacionada, el prototipo muestra «Sin OT relacionada», el estado «Sin OT» y los hitos de creación y cierre sin fecha. El avance a la siguiente etapa permanece deshabilitado.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo V12.1](../Insumos/Flujo%20Ejecutivo_V12_1.html)

---

## Mensajes de Error y Validaciones

- El prototipo incluye captura y validación del identificador de OT. Los criterios exactos de formato, duplicidad y respuesta ante una OT no encontrada deben confirmarse con Collateral.
- Si la solicitud o validación no se completa, la interfaz debe informar que no se confirmó y no debe presentar la OT como relacionada.
- El mensaje final para indisponibilidad del servicio, OT inválida o duplicada está pendiente de definición.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo V12.1](../Insumos/Flujo%20Ejecutivo_V12_1.html)

---

## Aprobación de Diseño

| Campo                | Valor |
| -------------------- | ----- |
| Aprobado por         | Pendiente |
| Rol                  | Pendiente |
| Fecha de Aprobación | Pendiente |

---

# Documento de Solución Técnica

## Enlace al Documento Técnico

* URL: Pendiente de definición
* Repositorio: `Raquelizue23/elementIA`
* Documento: Pendiente de definición; consultar como referencia el [Modelo de Dominio de Remarketing Tool](../Area%20de%20Trabajo/Modelo%20de%20Dominio%20-%20Remarketing%20Tool.md).

---

## Consideraciones Técnicas

### Arquitectura

El prototipo representa un panel de frontend para la Etapa 5 y una relación de la OT con la solicitud. La arquitectura, persistencia, consulta y sincronización con Collateral deben definirse con base en los servicios disponibles; el código de demostración no es una especificación de implementación.

### APIs e Integraciones

El alcance funcional enumera un servicio de Collateral para solicitar la creación de una OT. El contrato de solicitud/respuesta, el mecanismo para validar una OT capturada, la consulta de estado, los errores y la estrategia de actualización aún no están documentados en las fuentes consultadas. No se fijan rutas ni payloads en esta historia.

### Modelo de Datos

La fuente de alcance contempla órdenes de trabajo asociadas a solicitudes. Como mínimo, deben precisarse la relación de la OT con la solicitud/unidad, el identificador de OT, el estado y las fechas de solicitud/creación y cierre. El esquema, los nombres de campos, la unicidad y la auditoría quedan pendientes del diseño técnico.

### Seguridad

Se reutilizan los mecanismos existentes de autenticación, perfilamiento y control de acceso de la plataforma, según el alcance funcional. Los perfiles y permisos específicos para solicitar, capturar, validar y consultar la OT deben confirmarse con la matriz de acceso vigente. No se especifica aquí un protocolo o mecanismo de seguridad nuevo.

### Supuestos

- El prototipo V12.1 se usa como referencia de interacción y no como contrato aprobado de integración.
- El servicio de OT de Collateral se menciona en el alcance funcional; su disponibilidad efectiva y sus operaciones deben verificarse.
- La aprobación del mecanismo de captura manual frente a la solicitud integrada permanece pendiente, dada la diferencia entre el documento fuente US011 y el prototipo/alcance.

### Riesgos

- La diferencia entre la captura manual indicada en el documento fuente US011 y las acciones integradas representadas en V12.1 puede cambiar el alcance del MVP.
- La falta de contrato de Collateral puede impedir cerrar formato, validación, estados, fechas y manejo de errores.
- La falta de definición de la unicidad y del acceso por perfil puede producir relaciones duplicadas o acciones no autorizadas si se implementa sin validación.
