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
| Versión             | 1.0 (lista para desarrollo) |
| Fecha de Versión    | 2026-11-17 |
| Aprobado por         | Pendiente de aprobación |
| Fecha de Aprobación | Pendiente |

## Historial de Cambios

| Versión | Motivo del Cambio | Realizado por | Fecha |
| -------- | ----------------- | ------------- | ----- |
| 1.0 | Creación y especificación funcional completa de la historia de usuario para desarrollo, alineada con el Backlog Definitivo Remarketing 03112026 (Fila ID 08), el prototipo Flujo Ejecutivo_v11_2 y el documento adjunto de confirmación de programación. Se diferencian rigurosamente los criterios de aceptación (comportamiento observable del sistema) y las reglas de negocio (políticas y directrices de dominio). | user-story-analyst | 2026-11-17 |

---

# Historia de Usuario

| Campo                       | Valor |
| --------------------------- | ----- |
| Enlace Jira/Azure DevOps    | Pendiente |
| Resumen                     | Envío automático de notificación por correo electrónico al proveedor de recolección seleccionado al confirmarse o actualizarse la programación de recolección de una unidad. |
| Título de la Historia      | US008_26057_MX_Returns Module_Enviar correo con la solicitud de recolección al proveedor |
| Requerimiento Funcional     | CMP000-RF005 (R05 - Programación de recolección y notificaciones por correo electrónico) |
| Estimación                 | 8 Story Points (Consenso: M) |
| Sprint                      | Por definir |
| Nivel de Impacto de Negocio | Alto |

---

# Descripción

En el flujo operativo del Módulo de Devoluciones (Returns Module) de Remarketing Tool, una vez que una solicitud de devolución de unidad con tipo de ingreso "Recolección" es evaluada en la Etapa 2 ("Programación"), el Agente de EOL o Ejecutivo de Element confirma o ajusta los datos de recolección: proveedor asignado (carrier), patio destino, fecha de recolección y ventana horaria.

Al confirmar exitosamente la programación en la interfaz de usuario (lo cual despliega la notificación toast "✓ Recolección programada correctamente"), el sistema debe detonar de forma asíncrona el armado y envío de un correo electrónico formal al proveedor de recolección asignado. Este correo contiene la cédula completa de recolección con todos los datos necesarios para que el proveedor coordine la logística y el retiro físico de la unidad: número de solicitud (folio), VIN, número de unidad/económico, cliente, patio destino (con dirección y responsable), fecha y horario programado, así como los datos de contacto y ubicación física del vehículo.

Asimismo, la historia contempla la trazabilidad y resiliencia operativa: el sistema registra en la bitácora de la solicitud el resultado del envío (exitoso o con error) y, en caso de fallo en el servicio de correo o ausencia de dirección registrada, alerta al usuario en la interfaz y registra el incidente sin bloquear ni revertir la programación del activo en el sistema.

**Dependencias:**
- Predecesoras: Registro de solicitud de devolución (US003 / US004), Confirmación de proveedor y patio (US007) y Calendarización de recolección (US007 / Etapa 2 de Programación).
- Integración: Catálogo maestro de proveedores y patios con correos electrónicos y teléfonos de contacto vigentes.
- Servicio de Infraestructura: Componente transversal de notificaciones (`monitor notifications` / `API.ELEMENT.Notificaciones`).

**Trazabilidad:**
- [Backlog definitivo Remarketing 03112026 (1).xlsx](../Insumos/Backlog%20definitivo%20Remarketing%2003112026%20%281%29.xlsx) — Fila 12 (ID 8 / US008_26057_MX_Returns Module_Enviar correo con la solicitud de recolección al proveedor).
- [Flujo Ejecutivo_v11_2 (1).html](../Insumos/Flujo%20Ejecutivo_v11_2%20%281%29.html) — Etapa 2 de 7 "Programación", confirmación de proveedor/patio y toast de confirmación `Recolección programada correctamente`.
- [US008_26057_MX_Returns Module_Enviar correo con la solicitud de recolección al proveedor.docx](../Insumos/US008_26057_MX_Returns%20Module_Enviar%20correo%20con%20la%20solicitud%20de%20recolecci%C3%B3n%20al%20proveedor.docx) — Disparador: confirmación correcta de la recolección programada y evidencia gráfica del toast en pantalla.
- [product-backlog-consolidado-remarketing.md](../docs/product-backlog-consolidado-remarketing.md) — Requerimiento CMP000-RF005.

