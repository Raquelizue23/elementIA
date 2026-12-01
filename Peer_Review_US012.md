# Informe de Peer Review: US012 - Monitorear el cierre de la OT de la baja de placas

| Metadato | Detalle |
| :--- | :--- |
| **Proyecto** | PR-26057 MX Vehicle Returns Module (Remarketing Tool) |
| **Módulo** | Devoluciones / Etapa 5 - Baja de placas (Habilitación de Etapa 6 - Venta o Subasta) |
| **Artefacto Evaluado** | [US012_26057_MX_Returns Module_Monitorear el cierre de la OT de la baja de placas.docx](c:/Element/elementIA/Entregables/US012_26057_MX_Returns%20Module_Monitorear%20el%20cierre%20de%20la%20OT%20de%20la%20baja%20de%20placas.docx) |
| **Historia Refinada Revisada** | [US012_26057_MX_Returns Module_Monitorear el cierre de la OT de la baja de placas.md](c:/Element/elementIA/Entregables/US012_26057_MX_Returns%20Module_Monitorear%20el%20cierre%20de%20la%20OT%20de%20la%20baja%20de%20placas.md) |
| **Insumos de Contraste** | [Backlog definitivo Remarketing 03112026 (1).xlsx](c:/Element/elementIA/Insumos/Backlog%20definitivo%20Remarketing%2003112026%20%281%29.xlsx), [Flujo Ejecutivo_v13_1.html](c:/Element/elementIA/Insumos/Flujo%20Ejecutivo_v13_1.html), [Peer_Review_US011.md](c:/Element/elementIA/Peer_Review_US011.md) |
| **Autor de la Fuente** | Santos, Beatriz |
| **Aprobado por (fuente)** | Anton, Alfonso (Fecha: mm/dd/aaaa pendiente en DOCX) |
| **Versión Evaluada** | DOCX v1.0 (26/11/2026) / MD v1.1 (26/11/2026) |
| **Fecha de Evaluación** | 30 de noviembre de 2026 |
| **Rol Evaluador** | Revisor de Análisis / User Story Analyst |
| **Marco de Referencia** | [SKILL.md](c:/Element/elementIA/.github/skills/user-story-analyst/SKILL.md), [PEP1-UserStoryTemplate.md](c:/Element/elementIA/.github/skills/user-story-analyst/assets/PEP1-UserStoryTemplate.md), Criterios INVEST y Gherkin BDD |

---

## 1. Resumen Ejecutivo y Dictamen

**DICTAMEN: NO APROBADO / REQUIERE DECISIÓN EXPLÍCITA DE NEGOCIO Y ARQUITECTURA TÉCNICA ANTES DE DESARROLLO**

El artefacto [US012_26057_MX_Returns Module_Monitorear el cierre de la OT de la baja de placas.docx](c:/Element/elementIA/Entregables/US012_26057_MX_Returns%20Module_Monitorear%20el%20cierre%20de%20la%20OT%20de%20la%20baja%20de%20placas.docx) formaliza una necesidad operativa central: identificar cuándo una Orden de Trabajo (OT) de baja de placas ha concluido en el sistema externo Collateral, registrar la fecha/hora de cierre, transicionar la solicitud hacia la etapa comercial («Venta o Subasta») y registrar la trazabilidad en la bitácora del sistema.

Sin embargo, tras contrastar el documento DOCX con el [Backlog definitivo Remarketing 03112026 (1).xlsx](c:/Element/elementIA/Insumos/Backlog%20definitivo%20Remarketing%2003112026%20%281%29.xlsx) y con el prototipo funcional [Flujo Ejecutivo_v13_1.html](c:/Element/elementIA/Insumos/Flujo%20Ejecutivo_v13_1.html), se identificaron inconsistencias conceptuales, huecos funcionales bloqueantes y contradicciones de alcance que impiden su paso directo a desarrollo:

