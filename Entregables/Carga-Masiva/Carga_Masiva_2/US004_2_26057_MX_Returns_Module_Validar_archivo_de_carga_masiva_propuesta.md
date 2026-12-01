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
| Autor                | Pendiente de confirmar |
| Versión             | 0.1 (propuesta para revisión) |
| Fecha de Versión    | 2026-11-12 |
| Aprobado por         | Pendiente |
| Fecha de Aprobación | Pendiente |

## Historial de Cambios

| Versión | Motivo del Cambio | Realizado por | Fecha |
| -------- | ----------------- | ------------- | ----- |
| 0.1 | Refinamiento preliminar de US004_2 a partir de Peer Review US02; incluye regla propuesta de fin de datos por fila en blanco | Pendiente de confirmar | 2026-11-12 |
|          |                   |               |       |
|          |                   |               |       |

---

# Historia de Usuario

| Campo                       | Valor |
| --------------------------- | ----- |
| Enlace Jira/Azure DevOps    | Pendiente |
| Resumen                     | Seleccionar un archivo y validar sus condiciones generales antes de revisar sus datos |
| Título de la Historia      | US004_2_26057_MX_Returns Module_Validar archivo de carga masiva |
| Requerimiento Funcional     | CMP000-RF002 |
| Estimación                 | Pendiente; no definida en las fuentes revisadas |
| Sprint                      | Pendiente; no definido |
| Nivel de Impacto de Negocio | Pendiente de priorizar |

---

# Descripción

Esta historia cubre la selección de un archivo para la carga masiva y la validación general de su formato, tamaño, estructura y cantidad de unidades, así como la detección de un archivo sin registros de datos. Si el archivo supera estas validaciones, el sistema lo entrega a la validación detallada de datos/campos de US004_3 y US004_4. Esta historia no confirma ni registra la carga.

**Hechos confirmados en las fuentes revisadas:**

- CMP000-RF002 confirma la capacidad de cargar unidades en masa. PB-005 describe seleccionar un archivo de unidades para una solicitud y validar layout/contenido antes de pedir confirmación.
- RN-003 establece un límite de 1000 unidades; RN-005 establece el rechazo integral si el archivo no está 100% correcto y no define aceptación parcial.
- El prototipo Flujo Ejecutivo v10.2 presenta el modal “Carga masiva”, selección individual o por arrastre, y muestra `.xlsx`, `.xls` y `.csv` con máximo 10 MB. Estos datos representan la interfaz de referencia, no una aprobación del formato o del tamaño límite.
- El Excel compartido contiene 41 columnas en la hoja `Solicitudes de devolución`, encabezados en la fila 2, instrucciones y ejemplos en filas posteriores, y una hoja `Catalogos`. Es un insumo de referencia, no un layout aprobado.
- La historia original establece controles de tipo, tamaño, estructura, archivo sin registros y límite de 1000; sin embargo, especifica `.xlsx`, 10 MB y 42 columnas, en contradicción con el prototipo, el Excel y las preguntas abiertas de PB-005.
- El comportamiento original de “Procesando…” y bloqueo de una segunda carga describe interacción funcional, no un atributo de calidad medible.

**Propuestas y pendientes para aprobación:**

- Mantener el límite como máximo de 1000 unidades, según RN-003. La unidad que representa cada fila, cómo se identifica una fila procesable y si la carga agrega unidades a una solicitud existente o crea solicitudes por renglón deben alinearse con PB-005 y US004_5 antes de aprobar el layout y el conteo.
- Aprobar el formato o formatos admitidos y el tamaño máximo. No se fija aquí `.xlsx`, `.xls`, `.csv` ni 10 MB como requisito aprobado.
- Aprobar el esquema del layout junto con US004_1: hoja procesable, fila de encabezado, nombres/orden/cantidad de columnas, hojas auxiliares y primera fila de datos. No se fija 42 columnas ni se asume que las 41 del Excel sean definitivas.
- Definir en el layout aprobado el nombre fijo de la hoja de captura. La propuesta es procesar exclusivamente esa hoja, sin depender de la pestaña activa ni de su posición, e ignorar las demás hojas auxiliares.
- Para esta propuesta, una fila de captura está en blanco cuando todas las celdas de las columnas definidas por el layout están vacías o su valor evaluado contiene únicamente espacios en blanco. La primera fila así identificada después de los encabezados termina la lectura; cualquier fila posterior se ignora, aunque contenga datos. Una fila con al menos una celda con contenido no es separador y se entrega a validación, aunque esté incompleta.
- Alinear con US004_3 y US004_4 el tratamiento de las filas con contenido parcial y asegurar que solo reciban los registros anteriores al terminador.
- Si las validaciones generales pasan, continuar a US004_3/US004_4 sin crear registros. La confirmación del usuario y el registro corresponden a US004_5.

