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
| Fecha de Versión    | 2026-11-18 |
| Aprobado por         | Pendiente de aprobación |
| Fecha de Aprobación | Pendiente |

## Historial de Cambios

| Versión | Motivo del Cambio | Realizado por | Fecha |
| -------- | ----------------- | ------------- | ----- |
| 1.0 | Creación y especificación funcional exhaustiva de la historia de usuario para desarrollo, alineada con el documento de requerimiento e imágenes US009 (modalidades de Recolección y Entrega Directa), el Backlog Definitivo Remarketing 03112026 (Fila ID 9 / US009), el Backlog Priorizado Remarketing y el prototipo interactivo Flujo Ejecutivo_v11_2. Se definen criterios de aceptación verificables bajo formato BDD/Gherkin, reglas de negocio desacopladas, validaciones cronológicas, persistencia en bitácora y deslinde respecto a otras etapas del flujo. | user-story-analyst | 2026-11-18 |

---

# Historia de Usuario

| Campo                       | Valor |
| --------------------------- | ----- |
| Enlace Jira/Azure DevOps    | Pendiente |
| Resumen                     | Registro y confirmación formal de la llegada física de una unidad al patio de recepción en la Etapa 3 ("Entrega a patio"), soportando tanto el flujo de Recolección como el de Entrega Directa, actualizando el estatus de la unidad a "Recibida en patio" y habilitando el avance a la Etapa 4 de Documentación. |
| Título de la Historia      | US009_26057_MX_Returns Module_Registrar confirmación de llegada a patio |
| Requerimiento Funcional     | CMP000-RF005 (R04 - Asignación de patio/proveedor y recepción física de unidad en patio) |
| Estimación                 | 8 Story Points (Consenso: M) |
| Sprint                      | Sprint 3 (Sugerido según Backlog Priorizado Remarketing) |
| Nivel de Impacto de Negocio | Alto |

---

# Descripción

En el flujo operativo del Módulo de Devoluciones (Returns Module) de Remarketing Tool, tras haberse concluido satisfactoriamente la Etapa 2 ("Programación") —en la cual se confirmaron el patio destino, el proveedor de recolección (en caso de aplicar) y la cita logística programada—, la solicitud se sitúa en la **Etapa 3 de 7 ("Entrega a patio")**.

El objetivo de esta historia de usuario es permitir al Agente de EOL o Ejecutivo de Element capturar y formalizar la recepción física del vehículo en el patio de resguardo asignado. La interfaz se adapta dinámicamente según el tipo de ingreso definido para la solicitud:

1. **Modalidad Recolección (Folios con prefijo "R", ej. R00148):**
   - Muestra el bloque **RECOLECCIÓN** con los campos obligatorios `Fecha de recolección *` y `Hora de recolección *`, prellenados con los valores previamente programados, pero permitiendo su confirmación o ajuste conforme a la ejecución real de la logística.
   - Muestra el bloque **ENTREGA A PATIO** con los campos obligatorios `Fecha de entrega *`, `Hora de entrega *` y el campo bloqueado (sólo lectura) `Patio de recepción *` (previamente asignado en Etapa 2).
   - Incluye el campo abierto y multilínea `Observaciones de recepción (opcional)` para registrar notas sobre el estado físico de la unidad, llaves, accesorios o incidencias de entrega.
   - El sistema valida que la fecha y hora de entrega no sean anteriores a la fecha y hora de recolección.

2. **Modalidad Entrega Directa (Folios con prefijo "E", ej. E00147):**
   - No presenta el bloque de recolección.
   - Presenta directamente los campos obligatorios `Fecha de llegada *`, `Hora de llegada *` y el campo bloqueado (sólo lectura) `Patio de recepción *`.
   - Incluye el campo abierto y multilínea `Observaciones de recepción (opcional)`.
   - Valida que la fecha y hora de llegada no sean anteriores a la cita programada cuando se registre en el mismo día de la cita.

Al completar todos los datos requeridos y hacer clic en la acción principal **"Registrar entrega →"**, el sistema:
- Valida la integridad y congruencia cronológica de los datos.
- Previene registros duplicados (idempotencia del evento de llegada).
- Persiste la información de recepción en la solicitud.
- Si existen archivos o evidencias adjuntas asociadas a la recepción, las consolida como expediente de entrega.
- Actualiza automáticamente el estatus de la unidad a **"Recibida en patio"**.
- Avanza el stepper del proceso de la Etapa 3 ("Entrega a patio") a la Etapa 4 ("Documentación").
- Registra una entrada inmutable en la bitácora histórica de la solicitud documentando el usuario responsable, timestamp, estatus anterior, nuevo estatus, patio de recepción y detalles cronológicos.
- Despliega una notificación flotante (toast) de éxito: `"✓ Llegada a patio registrada correctamente"` (o `"✓ Llegada a patio confirmada · Unidad recibida"`).