1. **Contradicción basal de integración (Manual vs. Batch API vs. UI interactiva):** El requerimiento funcional base **R07** en el Backlog Definitivo indica que el registro de OT es manual y *"sin integración vía API"*, mientras que la HU 12 y el DOCX US012 plantean un proceso batch nocturno/matutino a las 5:00 a.m. consumiendo servicios de Collateral. A su vez, el prototipo interactivo [Flujo Ejecutivo_v13_1.html](c:/Element/elementIA/Insumos/Flujo%20Ejecutivo_v13_1.html) **no implementa ni representa un proceso batch**, sino una vista en pantalla para el Agente de EOL con consulta síncrona bajo demanda (botón *«Actualizar estatus»*) y simulación de polling reactivo (`colWatch`/`colTick` cada 4 segundos).
2. **Defecto crítico en el tratamiento de errores batch (Aborto del lote completo):** El criterio CA06 del DOCX estipula que si una OT genera un error HTTP 5xx o timeout con Collateral, *"el proceso batch finaliza su ejecución"*. Esto significa que si la primera orden de una lista de 100 falla, el sistema aborta el procesamiento de todas las solicitudes restantes del día, paralizando el avance de unidades en toda la flotilla.
3. **Omisión de Criterios de Aceptación para estados cancelados:** La regla RN03 reconoce el estado «Cancelada» y la regla RN07 mapea «Cancelada» a «Cancelado / Eliminado» en Collateral, pero **ningún criterio de aceptación (CA01 a CA06) describe qué debe hacer el sistema ante una OT cancelada o eliminada** (si se alerta al agente, si se desvincula la OT para capturar una nueva en US011, o si la solicitud queda bloqueada indefinidamente).
4. **Contradicción frontal sobre el Comprobante Oficial (PDF de baja de placas):** El prototipo [Flujo Ejecutivo_v13_1.html](c:/Element/elementIA/Insumos/Flujo%20Ejecutivo_v13_1.html) y la historia refinada [US012_26057_MX_Returns Module_Monitorear el cierre de la OT de la baja de placas.md](c:/Element/elementIA/Entregables/US012_26057_MX_Returns%20Module_Monitorear%20el%20cierre%20de%20la%20OT%20de%20la%20baja%20de%20placas.md) muestran e implementan la sincronización automática del archivo `Comprobante Baja de Placas` (`OT-XXXXX.pdf`) en la sección de Documentos adjuntos de DMS; en cambio, el DOCX evaluado declara explícitamente en su sección *Fuera de Alcance* que la gestión de archivos de comprobantes de Collateral queda excluida.
5. **Riesgo de congelamiento operativo por periodicidad única (5:00 a.m. L-V):** Al depender exclusivamente de un proceso batch matutino de lunes a viernes, cualquier orden cerrada durante la jornada diurna (ej. 9:00 a.m.) o el fin de semana queda congelada durante 24 a 72 horas sin poder transicionar a venta, salvo que se apruebe formalmente la consulta síncrona en pantalla mostrada en el prototipo o la ejecución manual del lote (RNF01).

---

## 2. Hechos Confirmados, Ambigüedades y Propuestas

| Clasificación | Elemento | Evidencia |
| :--- | :--- | :--- |
| **Confirmado (DOCX y Excel)** | La verificación del cierre de la OT es obligatoria para habilitar el avance a la etapa de «Venta o Subasta». | DOCX CA04, RN04; Excel Fila 16 (Criterios); Prototipo V13.1 (`platesOk = colClosed`). |
| **Confirmado (DOCX y Excel)** | El monitoreo batch se programa de lunes a viernes a las 5:00 a.m. (hora local Ciudad de México). | DOCX CA01, RN01; Excel Fila 16 (Notas y Criterios). |
| **Confirmado (DOCX y Excel)** | El alcance del monitoreo incluye tanto OTs originadas por Element como aquellas capturadas a partir de la gestión del proveedor de recolección. | DOCX RN02; Excel Fila 16 (Nota columna Consenso). |
| **Confirmado (DOCX y Excel)** | Al confirmarse el cierre, se debe capturar de manera inalterable la fecha y hora de cierre (`closed_at`) y excluir la OT de posteriores consultas batch. | DOCX CA03, RN05; Excel Fila 16. |
| **Confirmado (DOCX y Excel)** | Debe registrarse en bitácora el usuario/proceso (`SYSTEM_BATCH_OT`), timestamp, estatus anterior y nuevo estatus. | DOCX CA05, RN06; Excel Fila 16. |
| **Confirmado (DOCX)** | Se definen equivalencias de estatus entre Devoluciones y Collateral: «En trámite» = «Activo», «Cerrada» = «Cerrado», «Cancelada» = «Cancelado» / «Eliminado». | DOCX RN07. |
| **Contradicción Fuente** | Requerimiento Funcional base **R07** indica llenado manual *"sin integración vía API"*, mientras la HU 12 y el DOCX US012 definen consulta automatizada vía interfaz de servicios a Collateral. | Excel Hoja *Requerimientos funcionales* (Fila 9, R07) vs. Hoja *Historias de usuario* (Fila 16, ID 12). |
| **Contradicción Fuente** | El DOCX declara que los comprobantes documentales de Collateral están fuera de alcance; el prototipo V13.1 y el MD refinado sincronizan automáticamente el comprobante PDF en DMS. | DOCX Sección *Out of Scope* vs. Prototipo V13.1 (Líneas `Comprobante Baja de Placas` / chip Collateral) vs. MD CA07 y RN07. |
| **Contradicción Fuente** | El DOCX declara *"Screens Layouts: N/A"*; el prototipo V13.1 define una experiencia visual detallada en Etapa 5 con chips de color, hitos, botón interactivo y bloqueo de botón Siguiente. | DOCX Sección *Screens Layouts* vs. Prototipo V13.1 (Panel Etapa 5). |
| **Pendiente** | Comportamiento del sistema cuando Collateral responde «Cancelado» o «Eliminado». | Mencionado en RN03 y RN07 del DOCX, pero ausente en CA01-CA06. |
| **Pendiente** | Comportamiento cuando una OT no existe en Collateral (HTTP 404 / no encontrada por error tipográfico en captura). | DOCX CA06 sólo cubre HTTP 5xx y timeouts; no define el tratamiento de error de negocio. |
| **Pendiente** | Definición de si el paso a «Venta o Subasta» ocurre de forma desatendida en base de datos o si requiere confirmación del Agente de EOL al ingresar a pantalla. | DOCX CA04 / RN04 vs. Prototipo V13.1 (Gatekeeper interactivo con botón «Siguiente»). |
| **Pendiente** | Aprobación del botón «Actualizar estatus» (consulta bajo demanda) para evitar parálisis diurna de 24 horas. | Presente en prototipo V13.1 y en MD CA03, pero ausente en los CAs del DOCX (solo aludido como RNF01 para operador). |
| **Propuesta Prototipo** | Simulación de polling frontend cada 4 segundos (`colWatch`), botón «Actualizar estatus», chip `#E4EBF3` / `#D8FFEE`, notificación flash e inyección de PDF en Documentos. | [Flujo Ejecutivo_v13_1.html](c:/Element/elementIA/Insumos/Flujo%20Ejecutivo_v13_1.html). |

