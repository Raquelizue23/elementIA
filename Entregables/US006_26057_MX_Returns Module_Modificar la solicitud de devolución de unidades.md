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
| Versión             | 1.0 (propuesta para revisión) |
| Fecha de Versión    | 2026-11-09 |
| Aprobado por         | Pendiente |
| Fecha de Aprobación | Pendiente |

## Historial de Cambios

| Versión | Motivo del Cambio | Realizado por | Fecha |
| -------- | ----------------- | ------------- | ----- |
| 1.0 | Creación inicial de la historia de usuario basada en el prototipo interactivo [Flujo Ejecutivo_v9.html](../Insumos/Flujo%20Ejecutivo_v9.html), la imagen de cabecera de detalle de solicitud con las acciones de Editar y Cancelar, las definiciones de estados para modificación/cancelación y el requerimiento CMP000-RF002 del backlog consolidado de Remarketing Tool. | user-story-analyst | 2026-11-09 |

---

# Historia de Usuario

| Campo                       | Valor |
| --------------------------- | ----- |
| Enlace Jira/Azure DevOps    | Pendiente |
| Resumen                     | Modificar los datos registrados de una solicitud de devolución o cancelarla cuando las reglas de negocio y los estados del flujo lo permitan. |
| Título de la Historia      | US006_26057_MX_Returns Module_Modificar la solicitud de devolución de unidades |
| Requerimiento Funcional     | CMP000-RF002 |
| Estimación                 | Pendiente; por definir con el equipo de desarrollo |
| Sprint                      | Pendiente; por definir |
| Nivel de Impacto de Negocio | Alta |

---

# Descripción

En el módulo de Devoluciones (Returns Module) de la herramienta Remarketing Tool, los usuarios con rol Agente de EOL (Ejecutivo Element) requieren la capacidad de **modificar** la información capturada en una solicitud de devolución o **cancelar** definitivamente el trámite cuando este no deba continuar.

Con base en la lógica de negocio implementada en el prototipo [Flujo Ejecutivo_v9.html](../Insumos/Flujo%20Ejecutivo_v9.html), estas dos acciones críticas de cabecera están gobernadas por condiciones estrictas de estatus y etapas del proceso:

1. **Modificación de la Solicitud (Edición global)**:
   - **Condición de habilitación**: La solicitud debe encontrarse en estatus **"Nueva"** o **"En proceso"** y dentro de las etapas iniciales del proceso: **Etapa 1 (Solicitud creada)** o **Etapa 2 (Programación de recolección / entrega)** (`current <= 2`), o bien en estatus **"Pendiente"** cuando la solicitud fue devuelta al cliente para corrección y aún no se ha reenviado (`isPending && !resubmitted`).
   - **Comportamiento en pantalla**: Al presionar el botón `[Editar]`:
     - El encabezado muestra el distintivo visual `Modo edición` (chip azul `#00B4E1` con icono de lápiz) y oculta los botones de acción estándar.
     - Las secciones del detalle transforman sus campos informativos en controles de captura interactivos (textos, selects, radios, áreas de texto, selectores de fecha).
     - Se protegen los campos maestros del vehículo provenientes del contrato (VIN, placas, cliente/grupo, flota, marca, modelo, año, versión), los cuales se mantienen en modo solo lectura (`ro` / `lock`).
     - Se despliega una barra fija inferior con el estado de cambios (*"Sin cambios todavía."* / *"Tienes cambios sin guardar."*) y los botones de acción `[Descartar]` (cancela la edición y restaura los valores) y `[Guardar cambios]` (habilitado únicamente si existen modificaciones válidas respecto al estado original).
   - **Bloqueo de edición**: A partir de la **Etapa 3 (Entrega a patio)** o posterior, o cuando la solicitud se encuentra en estatus **"Completada"** o **"Cancelada"**, el botón `[Editar]` se deshabilita mostrando el motivo del bloqueo (ej. *"La solicitud está cerrada y ya no admite cambios."* o *"La edición y cancelación solo están disponibles hasta que se programa la entrega."*).