**Preguntas para cerrar la definición:**

- ¿Cada fila representa una unidad agregada a una solicitud existente o una solicitud nueva? ¿Cómo se identifica la solicitud destino?
- ¿Qué formatos de archivo se aceptarán y cuál será el tamaño máximo, incluyendo el tratamiento del tamaño exactamente igual al límite?
- ¿Cuál es la hoja procesable, fila de encabezado y esquema aprobado? ¿Cómo se resuelve la diferencia entre las 41 columnas del Excel y las 42 de la historia original?
- ¿Qué nombre fijo tendrá la hoja de captura? La propuesta es rechazar si falta esa hoja e ignorar pestañas adicionales, sin procesarlas.
- ¿Cómo se cuentan como unidades las filas no vacías pero parcialmente capturadas? La primera fila completamente vacía se propone como terminador y las filas posteriores no se leen ni se cuentan.
- Ante un rechazo, ¿se mantiene abierto el modal para reemplazar el archivo y reintentar? ¿Cuál será el texto aprobado para cada tipo de error?
- ¿Existe un objetivo medible de tiempo para validar el máximo de 1000 unidades?

**Dependencias y trazabilidad:** CMP000-RF002; PB-005 y RN-003 a RN-006 de [product-backlog-consolidado-remarketing.md](../../../docs/product-backlog-consolidado-remarketing.md); [alcance funcional detallado](../../../docs/ELEMENT-REMARKETING-AlcanceFuncionalDetallado-V01.00%4020261013-1800HRS%20%281%29.docx); [Peer Review US02](./Peer_Review_US02.md); [US004_1 propuesta](./US004_1_26057_MX_Returns_Module_Acceder_y_descargar_layout_propuesta.md); [US004_3](./US004_3_26057_MX%20Returns_Module_Validacion%20de%20datos%20del%20archivo%20de%20carga%20masiva.doc); [US004_4](./US004_4_26057_MX%20Returns_Module_Validacion%20de%20campos%20del%20archivo%20de%20carga%20masiva.doc); [US004_5](./US004_5_26057_MX%20Returns_Module_Confirmar-la-carga-y-registrar-las-solicitudes.doc); [Excel de referencia](../../../Insumos/Template%20Carga%20masiva%20solicitudes%20devolucion%20unidades.xlsx); [prototipo Flujo Ejecutivo v11.1](../../../Insumos/Flujo%20Ejecutivo_v11_1.html).

## Historia

**Como** Agente de EOL

**Quiero** seleccionar un archivo y que el sistema valide sus condiciones generales

**Para** detectar archivos que no pueden procesarse antes de iniciar la validación detallada de sus datos.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL | Selecciona o arrastra el archivo y consulta el resultado de las validaciones generales. |
| Sistema | Valida las condiciones generales definidas para el archivo y comunica si puede continuar a la validación detallada o si se rechaza. |

---

# Criterios de Aceptación

## CA01 — Selección de archivo válido

**Dado que** el modal “Carga masiva” está abierto y existe una definición aprobada de formatos y tamaño máximo

**Cuando** el Agente de EOL selecciona o arrastra un archivo que cumple esas condiciones

**Entonces** el sistema muestra el nombre y tamaño del archivo, permite retirarlo o reemplazarlo y habilita “Cargar archivo”.

**Pendiente de validación:** formatos y tamaño máximo definitivos.

---

## CA02 — Formato no admitido

**Dado que** el modal “Carga masiva” está abierto

**Cuando** el Agente de EOL selecciona o arrastra un archivo cuyo formato no está en la lista aprobada

**Entonces** el sistema no habilita la carga, informa que el formato no está admitido y permite seleccionar otro archivo.

**Pendiente de aprobación:** lista de formatos admitidos y texto final del mensaje.

---

## CA03 — Tamaño excedido

**Dado que** el modal “Carga masiva” está abierto y se aprobó un tamaño máximo de `[LÍMITE]`

**Cuando** el Agente de EOL selecciona un archivo cuyo tamaño supera `[LÍMITE]`

