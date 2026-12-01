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
| Proyecto             | PR-26057 MX Vehicle Returns Module |
| Autor                | Guijarro, Gabriel (v1.0); user-story-analyst (v1.1) |
| Versión             | 1.1 (propuesta para revisión) |
| Fecha de Versión    | 2026-11-06 |
| Aprobado por         | Pendiente (v1.0 aprobada por Anton, Alfonso; v1.1 sin aprobar) |
| Fecha de Aprobación | Pendiente |

## Historial de Cambios

| Versión | Motivo del Cambio | Realizado por | Fecha |
| -------- | ----------------- | ------------- | ----- |
| 1.0 | Creación del documento | Guijarro, Gabriel | 2026-11-04 |
| 1.1 | Se define como disparador el clic sobre el ID de la solicitud en el listado (prototipo "Devoluciones"); se alinean las secciones y campos con el prototipo del detalle (se agrega telemetría y se muestra Documentación según tipo de placa); los criterios de aceptación se reorganizan por condición de la solicitud; pendientes visibles | user-story-analyst | 2026-11-06 |

---

# Historia de Usuario

| Campo                       | Valor |
| --------------------------- | ----- |
| Enlace Jira/Azure DevOps    | Pendiente |
| Resumen                     | Consultar la información detallada de las solicitudes de devolución de unidades registradas en el sistema. |
| Título de la Historia      | US002_26057_MX_Returns Module_Consultar detalle para seguimiento de solicitud |
| Requerimiento Funcional     | R08. Internal tracking |
| Estimación                 | Por definir |
| Sprint                      | Por definir |
| Nivel de Impacto de Negocio | Muy Alta |

---

# Descripción

El Agente de EOL, desde el listado de Devoluciones, hace clic sobre el ID de una solicitud y el sistema muestra una pantalla de detalle con los datos capturados al registrarla, organizados en secciones numeradas.

Dependencias: US001 (listado de solicitudes, desde donde se dispara la consulta).

Trazabilidad: documento v1.0 de la US002; prototipos "Devoluciones" (listado, disparador), "Encabezado" y secciones 1–3 (Datos de la unidad, Documentación, Motivo de devolución) y 4–7 (Ubicación del vehículo, Odómetro y telemetría, Tipo de ingreso, Tenencias y daños).

Cambios respecto a la v1.0: (a) el disparador pasa de "clic sobre el renglón" a "clic sobre el ID de la solicitud" (hipervínculo en la columna ID SOLICITUD); (b) la sección Odómetro pasa a "Odómetro y telemetría" e incluye "¿Tiene telemetría instalada?" y "¿Se retiró el dispositivo?"; (c) los criterios se separan por condición porque el prototipo muestra combinaciones (p. ej., placa Carga + motivo diferente de "Otro motivo" + Recolección + daños) que no encajaban en los dos escenarios cerrados de la v1.0.

## Historia

**Como** Agente de EOL

**Quiero** consultar el detalle de la información de las solicitudes que se han registrado en el módulo de Devoluciones de Remarketing Tool

**Para** poder consultar todos los datos de las solicitudes cuando sea necesario obtener alguna información específica.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL | Consulta el detalle de las solicitudes de devolución registradas. |
| Sistema | Presenta los valores guardados de la solicitud seleccionada conforme a las reglas indicadas. |

---

# Criterios de Aceptación

## CA01 – Disparador: abrir el detalle desde el ID de la solicitud

**Dado que** me encuentro en el listado de Devoluciones y identifico la solicitud que requiero consultar

**Cuando** hago clic sobre el ID de la solicitud (columna ID SOLICITUD, mostrado como enlace; p. ej., R000150, E000149)

**Entonces** el sistema presenta la pantalla de detalle de esa solicitud con los valores guardados al registrarla.

**Y** hacer clic en otra parte del renglón no abre el detalle (pendiente de validar con el analista si el renglón completo también debe ser clicable; la v1.0 indicaba clic sobre el renglón).

---

## CA02 – Encabezado de la pantalla

**Dado que** se abrió el detalle de una solicitud

**Cuando** se presenta la pantalla

**Entonces** el encabezado muestra:

- Ruta de navegación (Devoluciones > Id de solicitud); "Devoluciones" permite regresar al listado.
- Etiqueta "SOLICITUD DE DEVOLUCIÓN"
- Id de la solicitud
- Estatus de la solicitud
- Grupo económico
- VIN de la unidad a devolver
- Fecha de creación de la solicitud
- Fecha de última actualización (fecha y hora)
- Días transcurridos

