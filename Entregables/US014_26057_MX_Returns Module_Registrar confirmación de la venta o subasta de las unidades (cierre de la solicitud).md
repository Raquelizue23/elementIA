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
| Versión             | 1.1 (propuesta para revisión) |
| Fecha de Versión    | 2026-11-26 |
| Aprobado por         | Pendiente |
| Fecha de Aprobación | Pendiente |

## Historial de Cambios

| Versión | Motivo del Cambio | Realizado por | Fecha |
| -------- | ----------------- | ------------- | ----- |
| 1.0 | Creación inicial de la historia a partir de las imágenes de US014, Flujo Ejecutivo v13.1, Backlog Priorizado de Remarketing y delimitación de alcance con US013 para evitar duplicidades. | user-story-analyst | 2026-11-24 |
| 1.1 | Actualización integral con base en el Backlog Definitivo de Remarketing (14).xlsx (Fila 18 / ID 14): estimación confirmada en 8 Story Points (M), prioridad de usuario 1, registro de datos del pago y confirmación de cierre de la solicitud, consulta detallada consolidada en estatus Cerrado (Unidad, Baja de placas / OT y Venta o Subasta), descarga en PDF con fecha y hora de creación en el nombre (aplicable transversalmente a todas las etapas), restricción estricta de modificación e inmutabilidad post-cierre, prohibición de subida documental y permisión exclusiva de descarga de documentos previamente cargados. | user-story-analyst | 2026-11-26 |
|          |                   |               |       |

---

# Historia de Usuario

| Campo                       | Valor |
| --------------------------- | ----- |
| Enlace Jira/Azure DevOps    | Pendiente |
| Resumen                     | Registrar la confirmación de la venta o subasta con los datos de pago para formalizar el cierre de la solicitud en estatus Cerrado, presentar la consulta detallada consolidada (Unidad, Baja de placas / OT y Venta o Subasta), descargar la información en formato PDF con fecha y hora de creación en el nombre (comportamiento aplicable a todas las etapas), restringir cualquier modificación e impedir la subida de nueva documentación, permitiendo únicamente la descarga de los documentos previamente cargados. |
| Título de la Historia      | US014_26057_MX_Returns Module_Registrar confirmación de la venta o subasta de las unidades (cierre de la solicitud) |
| Requerimiento Funcional     | CMP000-RF009 (Gestión del Cierre de Solicitudes de Remarketing - Dar de Alta el Registro de Cierre para una Solicitud de Remarketing y/o Unidades) / R09 del Backlog Definitivo |
| Estimación                 | 8 Story Points (Tamaño Mediano / M confirmado en el Backlog Definitivo, columnas 27 y 28) |
| Sprint                      | Pendiente; no asignado en Backlog Definitivo (Sprint 6 sugerido en el Backlog Priorizado para US-022) |
| Nivel de Impacto de Negocio | Prioridad 1 en Backlog Definitivo (Prioridad del usuario: 1; alto impacto en la conclusión legal, contable y operativa del activo devuelto) |

---

# Descripción

Esta historia de usuario abarca la acción culminante del flujo operativo de devolución de unidades en Remarketing Tool: la confirmación definitiva de la etapa comercial (Venta o Subasta), el registro de los datos del pago y la transición formal al estatus de **Cerrado** («Solicitud cerrada»), de acuerdo con lo especificado en el [Backlog definitivo Remarketing (14).xlsx](../Insumos/Backlog%20definitivo%20Remarketing%20%2814%29.xlsx) (hoja *Historias de usuario*, fila 18, ID 14), las imágenes del documento fuente US014 y el prototipo [Flujo Ejecutivo v13.1](../Insumos/Flujo%20Ejecutivo_v13_1.html).

Para formalizar el cierre de la solicitud, el sistema verifica que se cumpla con la totalidad de los requisitos previos del ciclo:
1. Haber completado las etapas operativas anteriores (Solicitud creada, Programación, Entrega a patio, Documentación y Baja de placas con OT en estatus «Cerrada»).
2. Contar con la captura íntegra de los datos del canal de salida definidos en [US013](./US013_26057_MX_Returns%20Module_Registrar%20confirmaci%C3%B3n%20del%20paso%20de%20las%20unidades%20a%20venta%20o%20subasta.md) y los datos correspondientes al pago o liquidación comercial (modo Venta o Subasta, fechas de inicio y fin, cliente comprador y monto del pago en MXN para venta directa, o proveedor de subasta para subasta).
3. Contar con el comprobante documental requerido («Comprobante de pago» para venta o «Comprobante de subasta» para subasta) subido en el expediente y debidamente validado por Element.
4. Contar con la confirmación expresa de la persona usuaria mediante la casilla obligatoria: *«Confirmo que la información general es correcta y autorizo el envío para cerrar la solicitud.»*