## Historia

**Como** Agente de EOL

**Quiero** que el sistema envíe automáticamente un correo electrónico con los datos de la solicitud de recolección al proveedor asignado cuando la programación de recolección sea confirmada o actualizada

**Para** notificar formalmente y de manera oportuna al proveedor para que coordine y ejecute la recolección de la unidad hacia el patio correspondiente, asegurando la trazabilidad del servicio.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL / Ejecutivo Element | Confirma la asignación del proveedor, patio, fecha y ventana de horario en la Etapa de Programación de la solicitud, y monitorea el estado del envío en la bitácora de seguimiento. |
| Proveedor de Recolección (Transportista / Grúa) | Recibe la notificación por correo electrónico con los datos de la unidad, origen y destino para ejecutar el servicio logístico. |
| Sistema (Returns Module / Remarketing Tool) | Captura el evento de confirmación, consulta los datos consolidados de la solicitud y catálogo, arma la plantilla HTML/texto, invoca el servicio de correo, registra el resultado en bitácora y presenta advertencias en pantalla si el servicio de correo falla. |

---

# Criterios de Aceptación

## CA01 – Envío automático de correo al confirmar la programación de recolección

**Dado que** el Agente de EOL se encuentra en el detalle de una solicitud activa con tipo de ingreso "Recolección" en la Etapa 2 ("Programación")
**Y** ha seleccionado o confirmado un proveedor de recolección válido, un patio destino, una fecha y una ventana de horario
**Cuando** el Agente de EOL hace clic en el botón de confirmación ("Confirmar recolección" / "Avanzar")
**Entonces** el sistema persiste la programación de la unidad, muestra el mensaje toast "✓ Recolección programada correctamente"
**Y** de manera inmediata y asíncrona, genera y envía un correo electrónico al buzón registrado para el proveedor de recolección seleccionado.

---

## CA02 – Estructura y datos mandatorios en el contenido del correo electrónico

**Dado que** se dispara el proceso de armado del correo de recolección
**Cuando** el sistema procesa los datos de la solicitud y del catálogo
**Entonces** genera un correo electrónico estructurado con las siguientes secciones e información mandatoria:
1. **Asunto (Subject):** `[Remarketing Element] Solicitud de Recolección - Folio: {ID_Solicitud} - VIN: {VIN} - Unidad: {Numero_Economico}`
2. **Encabezado:** Identificador institucional de Element Fleet Management y mención clara del tipo de servicio: "Solicitud de Asignación y Recolección de Unidad".
3. **Datos de la Solicitud y Cliente:**
   - Folio de la Solicitud (ej. R000150).
   - Razón Social del Cliente.
   - Flota / Fleet ID.
4. **Datos de Identificación del Vehículo:**
   - VIN (17 caracteres).
   - Número Económico / Unidad.
   - Placas y Tipo de Placa (Estatal / Federal).
   - Marca, Submarca/Modelo y Año.
   - Kilometraje / Odómetro registrado.
   - Estado de Telemetría (Indica si cuenta con telemetría instalada y si fue retirada).
   - Daños declarados / Observaciones físicas de la unidad.
5. **Datos de la Cita de Recolección (Ubicación Origen):**
   - Fecha programada de recolección (formato DD/MM/AAAA).
   - Horario / Ventana de atención programada (ej. 8:00 a 10:00 am).
   - Dirección completa de recolección: Calle, Número exterior/interior, Colonia, Código Postal, Municipio/Alcaldía y Estado.
   - Datos de contacto en sitio: Nombre del contacto de entrega, Teléfono y Correo electrónico.
6. **Datos del Patio Destino (Ubicación Entrega):**
   - Nombre oficial del Patio Element (ej. Patio Element Apodaca).
   - Dirección completa del patio destino.
   - Nombre del responsable de recepción en patio y teléfono de contacto.