**Entonces** el sistema no habilita la carga, informa que el archivo excede el límite aprobado y permite seleccionar otro archivo.

**Pendiente de aprobación:** valor y unidad del límite, tratamiento del archivo cuyo tamaño es exactamente igual al límite y texto final del mensaje.

---

## CA04 — Estructura conforme al layout

**Dado que** el Agente de EOL seleccionó un archivo y el layout vigente fue aprobado

**Cuando** selecciona “Cargar archivo” y el sistema valida la hoja y estructura contra ese layout

**Entonces** si la hoja, encabezados, cantidad y orden de columnas corresponden al layout, el archivo continúa a la validación detallada de US004_3 y US004_4 sin registrar información

**Y** si existe una diferencia, el sistema rechaza el archivo completo, informa que la estructura no corresponde al layout y no registra ninguna unidad o solicitud.

**Pendiente de aprobación:** nombre fijo de la hoja de captura, fila de encabezados, nombres, cantidad y orden de columnas, tolerancia ante columnas adicionales y texto final del mensaje. La propuesta para hojas auxiliares se detalla en CA08.

---

## CA05 — Archivo sin registros de datos antes del terminador

**Dado que** el archivo cumple la estructura del layout aprobado

**Y** no existe ninguna fila no vacía entre el inicio del área de datos y el fin de lectura de la hoja (fin de la hoja o primera fila en blanco)

**Cuando** el sistema valida el archivo

**Entonces** lo rechaza, informa que no contiene registros para procesar y no registra ninguna unidad o solicitud.

Una fila de captura se considera en blanco cuando todas las celdas de las columnas del layout están vacías o tienen un valor evaluado compuesto únicamente por espacios en blanco. Las filas posteriores a la primera fila en blanco no se consideran para determinar si el archivo tiene registros.

---

## CA06 — Límite máximo de unidades

**Escenario: archivo en el límite**

**Dado que** el archivo cumple la estructura aprobada y contiene 1000 filas no vacías antes de la primera fila en blanco, identificadas como unidades por el layout

**Cuando** el sistema valida la cantidad de unidades

**Entonces** acepta el volumen máximo y continúa a la validación detallada sin registrar información.

**Escenario: archivo excede el límite**

**Dado que** el archivo cumple la estructura aprobada y contiene más de 1000 filas no vacías antes de la primera fila en blanco, identificadas como unidades por el layout

**Cuando** el sistema valida la cantidad

**Entonces** rechaza el archivo completo, informa que excede el máximo de 1000 unidades y no registra ninguna unidad o solicitud.

**Pendiente de validación:** confirmar cómo identificar las filas de unidades y cómo contar las filas no vacías parcialmente capturadas; el máximo de 1000 unidades está confirmado por RN-003.

---

## CA07 — Estado durante la validación

**Dado que** el Agente de EOL seleccionó un archivo y pulsa “Cargar archivo”

**Cuando** el sistema valida las condiciones generales del archivo

**Entonces** muestra el estado “Procesando…” y deshabilita “Cargar archivo” mientras la validación está en curso

**Y** no permite iniciar una segunda carga hasta que finalice la validación en curso

**Y** al finalizar la validación, restablece el control de carga si el usuario permanece en el modal.

**Nota:** comportamiento recuperado del RNF01 de la historia original y reclasificado como comportamiento funcional de interfaz. Confirmar texto y duración del bloqueo con UX/producto; no se define un objetivo de tiempo de respuesta.

---

## CA08 — Selección de la hoja procesable

**Dado que** el Agente de EOL seleccionó un archivo de carga masiva

**Y** el layout vigente define el nombre de la hoja de captura como `[NOMBRE_APROBADO_DE_LA_HOJA]`

**Cuando** el sistema valida la estructura del archivo

**Entonces** busca en el archivo una hoja cuyo nombre coincida exactamente con `[NOMBRE_APROBADO_DE_LA_HOJA]`, según la definición vigente del layout

**Y** procesa únicamente los registros de esa hoja, sin depender de que sea la primera hoja ni de que esté activa

**Y** ignora las demás hojas del archivo, aunque contengan notas, cálculos auxiliares o catálogos, y no las interpreta como registros de carga

**Y dado que** el archivo no contiene una hoja con el nombre `[NOMBRE_APROBADO_DE_LA_HOJA]`

**Cuando** el sistema valida la estructura

**Entonces** rechaza el archivo completo, informa que falta la hoja de captura requerida y no inicia la validación detallada ni registra información.