Una vez satisfechas estas condiciones y activada la acción **«Confirmar y cerrar»**, el sistema ejecuta y gobierna las capacidades centrales requeridas en el backlog:
- **Transición a estatus Cerrado:** Transiciona formalmente la solicitud y sus unidades al estatus **«Cerrado»** / **«Cerrada»**, registrando de forma indeleble la fecha y hora de cierre.
- **Línea de tiempo completa:** Actualiza el progreso de la solicitud desplegando el indicador **«PROCESO COMPLETADO · Cierre de la devolución»** con las 7 etapas con marca de verificación (check) y sus respectivas fechas.
- **Presentación y consulta detallada consolidada:** Despliega el panel de cierre con la insignia **«ETAPA 8 DE 8 · CERRADA»** y encabezado **«Solicitud cerrada»**, presentando la información detallada de la solicitud agrupada en tres bloques ejecutivos:
  1. **Información de la Unidad:** Cliente, VIN, Placa, Tipo de ingreso y Patio receptor asignado.
  2. **Baja de placas (OT):** Folio alfanumérico de la Orden de Trabajo de baja de placas y estatus confirmado de conclusión en Collateral («Cerrada»).
  3. **Información de venta o subasta:** Tipo de canal comercial (Venta o Subasta), fecha de inicio, fecha de fin, datos del pago/comprador (Cliente comprador y monto en MXN para Venta) o Proveedor de subasta (para Subasta).
- **Descarga de información en formato PDF con fecha y hora en el nombre:** Habilita la acción para descargar la información de la solicitud mostrada en pantalla en un archivo PDF, incorporando automáticamente en el nombre del documento la fecha y hora de su creación (ej. `Solicitud_Cerrada_[Folio]_[YYYYMMDD_HHMMSS].pdf`). Conforme a la definición del backlog, este mismo comportamiento de descarga en PDF aplica transversalmente para todas las etapas de la solicitud.
- **Restricción estricta de modificación (Inmutabilidad post-cierre):** El sistema bloquea de manera definitiva cualquier opción de edición o modificación sobre la información de la solicitud.
- **Restricciones documentales post-cierre:**
  - **No se permite subir documentación:** Se ocultan e inhabilitan los componentes de carga, arrastre (drag & drop), reemplazo o eliminación de documentos.
  - **Solo se permiten descargas:** Se mantienen disponibles exclusivamente las opciones de descarga de los documentos que fueron previamente cargados y validados en el expediente.
- **Bitácora de auditoría:** Registro inalterable del evento de confirmación de cierre, almacenando el usuario responsable, marca temporal exacta, estatus previo («Venta o Subasta») y nuevo estatus («Cerrada»).

**Límites de alcance y relación con otras historias:**
- [US013: Registrar confirmación del paso de las unidades a venta o subasta](./US013_26057_MX_Returns%20Module_Registrar%20confirmaci%C3%B3n%20del%20paso%20de%20las%20unidades%20a%20venta%20o%20subasta.md): Es la historia predecesora responsable de la captura inicial de los campos del formulario comercial y la asociación del comprobante. US014 no duplica dicha captura; toma los datos ya ingresados y el registro de datos del pago, evalúa su completitud y validación, y ejecuta el cierre formal.
- [US010: Cargar documentación de la solicitud](./US010_26057_MX_Returns%20Module_Cargar%20documentaci%C3%B3n%20de%20la%20solicitud.md): Gestiona el repositorio documental y el mecanismo de validación de archivos; US014 únicamente verifica el estado de validación del comprobante e impone la restricción de solo descarga tras el cierre.
- [HU-PB-015: Registrar confirmación de la venta o subasta de las unidades (cierre de la solicitud)](./HU-PB-015-Registrar-confirmacion-de-la-venta-o-subasta-de-las-unidades-cierre-de-la-solicitud.md): Historia previa del backlog consolidado que contenía preliminarmente el cierre comercial. Esta US014 formaliza de manera quirúrgica y sin ambigüedades el alcance definitivo del Backlog Definitivo (Fila 18 / ID 14), las imágenes de US014 y el prototipo v13.1.
- [HU-PB-016: Trasladar solicitudes a tablas históricas](./HU-PB-016-Trasladar-solicitudes-a-tablas-historicas.md) / US015 del Backlog Definitivo: La depuración o traslado a históricos es un proceso batch calendarizado diferido; US014 deja la solicitud cerrada en el módulo operativo regular.

