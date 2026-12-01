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
| Fecha de Versión    | 2026-11-09 |
| Aprobado por         | Pendiente |
| Fecha de Aprobación | Pendiente |

## Historial de Cambios

| Versión | Motivo del Cambio | Realizado por | Fecha |
| -------- | ----------------- | ------------- | ----- |
| 1.0 | Creación inicial de la historia de usuario a partir del prototipo interactivo [Flujo Ejecutivo_v9.html](../Insumos/Flujo%20Ejecutivo_v9.html) y la imagen de cabecera de la solicitud. | user-story-analyst | 2026-11-09 |
| 2.0 | Reenfoque integral hacia reglas de negocio, ciclo de vida operativo, motivos de negocio para edición y cancelación, justificación de límites de custodia física y ventanas operativas de logística (24 hrs), depurando detalles técnicos de maquetación en los criterios de aceptación para centrarse en valor y comportamiento funcional observable sin ambigüedades. | user-story-analyst | 2026-11-09 |

---

# Historia de Usuario

| Campo                       | Valor |
| --------------------------- | ----- |
| Enlace Jira/Azure DevOps    | Pendiente |
| Resumen                     | Gestionar la modificación de datos operativos de la solicitud de devolución o su cancelación formal antes del ingreso físico de la unidad a patio. |
| Título de la Historia      | US006_26057_MX_Returns Module_Modificar la solicitud de devolución de unidades |
| Requerimiento Funcional     | CMP000-RF002 |
| Estimación                 | Pendiente; por definir con el equipo de desarrollo |
| Sprint                      | Pendiente; por definir |
| Nivel de Impacto de Negocio | Alta |

---

# Descripción

El proceso de devolución de unidades en la herramienta Remarketing Tool formaliza la entrega de activos vehiculares arrendados por los clientes hacia Element Fleet Management para su posterior comercialización o subasta. Durante las fases tempranas de la solicitud, la operación requiere flexibilidad para corregir información capturada erróneamente o actualizar datos logísticos, así como un mecanismo formal para cancelar solicitudes que ya no deben procesarse.

Esta historia de usuario define las capacidades de **Edición** y **Cancelación** de la solicitud de devolución desde la perspectiva del negocio, estableciendo límites claros basados en el ciclo de vida del activo y la custodia legal:

### 1. Modificación de Datos de la Solicitud (Edición)
- **Objetivo de Negocio**: Permitir que el Agente de EOL (Ejecutivo Element) actualice la información operativa del vehículo cuando existan correcciones solicitadas por el cliente, cambios en la ubicación del activo o necesidad de reprogramar datos de contacto antes de que se inicie el traslado físico.
- **Ventana Operativa de Negocio**:
  - La edición está habilitada exclusivamente durante las etapas iniciales del proceso: **Etapa 1 (Solicitud creada)** y **Etapa 2 (Programación de recolección / entrega)**, siempre que la solicitud se encuentre en estatus activo (**"Nueva"** o **"En proceso"**), o bien en estatus **"Pendiente"** cuando la mesa de control devolvió la solicitud al cliente para corrección de datos.
  - Una vez que la solicitud transiciona a la **Etapa 3 (Entrega a patio)** o posterior, la edición global queda bloqueada porque los datos ya han sido transferidos al operador logístico y al patio de recepción.
  - En la Etapa 3, si se requiere ajustar la fecha u horario de una recolección agendada, el negocio exige una ventana mínima de anticipación de **24 horas naturales** antes del inicio del bloque horario programado. Si faltan menos de 24 horas, la cita queda bloqueada para edición con el fin de evitar penalizaciones operativas por servicios en falso con el proveedor de grúas/transporte.
- **Inmutabilidad de Datos Maestros del Contrato**:
  - Los datos que vinculan jurídicamente la unidad con el contrato de arrendamiento (**VIN, Número de Placas, Cliente/Grupo Económico, Flota, Marca, Modelo, Año y Versión**) son estrictamente inmutables. El negocio determina que, si el VIN o la placa son erróneos, la solicitud no debe "editarse" cambiando de vehículo, sino cancelarse formalmente para generar una nueva solicitud con el activo correcto.
- **Alcance de Modificación Permitida**:
  - Se permite actualizar: personas de contacto (nombre, teléfono y correo para entrega), respuestas de documentación para vehículos de carga, motivo de devolución (y su detalle en caso de "Otro motivo"), domicilio de ubicación del vehículo (código postal, colonia, calle, número y referencias), odómetro actual reportado, preguntas de telemetría instalada/retirada, tipo de ingreso (recolección o entrega directa con sus datos logísticos propuestos) y el inventario declarativo de daños y tenencias.