---

## 3. Huecos Funcionales

| ID | Hueco / Severidad | Evidencia e Impacto | Acción Requerida |
| :--- | :--- | :--- | :--- |
| **G01 - Bloqueante** | **Contradicción de mecanismo de integración entre R07, US011 y US012** | El requerimiento general R07 del Backlog Definitivo estipula: *"registrar manualmente el número de OT, consultado en Collateral (sin integración vía API)"*. US012 asume que existe una interfaz de servicios de consulta con Collateral. Si el MVP se construye sin integración API (como se evaluó en [Peer_Review_US011.md](c:/Element/elementIA/Peer_Review_US011.md)), el proceso batch US012 no tiene contrato de ejecución viable. | Negocio y Arquitectura deben dictaminar formalmente si Collateral expondrá una API de consulta de estatus para el MVP o si el seguimiento de cierre será un registro manual de fecha de cierre por el Agente. |
| **G02 - Bloqueante** | **Ausencia total de flujo para OTs canceladas o eliminadas (RN03/RN07 sin CA)** | En el DOCX, las reglas RN03 y RN07 reconocen el estado «Cancelada» («Cancelado» / «Eliminado» en Collateral). Sin embargo, ningún criterio de aceptación (CA01 a CA06) define qué ocurre si Collateral reporta ese estado: ¿Se cancela la solicitud de devolución? ¿Se notifica al Agente? ¿Se permite desvincular la OT para ingresar una nueva en US011? Al no existir regla, las OTs canceladas quedan en limbo operativo y bloquean el avance de la unidad. | Redactar un criterio de aceptación específico para el escenario de OT Cancelada/Eliminada: actualización de estatus local, notificación al Agente, habilitación de reemplazo de OT en US011 y registro en bitácora. |
| **G03 - Bloqueante** | **Defecto en el manejo de errores batch: aborto del lote completo (CA06)** | El criterio CA06 del DOCX indica textualmente: *«El proceso batch, registra el error en los logs técnicos del sistema con el mensaje 'El servicio de Collateral no responde, Intenta más tarde' y no se registran los cambios de estatus en el módulo de devoluciones. El proceso batch finaliza su ejecución.»* Si falla una sola orden (por timeout o caída momentánea), ¡el job se detiene por completo y deja sin procesar las solicitudes restantes del día! | Corregir la lógica del batch para que opere con transaccionalidad individual por solicitud: ante fallo en la OT *i*, se registra la incidencia en log, se salta al registro *i+1* y el lote continúa procesando las demás solicitudes. |
| **G04 - Crítico** | **Contradicción sobre la evidencia documental (PDF de baja de placas)** | En el DOCX evaluado, la sección *Fuera de Alcance* excluye expresamente la consulta de comprobantes en Collateral. No obstante, el prototipo V13.1 renderiza automáticamente el documento `Comprobante Baja de Placas` (`OT-XXXXX.pdf`) con chip `Collateral` (`PDF · Sincronizado desde Collateral`), y la historia refinada MD incluyó CA07 y RN07. Si el DOCX mantiene fuera de alcance los comprobantes, el expediente queda sin evidencia de baja para la posterior venta. | Negocio debe confirmar si el comprobante PDF se transfiere de Collateral a DMS en US012 o si se gestionará en otra historia o mediante carga manual en US010. |
| **G05 - Crítico** | **Ambigüedad en la transición de estatus: Automatismo desatendido vs. Gatekeeper interactivo** | El DOCX CA04 indica que el batch actualiza el estatus de la solicitud a «Venta o Subasta» directamente a las 5:00 a.m. En contraste, el prototipo V13.1 muestra que el cierre de la OT únicamente desmarca el bloqueo y habilita el botón «Siguiente», requiriendo que el Agente de EOL revise y confirme el avance de etapa. La actualización desatendida podría transicionar unidades que aún tienen pendientes otros requisitos operativos o documentales de etapas previas. | Definir si la transición a «Venta o Subasta» es 100% automática y desatendida en base de datos al cerrar la OT, o si el batch solo marca la condición `plates_closed = true` y el avance de etapa lo confirma el usuario en pantalla. |
| **G06 - Crítico** | **Riesgo de parálisis operativa por periodicidad única (5:00 a.m. L-V)** | Si el monitoreo depende exclusivamente del batch matutino L-V, cualquier OT cerrada durante el día hábil queda detenida hasta la mañana siguiente (hasta 24 horas), y los viernes después de las 5:00 a.m. queda paralizada hasta el lunes (72 horas de retraso comercial). El prototipo resuelve esto con el botón «Actualizar estatus», pero en el DOCX dicho botón no existe (sólo se incluye un anexo RNF01 general para ejecución manual del batch). | Incorporar formalmente el criterio de consulta síncrona bajo demanda («Actualizar estatus») desde la interfaz de la Etapa 5, complementando el batch de las 5:00 a.m. |
| **G07 - Alto** | **Pantallas declaradas N/A en DOCX vs. Rol activo Agente de EOL** | El DOCX asigna como rol único al «Agente de EOL», pero en *Screens Layouts* declara *"N/A"* en todas las vistas. Un proceso batch de backend no tiene interfaz, pero el Agente de EOL sí necesita ver el estado de la OT, la fecha de cierre y el desbloqueo del botón de avance en el detalle de la solicitud, tal como lo modela el prototipo V13.1. | Eliminar la leyenda N/A y documentar los layouts de la Etapa 5 basados en V13.1: tarjeta de OT, chips de estatus, hitos, botón de actualización manual y mensaje de avance. |
| **G08 - Alto** | **Tratamiento indefinido de errores 404 / OT no localizada en Collateral** | El DOCX CA06 solo aborda caídas de servicio (HTTP 5xx / timeout). Si un número de OT fue capturado erróneamente en US011 o no existe en Collateral (código 404), el DOCX no define qué debe hacer el batch: ¿reintentar todos los días indefinidamente? En el prototipo se muestra: *«No encontramos la OT en Collateral. Verifica el número»*. | Especificar la regla para OT no encontrada: si Collateral responde que la orden no existe, registrar el error de negocio, alertar al Agente y habilitar la corrección del número en US011 en lugar de reintentar en bucle eterno. |
| **G09 - Alto** | **Falta de especificación técnica del lote batch (volumetría, paginación, resiliencia)** | RN01 y RN02 no fijan límites de transacciones, paginación de consultas hacia Collateral ni política de rate-limiting. Si existen cientos de solicitudes en estatus «En trámite», un barrido secuencial sin control de tasa de llamadas puede saturar la API de Collateral o provocar timeouts globales. | Definir parámetros no funcionales: tamaño de bloque (chunks de 50 registros), pausas entre bloques, tiempo máximo de ejecución del job y política de alertas a soporte ante fallos masivos. |
| **G10 - Alto** | **Inmutabilidad absoluta sin mecanismo de contingencia o corrección operativa** | RN05 y RN08 establecen que una vez cerrada, la OT es definitiva e inmutable. No se describe ningún procedimiento ante un falso positivo de cierre en Collateral, un número de OT vinculado por error a una unidad incorrecta en US011, o un trámite que deba ser reabierto por requerimiento de la gestoría vehicular. | Definir un protocolo de excepción para soporte/supervisión que permita desvincular o rectificar una OT cerrada en caso de discrepancia legal confirmada. |
| **G11 - Medio** | **Discrepancia en nomenclatura de estatus entre UI, BD y Bitácora** | CA04 menciona «Venta o Subasta», mientras que RN04 y CA05 indican que en bitácora se registrará como «En proceso de venta / subasta». En el prototipo V13.1 la etapa se titula «Venta o Subasta» y el subestado de solicitud muestra variaciones. | Estandarizar una única nomenclatura formal de estados de la solicitud y de la OT para persistencia, visualización en UI y bitácora de auditoría. |
| **G12 - Medio** | **Ambigüedad entre RNF01 (ejecución manual del batch) y consulta unitaria en pantalla** | El anexo RNF01 del DOCX sugiere que un operador pueda disparar el batch completo en cualquier momento. Esto no resuelve la necesidad del Agente de EOL que está atendiendo una unidad específica en pantalla y desea refrescar solo esa orden. | Distinguir formalmente dos mecanismos: 1) Ejecución manual del job batch para administradores/TI, y 2) Consulta puntual REST síncrona en pantalla para el Agente operativo. |