**Trazabilidad:**
- [Backlog definitivo Remarketing (14).xlsx](../Insumos/Backlog%20definitivo%20Remarketing%20%2814%29.xlsx): Hoja *Historias de usuario*, fila 18, ID 14: «Registrar confirmación de la venta o subasta de las unidades (cierre de la solicitud)». Criterios confirmados: consulta detallada (Información de la Unidad, Baja de placas / OT e información de venta o subasta), estatus Cerrado, descarga en PDF con fecha y hora en el nombre (extensible a todas las etapas), restricción de modificación de información, no permitir subir documentación y permitir solo descargas de documentos previamente cargados. Prioridad del usuario: 1. Estimación: M (8 SP). Notas: Registrar datos del pago y cerrar la solicitud.
- [Documento fuente US014](../Insumos/Insumos_24Nov/US014_26057_MX_Returns%20Module_Registrar%20confirmaci%C3%B3n%20de%20la%20venta%20o%20subasta%20de%20las%20unidades%20%28cierre%20de%20la%20solicitud%29.docx): Imágenes 1 y 2, nota de evidencia requerida, validación previa por Element, checkbox de autorización, botón «Confirmar y cerrar», transición al estado de cierre, indicador «PROCESO COMPLETADO», insignia «ETAPA 8 DE 8 · CERRADA», y tarjetas de resumen «UNIDAD», «BAJA DE PLACAS» y «VENTA O SUBASTA».
- [Flujo Ejecutivo v13.1](../Insumos/Flujo%20Ejecutivo_v13_1.html): Implementación de la transición `advanceFrom(step === 6 ? 8 : step + 1)`, renderizado de `showClosed`, cálculo de `closeGroups`, validación de comprobante en `saleDoc`, botón de descarga de PDF y mensaje flash `Solicitud cerrada`.
- [Backlog Priorizado de Remarketing](../docs/Backlog_Priorizado_Remarketing.xlsx): Ítem US-022 «Cerrar caso» (criterio: «Validar documentos, OT y venta», Complejidad Alta, Sprint 6).
- [Product Backlog Consolidado](../docs/product-backlog-consolidado-remarketing.md): PB-014 / CMP000-RF009 (creación del registro de cierre y actualización de repositorios locales).
- [Alcance Funcional Detallado](../docs/ELEMENT-REMARKETING-AlcanceFuncionalDetallado-V01.00%4020261013-1800HRS%20%281%29.docx): CMP000-RF009 («Dar de Alta el Registro de Cierre para una Solicitud de Remarketing»).

## Historia

**Como** Agente de EOL

**Quiero** registrar la confirmación de la venta o subasta con los datos de pago, formalizar el cierre de la solicitud en estatus Cerrado, consultar la información consolidada de la solicitud y descargar el reporte en PDF con fecha y hora

**Para** asegurar la inmutabilidad de la solicitud, impedir modificaciones y subida de nueva documentación, y disponer del expediente final con acceso exclusivo de descarga a los documentos previamente cargados.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL | Revisa la completitud de la información de salida y pago, verifica la validación de la evidencia, marca la casilla de confirmación/autorización, ejecuta la acción «Confirmar y cerrar», consulta el resumen consolidado de cierre, descarga la ficha en PDF y descarga los documentos previamente cargados. |
| Sistema (Returns Module) | Valida que todos los requisitos y documentos estén satisfechos; ejecuta la transición de estatus a Cerrado; bloquea la edición de datos; prohíbe la subida de nueva documentación; habilita la descarga de documentos preexistentes; genera el PDF con fecha y hora en el nombre; actualiza la línea de tiempo a proceso completado; despliega las tarjetas de resumen y registra el evento en bitácora. |
| Cliente / Usuario de Consulta | Visualiza la solicitud en modo de sólo lectura con su estatus de cerrada y consulta o descarga el resumen en PDF y los documentos autorizados según su perfil. |

