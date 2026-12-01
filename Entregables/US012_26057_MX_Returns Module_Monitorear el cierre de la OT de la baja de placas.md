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
| 1.0 | Creación inicial de la historia a partir de la definición de US012 en el Backlog Definitivo de Remarketing, Flujo Ejecutivo v13.1, Backlog Priorizado y delimitación respecto a US011 para eliminar ambigüedades y duplicidades. | user-story-analyst | 2026-11-24 |
| 1.1 | Actualización integral con base en el Backlog Definitivo de Remarketing (Fila 16 / ID 12): calendarización explícita del proceso batch a las 5:00 a.m. L-V, actualización automática del estatus de la solicitud a «Venta o Subasta» («En proceso de venta / subasta»), registro específico en bitácora de auditoría, precisión de lectura de OTs no cerradas (agente y proveedor) en Collateral y alineación de criterios de aceptación y reglas de negocio. | user-story-analyst | 2026-11-26 |
|          |                   |               |       |

---

# Historia de Usuario

| Campo                       | Valor |
| --------------------------- | ----- |
| Enlace Jira/Azure DevOps    | Pendiente |
| Resumen                     | Monitorear mediante proceso batch calendarizado (5:00 a.m. L-V) y bajo demanda el estatus y el cierre de las Órdenes de Trabajo (OT) de baja de placas consultando Collateral, actualizar el estatus de la OT («En trámite» a «Cerrada»), capturar fecha/hora de cierre, actualizar el estatus de la solicitud a «Venta o Subasta» («En proceso de venta / subasta»), registrar la trazabilidad en bitácora y sincronizar la evidencia documental. |
| Título de la Historia      | US012_26057_MX_Returns Module_Monitorear el cierre de la OT de la baja de placas |
| Requerimiento Funcional     | CMP000-RF007 (Solicitar y Relacionar Órdenes de Trabajo ligadas a Solicitudes de Remarketing) / R07 y R08 del Backlog Definitivo |
| Estimación                 | 13 Story Points (Tamaño Grande / G en Backlog Definitivo, columnas 27 y 28) |
| Sprint                      | Pendiente; no asignado en Backlog Definitivo (Sprint 4 sugerido en Backlog Priorizado para gestión de OT) |
| Nivel de Impacto de Negocio | Pendiente; no definido formalmente en Backlog Definitivo (Prioridad operativa Alta; la baja de placas es requisito legal y de negocio obligatorio para habilitar la comercialización del activo) |

---

# Descripción

Esta historia de usuario define la capacidad del sistema Remarketing Tool para dar seguimiento continuo, automatizado y bajo demanda al ciclo de vida de las Órdenes de Trabajo (OT) de baja de placas asociadas a las solicitudes de devolución, hasta confirmar su conclusión en el sistema externo Collateral.

De acuerdo con lo establecido en el [Backlog definitivo Remarketing 03112026 (1).xlsx](../Insumos/Backlog%20definitivo%20Remarketing%2003112026%20%281%29.xlsx) (hoja *Historias de usuario*, fila 16, ID 12: «Monitorear el cierre de la OT de la baja de placas», ítems R07 y R08), el sistema debe ejecutar un proceso batch calendarizado de lunes a viernes a las 5:00 a.m. para consultar en Collateral todas las órdenes de trabajo que no se encuentren cerradas (contemplando tanto las OT originadas por solicitud directa de Element como aquellas dadas de alta por el agente a partir de la gestión de proveedores de recolección), actualizar su estatus de «En trámite» a «Cerrada», registrar la fecha y hora de cierre, actualizar el estatus de la solicitud de devolución a «Venta o Subasta» («En proceso de venta / subasta») y registrar en bitácora la trazabilidad del cambio de estatus.

