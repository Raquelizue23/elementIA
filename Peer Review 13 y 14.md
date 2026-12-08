# Informe de Peer Review: US013 y US014 - Etapas de Venta o Subasta y Cierre de Solicitud

| Metadato | Detalle |
| :--- | :--- |
| **Proyecto** | PR-26057 MX Vehicle Returns Module (Remarketing Tool) |
| **Módulo** | Devoluciones / Etapa 6 (Venta o Subasta) y Etapa 7 (Cierre de Solicitud) |
| **Artefactos Evaluados** | 1. [US013_26057_MX_Returns Module_Registrar información de la venta o subasta para avance a cierre (1).doc](c:/Element/elementIA/Insumos/US013_26057_MX_Returns%20Module_Registrar%20informaci%C3%B3n%20de%20la%20venta%20o%20subasta%20para%20avance%20a%20cierre%20%281%29.doc)<br>2. [US014_26057_MX_Returns Module_Registrar confirmación de la venta o subasta de las unidades (cierre de la solicitud).docx](c:/Element/elementIA/Insumos/Insumos_24Nov/US014_26057_MX_Returns%20Module_Registrar%20confirmaci%C3%B3n%20de%20la%20venta%20o%20subasta%20de%20las%20unidades%20%28cierre%20de%20la%20solicitud%29.docx) |
| **Artefactos Complementarios Contrastados** | 3. [US014_26057_MX_Returns Module_Consultar información de solicitud en estatus cerrada.mht](c:/Element/elementIA/Insumos/US014_26057_MX_Returns%20Module_Consultar%20informaci%C3%B3n%20de%20solicitud%20en%20estatus%20cerrada.mht)<br>4. [US014_26057_MX_Returns Module_Registrar confirmación de la venta o subasta de las unidades (cierre de la solicitud).md](c:/Element/elementIA/Entregables/US014_26057_MX_Returns%20Module_Registrar%20confirmaci%C3%B3n%20de%20la%20venta%20o%20subasta%20de%20las%20unidades%20%28cierre%20de%20la%20solicitud%29.md) |
| **Insumos de Contraste y Referencia** | 1. [Backlog definitivo Remarketing (14).xlsx](c:/Element/elementIA/Insumos/Backlog%20definitivo%20Remarketing%20%2814%29.xlsx) (Filas 17 y 18 de la hoja *Historias de usuario*; Requerimientos R08 y R09)<br>2. [Flujo Ejecutivo_v15_3.html](c:/Element/elementIA/Insumos/Flujo%20Ejecutivo_v15_3.html) (Prototipo interactivo consensuado de alta fidelidad) |
| **Autores de los Documentos Fuentes** | Santos Guerra, María Beatriz (US013.doc y US014.mht) / Flores González, Rosario Ynuen (Modificaciones US014.mht) |
| **Aprobador Registrado (fuente)** | Anton, Alfonso Etian (Fecha de aprobación pendiente en ambos documentos) |
| **Versión Evaluada** | DOC v1.0 (US013 modif. 01/12/2026) / DOCX preliminar (US014 en Insumos_24Nov) y MHT v1.0 (US014 en Insumos modif. 02/12/2026) |
| **Fecha de Evaluación** | 1 de diciembre de 2026 |
| **Rol Evaluador** | Revisor de Análisis Funcional / User Story Analyst (Copilot SDK) |
| **Marco de Referencia** | [SKILL.md](c:/Element/elementIA/.github/skills/user-story-analyst/SKILL.md), [PEP1-UserStoryTemplate.md](c:/Element/elementIA/.github/skills/user-story-analyst/assets/PEP1-UserStoryTemplate.md), Criterios INVEST, Patrón Gherkin BDD |

---

## 1. Resumen Ejecutivo y Dictamen Global

**DICTAMEN: NO APROBADO / REQUIERE REINGENIERÍA Y ALINEACIÓN FUNCIONAL ANTES DE PASE A DISEÑO DE DETALLE Y DESARROLLO**

La revisión cruzada de las historias de usuario [US013](c:/Element/elementIA/Insumos/US013_26057_MX_Returns%20Module_Registrar%20informaci%C3%B3n%20de%20la%20venta%20o%20subasta%20para%20avance%20a%20cierre%20%281%29.doc) y [US014](c:/Element/elementIA/Insumos/Insumos_24Nov/US014_26057_MX_Returns%20Module_Registrar%20confirmaci%C3%B3n%20de%20la%20venta%20o%20subasta%20de%20las%20unidades%20%28cierre%20de%20la%20solicitud%29.docx), contrastadas contra el [Backlog definitivo Remarketing (14).xlsx](c:/Element/elementIA/Insumos/Backlog%20definitivo%20Remarketing%20%2814%29.xlsx) y el prototipo interactivo [Flujo Ejecutivo_v15_3.html](c:/Element/elementIA/Insumos/Flujo%20Ejecutivo_v15_3.html), determinó que **ninguna de las dos historias puede ser aprobada en su estado actual**. 

Existen deficiencias de integridad documental, colisiones de alcance, asimetrías de negocio y huecos arquitectónicos críticos que imposibilitan su construcción e implementación técnica ordenada:

