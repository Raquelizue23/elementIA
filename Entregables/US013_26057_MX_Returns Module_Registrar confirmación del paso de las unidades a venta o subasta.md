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
| Fecha de Versión    | 2026-11-24 |
| Aprobado por         | Pendiente |
| Fecha de Aprobación | Pendiente |

## Historial de Cambios

| Versión | Motivo del Cambio | Realizado por | Fecha |
| -------- | ----------------- | ------------- | ----- |
| 1.0 | Propuesta inicial a partir de las imágenes de US013, Flujo Ejecutivo v13.1 y los backlogs disponibles; decisiones abiertas señaladas para revisión. | user-story-analyst | 2026-11-24 |
|          |                   |               |       |
|          |                   |               |       |

---

# Historia de Usuario

| Campo                       | Valor |
| --------------------------- | ----- |
| Enlace Jira/Azure DevOps    | Pendiente |
| Resumen                     | Registrar los datos de la etapa Venta o Subasta de una unidad |
| Título de la Historia      | US013_26057_MX_Returns Module_Registrar confirmación del paso de las unidades a venta o subasta |
| Requerimiento Funcional     | Pendiente de confirmar. CMP000-RF009 cubre registros de cierre y no se asume que sea el requisito de esta etapa. |
| Estimación                 | Alta (mapeo aproximado a US-021 del backlog priorizado; confirmar) |
| Sprint                      | 6 sugerido en el backlog para US-021; no confirmado para US013 |
| Nivel de Impacto de Negocio | Pendiente; el backlog clasifica US-021 con prioridad Media, pero no define este campo. |

---

# Descripción

Esta propuesta especifica la captura de la etapa 6 de 7, «Venta o Subasta», que se muestra en las imágenes de US013 y en el Flujo Ejecutivo v13.1. La persona usuaria selecciona un tipo de salida y captura los datos que cambian según sea venta o subasta. Para venta, se requieren fecha de inicio y fin del proceso, cliente comprador y monto en MXN; para subasta, fecha de inicio y fin y proveedor de subasta. En ambas alternativas se requiere aceptar la declaración de conformidad y asociar evidencia del tipo correspondiente.

La evidencia se administra en «Documentos adjuntos» mediante la capacidad documental existente de US010; esta historia no duplica la carga, consulta, reemplazo ni administración general de documentos. El prototipo indica que Element debe validar la evidencia antes de cerrar la solicitud.

**Límites y relaciones con historias existentes:**

- La HU-PB-014 existente describe el mismo paso general de Venta o Subasta. Esta US013 amplía su detalle con los campos y las condiciones visibles en las imágenes; no debe implementarse como un flujo paralelo. La relación entre identificadores y la consolidación del alcance deben confirmarse antes de planificar.
- La HU-PB-015 existente registra la venta o subasta y el cierre de la solicitud, e incluye datos comerciales que se traslapan con las imágenes de US013. Para evitar capturar dos veces el mismo evento, debe confirmarse qué historia será dueña del registro final de venta/subasta y cómo se relacionará con la presente captura. Hasta esa decisión, el traslape queda visible y esta propuesta no se considera aprobada.
- Conforme a la decisión de alcance recibida para esta propuesta, el cierre de la solicitud y su estado final se mantienen fuera de US013 y corresponden a una historia independiente. La acción «Confirmar y cerrar» del prototipo y el texto que indica «envía para cerrar la solicitud» deben alinearse con ese límite antes de aprobar el diseño.

**Dependencias:** unidad y solicitud existentes; cumplimiento de los pasos previos del flujo y acceso a la etapa de Venta o Subasta; uso de la gestión documental descrita en US010; definición de la historia que consolidará el registro comercial final y del cierre independiente.

**Trazabilidad:**