7. **Instrucciones Operativas:** Texto con recordatorio de los requisitos para la entrega de la unidad e inventario al ingresar a patio.

---

## CA03 – Exclusión de envío para solicitudes con tipo de ingreso "Entrega directa"

**Dado que** la solicitud en proceso tiene configurado el tipo de ingreso como "Entrega directa"
**Cuando** el usuario confirma la asignación del patio y fecha de llegada en la Etapa de Programación
**Entonces** el sistema actualiza el estatus de la solicitud a "Entrega programada"
**Y** no genera ni envía ningún correo de solicitud de recolección a proveedores, omitiendo cualquier llamada al servicio de transportistas.

---

## CA04 – Manejo y feedback en interfaz ante falla en el servicio de correo

**Dado que** el Agente de EOL confirma la programación de una recolección
**Cuando** el componente de envío de correo (`monitor notifications`) responde con un error de comunicación, tiempo de espera agotado (timeout) o indisponibilidad del servicio SMTP
**Entonces** el sistema asegura la persistencia de la programación de la recolección en base de datos (no revierte la fecha, horario, proveedor ni patio)
**Y** muestra en pantalla un mensaje informativo de advertencia: *"Recolección programada correctamente. Advertencia: No fue posible enviar la notificación por correo al proveedor. Se ha registrado el incidente para seguimiento operativo."*
**Y** registra el incidente en la bitácora de la solicitud con estatus "Error de envío" y el detalle técnico del fallo.

---

## CA05 – Registro de auditoría y trazabilidad del envío en bitácora

**Dado que** se ejecuta el intento de envío de correo (sea exitoso o fallido)
**Cuando** finaliza la invocación al servicio de notificaciones
**Entonces** el sistema inserta un registro de auditoría en la bitácora de la solicitud con los siguientes campos:
- ID de Solicitud y VIN.
- Tipo de evento: "Notificación de recolección a proveedor".
- Destinatario principal (To): Dirección de correo a la que se intentó enviar.
- Fecha y hora exacta de la transacción (timestamp del servidor).
- Usuario responsable que confirmó la programación.
- Estatus del resultado: "Enviado exitosamente" o "Error de envío".
- Código de respuesta o ID de seguimiento del servicio de notificaciones (o mensaje de excepción en caso de error).

---

## CA06 – Validación de proveedor sin dirección de correo registrada

**Dado que** el Agente de EOL confirma la programación seleccionando un proveedor
**Cuando** el sistema consulta el catálogo de proveedores y detecta que el proveedor no tiene una dirección de correo electrónico registrada o el formato de correo es inválido
**Entonces** el sistema no ejecuta la llamada al servicio de envío
**Y** registra en la bitácora de la solicitud: Estatus "Error de envío - Proveedor sin correo electrónico registrado"
**Y** presenta en pantalla un mensaje de advertencia indicando que la programación quedó guardada pero el proveedor carece de correo configurado en el catálogo.

---

## CA07 – Reenvío de correo ante reprogramación o modificación de datos de recolección

**Dado que** una solicitud ya contaba con recolección programada previamente y correo enviado
**Cuando** el Agente de EOL edita y confirma una nueva fecha, horario, proveedor o patio destino antes de que se registre la llegada de la unidad
**Entonces** el sistema actualiza la programación de la solicitud
**Y** envía un nuevo correo electrónico al proveedor de recolección vigente con el asunto actualizado: `[Remarketing Element] REPROGRAMACIÓN: Solicitud de Recolección - Folio: {ID_Solicitud} - VIN: {VIN}`
**Y** en el cuerpo del correo resalta los datos modificados (ej. Nueva Fecha/Horario o Nuevo Patio Destino)
**Y** registra el nuevo evento de envío en la bitácora de la solicitud.

---

## CA08 – Reintento manual de envío de correo desde la vista de detalle