1. **Estado Inconcluso y Crítico del Artefacto US014 en `Insumos_24Nov`:** El archivo [US014...docx](c:/Element/elementIA/Insumos/Insumos_24Nov/US014_26057_MX_Returns%20Module_Registrar%20confirmaci%C3%B3n%20de%20la%20venta%20o%20subasta%20de%20las%20unidades%20%28cierre%20de%20la%20solicitud%29.docx) es un cascarón vacío de apenas dos renglones (*"Una vez confirmado se hace pasa al estado de cierre"*) y dos imágenes pegadas. Carece de criterios de aceptación, reglas de negocio, roles y especificación técnica. Aunque existe una versión redactada en formato MHT en [US014...mht](c:/Element/elementIA/Insumos/US014_26057_MX_Returns%20Module_Consultar%20informaci%C3%B3n%20de%20solicitud%20en%20estatus%20cerrada.mht), esta redefine unilateralmente el título y alcance a *"Consultar información de solicitud en estatus cerrada"*, divorciándose del Backlog Definitivo.
2. **Conflicto y Canibalización de Alcance entre US013 y US014:** El [Backlog definitivo Remarketing (14).xlsx](c:/Element/elementIA/Insumos/Backlog%20definitivo%20Remarketing%20%2814%29.xlsx) define una separación clara en dos tiempos:
   - **HU 13 (Fila 17):** Registro del paso a venta o subasta (fecha, hora, tipo) y transición al estatus transitorio *"En Proceso de Venta o Subasta"*.
   - **HU 14 (Fila 18):** Registrar datos del pago, confirmar la venta/subasta y ejecutar el cierre formal de la solicitud.
   Sin embargo, el documento [US013.doc](c:/Element/elementIA/Insumos/US013_26057_MX_Returns%20Module_Registrar%20informaci%C3%B3n%20de%20la%20venta%20o%20subasta%20para%20avance%20a%20cierre%20%281%29.doc) absorbió la captura del monto de pago, el checkbox *"autorizo el envío para cerrar la solicitud"*, el botón *"Confirmar y cerrar"* y el mensaje toast *"Solicitud cerrada"*, dejando a US014 como una mera vista pasiva de consulta post-cierre. Se requiere dictaminar si el MVP adopta el flujo colapsado en 1 paso del prototipo V15.3 o si respeta el flujo de 2 pasos del Backlog.
3. **Roto Funcional en la Rama «Subasta» en US013:** A pesar de titularse "Venta o Subasta", en [US013.doc](c:/Element/elementIA/Insumos/US013_26057_MX_Returns%20Module_Registrar%20informaci%C3%B3n%20de%20la%20venta%20o%20subasta%20para%20avance%20a%20cierre%20%281%29.doc) el criterio CA01, las reglas de obligatoriedad (RN07) y la auditoría (RN08) **únicamente modelan y exigen campos de Venta directa** (`Cliente comprador*` y `Monto de venta en pesos mexicanos*`). No se especifica la selección de casas subastadoras desde catálogo (`Morton Autos y Camiones`, `Subastas Ventura`) ni se contempla qué ocurre con el monto de venta cuando la unidad entra a subasta (donde el precio final se desconoce hasta el remate).
4. **Confusión Conceptual de Actores («Proveedor comprador»):** La regla RN05 de US013 mezcla erróneamente dos figuras comerciales distintas bajo el término inexistente *"Proveedor comprador"*: 
   - En **Venta**: El comprador es un cliente (persona física o moral) que adquiere la unidad.
   - En **Subasta**: Es un proveedor comisionista de servicio de subasta (casa de subastas).
5. **Auto-Validación Documental Fraudulenta en US013 (CA05):** El criterio CA05 establece que al hacer clic en «Confirmar y cerrar», el sistema automáticamente *«Cambia el estatus de tipo documental Comprobante de Venta o Subasta a 'Validado'»*. Esto anula el control humano de Element exigido en el prototipo [Flujo Ejecutivo_v15_3.html](c:/Element/elementIA/Insumos/Flujo%20Ejecutivo_v15_3.html), donde se requiere expresamente que un ejecutivo valide la evidencia contable antes de permitir el cierre (`closeOk`).
6. **Deficiencia en la Exportación PDF (US014):** El Backlog Definitivo exige generar un archivo PDF estructurado cuyo nombre contenga la fecha y hora de creación (`Solicitud_[Folio]_[YYYYMMDD_HHMMSS].pdf`), aplicable transversalmente a todas las etapas. El documento [US014.mht](c:/Element/elementIA/Insumos/US014_26057_MX_Returns%20Module_Consultar%20informaci%C3%B3n%20de%20solicitud%20en%20estatus%20cerrada.mht) degrada este requisito técnico a invocar la función de impresión nativa del navegador web (`window.print()`), lo cual no garantiza maquetación institucional, campos ejecutivos ni nomenclatura del archivo.
7. **Inconsistencias Editoriales y Vicios de Copy-Paste:**
   - US013 hereda en CA05 el prefijo `CA05_US007_...` (de US007 Programar recolección) y en CA06 el prefijo `CA06_US014_...`.
   - Ambos documentos conservan cabeceras y propiedades OLE de Word de `US001_26057_MX_Returns Module_Consultar listado de solicitudes devolución de unidades`.
   - Se mantienen estimaciones vacías (*"Por definer"*, *"Por definir"*) a pesar de que el Backlog Definitivo ya aprobó **8 Story Points (M)** para cada historia.

---

## 2. Hechos Confirmados, Ambigüedades y Propuestas