2. **Cancelación de la Solicitud**:
   - **Condición de habilitación**: La solicitud puede cancelarse mientras se encuentre activa y **antes de que la unidad ingrese físicamente al patio de recepción** (`!isDone && !isCancelled && !r.arrival`). Esto permite cancelar durante las etapas 1 y 2, e incluso durante la etapa 3 siempre y cuando el patio aún no haya confirmado la recepción de la unidad (`arrival == null`).
   - **Comportamiento en pantalla**: Al presionar `[Cancelar solicitud]` (botón con borde rojo `#C93B3B` e icono de cancelación):
     - El sistema despliega una ventana modal de confirmación advirtiendo: *"¿Estás seguro de que quieres cancelar esta solicitud? La solicitud [ID] se cancelará y los datos se perderán. Esta acción no se puede deshacer."*
     - Al confirmar mediante `[Sí, cancelar solicitud]`, el estatus de la solicitud cambia a **"Cancelada"**, se registra al usuario y timestamp del evento, se ocultan permanentemente los botones `[Editar]` y `[Cancelar solicitud]`, se retira el stepper operativo y se muestra un banner de advertencia gris indicando *"Solicitud cancelada"* con los datos del responsable y fecha.
   - **Bloqueo de cancelación**: Una vez que la unidad es recibida en patio (`arrival != null`), o si la solicitud ya está cerrada/completada (`isDone`) o previamente cancelada (`isCancelled`), el botón `[Cancelar solicitud]` se oculta completamente.

### Dependencias
- **Predecesoras**:
  - `US001 / US002`: Consulta del listado y visualización del detalle de la solicitud.
  - `US003 (sub-historias US003_1 a US003_5)`: Registro inicial de la solicitud con sus datos de unidad, ubicación, contactos, odometría y tipo de entrega.
- **Sucesoras / Relacionadas**:
  - `US008`: Programación de recolección (Etapa 2).
  - `US011`: Registro de llegada a patio (evento `arrival` que bloquea irrevocablemente la cancelación).

### Trazabilidad
- Prototipo interactivo de referencia: [Flujo Ejecutivo_v9.html](../Insumos/Flujo%20Ejecutivo_v9.html) (definición de variables `canEdit`, `editLocked`, `editReason`, `canCancel`, `openCancel`, `startEdit`, `saveEdit`, `cancelEdit`, `EDITABLE` y `changed`).
- Imagen de interfaz de usuario proporcionada: Cabecera de detalle de solicitud [R000148] con estatus `En proceso` y botones `[Editar]`, `[Cancelar solicitud]`, `[Descargar PDF]` y `[Subir documento]`.
- Requerimiento base: [ELEMENT-REMARKETING-AlcanceFuncionalDetallado-V01.00@20261013-1800HRS (1).docx](../docs/ELEMENT-REMARKETING-AlcanceFuncionalDetallado-V01.00@20261013-1800HRS%20(1).docx) (CMP000-RF002).

## Historia

**Como** Agente de EOL (Ejecutivo Element)

**Quiero** modificar los datos capturados de una solicitud de devolución o cancelarla cuando la operación lo requiera

**Para** mantener la información veraz y actualizada antes del arribo de la unidad y dar de baja formalmente solicitudes que no deban continuar en el proceso de Remarketing.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL (Ejecutivo Element) | Evalúa la necesidad de ajustar datos de la solicitud o cancelarla; ejecuta la edición y confirma los cambios o la cancelación definitiva en el sistema. |
| Sistema (Remarketing Tool) | Evalúa las reglas de habilitación de edición y cancelación según estatus y etapa; activa los controles de captura protegiendo los datos maestros del vehículo; valida consistencia de datos modificados; persiste cambios con fecha de actualización; procesa la cancelación y bloquea acciones posteriores. |

---

# Criterios de Aceptación

## CA01 – Disponibilidad y visualización de botones Editar y Cancelar solicitud

**Dado que** existe una solicitud de devolución registrada en el sistema

**Cuando** el Agente de EOL visualiza el encabezado de la pantalla de detalle de la solicitud