- [Documento fuente US013](../Insumos/Insumos_24Nov/US013_26057_MX_Returns%20Module_Registrar%20confirmaci%C3%B3n%20del%20paso%20de%20las%20unidades%20a%20venta%20o%20subasta.docx) — imágenes de la etapa, formularios de venta/subasta, datos obligatorios, consentimiento y evidencia requerida.
- [Flujo Ejecutivo v13.1](../Insumos/Flujo%20Ejecutivo_v13_1.html) — etapa 6 de 7, campos por tipo, categoría de evidencia, formatos/tamaño indicados y estado «En curso».
- [Backlog priorizado de Remarketing](../docs/Backlog_Priorizado_Remarketing.xlsx) — US-021 «Registrar venta» (fecha de venta y fecha de subasta; complejidad Alta, sprint sugerido 6) y US-022 «Cerrar caso». La correspondencia de esos IDs con US013 y los campos adicionales de las imágenes requiere confirmación.
- [Product Backlog consolidado](../docs/product-backlog-consolidado-remarketing.md) — CMP000-RF009/PB-014 registra cierres, pero deja campos, condiciones y efectos pendientes; no define por sí mismo los campos de la etapa comercial.
- [US010: Cargar documentación de la solicitud](./US010_26057_MX_Returns%20Module_Cargar%20documentaci%C3%B3n%20de%20la%20solicitud.md) — capacidad documental reutilizada, sin duplicar la administración general de archivos.
- [HU-PB-014: Registrar confirmación del paso de las unidades a venta o subasta](./HU-PB-014-Registrar-confirmacion-del-paso-de-las-unidades-a-venta-o-subasta.md) y [HU-PB-015: Registrar confirmación de la venta o subasta de las unidades (cierre de la solicitud)](./HU-PB-015-Registrar-confirmacion-de-la-venta-o-subasta-de-las-unidades-cierre-de-la-solicitud.md) — historias existentes con alcance relacionado o traslapado; requieren alineación para evitar doble captura.

La historia queda como propuesta para revisión, no como aprobada. Pendiente acordar la titularidad del registro comercial frente a HU-PB-014/HU-PB-015, el efecto de confirmar esta etapa sobre el estado de la unidad y la solicitud, y la interacción exacta con el proceso independiente de cierre.

## Historia

**Como** usuario operativo de Remarketing Tool responsable de la etapa comercial

**Quiero** registrar si la unidad pasa a venta o subasta y capturar los datos y la evidencia requeridos para esa alternativa

**Para** mantener trazable el resultado de la etapa y proporcionar la información necesaria al proceso independiente de cierre de la solicitud.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Usuario operativo de Remarketing Tool | Consulta la etapa, selecciona venta o subasta, captura sus campos obligatorios y confirma la información conforme a los permisos vigentes. El nombre definitivo del perfil debe validarse con la matriz de acceso existente. |
| Returns Module | Presenta los campos correspondientes al tipo seleccionado, valida la información requerida y conserva el registro asociado con la unidad y la solicitud, de acuerdo con las reglas aprobadas. |
| Element / mecanismo de validación documental | Valida la evidencia antes del cierre, según el texto del prototipo. El actor o servicio responsable, el resultado que se expone a la herramienta y el momento de validación están pendientes de definición. |

---

# Criterios de Aceptación

## CA01 – Acceso a la etapa y selección del tipo

**Dado que** existe una solicitud con una unidad en la etapa «Venta o Subasta» y la persona usuaria tiene acceso conforme a su perfil

**Cuando** abre la etapa

**Entonces** el sistema muestra «Etapa 6 de 7», el estado representado para la etapa, las opciones «Venta» y «Subasta» y no presenta los campos específicos hasta que se seleccione una opción

**Y** habilita la confirmación solo cuando se cumplen las validaciones de los datos obligatorios aplicables.

La regla exacta de elegibilidad de la etapa debe alinearse con las historias de las etapas previas, incluida la condición de cierre de la OT de baja de placas.

---

## CA02 – Captura de una venta

**Dado que** la persona usuaria seleccionó «Venta»

**Cuando** captura los datos de la operación

**Entonces** el sistema presenta como obligatorios la fecha de inicio del proceso, la fecha de fin del proceso, el cliente comprador y el monto de venta en pesos mexicanos (MXN)

**Y** solicita al menos un archivo asociado al tipo documental «Comprobante de pago»

**Y** no permite confirmar si falta alguno de esos datos o el comprobante requerido.

El formato numérico, precisión decimal y validación de rango de las fechas, salvo lo explícitamente indicado en las fuentes, requieren definición funcional.

---

## CA03 – Captura de una subasta

**Dado que** la persona usuaria seleccionó «Subasta»

**Cuando** captura los datos de la operación