| Clasificación | Elemento / Tema | Evidencia en Fuentes |
| :--- | :--- | :--- |
| **Confirmado** | **Secuencia de Etapas:** La etapa «Venta o Subasta» corresponde al Paso 6 de la solicitud, y el «Cierre» representa la etapa terminal (Paso 7 del stepper / Estado Cerrado). | [Backlog definitivo Remarketing (14).xlsx](c:/Element/elementIA/Insumos/Backlog%20definitivo%20Remarketing%20%2814%29.xlsx) Fila 17 y 18; [Flujo Ejecutivo_v15_3.html](c:/Element/elementIA/Insumos/Flujo%20Ejecutivo_v15_3.html) línea 982. |
| **Confirmado** | **Prerrequisito Obligatorio:** No se puede registrar la venta o subasta sin que la Orden de Trabajo (OT) de baja de placas esté formalmente en estatus «Cerrada». | Prototipo V15.3 (`platesOk = colClosed && otSame`); US013 CA01; US012 CA04. |
| **Confirmado** | **Alternativas Comerciales:** Los canales de salida son mutuamente excluyentes: «Venta» o «Subasta». | Prototipo V15.3 (`saleModes: ['Venta', 'Subasta']`); US013 RNF01, CA01; Backlog ID 13. |
| **Confirmado** | **Datos Requeridos para Venta:** Se capturan Fecha de inicio, Fecha de fin, Cliente comprador y Monto en MXN (> 0). | Prototipo V15.3 (`sd.start, sd.end, sd.buyer, sd.amount`); US013 CA01, RN02, RN03, RN04. |
| **Confirmado** | **Declaración de Conformidad:** Se requiere marcar una casilla expresa de autorización antes de habilitar el avance a cierre. | Prototipo V15.3 (`closeConfirmed`); US013 CA04; US014 DOCX imagen 1. |
| **Confirmado** | **Gobierno Post-Cierre:** Al cerrar, la solicitud queda 100% inmutable (solo lectura), se bloquea la subida/eliminación de documentos y solo se permite la descarga de documentos preexistentes. | Backlog ID 14; US014 MHT CA03, CA04; Prototipo V15.3 (`showClosed`). |
| **Confirmado** | **Estimación Oficial del Backlog:** Ambas historias (ID 13 e ID 14) están estimadas en **8 Story Points** cada una (Tamaño M, Mediano). | Backlog Definitivo hoja *Historias de usuario*, columnas 27 y 28 (Fila 17 y 18). |
| **Contradicción Fuente** | **Momento del Cierre (1 paso vs 2 pasos):** El Backlog ID 13 mueve la solicitud a *"En Proceso de Venta o Subasta"* y el ID 14 registra pago y cierra. En el prototipo V15.3 y en US013.doc, la acción "Confirmar y cerrar" cierra la solicitud inmediatamente en el paso 6. | Backlog ID 13 y 14 vs Prototipo V15.3 (`advanceFrom(step === 6 ? 8 : step + 1)`) vs US013 CA05. |
| **Contradicción Fuente** | **Especificación de Subasta:** El prototipo V15.3 modela catálogo de subastas (`Morton Autos y Camiones`, `Subastas Ventura`) y monto por definir; US013.doc solo modela campos obligatorios para Venta (RN07) y exige monto numérico > 0 para todo (RN04). | US013 CA01, RN04, RN07 vs Prototipo V15.3 (`panel.saleProviders`, `AUCTIONS`). |
| **Contradicción Fuente** | **Validación Documental:** US013 CA05 autovalida el documento a «Validado» al pulsar el botón; el prototipo V15.3 y US014 exigen que Element valide el documento manualmente antes de habilitar el botón (`closeOk`). | US013 CA05 vs Prototipo V15.3 (`panel.closePending`, `hasClosePending`, `proofNote`). |
| **Contradicción Fuente** | **Mecanismo de Exportación PDF:** Backlog ID 14 pide archivo PDF con fecha y hora en el nombre; US014 MHT CA02 y RNF01 describe usar el diálogo de impresión del navegador (`window.print()`). | Backlog Fila 18 Criterios vs US014 MHT CA02, RNF01. |
| **Contradicción Fuente** | **Estado del Insumo US014:** El archivo oficial en `Insumos_24Nov` es un cascarón vacío sin texto; el archivo en `Insumos` es un MHT completo pero con título modificado (*"Consultar información de solicitud en estatus cerrada"*). | [US014...docx](c:/Element/elementIA/Insumos/Insumos_24Nov/US014_26057_MX_Returns%20Module_Registrar%20confirmaci%C3%B3n%20de%20la%20venta%20o%20subasta%20de%20las%20unidades%20%28cierre%20de%20la%20solicitud%29.docx) vs [US014...mht](c:/Element/elementIA/Insumos/US014_26057_MX_Returns%20Module_Consultar%20informaci%C3%B3n%20de%20solicitud%20en%20estatus%20cerrada.mht). |
| **Pendiente** | **Confidencialidad del Monto de Venta en Pantalla de Cierre:** En V15.3 el monto solo se muestra si el usuario es Ejecutivo Element (`isExec`), ocultándolo al cliente. Esto no está regulado en US014. | Prototipo V15.3 línea 1427 vs US014 MHT RN01. |
| **Pendiente** | **Días Hábiles en Fin de Proceso:** RN03 exige día hábil para la fecha de fin, bloqueando subastas concluidas en fin de semana. | US013 RN03 vs Operación real de casas subastadoras. |
| **Propuesta Prototipo** | **Diseño To-Be V15.3:** Stepper con 7 círculos visuales, tarjeta de trabajo Etapa 6 con radio-buttons, validadores interactivos, resumen ejecutivo post-cierre en 3 tarjetas («UNIDAD», «BAJA DE PLACAS», «VENTA O SUBASTA») y banner verde de proceso completado. | [Flujo Ejecutivo_v15_3.html](c:/Element/elementIA/Insumos/Flujo%20Ejecutivo_v15_3.html) líneas 122-149 y 430-580. |

---