El comportamiento funcional comprende:
1. **Monitoreo periódico programado (Proceso Batch a las 5:00 a.m. L-V):** Un mecanismo automatizado de fondo calendarizado que se ejecuta de lunes a viernes a las 5:00 a.m. (hora de la Ciudad de México). Lee de la base de datos de Remarketing Tool todas las solicitudes activas cuya OT relacionada tenga un estatus distinto de «Cerrada», consulta su estatus vigente en Collateral y actualiza la información en la herramienta.
2. **Consulta y actualización manual bajo demanda («Actualizar estatus»):** Desde la interfaz de usuario de la Etapa 5 («Baja de placas»), el Agente de EOL dispone de la acción **«Actualizar estatus»** para forzar una consulta inmediata a Collateral respecto a la OT en pantalla, recibiendo retroalimentación visual al instante y permitiendo reflejar avances diurnos sin esperar a la siguiente corrida del batch.
3. **Mapeo y actualización de estatus de la OT:** Representación clara y actualización de los estados operativos de la orden:
   - **En trámite / En Proceso** (chip azul tenue `#E4EBF3`, texto `#00B4E1`): Trámite vehicular en gestión ante gestorías o dependencias gubernamentales (ej. SCT o secretarías de movilidad estatales).
   - **Cerrada** (chip verde menta `#D8FFEE`, texto verde `#0E7A55`): Trámite concluido formalmente con placas dadas de baja en Collateral.
4. **Hitos y marcas de tiempo:** Despliegue de los hitos «Creada» y «Cerrada». Al transicionar la OT a estatus «Cerrada», el sistema captura de manera indeleble la fecha y hora exacta de cierre (`closed_at`).
5. **Actualización automática del estatus de la solicitud de devolución:** Al confirmarse el cierre de la OT en Collateral, el sistema actualiza de forma automática el estatus de la solicitud de devolución a **«Venta o Subasta»** (registrado en bitácora como **«En proceso de venta / subasta»**), habilitando la transición operativa a la Etapa 6 de Venta o Subasta.
6. **Registro obligatorio en bitácora de auditoría:** Generación de un registro inalterable en la bitácora del sistema que almacena:
   - Usuario que registró el cambio de estatus (usuario operativo o identificador del proceso batch `SYSTEM_BATCH_OT`).
   - Fecha y hora del registro.
   - Estatus anterior.
   - Nuevo estatus.
7. **Sincronización y consulta de evidencia documental:** Al completarse el cierre de la OT en Collateral, el sistema incorpora automáticamente al expediente de la solicitud en la sección de *Documentos adjuntos* el archivo correspondiente al comprobante oficial (**«Comprobante Baja de Placas»**, ej. `OT-56094.pdf` con metadato *«PDF · Sincronizado desde Collateral»*), permitiendo su visualización y descarga directa.
8. **Habilitación del avance a la etapa comercial (Gatekeeper):** En la Etapa 5, el avance hacia la Etapa 6 («Venta o Subasta») permanece bloqueado y la verificación de control «Cierre de la OT monitoreado» permanece inactiva mientras la OT continúe abierta. Únicamente cuando la OT adquiere el estatus «Cerrada», se marca la verificación y se habilita la acción para avanzar de etapa.

**Límites de alcance y relación con otras historias:**
- [US011: Solicitar y relacionar OT de baja de placas](./US011_26057_MX_Returns%20Module_Solicitar%20y%20relacionar%20OT%20de%20baja%20de%20placas.md): Cubre la solicitud inicial de creación de la OT en Collateral o la captura y validación manual del identificador alfanumérico cuando fue creada por proveedores, así como la vinculación formal de la OT a la solicitud. US012 toma la OT ya relacionada y gobierna su seguimiento, actualización recurrente de estado, captura de fecha/hora de cierre, actualización del estatus de la solicitud, registro en bitácora, descarga de comprobante y desbloqueo de etapa.
- [US010: Cargar documentación de la solicitud](./US010_26057_MX_Returns%20Module_Cargar%20documentaci%C3%B3n%20de%20la%20solicitud.md): Regula la gestión general del repositorio documental en DMS; US012 únicamente gestiona la recepción y disponibilidad de la evidencia específica del trámite de baja sincronizada desde Collateral.
- [US013: Registrar confirmación del paso de las unidades a venta o subasta](./US013_26057_MX_Returns%20Module_Registrar%20confirmaci%C3%B3n%20del%20paso%20de%20las%20unidades%20a%20venta%20o%20subasta.md) / US014: Son las historias sucesoras; no pueden iniciarse operativamente hasta que US012 confirme el cierre de la OT de baja de placas y actualice el estatus de la solicitud a Venta o Subasta.