**Dependencias:**
- **Predecesoras requeridas:**
  - `US003` / `US004`: Registro de la solicitud de devolución de unidad (individual o masiva).
  - `US007`: Confirmación de proveedor de recolección y patio de destino.
  - `US008` / `US008_1`: Calendarización/programación de la fecha y ventana de horario de recolección o entrega directa.
  - `US008_Envío de correo`: Notificación enviada al transportista (para modalidad Recolección).
- **Sucesoras habilitadas por esta HU:**
  - `US010`: Cargar y validar documentación obligatoria de la solicitud (Etapa 4 "Documentación").
  - `US011` / `US012`: Solicitar y relacionar la Orden de Trabajo (OT) de baja de placas en Collateral (Etapa 5 "Baja de placas"), la cual exige como precondición de negocio que la unidad ya esté físicamente recibida en patio.

**Trazabilidad:**
- [Backlog definitivo Remarketing 03112026 (1).xlsx](../Insumos/Backlog%20definitivo%20Remarketing%2003112026%20%281%29.xlsx) — Fila ID 9 / `US009_26057_MX_Returns Module_Registrar confirmación de llegada a patio`.
- [Backlog_Priorizado_Remarketing.xlsx](../docs/Backlog_Priorizado_Remarketing.xlsx) — Fila US-009 / Asignación manual / recepción en patio, Sprint 3, Prioridad Alta.
- [US009_26057_MX_Returns Module_Registrar confirmación de llegada a patio.docx](../Insumos/US009_26057_MX_Returns%20Module_Registrar%20confirmaci%C3%B3n%20de%20llegada%20a%20patio.docx) — Especificación del alcance visual y disparador operativo para Recolección y Entrega Directa.
- [Flujo Ejecutivo_v11_2 (1).html](../Insumos/Flujo%20Ejecutivo_v11_2%20%281%29.html) — Etapa 3 de 7 "Entrega a patio", lógica de `arrCollect`, `arrOk`, validación `arrTimeErr`, botón `Registrar entrega`, bitácora y transición a `Documentación`.
- [product-backlog-consolidado-remarketing.md](../docs/product-backlog-consolidado-remarketing.md) — Requerimiento funcional CMP000-RF005.

## Historia

**Como** Agente de EOL / Ejecutivo de Element

**Quiero** registrar y confirmar la llegada física de una unidad al patio de recepción asignado (capturando fecha y hora de entrega/llegada, confirmando fecha/hora de recolección cuando aplique, visualizando el patio destino asignado e ingresando observaciones pertinentes)

**Para** formalizar el ingreso del activo a las instalaciones de resguardo, cambiar el estatus de la unidad a "Recibida en patio", dejar constancia auditable en la bitácora y habilitar el avance a las etapas de revisión documental y baja de placas.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL / Ejecutivo Element | Accede a la solicitud en Etapa 3 ("Entrega a patio"), verifica la información de recolección/llegada remitida por el patio o transportista, captura las fechas, horarios y observaciones, y confirma el registro de entrega en el sistema. |
| Personal de Patio / Transportista | Provee la confirmación operativa, boleta de entrada o evidencia física de recepción de la unidad (fuente externa de información para el Agente de EOL). |
| Sistema (Returns Module / Remarketing Tool) | Presenta la interfaz correspondiente según el tipo de entrega (Recolección vs Entrega Directa), prellena los datos conocidos, valida congruencia temporal y obligatoriedad, actualiza el estado de la unidad, avanza el stepper a la Etapa 4, registra la bitácora histórica y despliega las notificaciones al usuario. |

---

# Criterios de Aceptación

## CA01 – Visualización de formulario para solicitud en modalidad "Recolección" (Folio R)

**Dado que** existe una solicitud activa con tipo de ingreso "Recolección" (identificada con prefijo de folio "R", ej. `R00148`)
**Y** la Etapa 1 ("Solicitud creada") y la Etapa 2 ("Programación") han sido completadas con éxito
**Cuando** el Agente de EOL ingresa al detalle de la solicitud en la Etapa 3 ("Entrega a patio")
**Entonces** el sistema muestra el stepper con el paso 3 marcado como "En curso" (`ETAPA 3 DE 7: Entrega a patio`)
**Y** despliega una tarjeta de trabajo con el encabezado `ETAPA 3 DE 7 · EN CURSO`, título `Entrega a patio` y subtítulo descriptivo: `"Registra la recolección de la unidad y su llegada al patio."`
**Y** dentro de la tarjeta muestra dos secciones visualmente diferenciadas:
1. Sección **RECOLECCIÓN** conteniendo:
   - Campo obligatorio `Fecha de recolección *` con selector de calendario, prellenado con la fecha de recolección programada en la Etapa 2.
   - Campo obligatorio `Hora de recolección *` con selector de hora, prellenado con la hora de recolección programada en la Etapa 2.