## 3. Matriz Exhaustiva de Huecos Funcionales y Defectos

| ID | Severidad | Artefacto(s) Afectado(s) | Evidencia e Impacto | Acción Requerida |
| :--- | :--- | :--- | :--- | :--- |
| **G01** | **Bloqueante** | **US014 (DOCX en Insumos_24Nov)** | **Insumo formal vacío e inservible para desarrollo:** El archivo [US014...docx](c:/Element/elementIA/Insumos/Insumos_24Nov/US014_26057_MX_Returns%20Module_Registrar%20confirmaci%C3%B3n%20de%20la%20venta%20o%20subasta%20de%20las%20unidades%20%28cierre%20de%20la%20solicitud%29.docx) solo contiene 2 líneas de texto y 2 capturas de pantalla. No define reglas, criterios, validaciones ni manejo de errores. No se puede construir software a partir de este artefacto. | Sustituir formalmente el DOCX de `Insumos_24Nov` por la versión estructurada basada en [US014...md](c:/Element/elementIA/Entregables/US014_26057_MX_Returns%20Module_Registrar%20confirmaci%C3%B3n%20de%20la%20venta%20o%20subasta%20de%20las%20unidades%20%28cierre%20de%20la%20solicitud%29.md) y [US014...mht](c:/Element/elementIA/Insumos/US014_26057_MX_Returns%20Module_Consultar%20informaci%C3%B3n%20de%20solicitud%20en%20estatus%20cerrada.mht), homologando título y alcance con el Backlog Definitivo. |
| **G02** | **Bloqueante** | **US013 vs US014 vs Backlog** | **Traslape y conflicto de alcance sobre el Cierre de Solicitud:** El Backlog divide la operación en dos historias (HU 13 inicia el proceso y mueve a "En proceso de venta/subasta"; HU 14 registra pago y cierra). En cambio, US013.doc implementó el botón *"Confirmar y cerrar"* y el toast *"Solicitud cerrada"*, desvirtuando el alcance de US014. | Negocio y Arquitectura deben definir formalmente: ¿El cierre ocurre en US013 en un solo paso (como modela V15.3), quedando US014 como la vista post-cierre/PDF; o se mantendrán dos transacciones separadas en el sistema? |
| **G03** | **Bloqueante** | **US013 (CA01, RN04, RN07)** | **Roto funcional total en la rama «Subasta»:** En US013, CA01 y RN07 solo exigen `Cliente comprador` y `Monto de venta`. Si el usuario elige "Subasta", no existen campos definidos para la casa de subastas ni se contempla que el monto de adjudicación no se conoce al enviar a remate. RN04 exige obligatoriamente monto > 0, lo que bloquea el registro de una subasta en proceso. | Rediseñar CA01 y RN07 con comportamiento condicional estricto: para Venta (Cliente comprador texto libre + Monto > 0); para Subasta (Proveedor de subasta dropdown desde catálogo de subastadoras autorizadas + Monto opcional/por definir). |
| **G04** | **Crítico** | **US013 (RN05)** | **Confusión conceptual en catálogo («Proveedor comprador»):** RN05 titula *«Catálogo de Proveedores de Venta o Subasta»* pero el texto dice *«El campo Proveedor comprador es de selección obligatoria»*. "Proveedor comprador" es una contradicción en términos: el cliente que compra no es un proveedor, y la subastadora no compra el vehículo. | Eliminar el concepto "Proveedor comprador". Separar en dos campos: 1) `Cliente comprador`: campo alfanumérico libre para Venta; 2) `Proveedor de subasta`: lista desplegable de subastadoras autorizadas (`Morton Autos y Camiones`, `Subastas Ventura`) para Subasta. |
| **G05** | **Crítico** | **US013 (CA05)** | **Auto-validación documental fraudulenta que elude la revisión humana:** CA05 indica que al pulsar "Confirmar y cerrar", el sistema *«Cambia el estatus de tipo documental Comprobante de Venta o Subasta a 'Validado'»*. En V15.3 y US014, el sistema exige que Element valide el documento previamente en la sección documental (`closeOk`) para poder habilitar el botón de cierre. | Corregir CA05 de US013: el sistema NO debe autovalidar el comprobante. Debe verificar como condición de habilitación que el comprobante haya sido validado previamente por un Ejecutivo en el expediente. |
| **G06** | **Crítico** | **US014 (MHT CA02, RN02, RNF01)** | **Degradación técnica de la Exportación PDF a `window.print()`:** El Backlog exige un archivo PDF estructurado con fecha y hora de creación en el nombre del archivo. El MHT de US014 delega la exportación al diálogo nativo de impresión del navegador, lo que produce salidas no estandarizadas, sin membrete formal y con nombres de archivo aleatorios. | Redactar el criterio de exportación PDF como un servicio de generación de documento estructurado (backend o librería cliente) que compile las secciones de la solicitud y descargue un archivo nombrado formalmente: `Solicitud_[Folio]_[YYYYMMDD_HHMMSS].pdf`. |
| **G07** | **Alto** | **US013 (RN02, RN03)** | **Inflexibilidad operativa en fechas (bloqueo de operaciones en fin de semana):** RN03 exige que la fecha de fin del proceso *«corresponda a un día hábil»*. Las subastas comerciales y ventas digitales (ej. Morton, Kavak) suelen cerrar en sábados o domingos. Forzar días hábiles impedirá asentar la fecha legal real de la operación. | Flexibilizar RN03: Permitir que la Fecha de Fin sea cualquier fecha calendario (incluyendo sábados y domingos) siempre que sea igual o posterior a la Fecha de Inicio y menor o igual a la fecha actual. Ajustar RN02 para permitir inicio el mismo día de cierre de OT. |
| **G08** | **Alto** | **US014 (MHT RN01 vs V15.3)** | **Omisión de confidencialidad en el Monto de Venta en la vista de Cierre:** En el prototipo V15.3 (línea 1427), el Monto en la tarjeta «VENTA O SUBASTA» solo se muestra si el rol es Ejecutivo Element (`isExec`). En US014 MHT RN01 no se menciona esta restricción por rol, exponiendo el monto comercial a usuarios no autorizados (ej. Cliente). | Incorporar en RN01 de US014 la regla de visibilidad por rol: el campo «Monto» en la tarjeta de Venta o Subasta solo es visible para el Agente de EOL / Ejecutivo Element; para el rol Cliente debe omitirse o mostrarse como no disponible. |
| **G09** | **Alto** | **US013 y US014 (V15.3)** | **Ambigüedad en el Stepper (7 etapas vs 8 etapas):** El Backlog y los documentos mencionan 7 etapas del ciclo de vida. Sin embargo, en el prototipo V15.3 y en la imagen 2 de US014 aparece la etiqueta `ETAPA 8 DE 8 · CERRADA` debido a la indexación técnica interna (`ST_STEP.Cierre = 8`), mientras el stepper visual solo muestra 7 círculos. | Estandarizar la convención visual: La solicitud tiene **7 etapas operativas** (Paso 7: Cierre). Corregir la insignia en el diseño y en las HUs a: `ETAPA 7 DE 7 · CERRADA` o `PROCESO COMPLETADO · CERRADA`. |
| **G10** | **Alto** | **US013 y US014** | **Defectos severos de Copy-Paste en cabeceras y trazabilidad de criterios:** US013 contiene `CA05_US007_...` y `CA06_US014_...`. Ambos documentos conservan la cabecera OLE de `US001` (*"Consultar listado de solicitudes devolución de unidades"*). US013 tiene errata en el control de cambios (*"Santos, Beariz"*). | Limpiar todas las cabeceras heredadas, corregir la nomenclatura de criterios a `CA0X_US013_...` y `CA0X_US014_...`, y corregir las erratas tipográficas en los metadatos. |
| **G11** | **Medio** | **US014 (MHT CA05)** | **Falsa denominación de error ("Error de persistencia" para descarga):** En US014 MHT, CA05 se titula *"Tratamiento de errores y excepciones en la persistencia"*, pero su contenido describe una falla al momento de *descargar un archivo*. La descarga de un documento desde DMS no es una operación de persistencia. | Renombrar CA05 a: `CA05_US014_Tratamiento de errores en la descarga de archivos y generación de PDF`. |
| **G12** | **Medio** | **US013 y US014** | **Omisión de Story Points y Sprints oficiales:** Ambos documentos declaran estimación *"Por definer"* y Sprint *"Por definir"*, a pesar de que el Backlog Definitivo ya aprobó **8 Story Points (M)** para cada una. | Actualizar los metadatos de ambas historias con la estimación oficial del Backlog Definitivo: **8 Story Points (Tamaño M)**. |