---

## 4. Ambigüedades y Decisiones que Bloquean

### A01 – Mecanismo del MVP: ¿API con Collateral o Monitoreo Manual?
El requerimiento funcional base **R07** del Backlog Definitivo prohíbe la integración API (*"sin integración vía API, llenado manual"*), mientras US012 depende al 100% de una API de Collateral.
* **Pregunta bloqueante:** ¿El MVP contará con interfaz de servicios (API) expuesta y autorizada por el equipo de Collateral para consultar el estatus de las OTs, o el Agente de EOL deberá consultar Collateral en otra ventana y registrar manualmente la fecha de cierre en Remarketing Tool?
* **Opciones:**
  1. *Opción A (Recomendada para automatización):* Existe API de Collateral; se implementa US012 con proceso batch y consulta bajo demanda en UI.
  2. *Opción B (Apego a R07 manual):* No existe API en MVP; se descarta el proceso batch US012 y el cierre de la OT se realiza mediante captura manual de la fecha de cierre por el Agente dentro de US011.
  3. *Opción C (Evolutiva):* MVP inicia con captura manual de cierre (US011) y US012 pasa a Fase 2 cuando Collateral libere el servicio web.

### A02 – Tratamiento del Estatus «Cancelada / Eliminada»
La regla RN07 reconoce que Collateral puede reportar «Cancelado» o «Eliminado», pero no hay comportamiento definido.
* **Pregunta bloqueante:** ¿Qué debe ocurrir en Remarketing Tool cuando el servicio reporte que la OT fue cancelada o eliminada en Collateral?
* **Opciones:**
  1. La solicitud se marca con alerta visual, el estatus de la OT pasa a «Cancelada», se desvincula de la solicitud y se habilita nuevamente US011 para que el Agente capture o solicite una nueva OT válida.
  2. La solicitud completa pasa a estatus «Cancelada» o «Detenida» requiriendo intervención de supervisión.
  3. Se detiene el monitoreo de esa OT y se genera una tarea pendiente en la bandeja del Agente.