**Entonces** el sistema muestra el botón `[Editar]` (con icono de lápiz, borde azul `#00B4E1`, fondo blanco y texto `#222432`) si la solicitud cumple las condiciones de edición: estatus "Nueva" o "En proceso" en Etapa 1 o Etapa 2 (`current <= 2`), o estatus "Pendiente" con corrección no reenviada [RN01, RN03]

**Y** muestra el botón `[Cancelar solicitud]` (con icono de cancelación, borde rojo `#C93B3B`, fondo blanco y texto `#C93B3B`) si la solicitud cumple las condiciones de cancelación: estatus activo diferente de "Completada" y "Cancelada", y la unidad aún no ha ingresado a patio (`arrival == null`) [RN01, RN02].

---

## CA02 – Bloqueo de la acción de Edición fuera de ventana permitida

**Dado que** una solicitud de devolución se encuentra en alguna de las siguientes condiciones:
1. Estatus "Completada" (solicitud cerrada en Etapa 7) [RN03]
2. Estatus "Cancelada" [RN03]
3. Etapa 3 ("Entrega a patio") o posterior (`current > 2`), o la unidad ya cuenta con registro de llegada a patio (`arrival != null`) [RN03]
4. Estatus "Pendiente" con corrección enviada a revisión (`resubmitted != null`) [RN03]

**Cuando** el usuario visualiza el encabezado del detalle de la solicitud

**Entonces** el sistema no permite editar la solicitud y muestra el botón `[Editar]` deshabilitado con estilo grisáceo (fondo `#EEEEEF`, texto `#A9AAAF`, cursor `not-allowed`)

**Y** al pasar el cursor sobre el botón muestra el mensaje explicativo correspondiente:
- Para solicitudes completadas: *"La solicitud está cerrada y ya no admite cambios."*
- Para solicitudes en etapa 3 o posterior: *"La edición y cancelación solo están disponibles hasta que se programa la entrega."*
- Para solicitudes pendientes reenviadas: *"Corrección en revisión."*

---

## CA03 – Bloqueo de la acción de Cancelación tras arribo a patio o cierre

**Dado que** la unidad asociada a la solicitud ya cuenta con confirmación de llegada registrada en patio (`arrival != null`), o la solicitud se encuentra en estatus "Completada" o "Cancelada" [RN02]

**Cuando** el usuario visualiza el encabezado de la solicitud

**Entonces** el sistema oculta completamente el botón `[Cancelar solicitud]`, impidiendo cualquier intento de cancelación del trámite.

---

## CA04 – Activación de la interfaz en Modo Edición

**Dado que** el botón `[Editar]` se encuentra habilitado

**Cuando** el Agente de EOL hace clic sobre el botón `[Editar]`

**Entonces** el sistema activa el estado de edición global (`editing = true`) e inicializa un borrador con los datos actuales (`draft`)

**Y** en la cabecera de la solicitud despliega un chip distintivo con el texto *"Modo edición"* (fondo azul `#00B4E1`, texto blanco `#FFFFFF` e icono de lápiz)

**Y** oculta temporalmente los botones de cabecera (`[Editar]`, `[Cancelar solicitud]`, `[Descargar PDF]`, `[Subir documento]`) [RN04]

**Y** transforma los campos editables de las secciones de detalle en controles de captura de formulario interactivos [RN05]

**Y** despliega en la parte inferior de la ventana una barra de acciones fija con el estado de cambios y los botones `[Descartar]` y `[Guardar cambios]` [RN08].

---

## CA05 – Protección de datos maestros del vehículo (campos de solo lectura)

**Dado que** la solicitud se encuentra activa en Modo Edición

**Cuando** el Agente de EOL visualiza la sección "Datos de la unidad"

**Entonces** el sistema mantiene en modo estricto de solo lectura (`ro` / `lock`) los campos provenientes del contrato y del catálogo maestro de vehículos: VIN, Grupo económico / Cliente, Flota, Año, Marca, Modelo, Versión, Placa, Estado de emplacamiento y Tipo de placa [RN06]