---

## 4. Ambigüedades y Decisiones Bloqueantes de Negocio y Arquitectura

### A01 – Delimitación de Responsabilidad: ¿Flujo de Cierre en 1 Paso o en 2 Pasos?
* **Conflicto:** El [Backlog definitivo Remarketing (14).xlsx](c:/Element/elementIA/Insumos/Backlog%20definitivo%20Remarketing%20%2814%29.xlsx) planteó originalmente dos transacciones separadas en el tiempo:
  1. *HU 13:* Se registra que la unidad entra a venta o subasta y la solicitud pasa a *"En Proceso de Venta o Subasta"*.
  2. *HU 14:* Días o semanas después, al confirmarse el pago y la liquidación, se capturan los datos de pago y se pasa a *"Cerrado"*.
  Por el contrario, el prototipo [Flujo Ejecutivo_v15_3.html](c:/Element/elementIA/Insumos/Flujo%20Ejecutivo_v15_3.html) y el documento US013.doc colapsaron ambas acciones en una sola: en la Etapa 6 se captura el canal, las fechas, la contraparte, el monto y el comprobante, y un único botón («Confirmar y cerrar») culmina el proceso hacia Solicitud Cerrada.
* **Pregunta Bloqueante:** ¿El sistema debe soportar un estado intermedio persistido («En Proceso de Venta o Subasta») donde la unidad permanece abierta comercialmente antes del pago, o la Etapa 6 sólo se captura cuando la venta/subasta ya está finiquitada y lista para cierre inmediato?
* **Recomendación Técnica:** Formalizar el modelo del prototipo V15.3: la Etapa 6 captura la información completa del cierre comercial (incluyendo comprobante validado) y ejecuta la transición al estado final Cerrado en US013, mientras que US014 se establece como la historia de **Consulta Consolidada, Inmutabilidad, Gobierno Documental y Exportación en PDF** de la solicitud cerrada.

---