**Entonces** el sistema presenta como obligatorios la fecha de inicio del proceso, la fecha de fin del proceso y el proveedor de subasta

**Y** solicita al menos un archivo asociado al tipo documental «Comprobante de subasta»

**Y** no permite confirmar si falta alguno de esos datos o la evidencia requerida.

El catálogo de proveedores disponible y su fuente deben confirmarse; esta historia no inventa ni administra las opciones del catálogo.

---

## CA04 – Formato, tamaño y validación de la evidencia

**Dado que** se adjunta el comprobante requerido para el tipo de operación seleccionado

**Cuando** el sistema valida el archivo conforme a lo representado en el Flujo Ejecutivo v13.1

**Entonces** acepta únicamente archivos PDF, JPG o PNG de hasta 10 MB

**Y** relaciona el archivo con la solicitud, la unidad y el tipo documental correspondiente mediante la capacidad existente de US010

**Y** informa el resultado de la validación sin presentar como validado un archivo cuya validación no haya concluido satisfactoriamente.

La regla de que Element debe validar la evidencia antes del cierre no equivale a cerrar la solicitud en esta historia; el momento y mecanismo de validación deben coordinarse con la historia independiente de cierre.

---

## CA05 – Aceptación de la declaración

**Dado que** se muestran los datos de la alternativa seleccionada

**Cuando** la persona usuaria intenta confirmar sin marcar «Confirmo que la información general es correcta y autorizo el envío para cerrar la solicitud»

**Entonces** el sistema no confirma la captura e indica que debe aceptar la declaración

**Y** permite confirmar la captura únicamente cuando la declaración está aceptada y los demás requisitos de esta historia están satisfechos.

La redacción visible menciona autorizar el cierre; debe ajustarse si el cierre se ejecuta en una historia independiente.

---

## CA06 – Confirmación y persistencia de la captura

**Dado que** los campos obligatorios, la declaración y la evidencia exigida para la alternativa seleccionada están completos

**Cuando** la persona usuaria confirma la captura

**Entonces** el sistema persiste una sola vez el tipo seleccionado y los campos correspondientes a esa alternativa, asociados con la solicitud y la unidad

**Y** conserva la evidencia mediante la capacidad documental existente

**Y** registra la operación en la bitácora con el usuario y la fecha/hora disponibles

**Y** informa el resultado de la operación sin cerrar ni marcar como cerrada la solicitud.

El estado de la unidad después de guardar la captura y la transición que habilita el cierre quedan pendientes de definición. La acción «Confirmar y cerrar» mostrada actualmente debe alinearse para que no comunique un cierre que esta historia no realiza.

---

## CA07 – Errores de validación o persistencia

**Dado que** falta un dato obligatorio, un archivo no cumple el formato/tamaño permitido o la operación no puede persistirse

**Cuando** la persona usuaria intenta confirmar o el sistema procesa la solicitud

**Entonces** el sistema presenta un mensaje que identifica el requisito o el error

**Y** no informa un registro exitoso ni deja una captura parcial como confirmada

**Y** conserva los datos ingresados cuando sea posible corregirlos sin volver a capturarlos.

El contenido final de los mensajes y el tratamiento de reintentos están pendientes de definición.

---

## CA08 – Cambio entre venta y subasta

**Dado que** la persona usuaria cambia la selección entre «Venta» y «Subasta» antes de confirmar

**Cuando** el sistema presenta la alternativa seleccionada

**Entonces** muestra únicamente los campos específicos y el tipo de evidencia correspondientes a esa alternativa

**Y** no incluye en la captura confirmada los campos exclusivos de la alternativa no seleccionada.

La conservación o eliminación de valores ingresados antes del cambio de alternativa requiere confirmación de diseño.

---

# Fuera de Alcance

Documentar explícitamente los elementos que no forman parte de esta historia de usuario.