---

# Criterios de Aceptación

## CA01 – Verificación de prerrequisitos y registro de datos del pago para el cierre

**Dado que** la persona usuaria con perfil de Agente de EOL se encuentra en la etapa «Venta o Subasta» (Etapa 6 de 7) de una solicitud de devolución

**Cuando** el sistema evalúa la habilitación de la acción de cierre

**Entonces** verifica de forma simultánea que:
1. La OT de baja de placas se encuentre en estatus «Cerrada».
2. Los datos de venta o subasta y los datos del pago estén íntegramente capturados conforme a [US013](./US013_26057_MX_Returns%20Module_Registrar%20confirmaci%C3%B3n%20del%20paso%20de%20las%20unidades%20a%20venta%20o%20subasta.md): canal comercial seleccionado (Venta o Subasta), fechas válidas de inicio y fin, y datos de pago/contraparte (Cliente comprador y monto del pago en MXN para venta directa, o Proveedor de subasta para subasta).
3. Exista al menos un comprobante documental adjunto en el expediente correspondiente al canal seleccionado («Comprobante de pago» si el tipo es Venta, o «Comprobante de subasta» si el tipo es Subasta).
4. El comprobante adjunto cuente con estatus de «Validado» por parte de Element.
5. La casilla de verificación obligatoria *«Confirmo que la información general es correcta y autorizo el envío para cerrar la solicitud.»* esté seleccionada (marcada).

---

## CA02 – Bloqueo de la acción «Confirmar y cerrar» ante requisitos pendientes

**Dado que** no se cumple uno o más de los prerrequisitos de cierre descritos en CA01

**Cuando** la persona usuaria visualiza el pie del panel de la etapa

**Entonces** el botón «Confirmar y cerrar» permanece deshabilitado (`disabled`) con apariencia visual inactiva (fondo gris tenue y cursor no permitido)

**Y** si falta el comprobante de venta o subasta en Documentos adjuntos, el sistema muestra el mensaje de advertencia contextual:
- «Sube al menos un comprobante de pago en Documentos adjuntos.» (cuando el tipo seleccionado es Venta), o
- «Sube al menos un comprobante de subasta en Documentos adjuntos.» (cuando el tipo seleccionado es Subasta)

**Y** mantiene visible la nota informativa: *«Nota: Para pasar al cierre debes subir al menos un comprobante [o evidencia de la subasta / de pago de la venta] en la sección de Documentos adjuntos. El documento se agregará al expediente y Element deberá validarlo antes de cerrar la solicitud.»*

**Y** si la evidencia existe pero aún no ha sido validada por Element, o si la casilla de confirmación no está marcada, el botón de confirmación continúa bloqueado.

---

## CA03 – Ejecución de la acción «Confirmar y cerrar» y presentación de la solicitud en estatus Cerrado

**Dado que** la totalidad de prerrequisitos de CA01 se encuentran cumplidos y el botón «Confirmar y cerrar» está habilitado (color celeste corporativo `#00B4E1`, texto blanco y cursor tipo puntero)

**Cuando** la persona usuaria hace clic en «Confirmar y cerrar»

**Entonces** el sistema persiste de forma atómica:
1. El registro formal de cierre asociado a la solicitud y a la unidad (CMP000-RF009) con fecha y hora actual (`nowISO`).
2. La actualización del estatus general de la solicitud y de la unidad al estatus **«Cerrado»** / **«Cerrada»**.
3. La bitácora de auditoría con el identificador de usuario, fecha/hora, acción de cierre, estatus previo («Venta o Subasta») y nuevo estatus («Cerrada»).

**Y** muestra una notificación temporal (flash) en pantalla con el texto: *«Solicitud cerrada»*

**Y** actualiza de inmediato la línea de tiempo («Progreso de la solicitud») desplegando el indicador superior **«PROCESO COMPLETADO»** con subtítulo **«Cierre de la devolución»** y las 7 etapas con su marca de verificación (check) y fechas de conclusión