**Pendiente de aprobación:** sustituir `[NOMBRE_APROBADO_DE_LA_HOJA]` por el nombre exacto definido en el layout vigente.

---

## CA09 — Recuperación después de un rechazo

**Dado que** el sistema rechaza un archivo por una validación general

**Cuando** presenta el resultado de la validación

**Entonces** mantiene el modal disponible, informa el motivo del rechazo y permite retirar o reemplazar el archivo para reintentar, o cancelar sin registrar información.

**Propuesta de interacción pendiente de validación con UX/producto:** el rechazo no cierra el modal ni conserva el archivo como una carga válida.

---

## CA10 — La primera fila en blanco termina la lectura

**Dado que** el archivo cumple la estructura del layout aprobado y contiene una hoja de captura

**Y** las filas de datos comienzan después de los encabezados definidos por el layout

**Cuando** el sistema encuentra la primera fila en la que todas las celdas de las columnas del layout están vacías o tienen un valor evaluado compuesto únicamente por espacios en blanco

**Entonces** considera esa fila como el fin de los datos y detiene la lectura de la hoja de captura

**Y** no lee, valida, reporta ni cuenta como unidades las filas posteriores, aunque contengan información

**Y** conserva y reporta los errores encontrados en las filas no vacías anteriores a ese terminador

**Y** no elimina ni sustituye los errores detectados antes del terminador; si las validaciones del lote identifican errores, el archivo se rechaza íntegramente conforme a RN03 y RN-005

**Y** si hay al menos una fila no vacía antes del terminador y no existen errores de validación general, entrega únicamente esas filas a la validación detallada de US004_3 y US004_4

**Y** si no hay ninguna fila no vacía antes del terminador, rechaza el archivo conforme a CA05 por no contener registros de datos.

Una fila parcialmente capturada, es decir, con al menos una celda del layout que contiene un valor distinto de espacios en blanco, no se considera terminador; se entrega a la validación detallada. El archivo propuesto sigue sujeto a revisión y aprobación conforme al proceso del equipo.

---

# Fuera de Alcance

- Acceder al modal y descargar la plantilla, descrito en US004_1.
- Validar reglas de negocio, formatos y contenido de cada campo o registro, a cargo de US004_3 y US004_4.
- Solicitar confirmación de la carga y registrar los datos, a cargo de US004_5.
- Aprobar o administrar el layout, las hojas y los catálogos.
- Definir si cada fila representa una unidad que se agrega a una solicitud existente o una solicitud nueva; es una decisión funcional pendiente que afecta PB-005, US004_1 y US004_5.
- Aceptar parcialmente registros de un archivo con errores; el rechazo integral está confirmado por RN-005.

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01 | Límite de unidades | El archivo puede contener hasta 1000 unidades. La definición de fila/unidad procesable debe corresponder al layout aprobado. |
| RN02 | Correspondencia con el layout | La estructura debe corresponder al layout vigente aprobado. El layout define el nombre fijo de la hoja de captura, fila de encabezado, columnas, orden y tolerancias. El sistema procesa exclusivamente la hoja designada, sin depender de su posición o estado activo; las demás hojas no se procesan. No se establece aquí el nombre ni el número de columnas sin aprobación. |
| RN03 | Rechazo integral | Si el archivo no cumple una validación general obligatoria, se rechaza en su totalidad; no se registran parcialmente sus datos. |
| RN04 | Archivo con datos procesables | El archivo debe incluir al menos un registro de datos conforme a la definición aprobada; si no contiene ninguno, se rechaza. |
| RN05 | Formato y tamaño autorizados | El archivo debe usar uno de los formatos y respetar el tamaño máximo que apruebe negocio. Formatos y límite permanecen pendientes; el prototipo no constituye aprobación. |
| RN06 | Primera fila en blanco como fin de datos | En la hoja de captura, después de los encabezados, la primera fila cuyas celdas de las columnas definidas en el layout estén vacías o cuyo valor evaluado contenga únicamente espacios en blanco marca el fin de los datos. El sistema detiene la lectura en esa fila e ignora todo el contenido posterior: no lo lee, valida, reporta ni cuenta como unidades. Las filas no vacías anteriores se conservan para validación; una fila parcialmente capturada no se considera en blanco. |

---

# Diseños de Pantallas

## Pantalla Principal

Pantalla Devoluciones con la acción “Carga masiva”.

**Referencia:**