2. Sección **ENTREGA A PATIO** conteniendo:
   - Campo obligatorio `Fecha de entrega *` con selector de calendario y texto placeholder `"Selecciona una fecha"`.
   - Campo obligatorio `Hora de entrega *` con selector de hora y texto placeholder `"--:-- --"`.
   - Campo obligatorio `Patio de recepción *` en modo de sólo lectura (bloqueado, fondo `#F4F4F5`), mostrando el nombre del patio confirmado en la Etapa 2 (ej. `"Patio Element Tlalnepantla"`).
**Y** debajo de ambas secciones despliega el campo multilínea `Observaciones de recepción (opcional)` con el placeholder `"Estado general, accesorios recibidos, llaves, etc."`
**Y** al pie de la tarjeta muestra el botón de acción principal `Registrar entrega →` alineado a la derecha.

---

## CA02 – Visualización de formulario para solicitud en modalidad "Entrega Directa" (Folio E)

**Dado que** existe una solicitud activa con tipo de ingreso "Entrega directa" (identificada con prefijo de folio "E", ej. `E00147`)
**Y** la Etapa 1 ("Solicitud creada") y la Etapa 2 ("Programación") han sido completadas con éxito
**Cuando** el Agente de EOL ingresa al detalle de la solicitud en la Etapa 3 ("Entrega a patio")
**Entonces** el sistema muestra el stepper con el paso 3 marcado como "En curso" (`ETAPA 3 DE 7: Entrega a patio`)
**Y** despliega una tarjeta de trabajo con el encabezado `ETAPA 3 DE 7 · EN CURSO`, título `Entrega a patio` y subtítulo descriptivo: `"Registra la llegada de la unidad al patio."`
**Y** dentro de la tarjeta NO muestra la sección de recolección, sino que despliega directamente en cuadrícula horizontal los siguientes campos:
1. Campo obligatorio `Fecha de llegada *` con selector de calendario y texto placeholder `"Selecciona una fecha"`.
2. Campo obligatorio `Hora de llegada *` con selector de hora y texto placeholder `"--:-- --"`.
3. Campo obligatorio `Patio de recepción *` en modo de sólo lectura (bloqueado, fondo `#F4F4F5`), mostrando el nombre del patio confirmado en la Etapa 2 (ej. `"Patio Element León"`).
**Y** debajo despliega el campo multilínea `Observaciones de recepción (opcional)` con el placeholder `"Estado general, accesorios recibidos, llaves, etc."`
**Y** al pie de la tarjeta muestra el botón de acción principal `Registrar entrega →` alineado a la derecha.

---

## CA03 – Inmutabilidad del Patio de Recepción

**Dado que** el Agente de EOL se encuentra en la pantalla de la Etapa 3 ("Entrega a patio") en cualquiera de las dos modalidades (Recolección o Entrega Directa)
**Cuando** el usuario visualiza el campo `Patio de recepción *`
**Entonces** el campo se presenta bloqueado e inmutable para edición directa en esta etapa
**Y** preserva estrictamente el patio asignado y confirmado durante la Etapa 2 de Programación
**Y** no permite cambiar el patio destino desde este formulario, garantizando la consistencia logística del resguardo.

---

## CA04 – Habilitación condicional del botón de confirmación ("Registrar entrega →")

**Dado que** el Agente de EOL está interactuando con el formulario de la Etapa 3
**Cuando** alguno de los campos obligatorios aplicables (`Fecha de recolección`, `Hora de recolección`, `Fecha de entrega`/`Fecha de llegada`, `Hora de entrega`/`Hora de llegada`) no ha sido completado o contiene un error de validación temporal
**Entonces** el botón `Registrar entrega →` permanece en estado deshabilitado (`disabled`), con fondo gris `#EEEEEF`, texto atenuado `#A9AAAF` y cursor `not-allowed`.

**Dado que** todos los campos obligatorios requeridos para la modalidad correspondiente han sido completados con valores sintáctica y cronológicamente válidos
**Cuando** no existe ningún error de validación pendiente en el formulario
**Entonces** el botón `Registrar entrega →` cambia automáticamente a estado habilitado, con fondo color cyan institucional `#00B4E1`, texto blanco `#FFFFFF` y cursor `pointer`.

---

## CA05 – Validación cronológica en modalidad Recolección (Entrega posterior o igual a Recolección)