**Y** no permite modificar ninguno de estos valores bajo ninguna circunstancia dentro de esta pantalla.

---

## CA06 – Edición y validaciones de campos permitidos

**Dado que** la solicitud se encuentra activa en Modo Edición

**Cuando** el Agente de EOL interactúa con los campos permitidos [RN05]

**Entonces** el sistema aplica las siguientes reglas de edición y validación en tiempo real:
1. **Personas de contacto**: Permite editar Nombre, Teléfono (restringido a exactamente 10 dígitos numéricos) y Correo electrónico (validación de formato `@`).
2. **Documentación**: Permite alternar las respuestas de verificación y documentos vigentes (si aplica por placa Carga).
3. **Motivo de devolución**: Permite cambiar el motivo mediante selector; si se selecciona "Otro motivo", habilita como obligatorio el campo "Descripción del motivo".
4. **Ubicación del vehículo**: Permite capturar el Código Postal (exactamente 5 dígitos); al completarse consulta y autocompleta Estado y Municipio en modo lectura, habilita la selección de Colonia mediante menú desplegable y permite capturar Calle, Número y Referencias [RN07].
5. **Odómetro y telemetría**: Permite actualizar el kilometraje del Odómetro (numérico) y las opciones de telemetría.
6. **Tipo de ingreso**: Permite alternar entre "Recolección" y "Entrega directa". Si se selecciona "Recolección", permite ajustar la Fecha propuesta (con DatePicker de días hábiles) y el Horario.
7. **Tenencias y daños**: Permite modificar el responsable de tenencias y el reporte de daños; si se indica daño diferente de "Ninguno", exige seleccionar al menos un tipo de daño y capturar la descripción del daño.

---

## CA07 – Descarte de modificaciones en Modo Edición

**Dado que** el Agente de EOL se encuentra en Modo Edición y ha modificado uno o más campos

**Cuando** hace clic sobre el botón `[Descartar]` de la barra fija inferior

**Entonces** el sistema desecha todas las modificaciones realizadas en el borrador (`draft = null`), desactiva el Modo Edición (`editing = false`), retira la barra inferior y el chip *"Modo edición"*, y restaura la visualización de la solicitud en modo consulta con sus valores originales intactos.

---

## CA08 – Habilitación condicional y guardado de cambios

**Dado que** la solicitud está en Modo Edición

**Cuando** no se ha realizado ningún cambio respecto al estado original o alguno de los campos modificados contiene errores de validación

**Entonces** la barra inferior muestra el texto *"Sin cambios todavía."* y el botón `[Guardar cambios]` se mantiene deshabilitado (fondo `#EEEEEF`, texto `#A9AAAF`, cursor `not-allowed`) [RN08]

**Y cuando** existen cambios válidos y todos los campos obligatorios cumplen las validaciones (`changed == true`)

**Entonces** la barra inferior muestra el texto *"Tienes cambios sin guardar."* y el botón `[Guardar cambios]` se habilita (fondo azul `#00B4E1`, texto blanco `#FFFFFF`, cursor `pointer`)

**Y al hacer clic en `[Guardar cambios]`**:
- El sistema persiste los datos modificados en el registro de la solicitud.
- Actualiza la fecha y hora de "Última actualización" en el encabezado con la fecha/hora actual del sistema.
- Cierra el Modo Edición y retira la barra inferior fija.
- Muestra una notificación emergente tipo toast con el mensaje *"Cambios guardados"* (o *"Corrección enviada a revisión"* si el estatus original era Pendiente) [RN12].
- Presenta el detalle de la solicitud en modo consulta con los nuevos valores reflejados.

---

## CA09 – Despliegue de ventana modal de Cancelación de solicitud

**Dado que** el botón `[Cancelar solicitud]` se encuentra visible y habilitado (solicitud activa previa a llegada a patio) [RN02]

**Cuando** el Agente de EOL hace clic en el botón `[Cancelar solicitud]`

