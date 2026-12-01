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
| Autor                | Guijarro, Gabriel (v1.0); user-story-analyst (v1.1, v1.2) |
| Versión             | 1.2 (propuesta para revisión) |
| Fecha de Versión    | 2026-11-06 |
| Aprobado por         | Pendiente (v1.0 aprobada por Anton, Alfonso; v1.1 y v1.2 sin aprobar) |
| Fecha de Aprobación | Pendiente |

## Historial de Cambios

| Versión | Motivo del Cambio | Realizado por | Fecha |
| -------- | ----------------- | ------------- | ----- |
| 1.0 | Creación del documento | Guijarro, Gabriel | 2026-11-04 |
| 1.1 | Disparador por clic en el ID de la solicitud; secciones y campos alineados con el prototipo del detalle; criterios reorganizados por condición | user-story-analyst | 2026-11-06 |
| 1.2 | Atención de observaciones: se agregan RN01–RN06; la lógica condicional se mueve a reglas de negocio; AC01 se reduce a un escenario base; se agregan AC03–AC08 (documentación, descripción del motivo, recolección, descripción del daño, solicitud inexistente, regreso al listado); ambigüedades y huecos documentados como pendientes | user-story-analyst | 2026-11-06 |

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

El Agente de EOL, desde el listado de Devoluciones, hace clic sobre el ID de una solicitud y el sistema muestra una pantalla de detalle, en modo consulta, con la información registrada de la solicitud, organizada en secciones numeradas. La visibilidad de ciertas secciones y campos depende de las reglas de negocio RN01–RN04.

Dependencias: US001 (listado de solicitudes, desde donde se dispara la consulta).

Trazabilidad: documento v1.0 de la US002; prototipos "Devoluciones" (disparador), encabezado y secciones 1–7 del detalle; observaciones de revisión recibidas el 2026-11-06 (RN01–RN05, ambigüedades, huecos y estructura de criterios).

Estado de la propuesta: RN01–RN05 provienen de las observaciones de revisión. RN06 y los comportamientos marcados como "pendiente de validar" son propuestas, no decisiones aprobadas (ver "Pendientes por validar").

## Historia

**Como** Agente de EOL

**Quiero** consultar el detalle de la información de las solicitudes que se han registrado en el módulo de Devoluciones de Remarketing Tool

**Para** poder consultar todos los datos de las solicitudes cuando sea necesario obtener alguna información específica.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL | Consulta el detalle de las solicitudes de devolución registradas. |
| Sistema | Presenta la información registrada de la solicitud en modo consulta conforme a las reglas de negocio. |

---

# Criterios de Aceptación

## AC01 – Consulta exitosa de detalle

**Dado que** existe una solicitud registrada

**Cuando** el usuario selecciona la solicitud desde el listado haciendo clic en su ID (columna ID SOLICITUD)

**Entonces** el sistema muestra la información registrada para dicha solicitud en modo consulta [RN05].

---

## AC02 – Estructura de la pantalla de detalle

**Dado que** se abrió el detalle de una solicitud

**Cuando** el sistema presenta la pantalla

**Entonces** muestra el **encabezado** con: ruta de navegación (Devoluciones > Id de solicitud), etiqueta "SOLICITUD DE DEVOLUCIÓN", Id de la solicitud, Estatus, Grupo económico, VIN de la unidad, Fecha de creación, Fecha de última actualización (fecha y hora) y Días transcurridos [RN06].

**Y** muestra las secciones, numeradas consecutivamente según las que apliquen [RNF01], en este orden:

1. **Datos de la unidad**: Correo electrónico, VIN, Grupo económico, Flota, Año, Marca, Modelo, Versión, Placa, Estado de emplacamiento, Tipo de placa; y PERSONAS DE CONTACTO (Nombre, Teléfono, Correo electrónico e indicador de contacto principal).
2. **Documentación** (solo si aplica [RN01]): ¿Cuenta con verificación vigente?, ¿Los documentos están vigentes?
3. **Motivo de devolución**: Motivo y, si aplica [RN02], Descripción del motivo.
4. **Ubicación del vehículo**: Código postal, Estado, Municipio, Colonia, Calle, Número, Referencias.
5. **Odómetro y telemetría**: Odómetro, ¿Tiene telemetría instalada?, ¿Se retiró el dispositivo?
6. **Tipo de ingreso**: Tipo de ingreso y, si aplica [RN03], Fecha de recolección y Horario.
7. **Tenencias y daños**: Tenencias a cargo de, Daños reportados y, si aplica [RN04], Descripción del daño.