**Y** despliega la cabecera fija de cierre con la insignia verde **«ETAPA 8 DE 8 · CERRADA»** y encabezado de nivel 2 **«Solicitud cerrada»**.

---

## CA04 – Consulta de información detallada de la solicitud cerrada (Unidad, Baja de placas / OT y Venta o Subasta)

**Dado que** la solicitud se encuentra presentada en estatus Cerrado

**Cuando** la persona usuaria consulta el detalle de la solicitud

**Entonces** el sistema presenta la información detallada consolidada en tres tarjetas de resumen ejecutivo con borde perimetral y títulos en mayúsculas:

1. **Tarjeta «UNIDAD»**:
   - **Cliente**: Razón social del cliente (ej. *Operadora del Pacífico*).
   - **VIN**: Número de identificación vehicular de 17 caracteres (ej. *1UL11UZX3HNOOBZS7*).
   - **Placa**: Número de placa asignado (ej. *YUC-845-D*).
   - **Tipo de ingreso**: Tipo registrado (ej. *Entrega directa* o *Recolección*).
   - **Patio**: Nombre del patio receptor asignado (ej. *Patio Element Tlalnepantla* o guion *—* si no aplica).

2. **Tarjeta «BAJA DE PLACAS»**:
   - **OT**: Folio alfanumérico de la Orden de Trabajo de baja de placas (ej. *OT-56094* o guion *—*).
   - **Estatus**: Estado final de la orden en Collateral (ej. *Cerrada* o guion *—*).