**Entonces** el sistema despliega una ventana modal de confirmación con:
- Título: *"¿Estás seguro de que quieres cancelar esta solicitud?"*
- Texto de advertencia: *"La solicitud [ID] se cancelará y los datos se perderán. Esta acción no se puede deshacer."*
- Botón secundario: `[Cancelar]` (que cierra el modal sin alterar la solicitud).
- Botón principal de acción: `[Sí, cancelar solicitud]` (con estilo de alerta: fondo rojo `#C93B3B`, texto blanco `#FFFFFF`).

---

## CA10 – Confirmación de cancelación y cambio irreversible de estatus

**Dado que** la ventana modal de cancelación de solicitud se encuentra abierta

**Cuando** el Agente de EOL hace clic en `[Sí, cancelar solicitud]`

**Entonces** el sistema actualiza de forma inmediata e irreversible el estatus de la solicitud a **"Cancelada"** [RN09]

**Y** registra los metadatos de cancelación: usuario ejecutor (`cancel.by`) y fecha/hora exacta en formato ISO (`cancel.at`) [RN12]

**Y** actualiza la fecha y hora de "Última actualización" en el encabezado

**Y** cierra la ventana modal y despliega una notificación toast informativa: *"Solicitud cancelada"*

**Y** actualiza la pantalla de detalle con los siguientes cambios visuales y operativos [RN10]:
- El badge de estatus en el encabezado cambia a *"Cancelada"* con fondo gris claro (`#EEEEEF`) y texto gris (`#6E6F78`).
- Se ocultan de forma definitiva los botones de acción `[Editar]` y `[Cancelar solicitud]`.
- Se oculta el componente stepper de 7 etapas y los paneles de avance operativo.
- Se despliega un banner de estado en la parte superior del detalle con icono 'X' en círculo gris, título en negrita *"Solicitud cancelada"* y leyenda: *"[Usuario] · [Fecha y hora formateada]"*.
- Todas las secciones de datos quedan fijadas permanentemente en modo lectura, deshabilitando la carga o eliminación de documentos.

---

## CA11 – Bloqueo de reprogramación en ventana crítica menor a 24 horas

**Dado que** una solicitud de recolección se encuentra programada en Etapa 3 ("Entrega a patio") [RN11]

**Cuando** el tiempo restante para el inicio de la ventana de horario agendada es menor a 24 horas naturales (`lt48 == true`)

**Entonces** el sistema bloquea la edición de la cita en el bloque lateral de asignación

**Y** muestra el mensaje de bloqueo: *"No editable: faltan menos de 24 horas para la recolección agendada."*.

---

# Fuera de Alcance