**Trazabilidad:**
- [Backlog definitivo Remarketing 03112026 (1).xlsx](../Insumos/Backlog%20definitivo%20Remarketing%2003112026%20%281%29.xlsx): Hoja *Historias de usuario*, fila 16, ID 12: «Monitorear el cierre de la OT de la baja de placas» (Criterios: proceso batch a las 5am L-V, registro de actualizaciones de estatus de la OT, actualización de estatus de «En trámite» a «Cerrada», registro de fecha y hora de cierre, actualización del estatus de la solicitud de devolución a «Venta o Subasta», bitácora con usuario, fecha/hora, estatus anterior y nuevo estatus. Columna 29: consulta recurrente en Collateral de todas las OT no cerradas dadas de alta por agente o proveedor).
- [Flujo Ejecutivo v13.1](../Insumos/Flujo%20Ejecutivo_v13_1.html): Etapa 5 de 7 («Baja de placas»); constantes `COL = ['En trámite', 'Cerrada']`; funciones `colWatch()`, `colTick()` y `refreshCol()`; pie de panel «Monitoreando estatus · Última consulta...»; hito «Creada» y «Cerrada»; mensaje flash «[OT] cerrada en Collateral»; sincronización del documento «Comprobante Baja de Placas» (`OT-56094.pdf`); y condición de avance `platesOk = colClosed && otSame`.
- [Backlog Priorizado de Remarketing](../docs/Backlog_Priorizado_Remarketing.xlsx): Ítems US-015 («Registrar órdenes de trabajo») y US-016 («Consultar OT asociadas - Búsqueda y visualización»).
- [Product Backlog Consolidado](../docs/product-backlog-consolidado-remarketing.md): PB-010 / CMP000-RF007.
- [Alcance Funcional Detallado](../docs/ELEMENT-REMARKETING-AlcanceFuncionalDetallado-V01.00%4020261013-1800HRS%20%281%29.docx): Sección CMP000-RF007 («Solicitar y Relacionar Órdenes de Trabajo ligadas a Solicitudes de Remarketing»).

## Historia

**Como** Agente de EOL

**Quiero** que el sistema monitoree mediante un proceso batch calendarizado (5:00 a.m. L-V) y permita consultar bajo demanda el estatus de las Órdenes de Trabajo de baja de placas en Collateral hasta su cierre, actualizando el estatus de la OT y de la solicitud de devolución

**Para** contar oportunamente con el comprobante oficial de baja, registrar la trazabilidad requerida en bitácora y habilitar el paso de la unidad al proceso de venta o subasta.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL | Visualiza el estado actual de la OT en el panel de Baja de placas, ejecuta consultas de actualización manual bajo demanda («Actualizar estatus»), consulta y descarga el comprobante oficial sincronizado y continúa con la gestión comercial de la unidad al habilitarse la etapa de Venta o Subasta. |
| Sistema Collateral | Sistema externo de administración de trámites vehiculares; procesa la orden, expone el estado vigente del trámite ante autoridades gubernamentales y genera el documento/comprobante oficial de conclusión de baja. |
| Returns Module (Proceso Batch / Servicio de Integración) | Ejecuta de lunes a viernes a las 5:00 a.m. la lectura programada de órdenes abiertas, consume el servicio de consulta de Collateral, actualiza los estados locales en base de datos («En trámite» a «Cerrada»), registra la fecha y hora de cierre, actualiza el estatus de la solicitud a «Venta o Subasta» («En proceso de venta / subasta»), registra la bitácora de auditoría y sincroniza el archivo documental al expediente. |

---

# Criterios de Aceptación

## CA01 – Ejecución del proceso batch calendarizado (5:00 a.m. L-V) y selección de órdenes activas

**Dado que** existen solicitudes de devolución activas registradas en Remarketing Tool