**Dado que** la solicitud es de modalidad "Recolección"
**Cuando** el Agente de EOL selecciona una `Fecha de entrega`
**Entonces** el selector de fecha no permite elegir una fecha anterior a la `Fecha de recolección` capturada (la fecha mínima seleccionable es igual a la fecha de recolección).

**Dado que** la `Fecha de entrega` es idéntica a la `Fecha de recolección`
**Cuando** el Agente de EOL ingresa una `Hora de entrega` que es estrictamente anterior a la `Hora de recolección`
**Entonces** el sistema resalta el campo de hora con un borde rojo (`#C93B3B`)
**Y** despliega inmediatamente debajo un mensaje de error inline con icono de alerta:
`"La hora de entrega no puede ser anterior a la hora de recolección ({Hora de recolección})."`
**Y** deshabilita el botón `Registrar entrega →` hasta que el horario sea corregido a uno igual o posterior.

---

## CA06 – Validación cronológica en modalidad Entrega Directa (Llegada respecto a cita programada)

**Dado que** la solicitud es de modalidad "Entrega directa" con fecha y horario de cita programados en la Etapa 2 (`schedD` y `schedT`)
**Cuando** el Agente de EOL captura una `Fecha de llegada` que coincide con la fecha de la cita programada
**Y** captura una `Hora de llegada` que es anterior a la hora programada (`schedT`)
**Entonces** el sistema resalta el campo de hora de llegada con borde rojo (`#C93B3B`)
**Y** despliega inmediatamente debajo un mensaje de error inline con icono de alerta:
`"La hora de llegada no puede ser anterior a la programada ({Hora programada})."`
**Y** deshabilita el botón `Registrar entrega →` hasta que se capture una hora válida.

---

## CA07 – Captura de Observaciones de Recepción

**Dado que** el Agente de EOL se encuentra en el formulario de Etapa 3
**Cuando** el usuario introduce texto en el campo `Observaciones de recepción (opcional)`
**Entonces** el campo permite la captura libre de texto alfanumérico (hasta un límite de 1,000 caracteres) para detallar el estado físico de la unidad, cantidad de llaves entregadas, documentos en guantera, accesorios o anomalías detectadas en patio
**Y** si el usuario decide dejar el campo vacío, el sistema no bloquea el registro de la entrega por tratarse de un dato estrictamente opcional.

---

## CA08 – Confirmación exitosa de llegada y actualización de estatus de la unidad

**Dado que** todos los campos obligatorios del formulario de Etapa 3 han sido válidamente capturados
**Y** el botón `Registrar entrega →` se encuentra habilitado
**Cuando** el Agente de EOL hace clic en el botón `Registrar entrega →`
**Entonces** el sistema persiste de forma atómica:
1. La fecha y hora de entrega/llegada registrada.
2. La fecha y hora efectiva de recolección (en caso de modalidad Recolección).
3. El patio de recepción confirmado.
4. Las observaciones de recepción (si fueron ingresadas).
5. El identificador del usuario que realizó el registro y la marca de tiempo (timestamp) del sistema.
**Y** actualiza inmediatamente el estatus de la unidad a **"Recibida en patio"**
**Y** despliega en pantalla una notificación flotante (toast) de confirmación con mensaje:
`"✓ Llegada a patio registrada correctamente"` (o `"✓ Llegada a patio confirmada · Unidad recibida"`).

---

## CA09 – Avance en el Stepper del Flujo de la Solicitud

**Dado que** la llegada a patio ha sido confirmada exitosamente conforme al CA08
**Cuando** la pantalla se actualiza tras la persistencia
**Entonces** en el indicador de etapas (stepper):
1. El paso 3 ("Entrega a patio") cambia de "En curso" a estado completado (círculo con fondo azul claro `#E4EBF3`, icono de check azul `✓` y fecha de registro de llegada bajo la etiqueta).
2. El paso 4 ("Documentación") se activa como el paso actual en curso (círculo azul `#00B4E1` con número `4` en blanco y leyenda "En curso").
**Y** la tarjeta de trabajo de la página principal transiciona para mostrar el contenido y acciones de la Etapa 4 ("Documentación").

---

## CA10 – Registro inmutable en la Bitácora de la Solicitud (Auditoría)

**Dado que** se ha registrado exitosamente la confirmación de llegada a patio
**Cuando** el sistema procesa el evento en la bitácora de seguimiento de la solicitud
**Entonces** genera un nuevo registro histórico no modificable que contiene:
- **Evento / Acción:** `"Confirmación de llegada a patio"`
- **Usuario:** Nombre o identificador del Agente de EOL que ejecutó la acción.
- **Fecha y hora:** Timestamp oficial del registro en formato estándar (`DD/MM/AAAA, HH:MM`).
- **Detalle de transición:**
  - Estatus anterior de la unidad (ej. `"En traslado"` o `"Programada"`).
  - Estatus nuevo: `"Recibida en patio"`.
  - En modalidad Recolección: Detalle de recolección (fecha y hora), patio receptor, fecha y hora de entrega y número de evidencias registradas si aplican.
  - En modalidad Entrega Directa: Patio receptor, fecha y hora de llegada efectiva.