3. **Tarjeta «VENTA O SUBASTA»**:
   - **Tipo**: Canal comercial ejecutado (*Venta* o *Subasta*).
   - **Inicio**: Fecha de inicio del proceso formateada (ej. *8 ago 2026* o guion *—*).
   - **Fin**: Fecha de fin del proceso formateada (ej. *15 ago 2026* o guion *—*).
   - **Proveedor / Cliente comprador y Datos de pago**:
     - Si el tipo es *Subasta*: Muestra la etiqueta «Proveedor» con la razón social del proveedor de subasta registrado (ej. *Kavak*, *Subasta en línea #...* o guion *—*).
     - Si el tipo es *Venta*: Muestra la etiqueta «Cliente comprador» con el nombre o razón social capturado y el «Monto» de pago en moneda nacional formateado (ej. *$ 285,000 MXN*).

---

## CA05 – Descarga de la información de la solicitud en formato PDF (con fecha y hora de creación en el nombre)

**Dado que** la persona usuaria consulta la información de la solicitud en pantalla (tanto en estatus Cerrado como en cualquiera de las etapas del ciclo de vida de la solicitud)

**Cuando** hace clic en el botón o acción **«Descargar PDF»** ubicado en la cabecera de la solicitud

**Entonces** el sistema genera y descarga un archivo en formato PDF que contiene la información completa y detallada mostrada en pantalla

**Y** asigna automáticamente al archivo descargado una nomenclatura que incorpora la fecha y hora exacta de su creación (ej. `Solicitud_Cerrada_[Folio]_[YYYYMMDD_HHMMSS].pdf`)

**Y** asegura que este mismo comportamiento de descarga en PDF se encuentre disponible y aplique para todas las etapas de la solicitud.

---

## CA06 – Restricción absoluta de modificación de la información de la solicitud

**Dado que** la solicitud ha alcanzado el estatus Cerrado

**Cuando** cualquier persona usuaria (Agente de EOL, Patio o Cliente) interactúa con la pantalla de la solicitud

**Entonces** el sistema restringe totalmente la modificación de la información de la solicitud

**Y** presenta todos los campos en modo de sólo lectura estricto, bloqueando cualquier opción de edición, guardado o alteración de datos de la unidad, fechas, datos de baja de placas, información de venta/subasta o datos de pago.

---

## CA07 – Restricciones documentales post-cierre (prohibición de subida y permiso exclusivo de descarga)

**Dado que** la solicitud se encuentra en estatus Cerrado

**Cuando** la persona usuaria consulta la sección de Documentos adjuntos del expediente

**Entonces** el sistema aplica las siguientes restricciones documentales:
1. **No se permite subir documentación**: se ocultan y deshabilitan de forma definitiva los botones de carga («Subir documento»), zonas de arrastre (drag & drop), y opciones para reemplazar o eliminar archivos.
2. **Solo se permiten descargas**: se mantienen plenamente habilitados y accesibles los botones y enlaces de **«Descargar»** para cada uno de los documentos que fueron previamente cargados y validados durante las etapas activas de la solicitud.

---

## CA08 – Trazabilidad y auditoría de la confirmación de cierre

**Dado que** se procesa la confirmación de cierre

**Cuando** la transacción finaliza satisfactoriamente

**Entonces** la bitácora inalterable del sistema registra un nuevo evento que contiene obligatoriamente:
- Identificador de la solicitud y VIN de la unidad.
- Tipo de evento: «Cierre de solicitud / confirmación de venta o subasta».
- Identificador y nombre del usuario que ejecutó la confirmación (Agente de EOL).
- Fecha y hora exacta de la confirmación en formato estándar ISO.
- Estatus anterior («Venta o Subasta») y nuevo estatus («Cerrada» / «Cerrado»).
- Resumen de los valores comerciales y de pago confirmados (tipo, inicio, fin, contraparte e importe si aplica).

---

## CA09 – Tratamiento de errores y excepciones en la persistencia

**Dado que** la persona usuaria pulsa «Confirmar y cerrar»

**Cuando** ocurre un fallo de conectividad, caída del servicio de base de datos o error de integridad referencial

**Entonces** el sistema interrumpe la transacción, no aplica el cambio de estatus a cerrada ni marca las etapas como completadas

**Y** presenta un mensaje de error claro en pantalla indicando que la solicitud no pudo ser cerrada y que la información permanece en su estado actual para reintento

**Y** registra el detalle técnico de la excepción en los logs del servidor para diagnóstico.

---

# Fuera de Alcance

Documentar explícitamente los elementos que no forman parte de esta historia de usuario.

- La captura inicial de los campos del formulario comercial de Venta o Subasta (fechas, comprador, monto, proveedor) y la selección del radio button; dicha funcionalidad pertenece y es gobernada por [US013: Registrar confirmación del paso de las unidades a venta o subasta](./US013_26057_MX_Returns%20Module_Registrar%20confirmaci%C3%B3n%20del%20paso%20de%20las%20unidades%20a%20venta%20o%20subasta.md).
- La gestión documental general previa al cierre (subida física, almacenamiento binario en DMS, conversión de formatos o visor de archivos); regulada por [US010: Cargar documentación de la solicitud](./US010_26057_MX_Returns%20Module_Cargar%20documentaci%C3%B3n%20de%20la%20solicitud.md).
- La gestión, asignación de gestores o cierre operativo de la OT en el sistema externo Collateral; regulada por [US011](./US011_26057_MX_Returns%20Module_Solicitar%20y%20relacionar%20OT%20de%20baja%20de%20placas.md) y [US012](./US012_26057_MX_Returns%20Module_Monitorear%20el%20cierre%20de%20la%20OT%20de%20la%20baja%20de%20placas.md).
- La dispersión o recaudación bancaria de los fondos provenientes de la venta o subasta y la facturación fiscal de la operación comercial.
- La ejecución del proceso batch de depuración y traslado a tablas históricas (US015 del Backlog Definitivo / CMP000-RF010 / HU-PB-016).
- La reapertura o reactivación de solicitudes en estado cerrado (el alcance del MVP no contempla reapertura operativa).

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01     | Integridad de prerrequisitos y registro de pago para el cierre | Una solicitud de devolución únicamente puede pasar al estado de cierre cuando todas las etapas previas están concluidas, la OT de baja de placas está en estatus «Cerrada», la información comercial de Venta o Subasta y los datos de pago están completos, el comprobante asociado está validado por Element y se marcó la casilla de autorización. |
| RN02     | Presentación en estatus Cerrado | Al confirmarse el cierre, la solicitud y sus unidades transicionan formalmente al estatus general «Cerrado» / «Cerrada», actualizando la línea de progreso a «PROCESO COMPLETADO». |
| RN03     | Contenido obligatorio de la consulta detallada de cierre | La vista de cierre consolidada debe presentar obligatoriamente la información detallada de la solicitud estructurada en tres secciones: 1) Información de la Unidad, 2) Baja de placas (OT), y 3) Información de venta o subasta (incluyendo contraparte y datos de pago). |
| RN04     | Nomenclatura y alcance de la exportación en PDF | La descarga en formato PDF debe plasmar la información mostrada en pantalla e incorporar en el nombre del archivo la fecha y hora de creación; este comportamiento de exportación aplica transversalmente para todas las etapas de la solicitud. |
| RN05     | Restricción absoluta de modificación (Inmutabilidad post-cierre) | Una vez alcanzado el estatus Cerrado, el sistema bloquea y prohíbe de forma definitiva cualquier modificación, edición o alteración sobre los datos de la solicitud. |
| RN06     | Prohibición de subida documental post-cierre | En estatus Cerrado queda estrictamente prohibido subir, sustituir, adjuntar o eliminar documentos en el expediente de la solicitud. |
| RN07     | Permisión exclusiva de descargas documentales | En estatus Cerrado, la sección de Documentos adjuntos únicamente permite la descarga de los archivos que fueron previamente cargados y validados durante el ciclo de vida de la solicitud. |
| RN08     | Trazabilidad y auditoría obligatoria de cierre | El registro de cierre debe preservar de forma inalterable el usuario responsable del cierre, la marca temporal exacta, el estatus anterior y nuevo estatus Cerrado, el canal comercial y los datos de pago (CMP000-RF009). |