### 2. Cancelación de la Solicitud de Devolución
- **Objetivo de Negocio**: Proveer un mecanismo administrativo formal para dar de baja definitiva una solicitud cuando el cliente decide no desflotar la unidad, renueva el contrato de arrendamiento, o se registró una solicitud por duplicado o con vehículo incorrecto.
- **Límite Operativo de Custodia Legal**:
  - La solicitud puede cancelarse **única y exclusivamente antes de que la unidad ingrese físicamente al patio de Element**.
  - En el momento exacto en que el personal del patio registra la llegada física del vehículo (**Etapa 3 completada con registro de llegada / `arrival`**), Element asume la custodia física, inventario y responsabilidad legal sobre el activo. A partir de ese evento, la solicitud **no puede ser cancelada bajo ninguna circunstancia**, debiendo continuar su ciclo comercial o resolverse mediante los procedimientos legales y administrativos aplicables a activos en patio.
- **Impacto y Efecto de la Cancelación**:
  - La cancelación es definitiva, irreversible y extingue el trámite.
  - La solicitud cambia su estatus a **"Cancelada"**, se detienen todas las órdenes de recolección pendientes, se retira el flujo operativo de avance (stepper) y se genera un registro inalterable de auditoría que identifica al responsable, fecha y hora del descarte.

### Dependencias
- **Predecesoras**:
  - `US001 / US002`: Consulta del listado y acceso a la pantalla de detalle de solicitud.
  - `US003_1 a US003_5`: Alta y captura inicial de datos de la solicitud de devolución.
- **Sucesoras**:
  - `US008`: Programación de recolección (Etapa 2).
  - `US011`: Registro de llegada a patio (marca de agua operativa que extingue el derecho de cancelación).

### Trazabilidad
- Prototipo interactivo de negocio: [Flujo Ejecutivo_v9.html](../Insumos/Flujo%20Ejecutivo_v9.html).
- Evidencia visual: Cabecera de detalle de solicitud con estatus `En proceso` y acciones `[Editar]` y `[Cancelar solicitud]`.
- Requerimiento funcional del producto: [ELEMENT-REMARKETING-AlcanceFuncionalDetallado-V01.00@20261013-1800HRS (1).docx](../docs/ELEMENT-REMARKETING-AlcanceFuncionalDetallado-V01.00@20261013-1800HRS%20(1).docx) (CMP000-RF002).

## Historia

**Como** Agente de EOL (Ejecutivo Element)

**Quiero** modificar los datos operativos de una solicitud de devolución activa o cancelarla formalmente antes de la llegada de la unidad a patio

**Para** asegurar que la información operativa y logística refleje la realidad del servicio, prevenir costos innecesarios con proveedores y dar de baja oportunamente trámites que no continuarán en el proceso de Remarketing.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL (Ejecutivo Element) | Analiza las solicitudes de cambio o cancelación; ejecuta las modificaciones de datos operativos autorizados; y confirma la cancelación definitiva de solicitudes descartadas antes del arribo a patio. |
| Sistema (Remarketing Tool) | Aplica las reglas de negocio sobre el ciclo de vida y custodia; valida que la solicitud esté en estatus y etapa permitidos; bloquea la alteración de datos de contrato del vehículo; valida integridad de datos modificados; procesa la cancelación irreversible; y registra la trazabilidad en la bitácora inalterable. |

---

# Criterios de Aceptación

## CA01 – Habilitación de acciones según ciclo de vida de la solicitud

**Dado que** el Agente de EOL consulta una solicitud de devolución en el sistema

**Cuando** la solicitud se encuentra en estatus activo ("Nueva" o "En proceso") y dentro de las etapas preliminares (Etapa 1 o Etapa 2, previo al arribo de la unidad) [RN01, RN02]

**Entonces** el sistema pone a disposición del usuario las acciones de negocio "Editar" y "Cancelar solicitud" en el encabezado de la solicitud

**Y** si la solicitud se encuentra en estatus "Pendiente" por requerimiento de corrección, la acción "Editar" se encuentra disponible para solventar las observaciones [RN01].

---

## CA02 – Bloqueo de edición por avance de etapa o solicitud cerrada