* Enlace: No definido
* Imagen: Pendiente
* Archivo: [Flujo Ejecutivo v11.1](../../../Insumos/Flujo%20Ejecutivo_v11_1.html)

---

## Vista de Detalle

No aplica directamente a esta historia.

**Referencia:**

* Enlace: No aplica
* Imagen: No aplica
* Archivo: No aplica

---

## Ventanas Modales

Modal “Carga masiva” con selector/área de arrastre, “Cancelar” y “Cargar archivo”. El prototipo es referencia de interfaz; los formatos y tamaño que presenta deben aprobarse antes de considerarse reglas vigentes.

**Referencia:**

* Enlace: No definido
* Imagen: Pendiente
* Archivo: [Flujo Ejecutivo v11.1](../../../Insumos/Flujo%20Ejecutivo_v11_1.html)

---

## Exportaciones

No aplica. La plantilla descargable se especifica en US004_1.

**Referencia:**

* Enlace: No aplica
* Imagen: No aplica
* Archivo: [Excel de referencia](../../../Insumos/Template%20Carga%20masiva%20solicitudes%20devolucion%20unidades.xlsx); no constituye un layout aprobado.

---

## Estado Sin Información

No aplica como pantalla independiente. El archivo sin registros de datos se rechaza conforme a CA05.

**Referencia:**

* Enlace: No aplica
* Imagen: No aplica
* Archivo: Pendiente de diseño del mensaje conforme a UX.

---

## Mensajes de Error y Validaciones

Se requieren mensajes diferenciados para formato no admitido, tamaño excedido, estructura no correspondiente, archivo sin datos y límite excedido. El texto exacto no está definido en las fuentes revisadas y debe ser aprobado por producto/UX.

**Referencia:**

* Enlace: No definido
* Imagen: Pendiente
* Archivo: [Flujo Ejecutivo v11.1](../../../Insumos/Flujo%20Ejecutivo_v11_1.html) como referencia visual, no como catálogo de errores aprobado.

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

* URL: Pendiente
* Repositorio: Pendiente
* Documento: Pendiente

---

## Consideraciones Técnicas

### Arquitectura

Reutilizar los templates y la arquitectura existentes de Front-End y Back-End definidos para Remarketing Tool. Detalle de componentes y contratos técnicos pendiente.

### APIs e Integraciones

No se identifica en las fuentes revisadas una API específica para esta validación. Contrato del mecanismo de carga masiva existente y transferencia del archivo a US004_3/US004_4 pendientes de definición técnica.

### Modelo de Datos

No se persisten unidades ni solicitudes en esta historia. El mapeo de filas del archivo al modelo de datos corresponde a la definición aprobada del layout y a las historias posteriores.

### Seguridad

Reutilizar los mecanismos existentes de autenticación, perfilamiento y control de acceso de Remarketing Tool; el detalle aplicable al modal y al archivo requiere confirmación técnica.

### Supuestos

- Esta historia solo valida condiciones generales y no registra información.
- El archivo que supera las validaciones generales pasa a la validación detallada indicada en US004_3 y US004_4.
- Formatos, tamaño, layout, unidad por fila y definición de fila procesable no se consideran aprobados hasta que producto/negocio los confirme.
- La primera fila en blanco en el área de datos termina la lectura; las filas posteriores se ignoran incluso si hay errores en filas anteriores. La definición de celda vacía y el alcance de las columnas se especifican en RN06.
- El conflicto entre PB-005 (unidades para una solicitud existente) y US004_5 (una solicitud por renglón) permanece abierto y debe resolverse antes de aprobar el flujo integral.

### Riesgos

- Si se desarrolla con los valores no aprobados de la HU original (42 columnas, `.xlsx`, 10 MB), el layout del Excel de referencia podría ser rechazado y la carga no corresponder al prototipo.
- La regla de terminación por fila en blanco descarta cualquier contenido posterior. Si el usuario inserta accidentalmente una fila vacía antes de completar la captura, las filas posteriores no se leerán; el comportamiento debe comunicarse claramente en la experiencia de captura.
- Sin definir qué representa una fila ni cómo contar unidades, no es posible verificar consistentemente el máximo de 1000 ni la condición de archivo vacío.
- Las diferencias de alcance entre PB-005, US004_1 y US004_5 pueden producir un diseño incompatible de plantilla, validaciones y registro.
- No se especifica objetivo medible de desempeño para procesar el máximo de unidades; no se propone uno sin decisión del responsable.