- Cerrar la solicitud, cambiarla a estado «Cerrada» o crear el registro de cierre de CMP000-RF009; corresponde a la historia independiente de cierre.
- Definir o ejecutar las reglas de cierre por solicitud o por unidad, incluida la condición de que todas las unidades estén en estado final.
- Duplicar el registro de venta/subasta que ya se plantea en HU-PB-015. La titularidad de los campos que se traslapan debe resolverse antes de aprobar o implementar las historias relacionadas.
- Implementar en paralelo la confirmación general ya descrita por HU-PB-014; esta propuesta amplía esa misma etapa y requiere alinear sus identificadores y alcance.
- Crear, cargar, consultar, reemplazar o administrar en general archivos, función cubierta por US010.
- Determinar automáticamente si corresponde venta o subasta, administrar el catálogo de proveedores, ejecutar la venta/subasta, conciliar pagos o notificar al cliente; esas capacidades no están definidas en las imágenes de esta historia.

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01     | Alternativas de salida | El tipo de salida disponible en la etapa es Venta o Subasta. La selección determina los campos y la evidencia requeridos, conforme a las imágenes de US013 y al Flujo Ejecutivo v13.1. |
| RN02     | Datos requeridos para venta | Para Venta se requieren fecha de inicio del proceso, fecha de fin del proceso, cliente comprador y monto expresado en MXN. La fuente HU-PB-015 existente indica que el importe de venta debe ser mayor que cero; confirmar que esa regla aplica al mismo campo de esta etapa para no crear criterios contradictorios. |
| RN03     | Datos requeridos para subasta | Para Subasta se requieren fecha de inicio del proceso, fecha de fin del proceso y proveedor de subasta. El catálogo, los atributos de adjudicación y reglas adicionales no están definidos en estas imágenes. |
| RN04     | Evidencia por alternativa | Venta requiere al menos un «Comprobante de pago» y Subasta al menos un «Comprobante de subasta». El Flujo Ejecutivo v13.1 indica PDF, JPG o PNG, con tamaño máximo de 10 MB; Element debe validar la evidencia antes del cierre. |
| RN05     | Declaración de conformidad | El prototipo muestra una casilla de confirmación de la información. La captura no se confirma mientras la casilla no esté marcada. Su texto debe alinearse con el cierre independiente. |
| RN06     | Cierre independiente | US013 registra los datos de la etapa, pero no cierra la solicitud. El texto «Confirmar y cerrar» del prototipo no debe interpretarse como autorización para cerrar desde esta historia; la interacción con la historia de cierre está pendiente. |
| RN07     | No duplicar el registro comercial | La HU-PB-014 existente cubre la misma etapa y HU-PB-015 cubre el registro comercial/cierre con datos traslapados. La historia propietaria de cada dato/evento y la correspondencia de identificadores deben aprobarse antes de la implementación. |
| RN08     | Bitácora | La operación confirmada reutiliza la bitácora existente para registrar el usuario y la fecha/hora. El detalle de los atributos adicionales de auditoría se debe alinear con el mecanismo vigente. |
| RN09     | Reglas pendientes de fechas y montos | La relación cronológica entre las fechas, la zona horaria, precisión/escala del monto y otras validaciones de rango no están definidas por las imágenes ni por el backlog priorizado; no se fijan aquí. |
| RN10     | Efecto sobre el estado | El estado resultante de la unidad y la transición que permite pasar al cierre no están definidos de forma consistente en las fuentes consultadas; deben acordarse antes de aprobar los criterios finales. |

---

# Diseños de Pantallas

## Pantalla Principal

Etapa 6 de 7 «Venta o Subasta», con estado «En curso», selección del tipo de salida y botón de confirmación.

**Referencia:**

* Enlace: No definido
* Imagen: Imágenes 1 a 4 del documento fuente US013
* Archivo: [Documento fuente US013](../Insumos/Insumos_24Nov/US013_26057_MX_Returns%20Module_Registrar%20confirmaci%C3%B3n%20del%20paso%20de%20las%20unidades%20a%20venta%20o%20subasta.docx) y [Flujo Ejecutivo v13.1](../Insumos/Flujo%20Ejecutivo_v13_1.html)

---

## Vista de Detalle

El Flujo Ejecutivo v13.1 presenta la etapa dentro del detalle de solicitud, el avance de etapas anteriores y los documentos adjuntos asociados con la unidad. La referencia no confirma el estado posterior a la captura de US013.

**Referencia:**

* Enlace: No definido
* Imagen: Imágenes 1 a 4 del documento fuente US013
* Archivo: [Flujo Ejecutivo v13.1](../Insumos/Flujo%20Ejecutivo_v13_1.html)

---