**Dado que** una solicitud de recolección presenta un registro previo con estatus "Error de envío" en su bitácora
**Y** el Agente de EOL consulta el detalle de la solicitud
**Cuando** el Agente de EOL selecciona la opción "Reenviar correo al proveedor"
**Entonces** el sistema ejecuta una nueva llamada al servicio de notificaciones con la información vigente
**Y** actualiza la bitácora con el nuevo resultado (éxito o nuevo error), notificando en pantalla el resultado de la acción al usuario.

---

# Fuera de Alcance

- Creación, edición o mantenimiento del catálogo maestro de proveedores, patios o sus cuentas de correo (esta administración corresponde a los módulos de Catálogos / Supplier Portal).
- Modificación de la lógica de asignación automática de patios o proveedores (cubierta en US007).
- Confirmación de recepción o acuse de recibo interactivo por parte del proveedor mediante enlace web o API externa.
- Notificaciones de confirmación de llegada de la unidad a patio (cubiertas en US009 / US011 de Registro de llegada a patio).
- Notificaciones dirigidas al cliente final por concepto de liquidación o cierre de venta (cubiertas en US015).
- Modificación directa de la infraestructura de mensajería o servidores SMTP corporativos de Element.

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01 | Disparador exclusivo por confirmación de recolección | El correo electrónico debe generarse y enviarse automáticamente únicamente cuando el Agente de EOL o Ejecutivo Element confirma la asignación de proveedor, patio, fecha y ventana horaria en la Etapa 2 ("Programación"), o cuando se confirma una reprogramación formal. |
| RN02 | Inaplicabilidad para entrega directa | Si el tipo de ingreso registrado en la solicitud es "Entrega directa", la regla de negocio dictamina que la unidad es trasladada directamente por el cliente/arrendatario al patio; por lo tanto, queda estrictamente prohibido detonar correos dirigidos a proveedores de recolección. |
| RN03 | Dirección de correo válida desde catálogo maestro | La dirección electrónica destinataria debe ser leída directamente del registro activo del proveedor seleccionado en el catálogo de proveedores (Supplier Portal / Catálogo Element). El sistema no permitirá la captura libre o manual de correos en esta pantalla para evitar desvíos de información confidencial de clientes y activos. |
| RN04 | No bloqueo de la operación por fallo de notificación | La notificación por correo es un proceso asíncrono y desacoplado. Una falla en la red, en el servicio de correo o en el buzón del proveedor no debe revertir ni bloquear la confirmación de la recolección de la unidad ni su avance de estatus operativo en Remarketing Tool. |
| RN05 | Integridad de datos mínimos en la notificación | Para considerarse una solicitud de recolección válida ante el proveedor, el correo debe contener de forma mandatoria: Folio de solicitud, VIN de 17 posiciones, Número económico o de unidad, Cliente, Patio de destino con dirección y contacto, Fecha programada, Ventana horaria, Dirección completa de retiro y Datos de contacto de entrega en origen. |
| RN06 | Trazabilidad y auditoría obligatoria en bitácora | Todo intento de envío de correo (exitoso, fallido o cancelado por datos incompletos) debe quedar registrado de manera inmutable en la bitácora de la solicitud, especificando usuario ejecutor, marca de tiempo (timestamp), destinatario y código o descripción de respuesta. |
| RN07 | Notificación diferenciada por reprogramación | Cuando una solicitud con correo previamente enviado sufra un cambio en fecha, ventana horaria, patio o proveedor, el correo subsecuente debe identificarse explícitamente en el asunto y cuerpo como "REPROGRAMACIÓN / ACTUALIZACIÓN", evitando confusiones de citas duplicadas con el transportista. |
| RN08 | Destinatarios en copia (CC) operativos | Opcionalmente, y sujeto a configuración por parámetro de sistema, se podrá incluir en copia (CC) a la casilla corporativa del Agente de EOL responsable y/o a la cuenta de correo operativo del patio destino asignado para su debida prevención de recepción. |

---

# Diseños de Pantallas

## Pantalla Principal

Vista tabular de seguimiento de solicitudes de devolución ("Devoluciones" / Tracking list), donde se identifica el folio de la solicitud (p. ej. `R000150`), el tipo de ingreso ("Recolección"), el estatus general ("Programación") y el proveedor asignado.

