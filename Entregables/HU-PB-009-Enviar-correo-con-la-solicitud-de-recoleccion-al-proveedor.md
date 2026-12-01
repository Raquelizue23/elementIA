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
| Resumen                     | Enviar correo con la solicitud de recolección al proveedor |
| Título de la Historia      | US009_26057_MX_Returns Module_Enviar correo con la solicitud de recolección al proveedor |
| Requerimiento Funcional     | CMP000-RF005 |
| Estimación                 | Pendiente; no definida en el backlog |
| Sprint                      | Pendiente; no definido |
| Nivel de Impacto de Negocio | Pendiente; no definido |

---

# Descripción

El backlog definitivo confirma el envío automático al correo registrado del proveedor cuando se confirma la programación, con datos de solicitud, VIN, unidad, cliente, patio y fecha/hora. También exige registrar el resultado y mostrar error.

Dependencias: US008 debe confirmar la programación; correo del proveedor registrado en el catálogo; mecanismo existente de notificación por correo.

Análisis: propuesta para revisión; no aprobada. Plantilla, destinatarios adicionales, datos de contacto que se incluyen, idioma, mecanismo de reintento y criterios de fallo. La respuesta de dudas confirma que se notificará al proveedor y que las plantillas deben construirse.

Trazabilidad: [backlog definitivo (Historias de usuario)](../Insumos/Backlog%20definitivo%20Remarketing%2003112026%20%281%29.xlsx); [definiciones de negocio MVP](../Insumos/MX%20Vehicles%20Returns%20Module%20%E2%80%93%20Validaci%C3%B3n%20de%20Definiciones%20de%20Negocio%20para%20MVP%20%281%29.docx); [respuestas a dudas](../Insumos/Remarketing%20Tool%20-%20Devoluciones%20-%20Dudas%20%281%29.docx); [prototipo](../Insumos/Flujo%20Ejecutivo_v5_2%201.html).

## Historia

**Como** Agente de EOL

**Quiero** que el sistema notifique al proveedor cuando se confirme una recolección

**Para** compartir oportunamente los datos necesarios para coordinar el servicio.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL | Ejecuta o consulta la capacidad descrita en la historia, conforme a su perfil. |
| Sistema | Valida, persiste y presenta el resultado conforme a las reglas indicadas. |

---

# Criterios de Aceptación

## CA01

**Dado que** se confirma la programación de una recolección

**Cuando** el sistema procesa el evento

**Entonces** envía un correo a la dirección registrada del proveedor asignado.

---

## CA02

**Dado que** el correo se genera correctamente

**Cuando** el sistema arma el contenido

**Entonces** incluye número de solicitud, VIN, número económico/unidad, cliente, patio destino y fecha/hora programada; los datos de contacto se incluyen si se validan con negocio.

---

## CA03

**Dado que** el servicio de correo informa un error

**Cuando** termina el intento de envío

**Entonces** el usuario recibe un mensaje informativo y se registra el error para seguimiento operativo; no se presenta el envío como exitoso.

---

## CA04

**Dado que** se procesa cualquier intento

**Cuando** el sistema registra su resultado

**Entonces** la bitácora permite identificar el resultado de envío exitoso o fallido asociado a la solicitud.

---

# Fuera de Alcance

- Modificar/cancelar la programación; notificaciones al cliente por cierre de venta (consideradas en US015); gestión de direcciones/catálogos de proveedor.

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01 | Evento de envío | El correo se envía automáticamente cuando la programación de recolección queda confirmada. |
| RN02 | Destinatario | Se utiliza la dirección registrada para el proveedor seleccionado. |
| RN03 | Contenido mínimo | El correo incluye número de solicitud, VIN, número económico/unidad, cliente, patio destino y fecha/hora programada. |
| RN04 | Resultado de envío | El resultado exitoso o error se registra; si falla, se informa al usuario y se registra el incidente. |
| RN05 | Plantilla | El negocio confirma que se requieren plantillas, pero contenido final y datos de contacto están pendientes. |

---

# Diseños de Pantallas

## Pantalla Principal

Diseño o maqueta de la pantalla principal relacionada con la funcionalidad.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — No hay diseño de correo/plantilla en el prototipo. La vista Detalle es referencia para mostrar la programación y el resultado del envío si se aprueba.

---

## Vista de Detalle

Diseño o maqueta que muestra el detalle de la información.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — Vista Detalle de Solicitud, solo referencia para mostrar la programación y resultado del envío.

---

## Ventanas Modales

Representación de ventanas emergentes, confirmaciones o formularios secundarios.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — No se define modal de correo.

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
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — Se debe mostrar error de envío según backlog; mensaje y diseño no definidos.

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

Servicio existente de envío de correo; dirección de proveedor en catálogo; registro del resultado en bitácora. Contratos/reintentos pendientes.

### Modelo de Datos

Programación, proveedor, destinatario, mensaje/plantilla, estado de envío y evento de bitácora. Se reutilizan las entidades y repositorios del dominio de Remarketing; esquema definitivo pendiente.

### Seguridad

Reutilizar autenticación, perfilamiento y controles existentes de acceso a datos/documentos (RNF-002); no se crean roles. La matriz concreta de permisos para la operación está pendiente.

### Supuestos

La dirección de proveedor existe y está disponible en el catálogo; no se suponen reintentos automáticos.

### Riesgos

Correo incorrecto, plantilla no aprobada o fallos no identificables pueden impedir la coordinación de recolección.