**Cuando** se alcanza la hora de ejecución programada (de lunes a viernes a las 5:00 a.m., hora local de la Ciudad de México)

**Entonces** el sistema inicia el proceso batch de monitoreo e identifica y recupera todas las solicitudes que cuentan con una Orden de Trabajo (OT) de baja de placas relacionada cuyo estatus sea diferente de «Cerrada» (abarcando tanto las OT originadas mediante solicitud directa de Element como aquellas capturadas y validadas a partir de la gestión del proveedor de recolección)

**Y** excluye de la consulta automática a aquellas solicitudes canceladas o cuyas OT ya cuenten con estatus «Cerrada».

---

## CA02 – Sincronización automática de estatus de la OT («En trámite» a «Cerrada»)

**Dado que** el proceso batch recupera la lista de OT activas identificadas en CA01

**Cuando** consulta la interfaz de servicios de Collateral para cada identificador de OT

**Entonces** el sistema obtiene el estatus vigente reportado por Collateral

**Y** si Collateral reporta un avance o cambio de estatus respecto al valor almacenado en Remarketing Tool:
1. Actualiza el estatus local de la OT con el nuevo valor (de «En trámite» / «En Proceso» a «Cerrada»).
2. Actualiza la fecha y hora de última consulta realizada (`checked_at`).
3. Agrega un registro al historial de transiciones de la OT (`ot.hist`).
4. Si el estatus devuelto es «Cerrada», ejecuta las acciones de cierre especificadas en CA04, CA05, CA06 y CA07.

---

## CA03 – Consulta y actualización manual bajo demanda («Actualizar estatus»)

**Dado que** la persona usuaria consulta el detalle de una solicitud en la Etapa 5 («Baja de placas») que tiene una OT relacionada en estatus «En trámite» o «En Proceso»

**Cuando** hace clic en el botón o enlace **«Actualizar estatus»** del panel de seguimiento

**Entonces** el sistema realiza de forma inmediata una invocación al servicio de consulta de Collateral para dicha OT

**Y** mientras la respuesta se procesa, muestra un indicador de carga o deshabilitación temporal del botón para evitar solicitudes concurrentes duplicadas

**Y** al recibir la respuesta:
- Si la OT continúa abierta, refresca la marca temporal mostrada (*«Monitoreando estatus · Última consulta [fecha/hora]»*) y presenta una notificación informativa indicando el estado vigente.
- Si la OT cambió a «Cerrada», actualiza inmediatamente el panel a estatus «Cerrada», muestra la notificación flash *«[Folio OT] cerrada en Collateral»*, ejecuta el cierre y sincroniza la evidencia según CA04, CA05, CA06 y CA07.
- Si la OT ya se encontraba cerrada previamente, muestra la confirmación *«Estatus actualizado · OT cerrada»*.

---

## CA04 – Registro definitivo de fecha y hora de cierre de la OT

**Dado que** una OT en seguimiento es reportada con estatus «Cerrada» por Collateral (vía proceso batch o por actualización manual bajo demanda)

**Cuando** el sistema persiste la actualización

**Entonces** registra de forma definitiva e inalterable la fecha y hora exacta de cierre de la OT (`closed_at`)

**Y** cesa las invocaciones periódicas del proceso batch para dicha solicitud (exclusión del lote activo de monitoreo)

**Y** mantiene la orden vinculada a la solicitud en modo de sólo lectura, conservando la trazabilidad de su identificador y fechas.

---

## CA05 – Actualización automática del estatus de la solicitud de devolución a «Venta o Subasta»

**Dado que** la OT de baja de placas cambia al estatus «Cerrada» (vía proceso batch o por actualización manual bajo demanda)

**Cuando** el sistema confirma la persistencia del cierre de la orden

**Entonces** actualiza automáticamente el estatus de la solicitud de devolución a **«Venta o Subasta»** (registrado en bitácora como **«En proceso de venta / subasta»**)

**Y** marca automáticamente la casilla de verificación de etapa *«Cierre de la OT monitoreado»* en la Etapa 5 («Baja de placas»)

**Y** habilita de inmediato el botón de avance «Siguiente» para permitir la transición formal hacia la Etapa 6 («Venta o Subasta») conforme a CA08.