- Modificación o alteración de datos maestros del vehículo vinculados al contrato de arrendamiento (VIN, placas, marca, modelo, etc.); cualquier aclaración sobre dichos datos debe gestionarse en el sistema core/DMS de Element.
- Cancelación de solicitudes cuya unidad ya haya sido recibida físicamente en el patio (`arrival != null`).
- Definición y liquidación de penalizaciones económicas o cobro de tarifas por recolección en falso al cancelar una cita agendada (se gestiona a nivel comercial o de facturación externa).
- Edición de documentos adjuntos previamente validados y aprobados por la mesa de control de Element.
- Reversión o reapertura de una solicitud que ha sido transicionada al estatus "Cancelada".

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01 | Estados permitidos para modificación y cancelación | Una solicitud de devolución únicamente es candidata a ser editada o cancelada cuando se encuentra en estatus activo: "Nueva" o "En proceso", o "Pendiente" (para edición de correcciones). Solicitudes en estatus "Completada" o "Cancelada" no admiten ninguna de estas acciones. |
| RN02 | Límite operacional estricto para cancelación | La cancelación de una solicitud está permitida única y exclusivamente **antes de que se registre la llegada de la unidad al patio de recepción** (`arrival == null`). Una vez que el patio confirma la recepción física del activo (Etapa 3 completada con registro de llegada), la solicitud no podrá ser cancelada bajo ninguna circunstancia. |
| RN03 | Ventana de etapas permitida para edición global | La edición global de la solicitud mediante el botón `[Editar]` está permitida únicamente durante la **Etapa 1 (Solicitud creada)** y la **Etapa 2 (Programación de recolección / entrega)** (`current <= 2`). Al avanzar a la Etapa 3 o posterior, el botón `[Editar]` se desactiva con el mensaje: *"La edición y cancelación solo están disponibles hasta que se programa la entrega."* |
| RN04 | Exclusividad del Modo Edición | Al entrar en Modo Edición (`editing = true`), se ocultan todos los botones de acción del encabezado (`Editar`, `Cancelar solicitud`, `Descargar PDF`, `Subir documento`) para evitar acciones concurrentes, y se activa la barra fija de control inferior. |
| RN05 | Catálogo de campos editables | Los campos que admiten modificación en Modo Edición comprenden: información de contactos (nombre, teléfono, correo), documentación requerida para carga, motivo de devolución y su descripción, dirección de ubicación del vehículo (código postal, colonia, calle, número, referencias), odómetro, preguntas de telemetría, tipo de ingreso (recolección/entrega directa con fecha y horario propuestos), y tenencias/daños (responsable, reporte de daños, tipos y descripción). |
| RN06 | Inmutabilidad de datos del contrato del vehículo | Los datos estructurales de identificación de la unidad (VIN, Grupo económico, Flota, Año, Marca, Modelo, Versión, Placa, Estado de emplacamiento y Tipo de placa) son estrictamente de solo lectura y no son editables desde la solicitud de devolución. |
| RN07 | Autocompletado y validación de Código Postal | Al editar el Código Postal (5 dígitos numéricos válidos), el sistema autocompleta automáticamente en modo lectura el Estado y el Municipio asociados en el catálogo SEPOMEX, y actualiza el listado desplegable de colonias disponibles. |
| RN08 | Habilitación condicional del botón Guardar cambios | El botón `[Guardar cambios]` permanecerá deshabilitado mientras el borrador no presente diferencias con los datos guardados (`draft == r.f`) o mientras exista algún campo obligatorio incompleto o con error de formato. Se activará únicamente cuando la expresión lógica de cambios válidos sea verdadera (`changed == true`). |
| RN09 | Irreversibilidad de la cancelación | La cancelación de una solicitud de devolución es un acto administrativo definitivo e irreversible. Una solicitud cancelada no puede ser reactivada, reabierta ni modificada con posterioridad. |
| RN10 | Comportamiento del detalle ante cancelación | Al cancelarse una solicitud: (a) El estatus cambia a "Cancelada", (b) El badge se muestra en gris (`#EEEEEF` / `#6E6F78`), (c) Se ocultan permanentemente los botones `Editar` y `Cancelar solicitud`, (d) Se retiran el stepper de etapas y los paneles de acción, y (e) Se despliega el banner informativo con el responsable y fecha de cancelación. |
| RN11 | Bloqueo por ventana operativa de 24 horas | En solicitudes programadas para recolección en Etapa 3, si el tiempo restante para el inicio de la cita agendada es menor a 24 horas naturales, el sistema bloquea cualquier modificación a la cita logística mostrando la advertencia: *"No editable: faltan menos de 24 horas para la recolección agendada."* |
| RN12 | Trazabilidad y auditoría | Todo evento de modificación guardada o de cancelación de solicitud actualiza de forma obligatoria el campo "Última actualización" en la cabecera y genera un registro de auditoría con el identificador del usuario que realizó la acción y la fecha/hora en formato ISO. |

---

# Diseños de Pantallas

## Pantalla Principal

Diseño de la cabecera de la solicitud de devolución en modo consulta donde se ubican las acciones principales de gestión. Muestra la ruta de navegación (`Devoluciones > R000148`), metadatos de creación, última actualización y días hábiles transcurridos, ID de la solicitud con badge de estatus `En proceso`, datos del cliente y VIN, y la botonera de acciones con `[Editar]`, `[Cancelar solicitud]`, `[Descargar PDF]` y `[Subir documento]`.

**Referencia:**

* Enlace: Prototipo funcional interactivo
* Imagen: [Pasted Image.png](../Insumos/Pasted%20Image.png) (Cabecera de detalle de solicitud con botones Editar y Cancelar)
* Archivo: [Flujo Ejecutivo_v9.html](../Insumos/Flujo%20Ejecutivo_v9.html)