### A03 – Sincronización del Comprobante Oficial (PDF)
El DOCX pone los comprobantes fuera de alcance; el prototipo V13.1 y la versión MD sincronizan automáticamente el comprobante PDF.
* **Pregunta bloqueante:** ¿El proceso de cierre de la OT debe descargar y adjuntar automáticamente el archivo PDF de baja de placas al expediente documental de la solicitud en DMS?
* **Opciones:**
  1. *Sí:* Se incorpora CA07 y RN07 formalmente en la historia, definiendo el contrato del servicio documental con Collateral y DMS.
  2. *No:* El comprobante queda fuera de alcance de US012; el Agente debe cargarlo manualmente en la Etapa 4 (US010) si la gestoría se lo envía por correo.

### A04 – Transición a Etapa 6: ¿Desatendida en BD o Gatekeeper en Pantalla?
* **Pregunta bloqueante:** Al detectar el cierre de la OT a las 5:00 a.m., ¿el sistema transiciona automáticamente la solicitud al estatus «Venta o Subasta» en base de datos, o mantiene la solicitud en «Baja de placas» con la casilla «Cierre de OT monitoreado» marcada, esperando que el Agente presione «Siguiente»?
* **Opciones:**
  1. *Transición automática desatendida:* La solicitud amanece directamente en la bandeja de «Venta o Subasta» (Etapa 6).
  2. *Transición asistida (Gatekeeper):* La OT se actualiza a «Cerrada», pero la solicitud permanece en Etapa 5 hasta que el Agente pulse «Siguiente» para validar los datos antes de pasar a la etapa comercial.

### A05 – Disponibilidad Diurna: Consulta Síncrona Bajo Demanda
* **Pregunta bloqueante:** ¿Se aprueba la inclusión del botón «Actualizar estatus» en la pantalla de la Etapa 5 para permitir consultas síncronas inmediatas sin esperar al batch del día siguiente?
* **Opciones:**
  1. *Sí (Alineado a Prototipo V13.1):* Se incorpora formalmente el criterio CA03 en la historia de usuario para permitir refresco bajo demanda.
  2. *No:* Únicamente operará el batch matutino a las 5:00 a.m. L-V; si una unidad cierra a las 8:00 a.m., el Agente debe esperar 21 horas para que el sistema lo detecte.

---

## 5. Análisis Comparativo: Prototipo V13.1 y Backlog Definitivo