---

## CA06 – Registro en bitácora de auditoría de los cambios de estatus

**Dado que** se produce una actualización en el estatus de la OT o la transición de la solicitud al estatus «En proceso de venta / subasta» (vía proceso batch de las 5:00 a.m. L-V o por acción manual bajo demanda)

**Cuando** el cambio es confirmado en base de datos

**Entonces** el sistema genera una entrada inalterable en la bitácora de auditoría que almacena obligatoriamente:
- Usuario que registró el cambio de estatus (nombre/identificador del usuario operativo o identificador del proceso batch del sistema `SYSTEM_BATCH_OT`).
- Fecha y hora del registro (timestamp estándar ISO).
- Estatus anterior (ej. «En trámite», «Llegada a patio confirmada»).
- Nuevo estatus (ej. «Cerrada», «En proceso de venta / subasta»).

**Y** asocia el registro al identificador de la solicitud, VIN de la unidad y folio de la OT monitoreada.

---

## CA07 – Sincronización y disponibilidad de la evidencia documental de cierre

**Dado que** la OT de baja de placas ha cambiado al estatus «Cerrada»

**Cuando** el sistema confirma la persistencia del cierre

**Entonces** sincroniza de manera automática desde Collateral el archivo oficial de baja de placas (**«Comprobante Baja de Placas»**, ej. `OT-56094.pdf`)

**Y** lo asocia en la sección de **Documentos adjuntos** del expediente de la solicitud bajo la categoría correspondiente

**Y** muestra como metadatos del documento el texto: *«PDF · Sincronizado desde Collateral»* y la indicación *«Se obtiene automáticamente de Collateral al concluir la baja de placas»*

**Y** pone a disposición de la persona usuaria el botón de **«Descargar»** para que pueda consultar o almacenar el documento en su equipo.

---

## CA08 – Despliegue visual de estatus, hitos y control de avance en Etapa 5

**Dado que** se visualiza el panel de la Etapa 5 («Baja de placas») con una OT relacionada

**Cuando** el sistema renderiza la información de la orden y evalúa la habilitación del avance

**Entonces** muestra:
1. El identificador de la orden en formato alfanumérico (ej. *OT-56094*).
2. El distintivo visual de estatus (chip):
   - Con fondo azul tenue (`#E4EBF3`) y texto celeste (`#00B4E1`) con el texto **«En trámite»** (o **«En Proceso»**), cuando el trámite continúa activo.
   - Con fondo verde menta (`#D8FFEE`) y texto verde oscuro (`#0E7A55`) con el texto **«Cerrada»**, cuando el trámite concluyó.
3. La línea de hitos de la OT con dos puntos clave:
   - **Creada**: marcado como cumplido (círculo azul con check) con su fecha correspondiente.
   - **Cerrada**: marcado en gris/pendiente mientras la orden esté abierta, y marcado como cumplido (círculo verde con check) con su fecha cuando la orden cambie a cerrada.
4. El texto informativo de pie de panel:
   - Mientras esté abierta: *«OT [Folio] generada; monitoreando su estatus en Collateral.»* y *«Monitoreando estatus · Última consulta [fecha y hora]»*.
   - Al estar cerrada: oculta el mensaje de monitoreo en curso y muestra la confirmación de trámite completado.
5. El control de avance hacia la Etapa 6 («Venta o Subasta»):
   - Mientras la OT no esté cerrada: la casilla *«Cierre de la OT monitoreado»* permanece desmarcada, el botón «Siguiente» permanece inactivo (`disabled`) con cursor no permitido y muestra la leyenda *«Disponible cuando Collateral concluya la baja de placas»*.
   - Cuando la OT alcanza el estatus «Cerrada»: la casilla *«Cierre de la OT monitoreado»* se marca automáticamente, el botón «Siguiente» se habilita en color primario celeste (`#00B4E1`) y al pulsarlo se transiciona formalmente a la Etapa 6.

---

## CA09 – Tratamiento de fallos de comunicación o indisponibilidad con Collateral