---

## AC03 – Visualización de Documentación

**Dado que** se consulta el detalle de una solicitud

**Cuando** el Tipo de placa de la solicitud es Carga

**Entonces** se muestra la sección Documentación con los valores guardados.

**Y** cuando el Tipo de placa es diferente de Carga, la sección no se muestra y la numeración se recorre [RN01, RNF01].

---

## AC04 – Visualización de Descripción del motivo

**Dado que** se consulta el detalle de una solicitud

**Cuando** el Motivo de devolución es "Otro motivo"

**Entonces** la sección Motivo de devolución muestra el Motivo y la Descripción del motivo.

**Y** cuando el Motivo es diferente de "Otro motivo", no se muestra el campo Descripción del motivo [RN02].

---

## AC05 – Visualización de datos de recolección

**Dado que** se consulta el detalle de una solicitud

**Cuando** el Tipo de ingreso es Recolección

**Entonces** la sección Tipo de ingreso muestra, además del Tipo de ingreso, la Fecha de recolección y el Horario.

**Y** cuando el Tipo de ingreso es diferente de Recolección (p. ej., Entrega directa), no se muestran Fecha de recolección ni Horario [RN03].

---

## AC06 – Visualización de Descripción del daño

**Dado que** se consulta el detalle de una solicitud

**Cuando** el Daño reportado es distinto de "Ninguno"

**Entonces** la sección Tenencias y daños muestra, además de Tenencias a cargo de y Daños reportados, la Descripción del daño.

**Y** cuando el Daño reportado es "Ninguno", no se muestra el campo Descripción del daño [RN04].

---

## AC07 – Solicitud inexistente

**Dado que** se intenta abrir el detalle de una solicitud cuyo Id no existe, es inválido o no puede consultarse (error de consulta)

**Cuando** el sistema intenta cargar el detalle

**Entonces** el sistema no muestra información de ninguna solicitud e informa al usuario que no fue posible consultar la solicitud, permitiéndole regresar al listado.

*Pendiente de validar: texto del mensaje, diseño y si se distinguen los casos Id inválido, solicitud eliminada y error técnico (ver Hueco 2).*

---

## AC08 – Regreso al listado

**Dado que** el usuario se encuentra en el detalle de una solicitud

**Cuando** hace clic en "Devoluciones" de la ruta de navegación (Devoluciones > Id de solicitud)

**Entonces** el sistema regresa al listado de Devoluciones.

*Pendiente de validar: si se conservan los filtros y la página del listado al regresar.*

---

# Fuera de Alcance

- La presentación y manejo de la información de la línea de tiempo del flujo del proceso que seguirán las solicitudes, el registro y consulta de la información de cada paso, la administración de la documentación y las opciones de descarga a PDF de la información del avance de la solicitud, ya que cada una estará documentada en sus correspondientes historias de usuario.
- Edición de los datos de la solicitud desde esta pantalla [RN05].

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01 | Visualización de Documentación | La sección Documentación únicamente deberá mostrarse cuando la solicitud tenga configurado un Tipo de placa = Carga. |
| RN02 | Visualización de descripción del motivo | El campo Descripción del motivo únicamente deberá mostrarse cuando el motivo de devolución sea "Otro motivo". |
| RN03 | Visualización de datos de recolección | Los campos Fecha de recolección y Horario únicamente deberán mostrarse cuando el tipo de ingreso sea Recolección. |
| RN04 | Visualización de descripción del daño | El campo Descripción del daño únicamente deberá mostrarse cuando el daño reportado sea distinto de "Ninguno". |
| RN05 | Consulta en modo lectura | Toda la información presentada en la pantalla de detalle deberá visualizarse en modo consulta y no podrá ser modificada por el usuario. |
| RN06 | Días transcurridos (propuesta, pendiente de validar) | Los días transcurridos se calcularán como la diferencia en días naturales entre la fecha de creación y la fecha actual. Falta confirmar fecha final (¿fecha de cierre en solicitudes cerradas?), redondeo y días naturales vs. hábiles. |