### 5.1. Lo que revela el Prototipo Funcional ([Flujo Ejecutivo_v13_1.html](c:/Element/elementIA/Insumos/Flujo%20Ejecutivo_v13_1.html))

La inspección del código fuente y del árbol de componentes descompreso del prototipo arroja hallazgos determinantes sobre el comportamiento esperado por diseño:

1. **Ausencia total de componente batch en la UI:**
   En el prototipo no existe ningún panel, log o configuración de cron jobs a las 5:00 a.m. La palabra `batch` únicamente aparece en las librerías internas minificadas de React (`ReactCurrentBatchConfig`).
2. **Modelo reactivo con polling simulado:**
   En el prototipo, al asociarse o generarse una OT, el componente activa un temporizador en memoria:
   ```javascript
   this.colWatch(id);
   this.colT[id] = setInterval(() => this.colTick(id), 4000);
   ```
   Dicho timer simula el avance de estados desde `COL = ['En trámite', 'Cerrada']`. Cuando transiciona a cerrada, dispara una notificación flash:
   ```javascript
   this.flash(x.ot.num + ' cerrada en Collateral');
   ```
3. **Acción síncrona bajo demanda («Actualizar estatus»):**
   El prototipo implementa un botón interactivo con tooltips contextuales:
   ```javascript
   refreshTitle: col ? 'Actualizar estatus' : 'Valida una OT para consultar su estatus'
   refreshCursor: col ? 'pointer' : 'not-allowed'
   ```
   Esto demuestra que la experiencia de usuario diseñada contempla que el ejecutivo pueda refrescar el estado al instante.
4. **Sincronización documental en tiempo real:**
   Al detectarse el cierre de la orden, el prototipo inyecta dinámicamente un documento oficial en el expediente:
   ```javascript
   {
     type: 'Comprobante Baja de Placas',
     chip: 'Collateral',
     chipBg: '#E4EBF3',
     chipFg: '#223650',
     sub: 'Se obtiene automáticamente de Collateral al concluir la baja de placas',
     canUpload: false,
     files: [{
       name: col.num + '.pdf',
       info: ['PDF', 'Sincronizado desde Collateral', otSynced && fmtDT(otSynced)],
       canDelete: false
     }]
   }
   ```
   Este documento está protegido contra eliminación (`canDelete: false`) y contra carga manual (`canUpload: false`), demostrando que se concibió como un entregable automático de la integración.
5. **Comportamiento del Gatekeeper de Etapa:**
   El avance a la Etapa 6 («Venta o Subasta») está gobernado por:
   ```javascript
   platesOk = colClosed && otSame;
   ```
   Si la OT no está cerrada, el botón «Siguiente» permanece deshabilitado y muestra la advertencia:
   *«Disponible cuando Collateral cierre la OT»* o *«Disponible cuando la OT esté cerrada»*.
   Cuando la orden cierra, el botón se activa para que el usuario avance conscientemente hacia la etapa de venta.

### 5.2. Lo que establece el Backlog Definitivo ([Backlog definitivo Remarketing 03112026 (1).xlsx](c:/Element/elementIA/Insumos/Backlog%20definitivo%20Remarketing%2003112026%20%281%29.xlsx))

1. **Hoja *Historias de usuario* (Fila 16, ID 12):**
   - **Título:** *Monitorear el cierre de la OT de la baja de placas*.
   - **Notas:** *Proceso batch calendarizado*.
   - **Rol:** *Agente de EOL*.
   - **Criterios resumidos:**
     - Proceso batch a las 5:00 a.m. L-V.
     - Registro de actualizaciones de estatus de la OT.
     - Actualización de estatus de «En trámite» a «Cerrada».
     - Captura de fecha y hora de cierre.
     - Actualización del estatus de la solicitud a «Venta o Subasta».
     - Bitácora con usuario, fecha/hora, estatus anterior y nuevo estatus.
   - **Tamaño y Estimación:** Tamaño Grande (G) / 13 Story Points.
   - **Comentario de negocio clave (Columna Consenso):**
     *«Aquí está leyendo el estatus de la OT, debe de irla consultando para que se actualice el estatus en REMARKETING a cerrada y se está contemplando las OT que se dan de alta con el agente, (en COLLATERAL están las registradas por el Proveedor o Element) se tiene que leer las OT que no están cerradas y vas y consultas en COLLATERAL y lo que regrese se actualiza la información.»*
2. **Hoja *Requerimientos funcionales* (Fila 9, R07):**
   - *«Orden de Trabajo (OT): registrar manualmente el número de OT, consultado en Collateral (sin integración vía API), vinculándolo al caso dentro de Remarketing para proporcionar la trazabilidad que actualmente no existe.»*
   - **Conclusión de contraste:** Existe un choque de directrices dentro del propio Excel entre el requisito fundacional R07 (manual sin API) y la HU 12 (batch automático consumiendo Collateral).