### A02 – Tratamiento del Monto y Comprobante en la Rama de Subasta
* **Conflicto:** En una venta directa se tiene un comprador y un precio pactado de contado (`Monto > 0` con `Comprobante de pago`). En una subasta, la unidad se asigna a una subastadora (`Morton`, `Ventura`), y el monto final de remate y la liquidación suelen determinarse posteriormente. En US013 RN04 se exige forzosamente un Monto numérico > 0 sin excepción.
* **Pregunta Bloqueante:** Si el canal seleccionado es «Subasta», ¿el monto de venta es obligatorio al momento del registro, o debe permitirse marcar como *"Por definir"* (tal como lo maneja el prototipo V15.3 en la línea 1162)? ¿Qué comprobante documental se exige para Subasta: el contrato de consignación o el acta de remate final?
* **Recomendación Técnica:** Si la solicitud solo se cierra cuando la unidad ya fue subastada y liquidada, el monto debe ser el valor neto de adjudicación y el comprobante debe ser la «Liquidación de subasta». Si se permite avanzar a cierre antes de la subasta, el monto debe ser opcional y el comprobante la «Constancia de asignación a subasta». Negocio debe definir el estándar operativo.

---

### A03 – Catálogo de Subastadoras vs Cliente Comprador
* **Conflicto:** US013 RN05 menciona un *"Catálogo de Proveedores de Venta o Subasta"*, pero en una venta directa los compradores son cientos de personas físicas o morales no catalogadas.
* **Pregunta Bloqueante:** ¿Existirá un catálogo centralizado de clientes compradores en Remarketing Tool o solo aplicará catálogo para las casas subastadoras autorizadas?
* **Recomendación Técnica:** Aplicar la arquitectura de V15.3:
  - **Canal Venta:** Campo de texto abierto para la Razón Social o Nombre del Cliente Comprador.
  - **Canal Subasta:** Menú desplegable obligatorio alimentado del catálogo de casas de subasta autorizadas por Element (`Morton Autos y Camiones`, `Subastas Ventura`, etc.).

---

### A04 – Arquitectura de la Exportación en PDF (US014)
* **Conflicto:** El criterio CA02 de US014 MHT señala que el sistema abre la ventana de impresión del navegador (`window.print()`). Esto viola el requerimiento del Backlog de descargar un PDF con nomenclatura estructurada conteniendo fecha y hora de creación (`Solicitud_[Folio]_[YYYYMMDD_HHMMSS].pdf`).
* **Pregunta Bloqueante:** ¿El PDF se generará como un reporte estructurado formal desde backend (ej. servicio Node/Java/Python) o mediante una librería frontend de renderizado a PDF (ej. jsPDF / html2pdf), garantizando la nomenclatura solicitada?
* **Recomendación Técnica:** Implementar un servicio de generación de PDF formal con plantilla institucional de Element que compile las secciones de la unidad, baja de placas, venta/subasta y bitácora, nombrando automáticamente el archivo con el patrón oficial del Backlog.

---

### A05 – Puerta de Enlace de Validación Documental para el Cierre
* **Conflicto:** US013 CA05 dice que el sistema cambia automáticamente el estatus del comprobante a "Validado" al dar clic en Confirmar y cerrar. En V15.3 existe la sección interactiva *«Validación para cierre»* que exige que Element revise y valide previamente cada documento adjunto.
* **Pregunta Bloqueante:** ¿El comprobante de venta o subasta requiere validación explícita previa por un Agente de EOL antes de habilitar el cierre, o la acción de cerrar valida implícitamente todos los documentos pendientes?
* **Recomendación Técnica:** Mantener la regla del prototipo V15.3 (`closeOk`): la acción de cierre no debe autovalidar archivos a ciegas. Si existen documentos en estatus "Por validar", el sistema debe requerir su validación explícita en el expediente antes de habilitar el botón "Confirmar y cerrar".

---

## 5. Análisis Comparativo Cruzado (Matriz de Cobertura y Trazabilidad)

| Requisito / Dimensión | Backlog Definitivo (14).xlsx | Flujo Ejecutivo v15.3 | US013.doc Evaluado | US014 Evaluado (DOCX / MHT) | Estatus de Alineación |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Paso de salida comercial (HU 13)** | Registrar fecha, hora, tipo (Venta/Subasta), obs. Estatus: "En Proceso de Venta o Subasta". | Radio buttons Venta/Subasta, Fechas, Proveedor, Monto, Comprobante y Checkbox. | Captura Venta/Subasta, Fechas, Proveedor comprador, Monto y Comprobante. | Excluido (declarado como fuera de alcance en US014). | **Parcial / Desalineado en estados:** US013 cierra directamente en vez de pasar a estado intermedio. |
| **Rama Venta Directa** | Cubierta conceptualmente. | Captura de comprador (texto libre) y monto formateado en MXN. | Captura de Cliente comprador y Monto > 0. | Presenta resumen en tarjeta «VENTA O SUBASTA». | **Alineado.** |
| **Rama Subasta** | Cubierta conceptualmente. | Desplegable de subastadoras (`AUCTIONS`), monto por definir. | **No modelada en CA01 ni RN07.** Exige monto > 0 para todo. | Presenta resumen de subasta en tarjeta 3. | **Crítico / Roto en US013.** |
| **Cierre de Solicitud (HU 14)** | Registrar datos del pago y cerrar la solicitud. Estatus: Cerrado. | Botón "Confirmar y cerrar", toast "Solicitud cerrada", vista `showClosed`. | Ejecuta "Confirmar y cerrar", avanza a Cierre y toast "Solicitud cerrada". | DOCX vacío; MHT asume que la solicitud ya está cerrada y solo la consulta. | **Conflicto de Límite:** US013 ejecuta el cierre que el Backlog asignó a US014. |
| **Resumen Ejecutivo Consolidado** | Consulta detallada: Unidad, Baja de placas (OT), Venta/Subasta. | 3 tarjetas: UNIDAD, BAJA DE PLACAS, VENTA O SUBASTA. | Declarado fuera de alcance (se delega a US014). | MHT CA01 y RN01 reproducen fielmente las 3 tarjetas de V15.3. | **Alineado entre V15.3 y US014 MHT.** |
| **Inmutabilidad Post-Cierre** | Restringir modificación de la información. | Todos los campos de solo lectura (`read: true`, inputs bloqueados). | N/A (etapa activa). | MHT CA03 y RN03 bloquean edición en estatus Cerrado. | **Alineado.** |
| **Restricción Documental** | No subir documentos; solo permitir descargas previas. | Oculta botones subir/eliminar; mantiene botón descargar. | N/A (permite subir y eliminar en etapa 6). | MHT CA04, RN04, RN05 bloquean carga y permiten solo descarga. | **Alineado.** |
| **Descarga en PDF** | Descargar PDF con fecha y hora de creación en el nombre. | Botón de descarga en cabecera de la solicitud. | Declarado fuera de alcance. | MHT CA02 y RNF01 usan `window.print()` sin nombre estructurado. | **Desalineado técnicamente:** MHT degrada el requerimiento a impresión nativa. |
| **Estimación en Story Points** | 8 SP para HU 13 y 8 SP para HU 14 (Tamaño M). | N/A. | Indica *"Por definer"*. | DOCX vacío; MHT indica *"Por definir"*. | **Inconsistencia editorial:** No refleja los 8 SP del Backlog. |