**Dado que** una solicitud de devolución se encuentra en alguna de las siguientes situaciones de negocio:
1. La solicitud ya avanzó a la Etapa 3 ("Entrega a patio") o posterior [RN03]
2. La solicitud ya completó su ciclo de vida y se encuentra en estatus "Completada" (Cierre) [RN01, RN03]
3. La solicitud fue previamente dada de baja en estatus "Cancelada" [RN01, RN09]

**Cuando** el Agente de EOL visualiza el detalle de la solicitud

**Entonces** el sistema bloquea la edición global de la solicitud, mostrando la acción "Editar" inhabilitada

**Y** comunica al usuario la justificación de negocio correspondiente según el estado de la solicitud:
- Solicitud cerrada: *"La solicitud está cerrada y ya no admite cambios."*
- Solicitud en etapa de entrega o posterior: *"La edición y cancelación solo están disponibles hasta que se programa la entrega."*.

---

## CA03 – Bloqueo de cancelación por transferencia de custodia física a patio

**Dado que** el personal del patio de recepción ha confirmado la llegada física de la unidad mediante el registro correspondiente (`arrival != null`), o la solicitud se encuentra en estatus "Completada" o "Cancelada" [RN02, RN09]

**Cuando** el Agente de EOL consulta el detalle de la solicitud

**Entonces** el sistema restringe e inhabilita de manera absoluta la opción de cancelar la solicitud

**Y** no presenta el botón "Cancelar solicitud", garantizando que los activos bajo custodia física de Element no puedan ser dados de baja del sistema sin un proceso formal de salida.

---

## CA04 – Activación y control del Modo Edición

**Dado que** la solicitud cumple las condiciones de negocio para ser modificada [RN01, RN03]

**Cuando** el Agente de EOL ejecuta la acción "Editar"

**Entonces** el sistema activa el Modo Edición, señalizando visualmente el estado con el indicador "Modo edición" en la cabecera

**Y** suspende temporalmente las demás acciones de cabecera para evitar concurrencia de operaciones [RN04]

**Y** habilita la edición de los campos operativos autorizados, presentando en la parte inferior de la pantalla las opciones de control: "Descartar" y "Guardar cambios" [RN08].

---

## CA05 – Salvaguarda de datos contractuales del vehículo (Inmutabilidad)

**Dado que** la solicitud se encuentra en Modo Edición

**Cuando** el usuario visualiza los datos de identificación contractual del activo: VIN, Grupo Económico / Cliente, Flota, Año, Marca, Modelo, Versión, Placas, Estado de emplacamiento y Tipo de placa [RN06]

**Entonces** el sistema los presenta en modo estricto de solo lectura con indicador de bloqueo

**Y** no permite su alteración manual bajo ninguna condición, obligando al usuario a cancelar la solicitud si el vehículo asignado no corresponde al que se desea devolver.

---

## CA06 – Modificación de datos operativos y validación de reglas de negocio

**Dado que** la solicitud se encuentra en Modo Edición

**Cuando** el Agente de EOL realiza ajustes sobre los datos operativos permitidos [RN05]

**Entonces** el sistema exige y valida en tiempo real las siguientes reglas de negocio:
1. **Contactos operativos**: Valida que los teléfonos de contacto tengan exactamente 10 dígitos numéricos y que los correos electrónicos cumplan con estructura de buzón válida.
2. **Ubicación del vehículo**: Al capturar un Código Postal de 5 dígitos, valida su existencia en el catálogo oficial (SEPOMEX), autocompleta Estado y Municipio en modo lectura, restringe la Colonia a las opciones oficiales de dicho código postal y exige la captura de Calle y Número exterior [RN07].
3. **Motivo de devolución**: Si el motivo es clasificado como "Otro motivo", exige de forma obligatoria la captura de la justificación textual en "Descripción del motivo".
4. **Odometría**: Exige el registro numérico del odómetro reportado.
5. **Tipo de ingreso**: Si se selecciona "Recolección", exige que la fecha propuesta cumpla con la ventana de anticipación mínima de días hábiles (Lead Time de 72 horas) y la selección de una ventana horaria válida.
6. **Daños declarados**: Si se reportan daños en la unidad, exige seleccionar al menos un tipo de daño y capturar la descripción correspondiente.

---

## CA07 – Descarte de modificaciones sin afectación operativa

**Dado que** el Agente de EOL ha modificado información en Modo Edición pero decide no aplicarla

**Cuando** hace clic en la acción "Descartar"