**Referencia:**
* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v11_2 (1).html](../Insumos/Flujo%20Ejecutivo_v11_2%20%281%29.html) — Pantalla inicial de listado con filtros y acceso al detalle de la solicitud.

---

## Vista de Detalle

Pantalla de detalle de la solicitud en la Etapa 2 de 7 ("Programación"). Muestra el cuadrante de asignación con los campos:
- Proveedor de recolección (Carrier) desplegable.
- Patio de destino desplegable (muestra dirección y contacto del patio seleccionado).
- Fecha de recolección (selector de calendario).
- Horario de recolección (selector de ventana horaria).
- Botón de acción: "Confirmar recolección" / "Avanzar etapa".
- Pestaña / Sección de Bitácora de seguimiento donde se visualiza el registro de auditoría del envío del correo.

**Referencia:**
* Enlace: No definido
* Imagen: [image1.jpeg](c:/Users/rosario.flores/.copilot/session-state/f40c1224-9a0f-4749-bf35-897f2c3dfc44/files/image1.jpeg) — Vista del detalle mostrando la confirmación de la recolección y el patio asignado ("Patio Element Apodaca").
* Archivo: [Flujo Ejecutivo_v11_2 (1).html](../Insumos/Flujo%20Ejecutivo_v11_2%20%281%29.html) — Vista de detalle de solicitud, Etapa 2 de Programación.

---

## Ventanas Modales

No se requiere una ventana modal para el envío estándar, ya que el disparo del correo es automático tras la confirmación de la etapa. En caso de requerirse un reintento manual o confirmación de reprogramación, se utilizará el modal estándar de confirmación de acción del sistema ("¿Deseas reenviar la notificación de recolección al proveedor?").

**Referencia:**
* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v11_2 (1).html](../Insumos/Flujo%20Ejecutivo_v11_2%20%281%29.html) — Modal estándar del sistema.

---

## Exportaciones

La plantilla HTML del correo debe permitir su correcta visualización y descarga/impresión en formato PDF desde el cliente de correo del proveedor.

**Referencia:**
* Enlace: No definido
* Imagen: No definida
* Archivo: No aplica exportación directa desde la pantalla; el formato descargable es el propio mensaje de correo electrónico.

---

## Estado Sin Información

En la sección de bitácora de notificaciones, si la solicitud no ha alcanzado la etapa de confirmación de recolección o es de "Entrega directa", se desplegará el mensaje: *"No se han generado notificaciones a proveedores para esta solicitud."*

**Referencia:**
* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v11_2 (1).html](../Insumos/Flujo%20Ejecutivo_v11_2%20%281%29.html) — Estado vacío estándar.

---

## Mensajes de Error y Validaciones