**Dado que** el sistema intenta consultar el estatus de una OT en Collateral (vía batch de las 5:00 a.m. L-V o mediante «Actualizar estatus»)

**Cuando** el servicio de Collateral no responde, reporta un error HTTP 5xx, agota el tiempo de espera (timeout) o no se encuentra el número de OT

**Entonces** el sistema:
1. No altera el estatus actual de la OT ni de la solicitud de devolución, evitando falsos cierres.
2. Si la acción fue ejecutada bajo demanda por un usuario, despliega un mensaje claro:
   - Ante caída de servicio o timeout: *«El servicio de Collateral no está disponible en este momento. Inténtalo más tarde.»*
   - Ante OT no localizada: *«No encontramos la OT ‘[Folio]’ en Collateral. Verifica el número e inténtalo de nuevo.»*
3. Si la falla ocurrió durante el proceso batch de las 5:00 a.m., registra el error en los logs técnicos del sistema e incluye la OT en la lista para el siguiente ciclo programado de reintento.

---

# Fuera de Alcance

Documentar explícitamente los elementos que no forman parte de esta historia de usuario.

- La solicitud inicial de creación de la OT en Collateral o la captura y validación manual de su identificador cuando es generada por proveedores; gobernado por [US011: Solicitar y relacionar OT de baja de placas](./US011_26057_MX_Returns%20Module_Solicitar%20y%20relacionar%20OT%20de%20baja%20de%20placas.md).
- La gestión interna del trámite vehicular ante gestores, secretarías de movilidad estatales o SCT y el pago de derechos o aranceles vehiculares dentro de Collateral.
- La captura de datos comerciales, selección de modalidad (Venta o Subasta) y asignación de comprador o subastador; gobernado por [US013: Registrar confirmación del paso de las unidades a venta o subasta](./US013_26057_MX_Returns%20Module_Registrar%20confirmaci%C3%B3n%20del%20paso%20de%20las%20unidades%20a%20venta%20o%20subasta.md) / US014.
- El registro de liquidación, cobro/pago y cierre definitivo de la solicitud de devolución; gobernado por [US014/US015: Registrar confirmación de la venta o subasta de las unidades (cierre de la solicitud)](./US014_26057_MX_Returns%20Module_Registrar%20confirmaci%C3%B3n%20de%20la%20venta%20o%20subasta%20de%20las%20unidades%20%28cierre%20de%20la%20solicitud%29.md).
- La edición o alteración del archivo PDF de comprobante emitido por Collateral.

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01     | Calendarización del proceso batch de monitoreo | El proceso batch de monitoreo de Órdenes de Trabajo se ejecuta automáticamente de lunes a viernes a las 5:00 a.m. (hora local de la Ciudad de México). |
| RN02     | Universalidad de OTs no cerradas para monitoreo | El proceso batch debe consultar en Collateral todas las solicitudes activas cuya OT tenga un estatus diferente de «Cerrada», abarcando tanto órdenes originadas por Element como aquellas capturadas por el agente a partir de la gestión del proveedor. |
| RN03     | Estados operativos reconocidos de la OT | Para efectos del seguimiento en Remarketing Tool, los estados operativos reconocidos de la OT son «En trámite» / «En Proceso» (trámite en curso ante autoridades) y «Cerrada» (trámite formalmente concluido con placas dadas de baja). |
| RN04     | Transición automática de la solicitud a Venta o Subasta | Al confirmarse el estatus «Cerrada» de la OT en Collateral, el sistema actualiza automáticamente el estatus de la solicitud de devolución a «Venta o Subasta» (registrado en bitácora como «En proceso de venta / subasta») y habilita el avance a la Etapa 6. |
| RN05     | Registro inmutable de fecha y hora de cierre | Cuando una OT adquiere el estatus «Cerrada», el sistema debe registrar de forma permanente e inalterable la fecha y hora exacta del cierre (`closed_at`), excluyendo la orden de posteriores ciclos de monitoreo batch. |
| RN06     | Estructura obligatoria de la bitácora de auditoría | Toda confirmación de cambio de estatus (de OT o de solicitud) debe almacenar obligatoriamente en bitácora: 1) Usuario o proceso que registró el cambio, 2) Fecha y hora del registro, 3) Estatus anterior, y 4) Nuevo estatus. |
| RN07     | Sincronización automática de evidencia documental | El cierre de la OT en Collateral debe incorporar de forma automática el archivo del comprobante oficial de baja al expediente documental de la solicitud en Documentos adjuntos, sin requerir carga manual. |
| RN08     | Inmutabilidad tras el cierre de OT | Una vez que la OT adquiere el estatus «Cerrada», dicho estado es definitivo y no puede ser revertido a un estado abierto ni por el proceso batch ni por la interfaz de usuario. |
| RN09     | Tolerancia a fallos de integración y resiliencia | Los errores temporales de conexión, timeouts o indisponibilidad con Collateral no deben alterar el estatus de las órdenes ni de las solicitudes en Remarketing Tool, registrándose en logs técnicos para reintento en el siguiente ciclo batch. |