---

## Vista de Detalle

1. **Pantalla en Modo Edición Activo**: Vista completa donde los campos de las secciones 1 a 7 se transforman en controles de captura interactivos. El encabezado muestra el chip azul `Modo edición` junto al ID de la solicitud y se ocultan los botones de cabecera.
2. **Barra fija inferior de edición**: Componente fijo anclado al fondo de la pantalla (`bottom: 0`) que contiene el texto de estado (`Sin cambios todavía.` / `Tienes cambios sin guardar.`) y los botones `[Descartar]` y `[Guardar cambios]`.

**Referencia:**

* Enlace: Prototipo funcional interactivo
* Imagen: [Flujo Ejecutivo_v9.html](../Insumos/Flujo%20Ejecutivo_v9.html) — Estado interactivo `editing = true`
* Archivo: [Flujo Ejecutivo_v9.html](../Insumos/Flujo%20Ejecutivo_v9.html)

---

## Ventanas Modales

**Modal de Confirmación de Cancelación de Solicitud**: Ventana modal emergente que se despliega al presionar el botón `[Cancelar solicitud]`. Contiene:
- Título: `¿Estás seguro de que quieres cancelar esta solicitud?`
- Mensaje: `La solicitud R000148 se cancelará y los datos se perderán. Esta acción no se puede deshacer.`
- Acciones: Botón `[Cancelar]` (secundario) y botón `[Sí, cancelar solicitud]` (rojo alerta `#C93B3B`).

**Referencia:**

* Enlace: Prototipo funcional interactivo
* Imagen: [Flujo Ejecutivo_v9.html](../Insumos/Flujo%20Ejecutivo_v9.html) — Estado interactivo `modal = 'cancel'`
* Archivo: [Flujo Ejecutivo_v9.html](../Insumos/Flujo%20Ejecutivo_v9.html)

---

## Exportaciones

El botón `[Descargar PDF]` ubicado en el encabezado permite generar y descargar el reporte del expediente de la solicitud en formato imprimible; esta funcionalidad no se altera con las operaciones de edición.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v9.html](../Insumos/Flujo%20Ejecutivo_v9.html)

---

## Estado Sin Información

En caso de que una solicitud haya sido cancelada, se despliega el banner de estado de cancelación en la parte superior del detalle:
- Contenedor con borde gris `#DCDCDE` y fondo blanco `#FFFFFF`.
- Icono circular gris con una 'X'.
- Título: `Solicitud cancelada`.
- Leyenda: `[Usuario] · [Fecha y hora] · [Motivo de cancelación]`.

**Referencia:**

* Enlace: Prototipo funcional interactivo
* Imagen: [Flujo Ejecutivo_v9.html](../Insumos/Flujo%20Ejecutivo_v9.html) — Estado interactivo `isCancelled = true`
* Archivo: [Flujo Ejecutivo_v9.html](../Insumos/Flujo%20Ejecutivo_v9.html)

---

## Mensajes de Error y Validaciones

1. **Tooltip en botón Editar bloqueado**: Muestra el motivo por el cual no se puede editar (`editReason`).
2. **Mensaje de advertencia de ventana menor a 24 horas**: `No editable: faltan menos de 24 horas para la recolección agendada.`
3. **Notificación Toast de éxito al guardar**: `Cambios guardados` (duración 3.2 segundos).
4. **Notificación Toast de cancelación**: `Solicitud cancelada` (duración 3.2 segundos).

**Referencia:**

* Enlace: Prototipo funcional interactivo
* Imagen: [Flujo Ejecutivo_v9.html](../Insumos/Flujo%20Ejecutivo_v9.html)
* Archivo: [Flujo Ejecutivo_v9.html](../Insumos/Flujo%20Ejecutivo_v9.html)

---

## Aprobación de Diseño

| Campo                | Valor |
| -------------------- | ----- |
| Aprobado por         | Pendiente de revisión por Diseñador UX/UI y Product Owner |
| Rol                  | UX/UI Designer / Product Owner Remarketing Tool |
| Fecha de Aprobación | Pendiente |