1. **Notificación Toast de Éxito:**
   - Mensaje: `✓ Recolección programada correctamente`
   - Color: Fondo azul oscuro corporativo (#1A2B4C), texto blanco, icono de check cyan (#00B4E1).
   - Comportamiento: Desaparece automáticamente tras 3.2 segundos.

2. **Toast / Banner de Advertencia por Falla de Correo:**
   - Mensaje: `Recolección programada correctamente. Advertencia: No fue posible enviar la notificación por correo al proveedor. Se ha registrado el incidente para seguimiento operativo.`
   - Color: Fondo ámbar/advertencia (#FFF3CD), borde (#FFEEBA), texto (#856404).

3. **Error de Proveedor sin Correo:**
   - Mensaje: `Programación guardada. El proveedor seleccionado no tiene un correo electrónico configurado en el catálogo. Favor de verificar con el área de soporte/proveedores.`

**Referencia:**
* Enlace: No definido
* Imagen: [image1.jpeg](c:/Users/rosario.flores/.copilot/session-state/f40c1224-9a0f-4749-bf35-897f2c3dfc44/files/image1.jpeg) — Componente toast de confirmación `Recolección programada correctamente`.
* Archivo: [US008_26057_MX_Returns Module_Enviar correo con la solicitud de recolección al proveedor.docx](../Insumos/US008_26057_MX_Returns%20Module_Enviar%20correo%20con%20la%20solicitud%20de%20recolecci%C3%B3n%20al%20proveedor.docx).

---

## Aprobación de Diseño

| Campo                | Valor |
| -------------------- | ----- |
| Aprobado por         | Pendiente de aprobación |
| Rol                  | UX/UI Designer / Product Owner |
| Fecha de Aprobación | Pendiente |

---

# Documento de Solución Técnica

## Enlace al Documento Técnico

* URL: Pendiente de definición en repositorio central de arquitectura
* Repositorio: `Raquelizue23/elementIA`
* Documento: [ELEMENT-REMARKETING-AlcanceFuncionalDetallado-V01.00@20261013-1800HRS (1).docx](../docs/ELEMENT-REMARKETING-AlcanceFuncionalDetallado-V01.00@20261013-1800HRS%20%281%29.docx) y [Modelo de Dominio - Remarketing Tool.md](../Area%20de%20Trabajo/Modelo%20de%20Dominio%20-%20Remarketing%20Tool.md).

---

## Consideraciones Técnicas

### Arquitectura

1. **Patrón Orientado a Eventos y Procesamiento Asíncrono:**
   - La confirmación de programación en el frontend (`Returns Module UI`) invoca el endpoint REST del backend: `POST /api/v1/returns/requests/{requestId}/schedule-collection`.
   - La transacción principal actualiza la solicitud en la base de datos (campos de carrier, patio, collectDate, timeWindow, estatus `Recolección programada`).
   - Al confirmarse la transacción de datos, el backend publica internamente un evento de dominio: `CollectionScheduledEvent`.
   - Un worker o servicio consumidor asíncrono escucha dicho evento para preparar y despachar la notificación sin demorar la respuesta HTTP al cliente (evitando latencia en la UI y previniendo que una falla SMTP afecte la experiencia del usuario).

2. **Reutilización del Componente de Notificaciones:**
   - Se aprovecha la infraestructura corporativa existente mencionada en las notas técnicas del backlog: servicio/componente de correo (`monitor notifications` / servicio de mensajería empresarial).
   - El backend únicamente conforma el payload: `to`, `cc`, `subject`, `templateId` y `templateData` (variables dinámicas), delegando la conexión SMTP y entrega al microservicio correspondiente.

### APIs e Integraciones

1. **Integración con Servicio de Correo (`monitor notifications`):**
   - Método: `POST /api/v1/notifications/email/send`
   - Payload JSON estimado:
     ```json
     {
       "templateCode": "REMARKETING_PICKUP_REQUEST_V1",
       "recipients": {
         "to": ["operaciones@transportes-kavak.com"],
         "cc": ["agente.eol@elementfleet.com", "patio.apodaca@elementfleet.com"]
       },
       "subject": "[Remarketing Element] Solicitud de Recolección - Folio: R000150 - VIN: 3HAMMAAR8LL123456",
       "data": {
         "requestId": "R000150",
         "clientName": "Transportes Terrestres SA",
         "fleetCode": "FL-00892",
         "vin": "3HAMMAAR8LL123456",
         "unitNumber": "ECO-104",
         "plate": "PZX-8921",
         "plateType": "Estatal",
         "make": "Freightliner",
         "model": "M2 106",
         "year": 2021,
         "mileage": "156,700 km",
         "telemetryInstalled": "Sí",
         "telemetryRemoved": "No",
         "damageNotes": "Golpe leve en facia trasera, requiere grúa",
         "scheduledDate": "2026-11-24",
         "timeWindow": "08:00 - 10:00 hrs",
         "originAddress": {
           "street": "Av. de las Industrias 450",
           "neighborhood": "Parque Industrial Escobedo",
           "postalCode": "66062",
           "municipality": "General Escobedo",
           "state": "Nuevo León"
         },
         "originContact": {
           "name": "Ing. Carlos Mendoza",
           "phone": "81 8329 1100",
           "email": "cmendoza@transportesterrestres.com"
         },
         "destinationYard": {
           "name": "Patio Element Apodaca",
           "address": "Carr. Miguel Alemán km 21, Apodaca, N.L.",
           "contactName": "Héctor Leal",
           "contactPhone": "81 8145 7700"
         },
         "isReschedule": false
       }
     }
     ```

2. **Integración con Catálogo de Proveedores y Patios:**
   - Consulta interna a la tabla/servicio `Supplier Portal` / `Catálogo Proveedores Element` para resolver el correo electrónico vigente del proveedor asociado (`carrier`).

### Modelo de Datos

1. **Entidad `NOTIFICACION_SOLICITUD` (Nueva / Ampliada):**
   - `id`: UUID (Clave primaria).
   - `solicitud_id`: VARCHAR(20) (Clave foránea hacia `SOLICITUD`).
   - `vin`: VARCHAR(17).
   - `evento`: VARCHAR(50) (Ej. 'SCHEDULE_COLLECTION', 'RESCHEDULE_COLLECTION').
   - `tipo_ingreso`: VARCHAR(30) ('Recolección').
   - `proveedor_nombre`: VARCHAR(100).
   - `destinatario_to`: VARCHAR(255).
   - `destinatario_cc`: VARCHAR(255) (Opcional).
   - `asunto`: VARCHAR(255).
   - `cuerpo_hash`: VARCHAR(64) (Hash SHA-256 del contenido generado).
   - `estatus_envio`: VARCHAR(30) ('ENVIADO', 'FALLIDO', 'PENDIENTE').
   - `codigo_respuesta`: VARCHAR(50).
   - `mensaje_error`: TEXT (Detalle técnico si falló).
   - `reintentos`: INT DEFAULT 0.
   - `fecha_creacion`: TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP.
   - `fecha_envio`: TIMESTAMP NULL.
   - `usuario_creacion`: VARCHAR(100).

2. **Entidad `BITACORA_SOLICITUD` (Actualización de auditoría):**
   - Registro de acción `Programación de recolección` y subclase `Envío de notificación a transportista` para visualización en el frontend.

### Seguridad

- **Control de Acceso Basado en Roles (RBAC):** Únicamente los usuarios con rol autorizado (`Agente de EOL`, `Ejecutivo Element`, `Administrador Remarketing`) pueden ejecutar la confirmación de recolección y detonar el reenvío manual.
- **Protección de Datos Personales (Privacidad):** En los logs y bitácoras de auditoría no se exponen credenciales ni contraseñas. Los datos de contacto del cliente en sitio son utilizados exclusivamente para la logística del traslado de la unidad.
- **Seguridad en Tránsito:** Toda llamada entre el backend y el microservicio de notificaciones debe viajar cifrada mediante TLS 1.3 / HTTPS con autenticación mutua o tokens JWT de servicio.

### Supuestos

1. Los proveedores de recolección que figuran en el catálogo de Element cuentan con al menos una dirección de correo electrónico corporativo asignada y monitoreada para órdenes de servicio.
2. El servicio transversal de notificaciones (`monitor notifications`) ya cuenta con las políticas corporativas de salida configuradas (SPF, DKIM, DMARC) y entrega a dominios externos.
3. Los datos de contacto de recolección capturados en la solicitud inicial (o editados en la Etapa 1) se encuentran completos al momento de confirmar la Etapa 2 de Programación.
4. Para la versión MVP, la plantilla de correo será fija con contenido responsivo en formato HTML y texto plano (fallback).

### Riesgos

1. **Riesgo:** Correos rechazados o clasificados como Spam por los servidores de los proveedores.
   - **Mitigación:** Asegurar que los correos salgan desde el dominio oficial autenticado de Element Fleet y registrar cabeceras de entrega en la bitácora técnica.
2. **Riesgo:** Ausencia o desactualización del correo del proveedor en el catálogo al momento de programar.
   - **Mitigación:** Regla de negocio RN03 y CA06 implementadas; el sistema alerta inmediatamente al Agente de EOL en pantalla para que coordine la actualización en catálogo y ejecute el reintento.
3. **Riesgo:** Sobrecarga o indisponibilidad temporal del servicio de correo corporativo.
   - **Mitigación:** Desacoplamiento asíncrono (RN04 y CA04) que garantiza que la programación operativa del vehículo nunca quede bloqueada, complementado con la función de reintento manual (CA08).