---

# Diseños de Pantallas

## Pantalla Principal

Diseño o maqueta de la pantalla principal relacionada con la funcionalidad.

**Referencia:**

* Enlace: No definido
* Imagen: [disparador.png](../Insumos/imagenes/disparador.png) — Listado de Devoluciones; el disparador es el clic sobre el ID de la solicitud.
* Archivo: No definido

---

## Vista de Detalle

Diseño o maqueta que muestra el detalle de la información.

**Referencia:**

* Enlace: No definido
* Imagen: [Imagen1 .png](../Insumos/imagenes/Imagen1%20.png) — secciones 1 a 3. [imagen2.png](../Insumos/imagenes/imagen2.png) — secciones 4 a 7. Encabezado y variantes de la v1.0 en el documento [US002 v1.0](../Insumos/imagenes/US002_26057_MX_Returns%20Module_Consultar%20detalle%20para%20seguimiento%20de%20solicitud.docx).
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
* Archivo: No definido; pendiente para campos vacíos (Referencias, contactos secundarios).

---

## Mensajes de Error y Validaciones

Diseño de mensajes de error, advertencias y validaciones del sistema.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: No definido; pendiente para AC07.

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

Solicitud, unidad, contactos, motivo, ubicación, odómetro/telemetría, ingreso, tenencias y daños. Pendiente definir si el detalle lee la información actual de la unidad o la capturada al registrar la solicitud (Ambigüedad 4).

### Seguridad

Pendiente; la matriz de permisos por perfil no está definida en las fuentes consultadas.

### Supuestos

El detalle solo lee y muestra datos; no los modifica [RN05].

### Riesgos

La definición de origen de los datos (actual vs. capturados al registrar) es crítica y puede cambiar el modelo y el alcance.

---

# Anexo – Requerimientos no funcionales

| Req. no funcional # | Nombre | Descripción |
| ------------------- | ------ | ----------- |
| RNF01 | Numeración de las secciones de información | La numeración de las secciones varía según la cantidad de secciones a mostrar de acuerdo con las condiciones de la solicitud (RN01). |

---

# Pendientes por validar (propuesta, no aprobada)

## Ambigüedades

1. **Días transcurridos**: confirmar RN06 (fecha inicial = creación; fecha final; redondeo; días naturales vs. hábiles). El encabezado del prototipo muestra 83 días con creación 14 ago 2026 y actualización 17 ago 2026, lo que parece dato de maqueta.
2. **Contacto principal**: qué valor se muestra (el prototipo muestra la etiqueta "Principal"), si puede haber más de uno y si siempre existe uno.
3. **Listado de contactos**: orden de visualización, máximo de registros y comportamiento con más de un contacto.
4. **Información histórica (crítica)**: ¿se muestra la información actual de la unidad (Opción A) o la capturada al registrar la solicitud (Opción B)? La v1.0 indica "valores guardados para la solicitud seleccionada", lo que sugiere B, pero no está confirmado.

## Huecos funcionales

1. **Navegación de regreso**: cubierto en AC08 solo para el breadcrumb; falta confirmar si hay otro control de regreso y si se conservan filtros/página.
2. **Solicitud inexistente**: AC07 propone un comportamiento mínimo; faltan mensajes y distinción de casos (Id inválido, eliminada, error de consulta).
3. **Solicitud cancelada**: no se define si puede consultarse. US001 excluye canceladas del listado; confirmar si por esa vía no se llega a ellas o si hay otro acceso (p. ej., enlace directo).
4. **Sin contactos secundarios**: no se define qué se muestra; ¿solo el principal?
5. **Sin referencias**: ¿se oculta el campo, se muestra vacío o "Sin información"?

## Otros

- **Estatus en el encabezado**: el prototipo muestra "En proceso", que no está entre los estatus del listado (Solicitud, Recolección, Documentación, Baja de placas, Venta o subasta, Cerrado).
- **Telemetría**: ¿"¿Se retiró el dispositivo?" se muestra solo si hay telemetría instalada?
- **Perfiles y permisos** de acceso al detalle.