**Y** este registro se visualiza cronológicamente en la pestaña o sección de Historial / Bitácora de la solicitud.

---

## CA11 – Control de concurrencia e idempotencia (Prevención de registros duplicados)

**Dado que** una unidad ya cuenta con una confirmación de llegada a patio registrada previamente
**Cuando** un usuario intenta invocar la acción de registro de entrega por cualquier vía (doble clic en interfaz, concurrencia de sesiones o reenvío de petición)
**Entonces** el sistema detecta que la unidad ya cuenta con llegada confirmada
**Y** rechaza la operación, impidiendo la duplicación del registro o la alteración del estatus
**Y** despliega una alerta al usuario indicando: `"La unidad ya tiene una llegada registrada"`.

---

## CA12 – Persistencia y Modo Sólo Lectura tras la Confirmación

**Dado que** la Etapa 3 ("Entrega a patio") ya fue confirmada y la solicitud se encuentra en Etapas posteriores (4, 5, 6 o 7)
**Cuando** el Agente de EOL o cualquier usuario autorizado consulte la información de la Etapa 3 o el resumen de recepción de la solicitud
**Entonces** el sistema presenta los datos de llegada (fechas, horas, patio y observaciones) en modo de sólo lectura
**Y** no permite modificar los datos de recepción física desde la interfaz operativa sin un proceso formal de reapertura o corrección debidamente autorizado.

---

# Fuera de Alcance

Para garantizar la delimitación funcional y evitar duplicidad con otras historias de usuario del backlog, quedan explícitamente fuera del alcance de esta historia:

1. **Confirmación y asignación de proveedor o patio (Etapa 2):** La selección inicial, cambio y confirmación del carrier y del patio de resguardo corresponden a la historia `US007_26057_MX_Returns Module_Confirmar proveedor de recolección y patio`.
2. **Programación y calendarización de citas (Etapa 2):** La definición de la fecha de recolección o cita de entrega directa corresponde a `US008` y `US008_1`.
3. **Envío de notificación por correo al transportista:** El armado y detonación del correo de recolección al transportista es responsabilidad exclusiva de `US008_26057_MX_Returns Module_Enviar correo con la solicitud de recolección al proveedor`.
4. **Carga y validación documental de la unidad (Etapa 4):** La carga del expediente, póliza de seguro, tarjeta de circulación, factura, comprobantes de tenencia y su validación documental corresponden a `US010_26057_MX_Returns Module_Cargar documentación de la solicitud`.
5. **Solicitud y monitoreo de la Orden de Trabajo (OT) de baja de placas (Etapa 5):** La integración con Collateral para la gestión de la baja vehicular corresponde a `US011` y `US012`.
6. **Cancelación de la solicitud:** El botón de cabecera `"Cancelar solicitud"` y su modal de confirmación con motivo de cancelación forman parte de la gestión global de solicitudes (`US002` / `US006`).
7. **Descarga de PDF de la solicitud:** La acción de cabecera `"Descargar PDF"` corresponde a la capacidad general de exportación documental del expediente (`US002` / `US019` / `US020`).
8. **Subida general de documentos desde cabecera:** La acción de cabecera `"Subir documento"` invoca el componente transversal de carga de archivos de la solicitud (`US010`).

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01 | Unicidad del registro de llegada (Idempotencia) | Una unidad asociada a una solicitud de devolución únicamente puede registrar una sola confirmación de llegada a patio en su ciclo de vida activo. El sistema no permite registrar una segunda llegada para la misma solicitud ni duplicar registros en base de datos. |
| RN02 | Transición automática de estado a "Recibida en patio" | Al confirmarse el registro de llegada satisfactoriamente, el estatus operativo de la unidad debe transicionar de manera obligatoria y automática a **"Recibida en patio"**. |
| RN03 | Inmutabilidad del patio de recepción en Etapa 3 | El campo `Patio de recepción` es estrictamente de lectura en la Etapa 3. Su valor proviene irrevocablemente del patio confirmado en la Etapa 2 de Programación; cualquier cambio de patio físico requiere un proceso previo de reprogramación antes de la recepción. |
| RN04 | Congruencia cronológica en Recolección (Entrega ≥ Recolección) | En solicitudes con tipo de ingreso "Recolección", la fecha de entrega en patio no puede ser anterior a la fecha efectiva de recolección. Asimismo, si la entrega ocurre en la misma fecha que la recolección, la hora de entrega debe ser estrictamente igual o posterior a la hora de recolección (`Fecha/Hora Entrega >= Fecha/Hora Recolección`). |
| RN05 | Congruencia cronológica en Entrega Directa (Llegada vs Programada) | En solicitudes con tipo de ingreso "Entrega directa", si la fecha de llegada registrada coincide con la fecha de cita programada, la hora de llegada no puede ser anterior a la hora estipulada en la cita de entrega. |
| RN06 | Bloqueo condicional de avance por obligatoriedad | El sistema mantendrá inactivo el botón de acción `"Registrar entrega →"` mientras no se encuentren completamente capturados y libres de error todos los campos obligatorios estipulados para la modalidad en cuestión. |
| RN07 | Trazabilidad y auditoría obligatoria en bitácora | Toda confirmación de llegada a patio debe generar un registro indeleble en la bitácora que almacene: (a) Identificador del usuario que ejecutó el registro, (b) Fecha y hora oficial del sistema, (c) Estatus anterior, (d) Estatus nuevo ("Recibida en patio"), y (e) Datos consolidados de recepción (patio, fechas, horas y observaciones). |
| RN08 | Habilitación de la Etapa 4 (Documentación) y desbloqueo de baja de placas | El registro exitoso de llegada a patio es la precondición mandatoria para avanzar al paso 4 ("Documentación") y desbloquea operativamente la posibilidad de solicitar la Orden de Trabajo de baja de placas en la Etapa 5 (conforme a la regla de negocio de US011/US012). |