---

## 6. Revisión Detallada por Historia de Usuario

### 6.1. Evaluación Detallada de US013

```text
ARTEFACTO: US013_26057_MX_Returns Module_Registrar información de la venta o subasta para avance a cierre (1).doc
ESTADO: NO APROBADO
```

* **Encabezado y Control de Cambios:**
  - *Hallazgo:* El documento conserva en sus metadatos internos y encabezado visual el texto de `US001_26057_MX_Returns Module_Consultar listado de solicitudes devolución de unidades`.
  - *Hallazgo:* Errata en el nombre de la autora en la tabla de control de cambios: *"Santos, Beariz"*.
  - *Hallazgo:* Estimación consignada como *"Por definer"*; debe ser **8 Story Points** según el Backlog Definitivo.
* **Criterio CA01 (Acceso a la etapa de Venta o Subasta):**
  - *Defecto Bloqueante:* Solo lista los campos de Venta (`Cliente comprador*`, `Monto de venta en pesos mexicanos*`). Si el usuario selecciona "Subasta", no se define ningún campo.
  - *Inconsistencia de Nomenclatura:* Menciona `Cliente comprador*`, pero en las reglas RN05, RN07 y RN08 lo llama `Proveedor comprador`.
* **Criterio CA02 (Carga de Comprobante):**
  - *Observación:* Menciona en el texto *"comprobante del pago"*, pero en el tipo documental lo llama *"Comprobante de Venta o Subasta"*. Se debe homologar la terminología.
* **Criterios CA03 y CA04 (Reglas de Habilitación de Cierre):**
  - *Defecto:* Dependen de RN07, la cual solo contempla datos obligatorios de Venta.
* **Criterio CA05 (Confirmación exitosa y transición):**
  - *Defecto Editorial:* Titulado erróneamente `CA05_US007_...` (herencia de US007).
  - *Defecto Funcional Crítico:* Auto-valida el documento a "Validado" sin intervención humana, saltándose el control de calidad documental de Element.
  - *Defecto de Alcance:* Envía el mensaje *"Solicitud cerrada"* y cambia el estatus a "Cierre", invadiendo el alcance de US014.
* **Criterio CA06 (Tratamiento de Errores):**
  - *Defecto Editorial:* Titulado erróneamente `CA06_US014_...` (herencia de US014).
  - *Omisión:* No especifica que los datos capturados en el formulario deben retenerse en pantalla tras el error transitorio de red o base de datos.
* **Reglas de Negocio (RN01 a RN09):**
  - *RN02 y RN03:* Exigir que la fecha de inicio sea estrictamente posterior al cierre de OT y que la fecha de fin sea estrictamente día hábil bloquea la operación real de fin de semana.
  - *RN04:* Monto obligatorio > 0 bloquea las subastas donde el monto no está definido al ingresar al canal.
  - *RN05:* Mezcla cliente con proveedor comisionista.
  - *RN07:* Titulado *"Datos obligatorios Venta"*; deja en el limbo a la Subasta.
  - *RN08:* Bitácora no contempla el registro de los datos propios de Subasta.

---

### 6.2. Evaluación Detallada de US014

```text
ARTEFACTO 1: Insumos_24Nov/US014_...docx  -> ESTADO: RECHAZADO / INCOMPLETO (Cascarón vacío)
ARTEFACTO 2: Insumos/US014_...mht        -> ESTADO: NO APROBADO (Requiere ajustes técnicos y alineación)
```

* **Evaluación del DOCX en `Insumos_24Nov`:**
  - El archivo contiene 2 párrafos y 2 imágenes. Carece de todo el contenido exigido por el estándar [PEP1-UserStoryTemplate.md](c:/Element/elementIA/.github/skills/user-story-analyst/assets/PEP1-UserStoryTemplate.md). No es evaluable como especificación técnica funcional.