**Entonces** el sistema anula todos los cambios en memoria sin persistir ningún dato

**Y** cierra el Modo Edición, restituyendo de inmediato la visualización en modo consulta con los valores previamente autorizados e inalterados.

---

## CA08 – Confirmación y persistencia de cambios con auditoría

**Dado que** el usuario ha realizado modificaciones válidas que cumplen todas las reglas de negocio (`changed == true`) [RN08]

**Cuando** el Agente de EOL selecciona la opción "Guardar cambios"

**Entonces** el sistema persiste la información actualizada en el expediente de la solicitud

**Y** actualiza la fecha y hora de "Última actualización" en el encabezado de la solicitud [RN12]

**Y** registra un asiento de auditoría en la bitácora inalterable con el identificador del usuario ejecutor, timestamp y detalle de campos actualizados

**Y** cierra el Modo Edición, notificando al usuario mediante mensaje de confirmación (*"Cambios guardados"* o *"Corrección enviada a revisión"* según aplique) y mostrando el detalle actualizado.

---

## CA09 – Confirmación previa para cancelación de solicitud

**Dado que** una solicitud de devolución está activa y no cuenta con registro de llegada a patio [RN02]

**Cuando** el Agente de EOL hace clic en "Cancelar solicitud"

**Entonces** el sistema suspende la operación y despliega una ventana modal de confirmación advirtiendo claramente el impacto irreversible del acto:
- Título: *"¿Estás seguro de que quieres cancelar esta solicitud?"*
- Mensaje: *"La solicitud [ID] se cancelará y los datos se perderán. Esta acción no se puede deshacer."*
- Acciones: Opción de desistir ("Cancelar") y opción de confirmar ("Sí, cancelar solicitud").

---

## CA10 – Extinción definitiva de la solicitud por Cancelación

**Dado que** el usuario confirma la acción en la ventana modal mediante "Sí, cancelar solicitud"

**Cuando** el sistema procesa la cancelación

**Entonces** actualiza de forma definitiva e irreversible el estatus de la solicitud a **"Cancelada"** [RN01, RN09]

**Y** registra en la bitácora inalterable al usuario ejecutor, motivo y fecha/hora exacta del descarte [RN12]

**Y** actualiza la fecha de "Última actualización" en el encabezado

**Y** ajusta la pantalla de detalle a su estado final de baja [RN10]:
- El indicador de estatus se actualiza a "Cancelada".
- Se eliminan de forma permanente los botones "Editar" y "Cancelar solicitud".
- Se retira el flujo de avance operativo (stepper de etapas).
- Se presenta en la parte superior un banner oficial de "Solicitud cancelada" que hace visible el responsable y fecha del descarte.
- Se inhabilita la adición o eliminación de documentos y toda la información pasa a ser estrictamente de consulta histórica.

---

## CA11 – Regla de ventana crítica logística de 24 horas para recolecciones

**Dado que** una solicitud con servicio de recolección programado se encuentra en Etapa 3 en espera de arribo al patio [RN11]

**Cuando** el tiempo restante para el inicio de la cita de recolección agendada es menor a 24 horas naturales

**Entonces** el sistema bloquea cualquier intento de reasignación o cambio de cita en el panel de programación

**Y** despliega la advertencia operativa: *"No editable: faltan menos de 24 horas para la recolección agendada."*, protegiendo la ruta asignada del transportista.

---

# Fuera de Alcance