---

# Diseños de Pantallas

## Pantalla Principal

Vista general del detalle de solicitud de devolución en la Etapa 3 de 7 ("Entrega a patio"), mostrando la cabecera con folio, chip de estatus, cliente, VIN, acciones de cabecera y el stepper del flujo de 7 pasos.

**Referencia:**

* Enlace: [Flujo Ejecutivo_v11_2 (1).html](../Insumos/Flujo%20Ejecutivo_v11_2%20%281%29.html)
* Imagen: [image1.png](../Insumos/us009_images/image1.png) (Modalidad Recolección - Folio R00148) y [image2.png](../Insumos/us009_images/image2.png) (Modalidad Entrega Directa - Folio E00147)
* Archivo: [US009_26057_MX_Returns Module_Registrar confirmación de llegada a patio.docx](../Insumos/US009_26057_MX_Returns%20Module_Registrar%20confirmaci%C3%B3n%20de%20llegada%20a%20patio.docx)

---

## Vista de Detalle

### Maqueta 1: Modalidad Recolección (Folio R00148)
- **Cabecera:** Folio `R00148` | Badge `Entrega a patio` | Subtítulo: `Transportes del Norte · VIN 3N1AB7AP6HY123456`
- **Botones de cabecera:** `Cancelar solicitud` (outline rojo), `Descargar PDF` (outline cyan), `Subir documento` (sólido cyan con icono de carga).
- **Stepper:** Paso 1 `Solicitud creada` (✓, 13 ago 2026), Paso 2 `Programación` (✓, 16 nov 2026), Paso 3 `Entrega a patio` (Activo, "En curso"), Pasos 4 a 7 pendientes.
- **Tarjeta de trabajo:**
  - Encabezado: `ETAPA 3 DE 7 · EN CURSO` | Título: `Entrega a patio`
  - Subtítulo: `Registra la recolección de la unidad y su llegada al patio.`
  - Grupo **RECOLECCIÓN:**
    - `Fecha de recolección *`: Selector de fecha (`jue, 26 de noviembre de 2026`) con icono de calendario.
    - `Hora de recolección *`: Selector de hora (`10:00 AM`) con icono de reloj.
  - Grupo **ENTREGA A PATIO:**
    - `Fecha de entrega *`: Selector de fecha con placeholder `Selecciona una fecha` e icono de calendario.
    - `Hora de entrega *`: Selector de hora con placeholder `--:-- --` e icono de reloj.
    - `Patio de recepción *`: Campo bloqueado (`Patio Element Tlalnepantla`), fondo gris `#F4F4F5`.
  - Campo: `Observaciones de recepción (opcional)` con placeholder `Estado general, accesorios recibidos, llaves, etc.`
  - Pie de tarjeta: Botón `Registrar entrega →` (deshabilitado en estado inicial).