---

# Diseños de Pantallas

## Pantalla Principal

Vista de la Etapa 5 («Baja de placas») en curso dentro del detalle de la solicitud, mostrando la tarjeta de seguimiento de OT, chip de estatus, hitos «Creada» y «Cerrada», fecha de última consulta, enlace «Actualizar estatus» y botón de avance bloqueado/habilitado según el estado.

**Referencia:**

* Enlace: No definido
* Imagen: No definida en documento independiente; representada en prototipo funcional
* Archivo: [Flujo Ejecutivo v13.1](../Insumos/Flujo%20Ejecutivo_v13_1.html) — Panel de la Etapa 5 («Baja de placas»).

---

## Vista de Detalle

Sección de la OT dentro de la barra lateral de información complementaria («Baja de placas y venta»), desplegando el folio de la OT (ej. *OT-56094*) y el estado del trámite (ej. *En trámite ante SCT* o *Cerrada*), así como la sección de *Documentos adjuntos* donde se renderiza el ítem *Comprobante Baja de Placas* sincronizado desde Collateral.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo v13.1](../Insumos/Flujo%20Ejecutivo_v13_1.html) — Barra lateral y lista de Documentos adjuntos.

---

## Ventanas Modales

No se requiere modal para la consulta o monitoreo; la retroalimentación se efectúa mediante actualización reactiva de los elementos en pantalla y notificaciones flotantes (flash messages).

**Referencia:**

* Enlace: No aplica
* Imagen: No aplica
* Archivo: No aplica

---

## Exportaciones

Descarga directa del comprobante de baja de placas (`.pdf`) sincronizado desde Collateral a través de la acción «Descargar» disponible en la sección de Documentos adjuntos.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo v13.1](../Insumos/Flujo%20Ejecutivo_v13_1.html)

---

## Estado Sin Información

Cuando una solicitud llega a la Etapa 5 pero aún no tiene una OT relacionada (antes de la ejecución de US011), el panel muestra *«Sin OT relacionada»*, estatus *«Sin OT»*, hitos vacíos y el enlace de actualización deshabilitado con opacidad reducida (`opacity: 0.5`, cursor no permitido), indicando que se requiere relacionar una OT para iniciar el monitoreo.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo v13.1](../Insumos/Flujo%20Ejecutivo_v13_1.html)

---

## Mensajes de Error y Validaciones

- Ante indisponibilidad del servicio de Collateral: *«El servicio de Collateral no está disponible en este momento. Inténtalo más tarde.»*
- Ante OT no encontrada en el sistema externo: *«No encontramos la OT ‘[Folio]’ en Collateral. Verifica el número e inténtalo de nuevo.»*
- Ante intento de avanzar sin cierre de OT: botón «Siguiente» inactivo con mensaje *«Disponible cuando Collateral concluya la baja de placas»*.
- Al confirmarse el cierre: notificación flash *«[Folio] cerrada en Collateral»*.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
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