- Modificación de los datos de contrato y especificaciones técnicas del vehículo (VIN, placas, marca, modelo, flota y cliente); estas correcciones deben gestionarse directamente en el sistema DMS/Core de contratos de Element.
- Cancelación de solicitudes cuando la unidad ya se encuentra ingresada físicamente en el patio de Element (`arrival != null`).
- Liquidación, facturación o cálculo de cargos por servicios en falso o penalizaciones de grúa generadas por cancelaciones extemporáneas.
- Reversa, reapertura o reactivación de solicitudes que hayan alcanzado el estatus "Cancelada".
- Aprobación o dictamen de documentos adjuntos por parte de la mesa de control de Element.

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01 | Ciclo de vida y estatus permitidos para gestión | Únicamente las solicitudes en estatus activo ("Nueva", "En proceso" o "Pendiente" en corrección) son elegibles para modificación o cancelación. Solicitudes con estatus terminal ("Completada" o "Cancelada") no admiten cambio alguno. |
| RN02 | Límite operacional de custodia física (Llegada a patio) | La cancelación de una solicitud está estrictamente limitada a la fase previa a la recepción física del vehículo en el patio (`arrival == null`). Una vez que el patio confirma el arribo de la unidad (Etapa 3), Element asume la custodia legal y física del activo, quedando extinguido el derecho de cancelación de la solicitud en el sistema. |
| RN03 | Límite de etapa para edición global de solicitud | La edición global de los datos de la solicitud mediante la acción de cabecera solo está disponible durante las Etapas 1 ("Solicitud creada") y 2 ("Programación de recolección / entrega"). A partir de la Etapa 3 ("Entrega a patio"), la información operativa queda congelada y solo admite seguimiento de recepción e inspección. |
| RN04 | Control de concurrencia en Modo Edición | Al iniciarse el Modo Edición, se deshabilitan u ocultan las acciones concurrentes de la cabecera (cancelar solicitud, subir documentos y descarga) para asegurar que el usuario complete o descarte el proceso de ajuste antes de ejecutar otra acción. |
| RN05 | Alcance y tipología de campos editables | La edición abarca exclusivamente los datos operativos susceptibles de cambio logístico: contactos de entrega, documentación para placas de carga, justificación del motivo de devolución, domicilio de ubicación del vehículo, kilometraje de odómetro, telemetría, tipo de ingreso (recolección/entrega directa) y reporte descriptivo de daños y tenencias. |
| RN06 | Inmutabilidad de los datos maestros del activo | Los atributos que identifican jurídicamente a la unidad y su contrato (VIN, Placas, Cliente, Flota, Marca, Modelo, Año, Versión, Estado de emplacamiento y Tipo de placa) son estrictamente inmutables. Si un activo fue registrado por error, la regla de negocio exige cancelar la solicitud y generar una nueva con el vehículo correcto. |
| RN07 | Validación e integridad de ubicación geográfica | El Código Postal capturado debe existir en el catálogo nacional SEPOMEX. El sistema autocompleta Estado y Municipio en modo lectura, condiciona las opciones de Colonia a las asociadas al código postal y obliga a registrar Calle y Número exterior para garantizar la localización de la unidad. |
| RN08 | Criterio de validación para guardado de cambios | El botón "Guardar cambios" solo se habilita cuando se detectan diferencias reales entre los datos modificados y los previamente almacenados (`draft != r.f`) y se satisface la totalidad de las reglas de obligatoriedad y formato de cada campo intervenido. |
| RN09 | Carácter definitivo e irreversible de la cancelación | La cancelación de una solicitud de devolución es un acto administrativo final. El sistema no permite reactivar, reabrir ni editar una solicitud que haya sido transicionada al estatus "Cancelada". |
| RN10 | Efecto operativo y visual de la solicitud cancelada | Al cancelarse la solicitud: se fija el estatus en "Cancelada", se deshabilitan permanentemente las acciones de edición y cancelación, se retira el flujo operativo de avance (stepper) y se hace visible el banner con los datos de auditoría de la baja. |
| RN11 | Ventana operativa crítica de 24 horas (SLA Logístico) | En solicitudes con servicio de recolección programado, no se permite modificar la cita logística si faltan menos de 24 horas naturales para el inicio de la ventana agendada, evitando penalizaciones por servicios en falso con el proveedor de transporte. |
| RN12 | Auditoría y trazabilidad inalterable | Cualquier guardado de edición o cancelación actualiza de forma obligatoria la fecha y hora de "Última actualización" en el encabezado de la solicitud y deja registro inalterable en la bitácora con ID de usuario, fecha/hora ISO y detalle de la operación. |

---

# Diseños de Pantallas

## Pantalla Principal

Vista de cabecera de la solicitud en modo consulta. Presenta la barra de navegación (`Devoluciones > [ID]`), metadatos de seguimiento (fechas de creación, actualización y días hábiles), identificación de la solicitud con estatus activo (`En proceso`), datos del cliente/VIN y la botonera de acciones con `[Editar]` y `[Cancelar solicitud]`.

**Referencia:**

* Enlace: Prototipo funcional interactivo
* Imagen: [Pasted Image.png](../Insumos/Pasted%20Image.png) — Cabecera de solicitud con acciones Editar y Cancelar
* Archivo: [Flujo Ejecutivo_v9.html](../Insumos/Flujo%20Ejecutivo_v9.html)

---

## Vista de Detalle