### Maqueta 2: Modalidad Entrega Directa (Folio E00147)
- **Cabecera:** Etiqueta superior `SOLICITUD DE DEVOLUCIÓN` | Folio `E00147` | Badge `Entrega a patio` | Subtítulo: `Logística Integral · VIN 1HGCM82633A004352`
- **Botones de cabecera:** `Cancelar solicitud`, `Descargar PDF`, `Subir documento`.
- **Stepper:** Paso 3 `Entrega a patio` (Activo, "En curso").
- **Tarjeta de trabajo:**
  - Encabezado: `ETAPA 3 DE 7 · EN CURSO` | Título: `Entrega a patio`
  - Subtítulo: `Registra la llegada de la unidad al patio.`
  - Campos directos (sin bloque de recolección):
    - `Fecha de llegada *`: Selector de fecha con placeholder `Selecciona una fecha`.
    - `Hora de llegada *`: Selector de hora con placeholder `--:-- --`.
    - `Patio de recepción *`: Campo bloqueado (`Patio Element León`), fondo gris `#F4F4F5`.
  - Campo: `Observaciones de recepción (opcional)` con placeholder `Estado general, accesorios recibidos, llaves, etc.`
  - Pie de tarjeta: Botón `Registrar entrega →` (deshabilitado en estado inicial).

**Referencia:**

* Enlace: [Flujo Ejecutivo_v11_2 (1).html](../Insumos/Flujo%20Ejecutivo_v11_2%20%281%29.html)
* Imagen: [image1.png](../Insumos/us009_images/image1.png) y [image2.png](../Insumos/us009_images/image2.png)
* Archivo: [US009_26057_MX_Returns Module_Registrar confirmación de llegada a patio.docx](../Insumos/US009_26057_MX_Returns%20Module_Registrar%20confirmaci%C3%B3n%20de%20llegada%20a%20patio.docx)

---

## Ventanas Modales

Esta historia de usuario no requiere ventanas modales para el flujo estándar de confirmación de entrega; el registro y confirmación se ejecutan de manera directa en la tarjeta de trabajo de la Etapa 3 mediante el botón `Registrar entrega →`.

**Referencia:**

* Enlace: No aplica
* Imagen: No aplica
* Archivo: No aplica

---

## Exportaciones

No aplica generación ni exportación de archivos en esta historia; la consulta histórica y auditoría quedan plasmadas en la bitácora de la solicitud y en el PDF global del expediente (`US002` / `US020`).

**Referencia:**

* Enlace: No aplica
* Imagen: No aplica
* Archivo: No aplica

---

## Estado Sin Información

Aplica cuando una solicitud en Etapa 3 no cuenta con patio confirmado proveniente de la Etapa 2 de Programación (anomalía de datos):
- El campo `Patio de recepción *` mostrará el valor `"Por confirmar por Element"` o `"—"`.
- El botón `Registrar entrega →` permanecerá deshabilitado.
- Se presenta una nota de advertencia informativa: `"La solicitud no cuenta con un patio de destino confirmado. Revisa la etapa de Programación antes de registrar la llegada."`

**Referencia:**

* Enlace: [Flujo Ejecutivo_v11_2 (1).html](../Insumos/Flujo%20Ejecutivo_v11_2%20%281%29.html)
* Imagen: No aplica
* Archivo: No aplica

---

## Mensajes de Error y Validaciones

1. **Error cronológico en Recolección (Hora de entrega anterior a recolección):**
   - **Disparador:** Fecha de entrega igual a fecha de recolección y hora de entrega menor a hora de recolección.
   - **Indicador visual:** Borde de campo en color rojo (`#C93B3B`).
   - **Mensaje inline:** `"La hora de entrega no puede ser anterior a la hora de recolección ({Hora de recolección})."`
2. **Error cronológico en Entrega Directa (Hora de llegada anterior a cita programada):**
   - **Disparador:** Fecha de llegada igual a fecha programada y hora de llegada menor a hora de cita.
   - **Indicador visual:** Borde de campo en color rojo (`#C93B3B`).
   - **Mensaje inline:** `"La hora de llegada no puede ser anterior a la programada ({Hora programada})."`
3. **Alerta de registro duplicado (Concurrencia/Idempotencia):**
   - **Disparador:** Intento de reconfirmación cuando la unidad ya tiene llegada persistida.
   - **Mensaje Toast flotante (alerta):** `"La unidad ya tiene una llegada registrada"`.
4. **Notificación de confirmación exitosa:**
   - **Disparador:** Confirmación satisfactoria del formulario.
   - **Mensaje Toast flotante (éxito):** `"✓ Llegada a patio registrada correctamente"` (o `"✓ Llegada a patio confirmada · Unidad recibida"`).

**Referencia:**

* Enlace: [Flujo Ejecutivo_v11_2 (1).html](../Insumos/Flujo%20Ejecutivo_v11_2%20%281%29.html)
* Imagen: No aplica
* Archivo: No aplica