---

# Diseños de Pantallas

## Pantalla Principal

Etapa 6 en curso con la sección inferior de validación de comprobante, datos de pago, casilla de confirmación y botón «Confirmar y cerrar».

**Referencia:**

* Enlace: No definido
* Imagen: Imagen 1 del documento fuente US014
* Archivo: [Documento fuente US014](../Insumos/Insumos_24Nov/US014_26057_MX_Returns%20Module_Registrar%20confirmaci%C3%B3n%20de%20la%20venta%20o%20subasta%20de%20las%20unidades%20%28cierre%20de%20la%20solicitud%29.docx) y [Flujo Ejecutivo v13.1](../Insumos/Flujo%20Ejecutivo_v13_1.html)

---

## Vista de Detalle

Pantalla de la solicitud en estatus Cerrado con la línea de tiempo («PROCESO COMPLETADO · Cierre de la devolución»), cabecera de confirmación «ETAPA 8 DE 8 · CERRADA / Solicitud cerrada» y las tres tarjetas de resumen consolidado («UNIDAD», «BAJA DE PLACAS», «VENTA O SUBASTA»), con restricción absoluta de modificación y modo solo descarga en documentos adjuntos.

**Referencia:**

* Enlace: No definido
* Imagen: Imagen 2 del documento fuente US014
* Archivo: [Documento fuente US014](../Insumos/Insumos_24Nov/US014_26057_MX_Returns%20Module_Registrar%20confirmaci%C3%B3n%20de%20la%20venta%20o%20subasta%20de%20las%20unidades%20%28cierre%20de%20la%20solicitud%29.docx) y [Flujo Ejecutivo v13.1](../Insumos/Flujo%20Ejecutivo_v13_1.html)

---

## Ventanas Modales

No se requiere ventana modal emergente para el cierre; la confirmación se ejecuta en línea mediante la casilla de verificación y el botón «Confirmar y cerrar».

**Referencia:**

* Enlace: No aplica
* Imagen: No aplica
* Archivo: No aplica

---

## Exportaciones

Descarga de la información de la solicitud en formato PDF mediante la acción «Descargar PDF» presente en la cabecera general de la solicitud. El archivo generado adopta una nomenclatura que incluye la fecha y hora de creación (ej. `Solicitud_Cerrada_[Folio]_[YYYYMMDD_HHMMSS].pdf`). Este mismo comportamiento de descarga en PDF aplica transversalmente para todas las etapas de la solicitud.

**Referencia:**

* Enlace: No definido
* Imagen: Imagen 2 del documento fuente US014
* Archivo: [Flujo Ejecutivo v13.1](../Insumos/Flujo%20Ejecutivo_v13_1.html)

---

## Estado Sin Información

En caso de que algún dato del resumen de cierre no haya sido registrado en etapas previas (por ejemplo, si no aplica orden de trabajo o patio), el sistema despliega un guion medio (*—*) en la posición correspondiente dentro de las tarjetas de resumen.