1. **Pantalla en Modo Edición**: Muestra las secciones del detalle con controles de captura activos, campos maestros bloqueados con candado y el distintivo visual `Modo edición` en cabecera.
2. **Barra de Control de Edición**: Componente fijo inferior que informa el estado de cambios y contiene las acciones `[Descartar]` y `[Guardar cambios]`.

**Referencia:**

* Enlace: Prototipo funcional interactivo
* Imagen: [Flujo Ejecutivo_v9.html](../Insumos/Flujo%20Ejecutivo_v9.html) (estado `editing = true`)
* Archivo: [Flujo Ejecutivo_v9.html](../Insumos/Flujo%20Ejecutivo_v9.html)

---

## Ventanas Modales

**Modal de Confirmación de Cancelación**: Ventana emergente de confirmación destructiva que previene cancelaciones accidentales, requiriendo validación explícita mediante el botón de alerta `[Sí, cancelar solicitud]`.

**Referencia:**

* Enlace: Prototipo funcional interactivo
* Imagen: [Flujo Ejecutivo_v9.html](../Insumos/Flujo%20Ejecutivo_v9.html) (estado `modal = 'cancel'`)
* Archivo: [Flujo Ejecutivo_v9.html](../Insumos/Flujo%20Ejecutivo_v9.html)

---

## Exportaciones

La acción de cabecera `[Descargar PDF]` se mantiene disponible para generar el comprobante del expediente en cualquier momento de la consulta.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v9.html](../Insumos/Flujo%20Ejecutivo_v9.html)

---

## Estado Sin Información

En solicitudes con estatus `Cancelada`, se presenta el banner superior de aviso:
- Icono 'X' de cancelación.
- Título: *"Solicitud cancelada"*.
- Metadatos: *[Usuario] · [Fecha y hora de cancelación]*.

**Referencia:**

* Enlace: Prototipo funcional interactivo
* Imagen: [Flujo Ejecutivo_v9.html](../Insumos/Flujo%20Ejecutivo_v9.html) (estado `isCancelled = true`)
* Archivo: [Flujo Ejecutivo_v9.html](../Insumos/Flujo%20Ejecutivo_v9.html)

---

## Mensajes de Error y Validaciones

1. Mensajes explicativos en tooltip ante intentos de edición fuera de etapa o estatus.
2. Advertencia de ventana menor a 24 horas: *"No editable: faltan menos de 24 horas para la recolección agendada."*
3. Notificaciones Toast informativas al usuario: *"Cambios guardados"* y *"Solicitud cancelada"*.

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

- **Front-End**: Manejo de estado local aislado para borrador (`draft`) que evita mutaciones en caliente del modelo de datos hasta confirmar el guardado. Detección reactiva de cambios (`changed`) mediante comparación estructural.
- **Back-End**:
  - `PATCH /api/v1/returns/requests/{id}`: Actualización atómica de datos operativos; rechaza modificaciones en campos bloqueados o si la solicitud no está en Etapa 1 o 2.
  - `POST /api/v1/returns/requests/{id}/cancel`: Transacción de cancelación; valida la precondición `arrival == null` con bloqueo pesimista en base de datos para prevenir condiciones de carrera con la recepción de patio.

### APIs e Integraciones

- Servicio de Catálogo Postal SEPOMEX para validación geográfica.
- Emisión de eventos de dominio (`ReturnRequestUpdatedEvent`, `ReturnRequestCancelledEvent`) hacia el bus de integración de Remarketing.

### Modelo de Datos

- Entidad `ReturnRequest` con control de estatus (`Nueva`, `En proceso`, `Pendiente`, `Completada`, `Cancelada`), etapa actual (`current_stage`) y puntero a registro de recepción física (`arrival_id`).
- Tabla de auditoría inmutable que registra cada evento de modificación y cancelación con usuario, fecha/hora y diferencias.

### Seguridad

- Control de acceso por roles (RBAC) asegurando que solo usuarios con rol de Agente de EOL / Ejecutivo Element puedan ejecutar las operaciones.
- Validación de integridad de negocio replicada estrictamente en el Back-End.

### Supuestos

- La recepción física en patio es el hito irrefutable de transferencia de custodia sobre el activo.
- Los datos maestros del contrato provienen del sistema core DMS y son la fuente de verdad contractual.

### Riesgos

- **Cancelación concurrente con llegada física**: Resuelto mediante validación transaccional en Back-End que verifica el campo `arrival` antes de aplicar la cancelación.