---

## 6. Evaluación contra la Plantilla Oficial PEP1

| Sección del Template | Estado | Observación y Brechas Identificadas |
| :--- | :--- | :--- |
| **Control de Cambios** | **Parcial** | Cuenta con versión 1.0 y autora (Beatriz Santos). Sin embargo, el aprobador (Alfonso Anton) no tiene fecha de aprobación (`mm/dd/aaaa`) y no hay registro formal de validación técnica de arquitectura. |
| **Historia de Usuario** | **Parcial** | Resumen y título bien delimitados. Estimación y Sprint aparecen como «Por definir» en el DOCX (a pesar de que en el Excel ya contaba con 13 Story Points / Tamaño G). Impacto marcado como «Alta». |
| **Descripción** | **Parcial** | Define la narrativa del Agente de EOL, pero omite el contexto operativo de cómo el Agente interactúa con una funcionalidad puramente batch. |
| **Roles Involucrados** | **NO APROBADO** | Solo declara al «Agente de EOL». Para una historia centrada en un proceso batch con integración externa, deben incluirse como roles del sistema: *Servicio de Integración / Scheduler Batch de Remarketing Tool* y el *Sistema Externo Collateral*. |
| **Criterios de Aceptación** | **NO APROBADO** | Estructurados en formato Gherkin (Dado/Cuando/Entonces), pero CA06 contiene la falla crítica de abortar todo el lote batch ante un error individual, no existe criterio para OTs canceladas/eliminadas, no contempla errores 404 ni la consulta bajo demanda interactiva. |
| **Fuera de Alcance** | **NO APROBADO** | Excluye la gestión documental de comprobantes de Collateral, entrando en contradicción directa con el prototipo V13.1 y dejando al expediente sin comprobante oficial de baja. |
| **Reglas de Negocio** | **Parcial** | RN01 a RN09 detallan la lógica de negocio, pero RN03 y RN07 introducen el estado «Cancelada» sin respaldo en los Criterios de Aceptación. RN08 impone inmutabilidad estricta sin protocolo de contingencia. |
| **Diseños de Pantallas** | **NO APROBADO** | Declara *"N/A"* en todas las secciones de mockups. Debe referenciar formalmente las vistas de la Etapa 5 del prototipo V13.1 (tarjeta de OT, chips, hitos y control de avance). |
| **Anexos / RNF / Solución Técnica**| **Parcial** | RNF01 menciona la ejecución manual del batch de forma ambigua. Carece de contrato de interfaz con Collateral, estructura de payload, volumetría, rate-limiting y política de reintentos. |

---

## 7. Evaluación Criterios INVEST

| Criterio | Calificación | Justificación y Hallazgos |
| :--- | :--- | :--- |
| **Independent (Independiente)** | **No cumple** | Está fuertemente acoplada a [US011](c:/Element/elementIA/Entregables/US011_26057_MX_Returns%20Module_Solicitar%20y%20relacionar%20OT%20de%20baja%20de%20placas.md) (que define si hay o no API con Collateral) y bloquea directamente a [US013](c:/Element/elementIA/Entregables/US013_26057_MX_Returns%20Module_Registrar%20confirmaci%C3%B3n%20del%20paso%20de%20las%20unidades%20a%20venta%20o%20subasta.md). Si US011 se implementa manual, US012 queda huérfana de API. |
| **Negotiable (Negociable)** | **Cumple** | Permite negociar si el refresco se hace solo por batch, por batch + botón bajo demanda, o por captura manual de fecha de cierre. |
| **Valuable (Valioso)** | **Cumple** | Aporta alto valor al automatizar la verificación legal de que el vehículo no porta placas activas antes de ponerlo en subasta o venta comercial. |
| **Estimable (Estimable)** | **No cumple** | No puede estimarse con precisión técnica mientras no se defina el contrato de servicios con Collateral (REST, SOAP, webhook o base de datos compartida), el manejo de comprobantes y la transaccionalidad del batch. |
| **Small (Pequeña)** | **Parcial** | En el backlog tiene 13 Story Points (Tamaño G). Si abarca el scheduler batch, la integración REST con Collateral, la bitácora de auditoría, la sincronización documental con DMS y la UI de la Etapa 5, es una historia demasiado grande que debería dividirse. |
| **Testable (Verificable / Probable)**| **No cumple** | La regla de aborto del batch ante errores (CA06), la falta de criterio para OTs canceladas y la omisión de layouts de pantalla impiden construir matrices de pruebas QA completas y deterministas. |

---

## 8. Recomendación de Refinamiento y División (Splitting)

Dado el tamaño asignado (13 Story Points) y la multiplicidad de componentes involucrados, se recomienda **dividir (split)** la capacidad funcional en dos historias independientes y complementarias:

```text
[ US012 - Capacidad Completa de Monitoreo de OT (13 SP) ]
                     │
     ┌───────────────┴───────────────┐
     ▼                               ▼
[ US012.1 - Backend / Batch ]   [ US012.2 - Frontend / UI ]
Proceso Batch (5:00 a.m. L-V)   Panel Etapa 5 en Remarketing Tool
Consulta de OTs abiertas a Collateral  Visualización de chip e hitos
Mapeo de estados (En trámite / Cerrada / Cancelada)  Botón «Actualizar estatus» (consulta síncrona)
Persistencia de fecha/hora de cierre  Sincronización/descarga de Comprobante PDF
Registro en Bitácora de Auditoría      Gatekeeper de avance a Etapa 6
Transaccionalidad y manejo de errores
```

### Plan de acción inmediato sobre la especificación:
1. **Resolver la contradicción de arquitectura con R07:** Obtener confirmación firmada de Negocio y TI de que Collateral dispondrá de un endpoint de consulta para Remarketing Tool en el MVP.
2. **Corregir CA06 (Transaccionalidad del lote batch):** Modificar la redacción para que el fallo en una orden no aborte el lote; registrar el error en log técnico de esa orden y continuar con la siguiente.
3. **Incorporar CA de OTs Canceladas:** Definir explícitamente el flujo ante respuesta «Cancelada» o «Eliminada» de Collateral.
4. **Incorporar CA de Consulta Síncrona Bajo Demanda («Actualizar estatus»):** Formalizar el comportamiento interactivo del prototipo V13.1 para evitar parálisis diurna de 24 horas.
5. **Armonizar la gestión del comprobante PDF:** Decidir si US012 descarga el comprobante a DMS (como V13.1) o eliminarlo de las pantallas y de la historia refinada.
6. **Vincular formalmente los Mockups de Pantalla:** Reemplazar los *"N/A"* por las capturas y especificaciones del prototipo V13.1 para la Etapa 5.

---

## 9. Preguntas Bloqueantes para Negocio y Arquitectura Técnica

1. **¿Existe confirmación oficial de que Collateral expondrá una API de consulta de estatus en el MVP, superando la restricción manual de R07?**
2. **¿Qué debe hacer el sistema si Collateral reporta que la OT fue «Cancelada» o «Eliminada»? ¿Se notifica al Agente y se desvincula para capturar otra?**
3. **¿Qué debe ocurrir si una OT registrada en US011 no existe en Collateral (error 404)? ¿Se reintenta todos los días o se emite alerta de dato inválido?**
4. **¿Se aprueba la acción de consulta bajo demanda («Actualizar estatus») desde la pantalla para no forzar al Agente a esperar el batch de las 5:00 a.m. del día siguiente?**
5. **¿El comprobante PDF oficial de baja de placas debe ser descargado automáticamente por Remarketing Tool y archivado en DMS, o queda fuera de alcance?**
6. **Al concluir la baja a las 5:00 a.m., ¿la solicitud avanza de forma 100% automática a «Venta o Subasta» sin intervención humana, o requiere que el Agente pulse «Siguiente» en pantalla?**
7. **¿Cuál es el volumen estimado de OTs activas concurrentes que consultará el batch cada madrugada y qué límite de llamadas por minuto impone Collateral?**
8. **¿Existe algún protocolo para corregir o desvincular una OT si fue marcada como «Cerrada» por error o asociada a un VIN equivocado?**

---

## 10. Dictamen Final

El documento [US012_26057_MX_Returns Module_Monitorear el cierre de la OT de la baja de placas.docx](c:/Element/elementIA/Entregables/US012_26057_MX_Returns%20Module_Monitorear%20el%20cierre%20de%20la%20OT%20de%20la%20baja%20de%20placas.docx) formula correctamente la regla central de negocio (la OT debe estar cerrada para avanzar a venta y debe auditarse en bitácora). Sin embargo, **no puede ser aprobado para desarrollo** en su estado actual debido a que:

- Presenta una contradicción de viabilidad con el requerimiento general R07 (manual sin API).
- Presenta un defecto bloqueante de diseño técnico en CA06 (aborto de todo el lote por falla en un registro).
- Omite por completo el comportamiento ante OTs canceladas (RN03/RN07).
- Niega el diseño visual interactivo y la sincronización documental ya consolidados y demostrados en el prototipo [Flujo Ejecutivo_v13_1.html](c:/Element/elementIA/Insumos/Flujo%20Ejecutivo_v13_1.html).

**Estado:** **NO APROBADO (REQUIERE REFINAMIENTO Y DECISIONES TÉCNICAS)**

**Condición para aprobación:** Resolver los huecos G01 a G06, incorporar el criterio de actualización bajo demanda, corregir el algoritmo de procesamiento transaccional del batch y alinear el alcance de comprobantes documentales con las decisiones de integración de Collateral y DMS.