---

# Documento de Solución Técnica

## Enlace al Documento Técnico

* URL: Pendiente de asignación en repositorio de arquitectura
* Repositorio: `Raquelizue23/elementIA`
* Documento: [IMI-TSD — Plantilla por Feature _ Technical Solution Design](../docs/Templates/IMI-TSD%20%E2%80%94%20Plantilla%20por%20Feature%20_%20Technical%20Solution%20Design-211026-180942.pdf)

---

## Consideraciones Técnicas

### Arquitectura

- **Front-End**: Se implementa en la vista de detalle de solicitud mediante gestión de estado desacoplado:
  - Estado `editing`: Controla el modo de visualización entre solo lectura y formulario interactivo.
  - Estado `draft`: Clona en memoria los datos originales de la solicitud (`JSON.parse(JSON.stringify(r.f))`) para aislar las modificaciones hasta su confirmación o descarte.
  - Evaluación de reactividad `changed`: Compara de forma profunda el borrador contra los datos persistidos y valida todas las restricciones de integridad antes de habilitar el botón de guardado.
- **Back-End**:
  - `PATCH /api/v1/returns/requests/{requestId}`: Endpoint para la actualización parcial de campos editables de la solicitud. Valida en servidor que la solicitud se encuentre en etapa permitida (`current <= 2`) y que no se intenten modificar campos protegidos del contrato.
  - `POST /api/v1/returns/requests/{requestId}/cancel`: Endpoint transaccional para la cancelación de la solicitud. Valida en servidor que `arrival == null` y que el estatus actual permita cancelación (`!isDone && !isCancelled`).

### APIs e Integraciones

- Servicio de Código Postal (SEPOMEX): `GET /api/v1/catalogs/postal-codes/{cp}` para resolución inmediata de Estado, Municipio y lista de Colonias.
- Bus de eventos interno: Publicación del evento `ReturnRequestCancelledEvent` al confirmar la cancelación, para notificar a los sistemas satélite (DMS, logística y tracking).

### Modelo de Datos

- **Entidad `ReturnRequest`**:
  - `status`: Enum (`Nueva`, `En proceso`, `Pendiente`, `Completada`, `Cancelada`).
  - `current_stage`: Entero (1 a 7).
  - `arrival_id`: Llave foránea nullable al registro de recepción en patio. Si no es nulo, indica que la unidad ya arribó y bloquea la cancelación.
  - `updated_at`: Timestamp de última modificación.
  - `cancel_metadata`: Objeto embebido o tabla relacionada con `cancelled_by`, `cancelled_at`, `reason`, `notes`.
- **Entidad `ReturnRequestAudit`**:
  - Almacena el histórico de modificaciones con snapshot de campos modificados (valores anteriores y valores nuevos), usuario y fecha.

### Seguridad

- Reutilización de los mecanismos de autenticación OAuth2 / JWT y control de acceso basado en roles (`RNF-002`).
- Autorización en API: Solo usuarios con perfil `Agente de EOL` o `Ejecutivo Element` asignado pueden invocar los endpoints de edición o cancelación.
- Doble validación de reglas de negocio en capa de servicio (Back-End) para prevenir bypass de restricciones de UI.

### Supuestos

- Los campos maestros del vehículo son inalterables porque rigen el contrato de arrendamiento y la responsabilidad legal de la unidad.
- La confirmación de llegada a patio es un hecho físico operativo registrado por el personal de patio que consolida la tenencia del activo por parte de Element; por ello, la cancelación posterior a este punto es inviable operativamente.

### Riesgos

- **Condiciones de carrera**: Que un agente intente cancelar una solicitud en el mismo instante en que el patio registra la llegada física de la unidad; se mitiga implementando bloqueo optimista o validación transaccional con bloqueo de fila en base de datos.
- **Cancelaciones involuntarias**: Mitigado mediante la exigencia del modal de confirmación con botón de acción destructiva claramente diferenciado en rojo.