---

## CA03 – Secciones comunes (siempre visibles)

**Dado que** se abrió el detalle de una solicitud

**Cuando** se presenta el cuerpo de la pantalla

**Entonces** se muestran, en este orden y con numeración consecutiva [RNF01], las siguientes secciones con los valores guardados:

- **Datos de la unidad** (subtítulo: "Contacto e identificación del vehículo"): Correo electrónico, VIN, Grupo económico, Flota, Año, Marca, Modelo, Versión, Placa, Estado de emplacamiento, Tipo de placa.
  - **PERSONAS DE CONTACTO** (listado): por cada contacto, Nombre, Teléfono, Correo electrónico e indicador "Principal" en el contacto principal.
- **Motivo de devolución** (subtítulo: "Razón por la que se devuelve la unidad"): Motivo.
- **Ubicación del vehículo** (subtítulo: "Dirección donde se encuentra la unidad"): Código postal, Estado, Municipio, Colonia, Calle, Número, Referencias.
- **Odómetro y telemetría** (subtítulo: "Kilometraje y dispositivo de rastreo"): Odómetro (km), ¿Tiene telemetría instalada?, ¿Se retiró el dispositivo?
- **Tipo de ingreso** (subtítulo: "Cómo llegará la unidad al patio"): Tipo de ingreso.
- **Tenencias y daños** (subtítulo: "Administración de tenencias y estado de la unidad"): Tenencias a cargo de, Daños reportados.

---

## CA04 – Sección Documentación cuando el Tipo de placa es Carga

**Dado que** la solicitud tiene Tipo de placa igual a Carga

**Cuando** se presenta el detalle

**Entonces** se muestra la sección **Documentación** (subtítulo: "Tarjeta de circulación y documentos de la unidad") después de Datos de la unidad, con "¿Cuenta con verificación vigente?" y "¿Los documentos están vigentes?" y sus respuestas guardadas.

**Y** cuando el Tipo de placa es diferente de Carga, la sección no se muestra y la numeración de las secciones se recorre [RNF01].

---

## CA05 – Descripción del motivo cuando el Motivo es "Otro motivo"

**Dado que** la solicitud tiene Motivo de devolución igual a "Otro motivo"

**Cuando** se presenta la sección Motivo de devolución

**Entonces** se muestran el Motivo y la **Descripción del motivo**.

**Y** cuando el Motivo es diferente de "Otro motivo" (p. ej., "Desflote"), solo se muestra el Motivo.

---

## CA06 – Tipo de ingreso "Recolección"

**Dado que** la solicitud tiene Tipo de ingreso igual a "Recolección"

**Cuando** se presenta la sección Tipo de ingreso

**Entonces** se muestran Tipo de ingreso, **Fecha de recolección** y **Horario** (p. ej., "10:00 a 12:00 pm").

**Y** cuando el Tipo de ingreso es "Entrega directa", solo se muestra el Tipo de ingreso.

---

## CA07 – Daños reportados

**Dado que** la solicitud tiene daños reportados con un valor diferente de "Ninguno" (p. ej., "Daños estéticos")

**Cuando** se presenta la sección Tenencias y daños

**Entonces** se muestran Tenencias a cargo de, Daños reportados y **Descripción del daño**.

**Y** cuando Daños reportados es "Ninguno", se muestran Tenencias a cargo de y Daños reportados con el valor "Ninguno", sin Descripción del daño.

---

## CA08 – Numeración dinámica de las secciones

**Dado que** el número de secciones varía según las condiciones de la solicitud (CA04)

**Cuando** se presenta el detalle

**Entonces** las secciones se numeran de forma consecutiva desde 1, en el orden: Datos de la unidad, Documentación (si aplica), Motivo de devolución, Ubicación del vehículo, Odómetro y telemetría, Tipo de ingreso, Tenencias y daños [RNF01].

*Ejemplo del prototipo (placa Carga, motivo "Desflote", Recolección, daños estéticos): 1 Datos de la unidad, 2 Documentación, 3 Motivo de devolución, 4 Ubicación del vehículo, 5 Odómetro y telemetría, 6 Tipo de ingreso, 7 Tenencias y daños.*

---

# Fuera de Alcance