## Ventanas Modales

No se identifica una ventana modal específica para confirmar la captura en las imágenes. Los mensajes de validación y resultado deben definirse conforme a los criterios de aceptación.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo v13.1](../Insumos/Flujo%20Ejecutivo_v13_1.html)

---

## Exportaciones

No se define exportación específica para la etapa de Venta o Subasta.

**Referencia:**

* Enlace: No aplica
* Imagen: No aplica
* Archivo: No aplica

---

## Estado Sin Información

La referencia muestra la etapa en curso antes de seleccionar una alternativa. No define un estado vacío de datos persistidos después de confirmar.

**Referencia:**

* Enlace: No definido
* Imagen: Imagen 1 del documento fuente US013
* Archivo: [Documento fuente US013](../Insumos/Insumos_24Nov/US013_26057_MX_Returns%20Module_Registrar%20confirmaci%C3%B3n%20del%20paso%20de%20las%20unidades%20a%20venta%20o%20subasta.docx)

---

## Mensajes de Error y Validaciones

El prototipo muestra la evidencia requerida según el tipo, los formatos PDF/JPG/PNG y el límite de 10 MB. Los mensajes de error, el resultado de la validación de Element, la semántica del botón «Confirmar y cerrar» y la respuesta a fallos de guardado no están especificados.

**Referencia:**

* Enlace: No definido
* Imagen: Imágenes 2 a 4 del documento fuente US013
* Archivo: [Flujo Ejecutivo v13.1](../Insumos/Flujo%20Ejecutivo_v13_1.html)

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
* Documento: Pendiente de definición

---

## Consideraciones Técnicas

### Arquitectura

Reutilizar los templates y la arquitectura existentes de Front-End y Back-End, así como autenticación, perfilamiento y bitácora. El prototipo constituye referencia de interacción, no especificación de arquitectura o persistencia.

### APIs e Integraciones

La gestión de evidencia reutiliza la capacidad documental existente y los servicios DMS contemplados para documentos, según aplique. La fuente no define una API de venta/subasta ni el contrato del mecanismo con el que Element valida comprobantes. No se fijan rutas, payloads, reintentos ni estados de integración.

### Modelo de Datos

Se requiere asociar con la unidad y solicitud el tipo de salida, los datos aplicables a esa alternativa, la evidencia y la trazabilidad de la operación. La entidad propietaria de estos datos debe alinearse con los registros de cierre y de venta/subasta ya descritos en HU-PB-014 y HU-PB-015; el esquema y las relaciones no están definidos en las fuentes.

### Seguridad

Reutilizar la autenticación, el perfilamiento y los controles de acceso a datos/documentos existentes. El perfil autorizado para registrar la etapa y los permisos para consultar o actualizar su información deben confirmarse con la matriz vigente.

### Supuestos

- Los campos con asterisco en las imágenes se consideran obligatorios.
- Los formatos PDF/JPG/PNG y el límite de 10 MB se toman del Flujo Ejecutivo v13.1.
- El cierre de la solicitud se realiza en una historia independiente, conforme a la delimitación solicitada para esta propuesta.
- US010 conserva la responsabilidad sobre la administración general de documentos; esta historia solo define la evidencia específica que se requiere para cada alternativa.
- La relación funcional entre US013, HU-PB-014 y HU-PB-015 debe acordarse antes de la planificación, sin implementar capturas paralelas.

### Riesgos

- El mismo paso aparece en HU-PB-014, y el registro comercial con cierre aparece en HU-PB-015; sin consolidar esos alcances se puede duplicar la captura de comprador, monto, fechas o evidencia.
- La interfaz dice «Confirmar y cerrar» y autoriza el envío «para cerrar la solicitud», mientras esta propuesta deja el cierre fuera de US013. Se requiere ajustar el diseño o acordar el flujo de transferencia a la historia independiente.
- No están definidas la transición de estado al guardar, la regla temporal entre las fechas, la validación del proveedor, el mecanismo de validación de evidencia ni el tratamiento de la selección alternada entre Venta y Subasta.
- El backlog priorizado asigna complejidad Alta y sprint sugerido 6 a US-021 «Registrar venta»; la correspondencia con esta US013 y el esfuerzo de la captura de subasta son pendientes, no compromisos aprobados.