---

## Aprobación de Diseño

| Campo                | Valor |
| -------------------- | ----- |
| Aprobado por         | Product Owner / Business Analyst Element |
| Rol                  | Aprobador Funcional de Remarketing Tool |
| Fecha de Aprobación | Pendiente de aprobación formal |

---

# Documento de Solución Técnica

## Enlace al Documento Técnico

* URL: Pendiente de definición de arquitectura
* Repositorio: `Raquelizue23/elementIA`
* Documento: Arquitectura y Modelo de Dominio de Remarketing Tool (`Area de Trabajo/Modelo de Dominio - Remarketing Tool.md`)

---

## Consideraciones Técnicas

### Arquitectura
- Componente Front-End basado en la arquitectura estándar de microfrontends / React de Remarketing Tool.
- El panel de la Etapa 3 evalúa el tipo de entrega (`solicitud.deliveryType === 'Entrega directa'`) para renderizar condicionalmente el bloque de recolección (`arrCollect: !direct`).
- Manejo reactivo de estado para los selectores de calendario (`arrCal`, `pickCal`) y timepickers con validación inmediata en cliente para actualización del estado `allOk` y `arrOk`.

### APIs e Integraciones
- **Endpoint de Confirmación de Llegada:**
  - `POST /api/v1/returns/requests/{id}/arrival`
  - **Payload:**
    ```json
    {
      "deliveryType": "Recoleccion" | "EntregaDirecta",
      "pickupDate": "2026-11-26",
      "pickupTime": "10:00",
      "arrivalDate": "2026-11-26",
      "arrivalTime": "14:30",
      "receptionYardId": "YARD-TLALNEPANTLA-01",
      "receptionYardName": "Patio Element Tlalnepantla",
      "receptionNotes": "Unidad recibida con duplicado de llaves y tarjeta de circulación. Detalle menor en facia delantera.",
      "evidenceFiles": []
    }
    ```
  - **Respuesta exitosa:** `200 OK` con entidad actualizada y nuevo estatus de unidad `"Recibida en patio"`.
  - **Respuesta por duplicidad:** `409 Conflict` con código de error `"ARRIVAL_ALREADY_REGISTERED"`.
- **Servicio de Auditoría / Bitácora:** Invocación interna al servicio de bitácora para registrar la transición de estado, usuario ejecutor, timestamp y detalle textual consolidado.

### Modelo de Datos
- Entidades involucradas:
  - `ReturnRequest`: Actualización de etapa actual (`currentStep = 4`), estatus general (`status = 'Documentación'`) y objeto de llegada `arrivalData`.
  - `VehicleUnit`: Transición de campo `unitStatus` a `"Recibida en patio"`.
  - `ArrivalRecord`:
    - `id`: Identificador único UUID.
    - `requestId`: Relación a la solicitud.
    - `pickupDate`: Fecha de recolección efectiva (opcional en entrega directa).
    - `pickupTime`: Hora de recolección efectiva (opcional en entrega directa).
    - `arrivalDate`: Fecha efectiva de ingreso a patio.
    - `arrivalTime`: Hora efectiva de ingreso a patio.
    - `yardId` / `yardName`: Patio de recepción confirmado.
    - `notes`: Observaciones generales de recepción.
    - `registeredBy`: Identificador del usuario Agente EOL.
    - `registeredAt`: Marca de tiempo ISO-8601.
  - `RequestLog` (Bitácora): Registro del evento `"Confirmación de llegada a patio"`.

### Seguridad
- Autenticación mediante Azure Active Directory / JWT corporativo de Element.
- Autorización por rol: Únicamente usuarios con rol `Agente de EOL`, `Ejecutivo Element` o `Administrador` tienen permisos de escritura para invocar el registro de llegada. Usuarios con rol de sólo consulta o clientes únicamente pueden visualizar el registro en modo lectura.

### Supuestos
- El patio de recepción se encuentra previamente determinado y validado en la Etapa 2 de Programación; esta etapa no admite reasignación logística de patio sin un flujo de reprogramación formal.
- La confirmación física y entrega del vehículo son reportadas oportunamente al Agente de EOL por el transportista o personal de patio mediante boleta de entrada, remisión o notificación operativa.

### Riesgos
- **Discrepancia de zona horaria:** Riesgo de registrar horas con desfase entre la zona horaria del servidor y la zona geográfica del patio receptor. Se mitiga almacenando la marca de tiempo en UTC y mostrando la hora local del patio receptor.
- **Concurrencia en registro:** Riesgo de que dos agentes intenten confirmar la llegada al mismo tiempo. Se mitiga con validación transaccional e idempotencia en el backend (retornando `409 Conflict` y toast informativo).