- La presentación y manejo de la información de la línea de tiempo del flujo del proceso que seguirán las solicitudes, el registro y consulta de la información de cada paso, la administración de la documentación y las opciones de descarga a PDF de la información del avance de la solicitud, ya que cada una estará documentada en sus correspondientes historias de usuario.
- Edición de los datos de la solicitud desde esta pantalla.

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| N/A | N/A | N/A (la v1.0 no define reglas de negocio; las condiciones de visibilidad por tipo de placa, motivo, tipo de ingreso y daños están en los criterios CA04–CA07). |

---

# Diseños de Pantallas

## Pantalla Principal

Diseño o maqueta de la pantalla principal relacionada con la funcionalidad.

**Referencia:**

* Enlace: No definido
* Imagen: [disparador.png](../Insumos/imagenes/disparador.png) — Listado de Devoluciones; el disparador es el clic sobre el ID de la solicitud (columna ID SOLICITUD).
* Archivo: No definido

---

## Vista de Detalle

Diseño o maqueta que muestra el detalle de la información.

**Referencia:**

* Enlace: No definido
* Imagen: [Imagen1 .png](../Insumos/imagenes/Imagen1%20.png) — secciones 1 Datos de la unidad, 2 Documentación, 3 Motivo de devolución. [imagen2.png](../Insumos/imagenes/imagen2.png) — secciones 4 Ubicación del vehículo, 5 Odómetro y telemetría, 6 Tipo de ingreso, 7 Tenencias y daños. Encabezado y variantes de la v1.0 en el documento [US002 v1.0](../Insumos/imagenes/US002_26057_MX_Returns%20Module_Consultar%20detalle%20para%20seguimiento%20de%20solicitud.docx).
* Archivo: No definido

---

## Ventanas Modales

Representación de ventanas emergentes, confirmaciones o formularios secundarios.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: No aplica; no se define modal.

---

## Exportaciones

Ejemplo de salida esperada para archivos exportados (Excel, PDF, CSV, etc.).

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: No aplica; la descarga a PDF está fuera de alcance de esta historia.

---

## Estado Sin Información

Diseño que se mostrará cuando no existan datos disponibles.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: No definido; pendiente (ver preguntas pendientes).

---

## Mensajes de Error y Validaciones

Diseño de mensajes de error, advertencias y validaciones del sistema.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: No definido; pendiente.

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

Pendiente.

### APIs e Integraciones

Lectura de la solicitud por Id desde el listado. Contrato pendiente.

### Modelo de Datos

Solicitud, unidad, contactos, motivo, ubicación, odómetro/telemetría, ingreso, tenencias y daños, según lo capturado en el registro (HU de registro). Detalle pendiente.

### Seguridad

Pendiente; la matriz de permisos por perfil no está definida en las fuentes consultadas.

### Supuestos

El detalle solo lee y muestra datos previamente capturados; no se modifican.

### Riesgos

Ver preguntas pendientes.

---

# Anexo – Requerimientos no funcionales

| Req. no funcional # | Nombre | Descripción |
| ------------------- | ------ | ----------- |
| RNF01 | Numeración de las secciones de información | La numeración de las secciones varía según la cantidad de secciones a mostrar de acuerdo con las condiciones de la solicitud (CA04–CA08). |

---

# Pendientes por validar (propuesta, no aprobada)

1. **Disparador**: ¿solo el ID es clicable o también el renglón completo? (v1.0 decía renglón; la indicación actual y el prototipo señalan el ID).
2. **Estatus**: el prototipo del encabezado muestra "En proceso", pero el listado maneja Solicitud, Recolección, Documentación, Baja de placas, Venta o subasta y Cerrado. ¿Qué valor se muestra en el encabezado?
3. **Telemetría**: ¿"¿Se retiró el dispositivo?" se muestra solo si "¿Tiene telemetría instalada?" = Sí? ¿Cómo se muestra cuando no hay telemetría?
4. **Documentación**: ¿se muestra solo con placa Carga (como en v1.0) o en otros casos? El prototipo la muestra con placa Carga.
5. **Días transcurridos**: regla de cálculo (¿hasta hoy o hasta el cierre? ¿días naturales?). El ejemplo muestra 83 días con creación 14 ago 2026 y actualización 17 ago 2026, lo que sugiere un dato de maqueta.
6. **Secciones por estatus**: ¿el detalle cambia según el estatus (backlog definitivo lo sugería en la v1.1 anterior de HU-PB-002)? No se incluye aquí por no estar en la v1.0 ni en los prototipos.
7. **Perfiles y permisos** de acceso al detalle; estado sin información y mensajes de error.