* **Evaluación del MHT en `Insumos`:**
  - **Título y Resumen:** Modificó el título del Backlog a *"Consultar información de solicitud en estatus cerrada"*. Si bien refleja lo que hace la vista post-cierre, debe quedar formalmente consensuado con el Product Owner si el registro de datos de pago se formaliza en US013 o aquí.
  - **CA01 y RN01 (Consulta consolidada en 3 tarjetas):** Excelente alineación con el prototipo [Flujo Ejecutivo_v15_3.html](c:/Element/elementIA/Insumos/Flujo%20Ejecutivo_v15_3.html). Modela fielmente las tarjetas «UNIDAD», «BAJA DE PLACAS» y «VENTA O SUBASTA».
    - *Omisión:* Falta incorporar la restricción de visibilidad por rol para el campo «Monto» (solo visible para Ejecutivo Element).
  - **CA02, RN02 y RNF01 (Descarga en PDF):**
    - *Defecto Crítico:* Describe la invocación de `window.print()` del navegador web. No asegura el cumplimiento del Backlog respecto a la nomenclatura estandarizada: `Solicitud_[Folio]_[YYYYMMDD_HHMMSS].pdf` ni la consistencia visual del reporte.
  - **CA03, CA04, RN03, RN04, RN05 (Inmutabilidad y Restricciones Documentales):** Totalmente alineados con el Backlog Definitivo y el prototipo V15.3. El bloqueo de edición y la exclusividad de descarga están correctamente descritos.
  - **CA05 (Tratamiento de Errores):**
    - *Defecto Conceptual:* Se titula *"Tratamiento de errores y excepciones en la persistencia"*, pero valida la descarga de documentos adjuntos. Debe corregirse la denominación.
  - **Estimación:** Indica *"Por definir"*; debe actualizarse a **8 Story Points** conforme al Backlog Definitivo.

---

## 7. Plan de Acción y Recomendaciones Quirúrgicas

Para habilitar el diseño de detalle de interfaz (UI/UX) y la posterior construcción sin contratiempos por parte del equipo de desarrollo, se deben ejecutar las siguientes acciones correctivas:

### Para la Historia US013:
1. **Modelar la Rama Condicional de Subasta en CA01 y RN07:**
   - Si `Tipo == 'Venta'`: Captura `Cliente comprador` (texto libre, obligatorio), `Monto de venta en MXN` (numérico > 0, obligatorio) y `Comprobante de venta` (documento obligatorio).
   - Si `Tipo == 'Subasta'`: Captura `Proveedor de subasta` (selección obligatoria desde catálogo: `Morton Autos y Camiones`, `Subastas Ventura`, etc.), `Monto de subasta` (opcional / por definir) y `Comprobante de subasta` (documento obligatorio).
2. **Eliminar el Término Confuso «Proveedor comprador»:** Separar formalmente el cliente de venta directa de la casa subastadora.
3. **Eliminar la Auto-Validación Documental en CA05:** Establecer que la validación del documento es una pre-condición que debe realizarse en el expediente antes de pulsar «Confirmar y cerrar».
4. **Flexibilizar Reglas de Fechas (RN02 y RN03):** Permitir que la Fecha de Fin sea cualquier día calendario (incluyendo sábados y domingos) para acomodar subastas de fin de semana, y permitir fecha de inicio igual a la fecha de cierre de OT.
5. **Sanear la Trazabilidad y Metadatos:** Corregir los identificadores a `CA05_US013_...` y `CA06_US013_...`, eliminar menciones a US001 y US007, corregir la errata de *"Santos, Beatriz"* y fijar la estimación oficial en **8 Story Points**.

### Para la Historia US014:
1. **Descartar el DOCX Incompleto de `Insumos_24Nov`:** Formalizar la versión basada en el archivo [US014...md](c:/Element/elementIA/Entregables/US014_26057_MX_Returns%20Module_Registrar%20confirmaci%C3%B3n%20de%20la%20venta%20o%20subasta%20de%20las%20unidades%20%28cierre%20de%20la%20solicitud%29.md) como entregable oficial.
2. **Reemplazar la Impresión de Navegador (`window.print()`) por Generación Formal de PDF:** Especificar el servicio o componente de renderizado que descargará el PDF con el formato y nomenclatura obligatoria del Backlog: `Solicitud_[Folio]_[YYYYMMDD_HHMMSS].pdf`.
3. **Incorporar la Regla de Visibilidad del Monto:** Restringir la visualización del campo «Monto» en la tarjeta «VENTA O SUBASTA» exclusivamente al Agente de EOL / Ejecutivo Element.
4. **Alinear la Nomenclatura del Stepper:** Homologar la etiqueta a `ETAPA 7 DE 7 · CERRADA` / `PROCESO COMPLETADO` para resolver la inconsistencia con la etiqueta `ETAPA 8 DE 8` del prototipo técnico.
5. **Corregir el Título de CA05:** Cambiar a *"Tratamiento de errores en la descarga documental y exportación PDF"*.
6. **Fijar la Estimación Oficial:** Actualizar el metadato a **8 Story Points**.

---

### Dictamen de Cierre

| Aspecto Evaluado | US013 (Venta o Subasta) | US014 (Cierre de Solicitud) |
| :--- | :---: | :---: |
| **Cumplimiento de Plantilla Oficial (PEP1)** | Regular (metadatos residuales) | Fallido en DOCX / Bueno en MHT y MD |
| **Cobertura de Alcance del Backlog Definitivo** | Parcial (Roto en Subasta; colisión de cierre) | Parcial (Degradación de PDF a print) |
| **Alineación con Prototipo To-Be (Flujo V15.3)** | Parcial (Faltan validadores y catálogo subasta) | Alta (Coincide en tarjetas e inmutabilidad) |
| **Claridad y Factibilidad Técnica para Desarrollo** | **Bloqueada** (Requiere subsanar Subasta y límites) | **Bloqueada** (DOCX vacío / PDF no especificado) |
| **Veredicto Final del Revisor** | **NO APROBADO (Requiere Refinamiento)** | **NO APROBADO (Requiere Sustitución y Ajustes)** |