Se apega a los lineamientos arquitectónicos y templates de Front-End y Back-End de Remarketing Tool (RNF-001). Comprende un componente frontend reactivo para la Etapa 5 y un servicio backend de integración con doble modalidad de ejecución:
1. **Proceso Batch Calendarizado (5:00 a.m. L-V):** Tarea programada en segundo plano (cron/scheduler o worker batch) que se ejecuta de lunes a viernes a las 5:00 a.m., identifica las solicitudes con OTs no cerradas, consulta la API de Collateral, actualiza el estatus de la OT y de la solicitud a «Venta o Subasta» («En proceso de venta / subasta»), persiste la bitácora y sincroniza la evidencia.
2. **Servicio REST Síncrono Bajo Demanda:** Endpoint de consulta expuesto hacia el frontend para que el Agente de EOL ejecute consultas inmediatas («Actualizar estatus») sobre la OT en pantalla durante la jornada operativa.

### APIs e Integraciones

- **API Collateral (Consulta de Estatus de OT):** Endpoint de consulta que recibe el identificador alfanumérico de la OT y retorna el estado actual del trámite, marca temporal del último movimiento y enlace o payload binario del comprobante de baja.
- **Servicio DMS de Documentos:** Invocación interna al repositorio documental para almacenar y vincular el comprobante oficial de baja de placas (`OT-[num].pdf`) generado por Collateral al expediente de la solicitud bajo la categoría correspondiente.
- **Servicio de Bitácora Centralizada:** Registro de auditoría inmutable para eventos de cambio de estatus de OT y avance de solicitud (RNF-003), con los campos obligatorios de usuario/proceso, fecha/hora, estatus anterior y nuevo estatus.

### Modelo de Datos

- Entidad `Órdenes de Trabajo por Solicitud de Remarketing` (CMP000-RF007):
  - Atributos: `ot_number`, `solicitud_id`, `vin`, `status` (`'En trámite'` / `'Cerrada'`), `created_at`, `closed_at`, `last_checked_at`, `source` (`'collateral'` / `'manual_provider'`), `document_dms_id`.
  - Historial de estados: tabla relacional o estructura jsonb `ot_history` (`status`, `timestamp`, `actor`).
- Entidad `Solicitud de Remarketing`:
  - Estatus de la solicitud: transiciona a `'Venta o Subasta'` (registrado en bitácora como `'En proceso de venta / subasta'`).
  - Bandera de control de etapa: `plates_closed = true`.
- Entidad `Bitácora de Auditoría`:
  - Registro inalterable con: `usuario` / `proceso_id` (`SYSTEM_BATCH_OT`), `fecha_hora` (ISO timestamp), `estatus_anterior`, `nuevo_estatus`, `solicitud_id`, `vin`, `ot_number`.

### Seguridad

Reutilización de los mecanismos existentes de autenticación y autorización (RNF-002). La acción manual de actualización de estatus se perfila para roles operativos autorizados (Agente de EOL / Ejecutivo Element). Las credenciales y tokens de acceso para la integración entre Remarketing Tool y Collateral deben gestionarse mediante bóveda segura de configuración (secrets management).

### Supuestos

- Collateral expone una interfaz de consulta confiable que permite verificar el estado de una OT mediante su folio.
- El tiempo promedio de respuesta del servicio de Collateral es compatible con llamadas síncronas bajo demanda desde el frontend.
- Collateral genera el comprobante en formato PDF una vez que el trámite concluye ante las autoridades competentes.

### Riesgos

- **R-001 — Indisponibilidad o intermitencia de Collateral:** Caídas temporales en la API externa podrían retrasar la detección de cierres de OT; mitigado mediante manejo robusto de excepciones, reintentos en batch y opción de refresco manual en pantalla.
- **R-002 — Discrepancia en nomenclaturas de estados:** Collateral puede manejar submúltiples estados internos (cotización, gestor asignado, comprobación, etc.); mitigado mediante una capa de mapeo que normalice los estados hacia el dominio de Remarketing Tool («En Proceso» / «Cerrada»).
- **R-003 — Sobrecarga por sondeo masivo:** Un volumen elevado de solicitudes abiertas consultando simultáneamente Collateral podría saturar el servicio externo; mitigado mediante procesamiento batch paginado en bloques con pausas controladas (rate limiting).