**Referencia:**

* Enlace: No definido
* Imagen: Imagen 2 del documento fuente US014
* Archivo: [Flujo Ejecutivo v13.1](../Insumos/Flujo%20Ejecutivo_v13_1.html)

---

## Mensajes de Error y Validaciones

- Si falta el comprobante de subasta o pago: texto de advertencia al pie *«Sube al menos un comprobante de [subasta/pago] en Documentos adjuntos.»*
- Si se intenta enviar sin marcar la casilla de autorización: botón inactivo.
- Si ocurre error de guardado en servidor: notificación de error y mantenimiento del estado en curso.
- Si se intenta modificar información o subir documentos en estado Cerrado: acción bloqueada por interfaz y validaciones de API.

**Referencia:**

* Enlace: No definido
* Imagen: Imagen 1 del documento fuente US014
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
* Documento: Pendiente de definición; consultar [Modelo de Dominio - Remarketing Tool](../Area%20de%20Trabajo/Modelo%20de%20Dominio%20-%20Remarketing%20Tool.md).

---

## Consideraciones Técnicas

### Arquitectura

Se apega a los lineamientos arquitectónicos y templates de Front-End y Back-End establecidos para Remarketing Tool (RNF-001). Comprende:
1. Componente visual interactivo que renderiza condicionalmente el panel operativo de cierre o la vista consolidada de solo lectura (`showClosed`) con base en el estatus del registro (`status === 'Cerrada'` o etapa final).
2. Servicio de generación de reportes PDF que serializa los datos mostrados en pantalla e incrusta la marca temporal de creación en el nombre del archivo descargado, operable de forma transversal en cualquier etapa del flujo.
3. Guardas y filtros de inmutabilidad en backend que rechazan cualquier petición de mutación (`PUT`, `PATCH`, `DELETE`) o subida documental sobre solicitudes que ya se encuentren en estatus Cerrado.

### APIs e Integraciones

- Servicio interno de actualización de estado y registro de cierre (CMP000-RF009).
- Consulta al servicio DMS documental para verificar el estado de validación del comprobante de venta o subasta (`docValid`).
- Reglas de seguridad en el servicio DMS para denegar llamadas de carga (`POST /documents`) e invocar únicamente la descarga de binarios existentes (`GET /documents/{id}/download`).
- Servicio de bitácora centralizada para la persistencia del log de auditoría inmutable (RNF-003).

### Modelo de Datos

- Entidad `Solicitud de Remarketing`: actualización de atributos de estatus (`status = 'Cerrada'`), fecha de cierre (`closed_at`), y etapa actual (`current_step = 7` / `Etapa 8 completada`).
- Entidad `Registros de Cierre por Solicitud de Remarketing` (CMP000-RF009): persistencia del folio de cierre, identificador de solicitud, usuario que confirma (Agente de EOL), canal de salida (`mode`), datos comerciales consolidados, datos del pago y marcas temporales.

### Seguridad

Reutilización integral de los módulos de autenticación y autorización vigentes (RNF-002). La acción de cierre y la validación documental se restringen estrictamente a roles con permiso de ejecución operativa (Agente de EOL), evitando que usuarios cliente o de consulta ejecuten el cierre. Se imponen permisos de solo lectura y solo descarga sobre solicitudes cerradas para todos los perfiles.

### Supuestos

- La solicitud ya cuenta con los datos de venta/subasta y pago capturados según la especificación de US013.
- Las validaciones documentales son realizadas previamente por personal de Element dentro del módulo de Documentos adjuntos.
- Al confirmar el cierre no se requieren etapas adicionales en el flujo operativo regular en línea.
- La capacidad de descarga en PDF reutiliza el mismo componente de renderizado documental para todas las etapas del módulo.

### Riesgos

- **R-001:** Intentar cerrar solicitudes sin validación formal del comprobante de pago o subasta; mitigado mediante la verificación estricta de `docValid[saleDoc]`.
- **R-002:** Inconsistencias de concurrencia si dos ejecutivos intentan cerrar la misma solicitud simultáneamente; mitigado mediante control de concurrencia optimista en base de datos.
- **R-003:** Intentos de mutación o subida documental extemporánea en solicitudes cerradas; mitigado mediante validación estricta de estado en los endpoints del backend.
