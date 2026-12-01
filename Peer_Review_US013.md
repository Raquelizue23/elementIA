# Informe de Peer Review: US013 - Registrar información de la venta o subasta para avance a cierre

| Metadato | Detalle |
| :--- | :--- |
| **Proyecto** | PR-26057 MX Vehicle Returns Module (Remarketing Tool) |
| **Módulo** | Devoluciones / Etapa 6 - Venta o Subasta (Habilitación de Etapa 7 - Cierre) |
| **Artefacto Evaluado** | [US013_26057_MX_Returns Module_Registrar información de la venta o subasta para avance a cierre.doc](c:/Element/elementIA/Entregables/US013_26057_MX_Returns%20Module_Registrar%20informaci%C3%B3n%20de%20la%20venta%20o%20subasta%20para%20avance%20a%20cierre.doc) |
| **Historia Refinada Relacionada** | [US013_26057_MX_Returns Module_Registrar confirmación del paso de las unidades a venta o subasta.md](c:/Element/elementIA/Entregables/US013_26057_MX_Returns%20Module_Registrar%20confirmaci%C3%B3n%20del%20paso%20de%20las%20unidades%20a%20venta%20o%20subasta.md) |
| **Historia Siguiente (Cierre)** | [US014_26057_MX_Returns Module_Registrar confirmación de la venta o subasta de las unidades (cierre de la solicitud).md](c:/Element/elementIA/Entregables/US014_26057_MX_Returns%20Module_Registrar%20confirmaci%C3%B3n%20de%20la%20venta%20o%20subasta%20de%20las%20unidades%20%28cierre%20de%20la%20solicitud%29.md) |
| **Insumos de Contraste** | [Backlog definitivo Remarketing (14).xlsx](c:/Element/elementIA/Insumos/Backlog%20definitivo%20Remarketing%20%2814%29.xlsx), [Flujo Ejecutivo_v13_1.html](c:/Element/elementIA/Insumos/Flujo%20Ejecutivo_v13_1.html), [Peer_Review_US012.md](c:/Element/elementIA/Peer_Review_US012.md) |
| **Autor de la Fuente** | Santos, Beatriz (con errata *"Santos, Beariz"* en Control de Cambios) |
| **Aprobado por (fuente)** | Anton, Alfonso Etian (Fecha de aprobación: pendiente / no especificada) |
| **Versión Evaluada** | DOC v1.0 (25/11/2026 / modificado 01/12/2026) |
| **Fecha de Evaluación** | 1 de diciembre de 2026 |
| **Rol Evaluador** | Revisor de Análisis / User Story Analyst |
| **Marco de Referencia** | [SKILL.md](c:/Element/elementIA/.github/skills/user-story-analyst/SKILL.md), [PEP1-UserStoryTemplate.md](c:/Element/elementIA/.github/skills/user-story-analyst/assets/PEP1-UserStoryTemplate.md), Criterios INVEST y Gherkin BDD |

---

## 1. Resumen Ejecutivo y Dictamen

**DICTAMEN: NO APROBADO / REQUIERE SUBSANAR HUECOS FUNCIONALES BLOQUEANTES, CORREGIR LA RAMA DE SUBASTA Y ALINEAR LÍMITES CON US014 ANTES DE PASE A DESARROLLO**

El artefacto [US013_26057_MX_Returns Module_Registrar información de la venta o subasta para avance a cierre.doc](c:/Element/elementIA/Entregables/US013_26057_MX_Returns%20Module_Registrar%20informaci%C3%B3n%20de%20la%20venta%20o%20subasta%20para%20avance%20a%20cierre.doc) tiene como objetivo formalizar la captura de los datos de disposición comercial de la unidad devuelta (canal de venta directa o subasta) en la **Etapa 6 de 7** del módulo de devoluciones, asociar la evidencia documental correspondiente en DMS y habilitar el avance de la solicitud hacia la etapa final de cierre.

Sin embargo, tras una revisión técnica y funcional exhaustiva contrastando el documento Word con el prototipo funcional interactivo [Flujo Ejecutivo_v13_1.html](c:/Element/elementIA/Insumos/Flujo%20Ejecutivo_v13_1.html) y con el [Backlog definitivo Remarketing (14).xlsx](c:/Element/elementIA/Insumos/Backlog%20definitivo%20Remarketing%20%2814%29.xlsx), se identificaron inconsistencias de fondo, omisiones de ramas de negocio críticas, traslapes de límites con US014 y vicios formales de redacción que impiden considerarla lista para desarrollo:

1. **Roto funcional total en la rama «Subasta» (Especificación incompleta y asimétrica):** Aunque el título, descripción y RNF01 declaran que el usuario puede elegir entre «Venta» o «Subasta», **el criterio CA01, las reglas de obligatoriedad (RN07) y la bitácora (RN08) solo especifican y validan los campos de «Venta»** (`Cliente comprador*` y `Monto de venta en pesos mexicanos*`). Los campos específicos de subasta mostrados en el prototipo (`Proveedor de subasta*` mediante catálogo de subastadoras y monto en estado `Por definir`) no están modelados en los criterios de aceptación. Una implementación estricta del DOCX haría imposible capturar o validar una subasta.
2. **Confusión conceptual de Catálogo vs. Texto Libre (RN05 vs. Prototipo):** La regla RN05 introduce un concepto híbrido confuso denominado *«Proveedor comprador»* que supuestamente se obtiene dinámicamente de un catálogo. En el prototipo interactivo V13.1 existen dos conceptos claramente separados:
   - En **Venta**: se captura `Cliente comprador` como campo de texto libre (`placeholder="Nombre o razón social"`).
   - En **Subasta**: se selecciona `Proveedor de subasta` desde un menú desplegable con subastadoras autorizadas (`Morton Autos y Camiones`, `Subastas Ventura`).
   Al fusionar ambos en un inexistente "Proveedor comprador", la historia pierde rigor y desorienta al equipo de frontend/backend.
3. **Traslape y conflicto de alcance con US014 (¿Avance a Cierre vs. Cierre Efectivo de Solicitud?):** La historia se titula *"Registrar información de la venta o subasta para avance a cierre"* y en su sección *Fuera de Alcance* excluye el resumen del cierre indicando que estará en su correspondiente historia (US014). No obstante, en CA04 y CA05 implementa el checkbox *"autorizo el envío para cerrar la solicitud"*, el botón de acción *"Confirmar y cerrar"* y emite el mensaje flash *"Solicitud cerrada"*. Esto duplica o canibaliza el alcance de [US014](c:/Element/elementIA/Entregables/US014_26057_MX_Returns%20Module_Registrar%20confirmaci%C3%B3n%20de%20la%20venta%20o%20subasta%20de%20las%20unidades%20%28cierre%20de%20la%20solicitud%29.md) (Backlog fila 18 / ID 14), que es la encargada formal de registrar los datos del pago y cerrar la solicitud.
4. **Discrepancia en Tipología Documental (Tipo genérico plano vs. Tipos dinámicos en V13.1):** El DOC define un único tipo documental estático: `Comprobante de Venta o Subasta` (e incluye residuos de texto en CA02 que dicen *"comprobante del pago"*). En el prototipo V13.1, la tipología documental se adapta estrictamente a la alternativa elegida:
   - Para Venta: se exige `Comprobante de pago`.
   - Para Subasta: se exige `Comprobante de subasta`.
5. **Vulneración del Gatekeeper de Validación Documental (CA05 vs. Prototipo):** En CA05 se estipula que al hacer clic en «Confirmar y cerrar», el sistema *«Cambia el estatus de tipo documental Comprobante de Venta o Subasta a 'Validado'»*. Esto genera una auto-validación automática desatendida. En el prototipo V13.1 se aclara explícitamente: *«El documento se agregará al expediente y Element deberá validarlo antes de cerrar la solicitud»*, y existe una regla que bloquea el envío si los documentos requeridos no han sido validados (`closeOk`).
6. **Inflexibilidad operativa en fechas (RN02 y RN03):** La regla RN03 exige que la `Fecha de Fin del Proceso` *«corresponda a un día hábil»*. Esto no refleja la operación de subastas (ej. subastas en línea como Kavak o Morton que cierran en fines de semana). Forzar días hábiles en la fecha de adjudicación/fin bloqueará el registro de eventos reales.
7. **Defectos graves de Copy-Paste en trazabilidad de Criterios de Aceptación:**
   - CA05 fue titulado: `CA05_US007_26057_MX_Returns Module_Confirmación exitosa de Venta o subasta y transición de estatus` (¡Hereda código `US007`!).
   - CA06 fue titulado: `CA06_US014_26057_MX_Returns Module_Tratamiento de errores y excepciones en la persistencia` (¡Hereda código `US014`!).
   - El encabezado del archivo contiene texto residual de `US001` (*"Consultar listado de solicitudes devolución de unidades"*).
   - Control de Cambios tiene errata en el nombre de la autora (*"Santos, Beariz"*).
   - Sección *Diseños de pantallas* declara mockups vacíos, ignorando el diseño completo existente en V13.1.

---

## 2. Hechos Confirmados, Ambigüedades y Propuestas

| Clasificación | Elemento | Evidencia |
| :--- | :--- | :--- |
| **Confirmado (DOC, Prototipo y Backlog)** | La Etapa 6 de 7 corresponde al paso comercial de «Venta o Subasta» y requiere haber cerrado la OT de baja de placas previamente. | DOC CA01, RN02; Prototipo V13.1 (Paso 6); Backlog fila 17 (ID 13). |
| **Confirmado (DOC, Prototipo y Backlog)** | Las opciones de disposición comercial son mutuamente excluyentes: «Venta» o «Subasta». | DOC RNF01, CA01; Prototipo V13.1 (`saleModes = ['Venta', 'Subasta']`); Backlog fila 17. |
| **Confirmado (DOC y Prototipo)** | Para Venta se registran: Fecha de inicio, Fecha de fin, Cliente comprador y Monto de venta en MXN (positivo > 0). | DOC CA01, RN02, RN03, RN04; Prototipo V13.1 (`buyer`, `amount`, `start`, `end`). |
| **Confirmado (DOC y Prototipo)** | Se requiere la aceptación explícita de una declaración de conformidad antes de habilitar la acción de avance/cierre. | DOC CA04, RNF02; Prototipo V13.1 (`confirmed`). |
| **Confirmado (DOC y Prototipo)** | La carga y gestión de archivos reutiliza la capacidad documental de US010 en la sección «Documentos adjuntos». | DOC CA02, RN09, Fuera de Alcance; Prototipo V13.1 (Llamada a carga documental). |
| **Confirmado (DOC, Prototipo y Backlog)** | Toda confirmación genera un registro inmutable en la bitácora de auditoría con usuario, timestamp, estatus anterior y nuevo estatus. | DOC CA05, RN08; Prototipo V13.1 (`logAdd`); Backlog fila 17. |
| **Contradicción Fuente** | El DOC solo especifica campos y obligatoriedad para Venta (RN07); el prototipo V13.1 modela campos específicos para Subasta (`Proveedor de subasta` con dropdown y monto no requerido). | DOC CA01, RN07 vs. Prototipo V13.1 (`isSubasta`, `AUCTIONS`, `value: 'Por definir'`). |
| **Contradicción Fuente** | El DOC maneja un tipo documental único («Comprobante de Venta o Subasta»); el prototipo V13.1 exige dinámicamente «Comprobante de pago» para Venta y «Comprobante de subasta» para Subasta. | DOC RN01, RN06 vs. Prototipo V13.1 (`SALE_DOCS`, `saleDoc`). |
| **Contradicción Fuente** | El DOC autovalida el documento a «Validado» en CA05 al enviar; el prototipo V13.1 exige que Element valide el documento previamente (`closeOk`) para permitir el envío. | DOC CA05 vs. Prototipo V13.1 (`proofNote`, `closeOk`, `dvAll`). |
| **Contradicción Fuente** | El DOC titula "avance a cierre" y envía toast *"Solicitud cerrada"*; el Backlog ID 13 actualiza estatus a *"En Proceso de Venta o Subasta"*, reservando el cierre a US014 (ID 14). | DOC Título, CA05 vs. Backlog fila 17 (ID 13) vs. Backlog fila 18 (ID 14) / US014. |
| **Pendiente** | Definición de catálogo oficial de proveedores de subasta: si se alimenta desde base de datos de proveedores o lista fija configurable. | DOC RN05 vs. Prototipo V13.1 (`AUCTIONS = ['Morton Autos y Camiones', 'Subastas Ventura']`). |
| **Pendiente** | Confirmación de si la solicitud pasa a estatus intermedio («En proceso de venta o subasta» / «Cierre») o si se cierra formalmente en este paso. | Backlog ID 13 vs. DOC CA05 vs. US014. |
| **Propuesta Prototipo** | Interfaz con selector radio tipo card (`#00B4E1`), validación dinámica de fechas `end >= start`, formateador de moneda MXN con comas, chips de estado de documentos y tooltips de bloqueo. | [Flujo Ejecutivo_v13_1.html](c:/Element/elementIA/Insumos/Flujo%20Ejecutivo_v13_1.html) (Panel Etapa 6). |

---

## 3. Huecos Funcionales

| ID | Hueco / Severidad | Evidencia e Impacto | Acción Requerida |
| :--- | :--- | :--- | :--- |
| **G01 - Bloqueante** | **Ausencia total de especificación de campos y reglas para la opción «Subasta»** | En CA01, RN07 y RN08, el DOC solo lista campos de Venta (`Cliente comprador` y `Monto de venta`). No existe ningún criterio que defina qué campos se muestran cuando el usuario elige «Subasta». En el prototipo V13.1, Subasta muestra `Proveedor de subasta` (menú con `Morton Autos y Camiones` y `Subastas Ventura`) y el monto es no aplicable (`Por definir`). Sin esta especificación, los desarrolladores no pueden construir la UI ni los validadores para subastas. | Dividir CA01 en dos comportamientos condicionales (CA01.A Venta y CA01.B Subasta), crear una regla de negocio específica para datos obligatorios de Subasta (RN07.B) y ajustar la auditoría (RN08) para contemplar campos de subasta. |
| **G02 - Bloqueante** | **Confusión y traslape de responsabilidades entre US013 y US014 sobre el Cierre Formal** | El título del DOCX indica *"avance a cierre"*, sugiriendo que US013 deja la unidad lista para que US014 la cierre. Sin embargo, CA04 exige confirmar *"autorizo el envío para cerrar la solicitud"*, el botón se titula *"Confirmar y cerrar"* y CA05 envía el mensaje *"Solicitud cerrada"* y avanza el stepper a Cierre. En el Backlog, la HU 13 pasa a *"En Proceso de Venta o Subasta"*, y la HU 14 (US014) es la responsable de *"Registrar datos del pago y cerrar la solicitud"*. Si US013 cierra la solicitud, US014 queda desvirtuada o duplicada. | Alinear formalmente el límite: US013 captura los datos y el comprobante del canal comercial y transiciona la solicitud al estatus de etapa «Cierre» (Etapa 7), dejando para US014 la presentación consolidada post-cierre, bloqueo de edición y generación del PDF de cierre. Corregir el mensaje de toast de CA05 a: *"Datos de venta/subasta registrados; solicitud lista para cierre"* (o similar). |
| **G03 - Crítico** | **Discrepancia en tipología de evidencia documental (Genérico vs. Específico V13.1)** | El DOC establece un único tipo documental: `Comprobante de Venta o Subasta` (RN01, RN06) e incurre en un error en CA02 al hablar de *"comprobante del pago"*. En cambio, el prototipo interactivo V13.1 implementa tipología documental dinámica: si es Venta pide `Comprobante de pago`; si es Subasta pide `Comprobante de subasta` (`SALE_DOCS`). La tipología genérica enreda la clasificación en DMS y no permite diferenciar contablemente el soporte de pago directo frente al acta de remate/subasta. | Modificar RN01 y RN06 para adoptar los dos tipos documentales oficiales del prototipo: `Comprobante de pago` (para Venta) y `Comprobante de subasta` (para Subasta), actualizando CA01 y CA02 para que el tipo documental requerido cambie reactivamente según la selección. |
| **G04 - Crítico** | **Ambigüedad y contradicción conceptual en RN05 («Proveedor comprador»)** | RN05 titula *«Catálogo de Proveedores de Venta o Subasta»* pero en su redacción dice: *«El campo Proveedor comprador es de selección obligatoria y sus opciones deberán ser obtenidas dinámicamente del catálogo...»*. «Proveedor comprador» es un oxímoron que mezcla al Cliente comprador (persona física o moral que compra la unidad en venta directa) con el Proveedor de subasta (casa subastadora comisionista). En V13.1, Cliente comprador es texto libre y Proveedor de subasta es un catálogo. | Eliminar el término "Proveedor comprador". Reemplazar RN05 por dos definiciones claras: 1) `Cliente comprador`: campo alfanumérico libre (Nombre o Razón Social) para Venta; 2) `Proveedor de subasta`: campo de selección obligatoria desde el catálogo de subastadoras autorizadas para Subasta. |
| **G05 - Crítico** | **Auto-validación automática de documentos en CA05 que elude la revisión humana de Element** | CA05 estipula: *«Cambia el estatus de tipo documental Comprobante de Venta o Subasta a 'Validado'»*. Esto significa que el mismo archivo que el agente sube en CA02 en estatus "Pendiente" se auto-aprueba mágicamente al pulsar el botón. En el prototipo V13.1, la nota oficial dice: *«El documento se agregará al expediente y Element deberá validarlo antes de cerrar la solicitud»*, y existe una regla que exige validación previa (`closeOk`). La auto-validación de CA05 anula el control de calidad contable y legal de Element sobre los comprobantes de pago. | Definir si el rol de Agente de EOL tiene facultades de validación automática para este documento en específico, o si el flujo requiere que el documento sea validado en la sección documental antes de habilitar el botón «Confirmar y cerrar», tal como lo modela el prototipo (`closeOk`). |
| **G06 - Alto** | **Restricción inflexible de días hábiles en RN02 y RN03 que bloquea operaciones de fin de semana** | RN03 señala que la `Fecha de Fin del Proceso` debe *«corresponder a un día hábil»*. En la práctica comercial automotriz, los eventos de subasta y remates digitales (ej. plataformas Kavak, Morton, etc.) frecuentemente cierran en sábados o domingos. Exigir forzosamente un día hábil imposibilitará que el agente capture la fecha real de adjudicación. Además, RN02 exige que la fecha de inicio sea al menos 1 día hábil posterior a la baja de placas, impidiendo capturas el mismo día hábil en que se cerró la OT. | Flexibilizar RN03: La Fecha de Fin debe ser igual o posterior a la Fecha de Inicio y menor o igual a la fecha actual, permitiendo sábados y domingos si la subasta o venta concluyó en fin de semana. Ajustar RN02 para permitir inicio el mismo día de cierre de OT si la baja de placas ya está formalizada. |
| **G07 - Alto** | **Defectos graves de Copy-Paste en identificadores y encabezados de Criterios** | En el documento evaluado: CA05 tiene el título `CA05_US007_...` (remanente de US007 Confirmar proveedor/patio); CA06 tiene el título `CA06_US014_...` (remanente de US014); el tope del documento conserva la cabecera de `US001`; y el control de cambios indica *"Santos, Beariz"*. Estos errores denotan falta de revisión de calidad editorial y generan confusión en trazabilidad de pruebas automatizadas y en Jira. | Corregir la nomenclatura de todos los criterios al estándar del proyecto: `CA01_US013_...`, `CA02_US013_...`, `CA03_US013_...`, `CA04_US013_...`, `CA05_US013_...`, `CA06_US013_...`, y limpiar textos residuales de US001 y US007. |
| **G08 - Alto** | **Omisión total de mockups en la sección *Diseños de pantallas* a pesar de existir V13.1** | El DOCX declara etiquetas vacías (*"Mockup de pantalla principal"*, *"Mockup de vista de detalle"* sin imágenes ni enlaces). Existiendo el prototipo de alta fidelidad [Flujo Ejecutivo_v13_1.html](c:/Element/elementIA/Insumos/Flujo%20Ejecutivo_v13_1.html), la especificación desaprovecha el diseño To-Be consensuado (tarjetas de selección de modo, layout de inputs, llamada a comprobante, banners informativos y estados de validación). | Incrustar o referenciar formalmente en la sección de pantallas las capturas y especificaciones del prototipo V13.1 (Panel Etapa 6 de 7). |
| **G09 - Medio** | **Falta de especificación de preservación de estado/formulario ante error en CA06** | CA06 indica que ante error de base de datos se interrumpe la transacción y se muestra un mensaje genérico. No especifica si el formulario retiene los datos que el usuario ya capturó en pantalla (modo, fechas, cliente, monto) para evitar que el agente tenga que reingresarlos desde cero tras un error transitorio. | Añadir en CA06 que el sistema mantendrá los valores capturados en el formulario y los archivos cargados en DMS, permitiendo reintentar la acción sin pérdida de datos. |
| **G10 - Medio** | **Omisión de estimación y sprint asignados en el Backlog Definitivo** | El DOCX declara Estimación y Sprint como *«Por definer / Por definir»*. En el Backlog Definitivo (hoja *Historias de usuario*, fila 17, ID 13), la historia ya cuenta con tamaño **M (8 Story Points)**. Mantenerlo en blanco retrasa la planeación de capacidad. | Registrar la estimación oficial de 8 Story Points (Tamaño M) en los metadatos de la historia. |
| **G11 - Medio** | **Inconsistencia en la nomenclatura de estatus entre UI, BD y Bitácora** | CA05 menciona que actualiza el estatus operativo a *"Cierre"*, mientras que en RN08 bitácora registra la acción *"Venta de unidad o subasta de la unidad"*, el Backlog Definitivo habla de *"En Proceso de Venta o Subasta"*, y el toast dice *"Solicitud cerrada"*. Cuatro nombres distintos para el mismo hito. | Estandarizar una matriz única de estados: Estatus operativo de etapa: `Cierre` (o `En proceso de venta o subasta`); Estatus de solicitud: `En proceso`; Acción de bitácora: `Registro de Venta` o `Registro de Subasta`; Mensaje informativo en pantalla: `Información de Venta/Subasta registrada con éxito`. |

---

## 4. Ambigüedades y Decisiones que Bloquean

### A01 – Delimitación de Frontera entre US013 y US014: ¿Quién cierra formalmente la solicitud?
En el Backlog Definitivo y en el modelo de etapas:
- **HU 13 (US013):** Registra el paso/datos a venta o subasta y avanza hacia cierre.
- **HU 14 (US014):** Registra datos del pago, formaliza el cierre en estatus «Cerrado», bloquea modificaciones, restringe subida de documentos y habilita la descarga del PDF de cierre.
- **Conflicto en DOC US013:** La historia evaluada incorporó el botón «Confirmar y cerrar», la declaración de autorización de cierre y el toast de «Solicitud cerrada», dejando a US014 sin un propósito claro de acción.
- **Pregunta bloqueante:** ¿La acción del botón en US013 formaliza el cierre definitivo de la solicitud (dejándola en estatus «Cerrada»), o US013 transiciona a la Etapa 7 («Cierre») donde el usuario en US014 ejecuta la confirmación de cierre y descarga del PDF?
- **Opciones de decisión:**
  1. *Opción A (Recomendada y alineada con Prototipo V13.1):* US013 captura los datos comerciales, sube el comprobante y, al confirmar, avanza la solicitud a la **Etapa 7 de 7 («Cierre»)**. Al entrar a Etapa 7, la solicitud ya se visualiza como «Solicitud cerrada» (gobernada por US014 para la consulta ejecutiva, restricción de edición y descarga de PDF). El botón en US013 puede llamarse «Confirmar y avanzar a cierre» o «Confirmar y cerrar», pero el mensaje toast debe decir *«Información registrada correctamente»*.
  2. *Opción B (Fusión total US013 + US014):* Si US013 cierra la solicitud, fusionar el alcance de US014 dentro de US013, eliminando la duplicidad y definiendo una sola historia de 13 Story Points.
  3. *Opción C (Apego estricto a Backlog original ID 13):* US013 es únicamente el registro previo de envío a venta (cambia a «En proceso de venta o subasta») y US014 captura los datos comerciales finales y cierra. *(Nota: El prototipo V13.1 ya superó este esquema y consolidó la captura en Etapa 6).*

### A02 – Tipología Documental: ¿Un tipo genérico o tipos dinámicos por alternativa?
- En el DOC se declara `Comprobante de Venta o Subasta`.
- En el Prototipo V13.1 se declaran dos tipos específicos: `Comprobante de pago` (Venta) y `Comprobante de subasta` (Subasta).
- **Pregunta bloqueante:** ¿DMS y el módulo de devoluciones manejarán una sola categoría genérica de archivo o dos tipos documentales diferenciados según el modo seleccionado?
- **Opciones de decisión:**
  1. *Opción A (Recomendada - Tipos Dinámicos V13.1):* Configurar dos tipos en catálogo documental: `Comprobante de pago` y `Comprobante de subasta`. En la pantalla de Etapa 6 se muestra únicamente el tipo correspondiente a la opción activa (`saleDoc`).
  2. *Opción B (Tipo Único):* Mantener `Comprobante de Venta o Subasta` para simplificar la configuración de DMS, pero corrigiendo todas las menciones en CA01 y CA02 para no referirse a "comprobante de pago".

### A03 – Validación de Documentos: ¿Auto-validación inmediata o Gatekeeper de Element?
- CA05 auto-valida el documento subido a «Validado».
- El prototipo V13.1 indica que Element debe validarlo antes de cerrar (`closeOk`).
- **Pregunta bloqueante:** ¿El Agente de EOL tiene autorización para que el sistema valide automáticamente el comprobante en el momento en que pulsa «Confirmar y cerrar», o se requiere que un rol supervisor/analista valide el documento previamente en la bandeja de documentos adjuntos?
- **Opciones de decisión:**
  1. *Opción A (Auto-validación operativa para MVP):* Dado que el Agente de EOL es un usuario interno calificado de Element, al adjuntar el archivo y marcar el consentimiento bajo protesta de que la información es verídica, el sistema pasa el documento a «Validado» automáticamente en CA05 para agilizar el flujo.
  2. *Opción B (Segregación de funciones / Gatekeeper estricto):* El documento subido queda en «Pendiente». Un usuario con rol de validación documental debe aprobarlo en DMS antes de que se habilite el botón de confirmación en Etapa 6.

### A04 – Restricción de Fechas en Fin de Proceso (Días Hábiles vs. Fines de Semana)
- RN03 impone que la fecha de fin de proceso debe ser día hábil.
- **Pregunta bloqueante:** ¿Se rechazarán fechas de fin de subasta o venta que ocurran en sábado o domingo?
- **Opciones de decisión:**
  1. *Opción A (Recomendada):* Permitir que la fecha de fin sea cualquier día natural (incluyendo sábados y domingos) siempre que sea `>= fecha_inicio` y `<= fecha_actual`.
  2. *Opción B:* Mantener la restricción de días hábiles solo para la fecha de inicio, liberando la fecha de fin para cualquier día natural.

---

## 5. Hallazgos Específicos por Insumo de Contraste

### 5.1. Lo que implementa y define el Prototipo Funcional ([Flujo Ejecutivo_v13_1.html](c:/Element/elementIA/Insumos/Flujo%20Ejecutivo_v13_1.html))

Al desempaquetar y analizar el código fuente reactivo del componente `Detalle de Solicitud` en V13.1, se revelan las especificaciones exactas de diseño e interacción para la Etapa 6 («Venta o Subasta»):

1. **Estructura del Stepper y Fases:**
   - La etapa se titula: **«VENTA O SUBASTA»** (Etapa 6 en stepper; paso 6 de 7 o 6 de 8 según modo de visualización).
   - Constante de pasos: `ST_STEP = { 'Programación': 2, 'Entrega a patio': 3, 'Documentación': 4, 'Baja de placas': 5, 'Venta o Subasta': 6, 'Cierre': 8 }`.
   - Colores de chip en lista: `'Venta o Subasta': ['#C1DEED', '#0E7A55']`.
2. **Selector de Modalidad (Radio Cards):**
   - Selector visual interactivo:
     ```javascript
     saleModes: ['Venta', 'Subasta'].map(m => ({
       label: m,
       on: sd.mode === m ? 'true' : 'false',
       border: sd.mode === m ? '#00B4E1' : '#DCDCDE',
       bg: sd.mode === m ? '#F4FBFD' : '#FFFFFF',
       dot: sd.mode === m ? '#00B4E1' : '#A9AAAF'
     }))
     ```
   - No presenta inputs de detalle hasta que el usuario hace clic en «Venta» o «Subasta».
3. **Formulario Condicional por Modo:**
   - **Campos comunes:**
     - Fecha de inicio: `<input type="date" value="{{ panel.sale.start }}">`
     - Fecha de fin: `<input type="date" min="{{ panel.sale.start }}" value="{{ panel.sale.end }}">`
   - **Campos exclusivos de «Venta» (`panel.isVenta`):**
     - Cliente comprador: `<input type="text" placeholder="Nombre o razón social" value="{{ panel.sale.buyer }}">`
     - Monto de venta: `<input type="text" inputmode="numeric" placeholder="0" value="{{ panel.sale.amountLabel }}">` con prefijo `$`, sufijo `MXN` y formateo automático de millares.
   - **Campos exclusivos de «Subasta» (`panel.isSubasta`):**
     - Proveedor de subasta: `<select value="{{ panel.sale.provider }}">` con opciones del arreglo `AUCTIONS = ['Morton Autos y Camiones', 'Subastas Ventura']`.
     - **En Subasta NO hay campo de Monto**; internamente el prototipo almacena `value: 'Por definir'`.
4. **Comprobante Documental Dinámico (`saleDoc`):**
   - La regla documental establece:
     ```javascript
     const saleDoc = saleMode ? (saleMode === 'Venta' ? 'Comprobante de pago' : 'Comprobante de subasta') : null;
     const SALE_DOCS = ['Comprobante de pago', 'Comprobante de subasta'];
     ```
   - Si no se ha subido archivo, muestra el hint:
     *«Sube al menos un [comprobante de pago / comprobante de subasta] en Documentos adjuntos.»*
5. **Regla de Habilitación de la Acción:**
   - `saleOk` evalúa:
     ```javascript
     const saleOk = proofFiles.length > 0 &&
                    !!sd.start &&
                    !!sd.end &&
                    sd.end >= sd.start &&
                    (sd.mode === 'Venta' ? !!sd.buyer.trim() && Number(sd.amount) > 0 :
                     sd.mode === 'Subasta' ? !!sd.provider : false);
     ```
   - La condición de avance global exige:
     `allOk = saleOk && closeOk && confirmed`.
6. **Efecto de la Confirmación:**
   - Botón: `'Confirmar y cerrar'`.
   - Transacción:
     ```javascript
     const sale = sd.mode === 'Venta'
       ? { mode: 'Venta', where: sd.buyer.trim(), value: money(sd.amount), start: sd.start, end: sd.end }
       : { mode: 'Subasta', where: sd.provider, value: 'Por definir', start: sd.start, end: sd.end };
     this.upd(y => logAdd(y, 'Inicio de ' + sale.mode.toLowerCase(), fmt(sd.start) + ' · ' + sale.where));
     this.advanceFrom(cur, user[0], { sale });
     ```
   - Registra en bitácora `"Inicio de venta"` o `"Inicio de subasta"` con la fecha y el comprador/proveedor, y avanza la solicitud a la etapa de Cierre.

---

### 5.2. Lo que establece el Backlog Definitivo ([Backlog definitivo Remarketing (14).xlsx](c:/Element/elementIA/Insumos/Backlog%20definitivo%20Remarketing%20%2814%29.xlsx))

1. **Hoja *Historias de usuario* (Fila 17, ID 13):**
   - **Título:** *Registrar confirmación del paso de las unidades a venta o subasta*.
   - **Código:** `US013_26057_MX_Returns Module_Registrar confirmación del paso de las unidades a venta o subasta`.
   - **Rol:** *Agente de EOL*.
   - **Complejidad / Estimación:** Mediana (M) / **8 Story Points**.
   - **Criterios resumidos en Backlog:**
     - Registrar fecha y hora de envío a venta o subasta.
     - Tipo de disposición seleccionado (Venta o Subasta).
     - Observaciones (opcional).
     - Cambio de estatus de la solicitud a «En Proceso de Venta o Subasta».
     - Bitácora con usuario, timestamp, estatus anterior y nuevo estatus.
     - Mensaje de confirmación exitoso.
   - **Nota de consenso:** *«Sería un proceso parecido al de confirmar cuando ya está en patio»*.
2. **Hoja *Historias de usuario* (Fila 18, ID 14):**
   - **Título:** *Registrar confirmación de la venta o subasta de las unidades (cierre de la solicitud)*.
   - **Código:** `US014_26057_MX_Returns Module_Registrar confirmación de la venta o subasta de las unidades (cierre de la solicitud)`.
   - **Alcance explícito:** *«Registrar datos del pago y cerrar la solicitud»*.
   - **Complejidad / Estimación:** Mediana (M) / **8 Story Points** / Prioridad de usuario: **1**.
   - **Criterios resumidos en Backlog:** Presentación en estatus Cerrado, consulta detallada, descarga en PDF con fecha/hora en nombre, bloqueo de modificación e inmutabilidad documental (solo descargas permitidas).
3. **Hoja *Requerimientos funcionales* (Fila 11, R09):**
   - *«Salida/Cierre: registrar la fecha de venta o subasta y marcar el caso como cerrado, generando el reporte operativo de cierre.»*

**Conclusión del contraste con el Backlog:**
El Backlog Definitivo originalmente concebía dos historias separadas:
- La **HU 13** como un traspaso de estatus a canal comercial («En proceso de venta o subasta»).
- La **HU 14** como el registro comercial del pago y cierre formal («Cerrado»).
En la evolución del prototipo V13.1 y en el documento DOC evaluado, la captura comercial completa se trasladó a la **Etapa 6 (US013)**. Esto obliga a delimitar con total nitidez que US013 es la *captura y confirmación de la disposición comercial*, y US014 es la *formalización ejecutiva del cierre, consulta consolidada y candados de inmutabilidad*.

---

## 6. Evaluación contra la Plantilla Oficial PEP1

| Sección del Template | Estado | Observación y Brechas Identificadas |
| :--- | :--- | :--- |
| **Control de Cambios** | **Parcial** | Cuenta con versión 1.0 y fecha 25 Nov 2026. Sin embargo, tiene una errata en el autor (*"Santos, Beariz"*), el aprobador no tiene fecha de aprobación y el encabezado contiene basura editorial de `US001`. |
| **Historia de Usuario** | **Parcial** | Resumen y título bien perfilados conceptualmente. Deja Estimación como *"Por definer"* (con errata) y Sprint como *"Por definir"*, a pesar de que el Backlog Definitivo ya fija **8 Story Points (M)**. |
| **Descripción** | **Parcial** | Buena estructura Como/Quiero/Para, pero no explica la dualidad condicional de formularios entre Venta y Subasta. |
| **Roles Involucrados** | **Parcial** | Solo declara al «Agente de EOL». Debe declararse la interacción con el servicio de gestión documental DMS / US010 para la asociación de comprobantes. |
| **Criterios de Aceptación** | **NO APROBADO** | **Falla crítica:** Omite por completo los campos y validaciones de Subasta en CA01; CA05 tiene título erróneo `CA05_US007_...`; CA06 tiene título erróneo `CA06_US014_...`; CA05 auto-valida el documento sin revisión de Element; y el mensaje *"Solicitud cerrada"* choca con el rol de US014. |
| **Fuera de Alcance** | **Aprobado** | Delimita adecuadamente la exclusión de la consulta del resumen de cierre (US014), la administración general de archivos (US010) y la conciliación bancaria externa. |
| **Reglas de Negocio** | **NO APROBADO** | RN01 y RN06 fijan un tipo documental único genérico contrariando a V13.1; RN05 inventa *"Proveedor comprador"* confundiendo cliente libre con subastadora; RN07 titula *"Datos obligatorios Venta"* y no existe regla de obligatoriedad para Subasta; RN03 bloquea fines de semana para fin de proceso; RN08 bitácora asume monto obligatorio. |
| **Diseños de Pantallas** | **NO APROBADO** | Los mockups están vacíos (*"Mockup de pantalla principal"*, *"Mockup de vista de detalle"*) con leyenda N/A. No se aprovechó el diseño visual terminado del prototipo V13.1. |
| **Documento de Solución Técnica** | **NO APROBADO** | Contiene el placeholder genérico `[EnlaceAlDocumentoTécnico]`. |
| **Anexos / RNF** | **Aprobado** | RNF01 (Alternativas de salida Venta/Subasta) y RNF02 (Orden libre de captura) son adecuados y aportan claridad a la experiencia de usuario. |

---

## 7. Evaluación Criterios INVEST

| Criterio | Calificación | Justificación y Hallazgos |
| :--- | :--- | :--- |
| **Independent (Independiente)** | **Parcial** | Depende lógicamente de US012 (baja de placas cerrada) y de US010 (componente documental). Sin embargo, su traslape con US014 (ambas reclaman cerrar la solicitud) genera acoplamiento y confusión sobre dónde termina una y empieza la otra. |
| **Negotiable (Negociable)** | **Cumple** | Permite negociar los catálogos de subasta, la flexibilidad en fines de semana para fechas y el momento exacto de validación documental. |
| **Valuable (Valioso)** | **Cumple** | Aporta un valor de negocio crítico: registrar el destino legal y económico de la unidad devuelta (comprador, monto o subastadora adjudicada) y soportarlo con evidencia documental auditable. |
| **Estimable (Estimable)** | **No cumple** | En su redacción actual no es estimable: falta especificar los componentes de Subasta, aclarar si `Cliente comprador` es texto libre o catálogo, y definir si la tipología documental es única o múltiple en DMS. |
| **Small (Pequeña)** | **Cumple** | Con una estimación de 8 Story Points (M), su tamaño es manejable siempre y cuando se respete su frontera y no absorba las pantallas de resumen y PDF de US014. |
| **Testable (Verificable / Probable)**| **No cumple** | Imposible de probar en QA: no existen criterios de aceptación para la opción Subasta, no se definen los mensajes de error para montos inválidos en frontend, y los IDs de los criterios (US007/US014) corrompen los scripts de prueba. |

---

## 8. Propuesta de Refinamiento y Plan de Acción

Para transformar el artefacto [US013_26057_MX_Returns Module_Registrar información de la venta o subasta para avance a cierre.doc](c:/Element/elementIA/Entregables/US013_26057_MX_Returns%20Module_Registrar%20informaci%C3%B3n%20de%20la%20venta%20o%20subasta%20para%20avance%20a%20cierre.doc) en una especificación lista para desarrollo (Ready for Sprint), se presenta la reestructuración completa de Criterios de Aceptación y Reglas de Negocio:

### 8.1. Criterios de Aceptación Corregidos (Propuesta Gherkin BDD)

#### CA01 – Acceso a la Etapa y Despliegue Condicional por Modalidad
**Dado que** existe una solicitud en estatus activo cuya OT de baja de placas ha sido confirmada como «Cerrada» (Etapa 5 completada)  
**Cuando** el Agente de EOL consulta el detalle de la solicitud y se posiciona en la Etapa 6 («Venta o Subasta»)  
**Entonces** el sistema muestra en el stepper el paso 6 marcado como "En curso" (`ETAPA 6 DE 7 · EN CURSO`) con título *«Venta o Subasta»* y subtítulo descriptivo: *«Registra el tipo de salida de la unidad y sus datos, confirma la información y envía para cerrar la solicitud.»*  
**Y** despliega dos tarjetas selectoras excluyentes (radio buttons tipo card): **«Venta»** y **«Subasta»**, inicialmente sin selección  
**Y** mientras no se seleccione una opción, no muestra los campos de captura detallada y mantiene deshabilitada la acción *«Confirmar y cerrar»*.

---

#### CA02 – Captura de Alternativa «Venta»
**Dado que** el Agente de EOL seleccionó la opción **«Venta»**  
**Cuando** se despliega el formulario de venta  
**Entonces** el sistema presenta los siguientes campos obligatorios:
1. `Fecha de inicio del proceso *`: selector de fecha (`input type="date"`) [RN02].
2. `Fecha de fin del proceso *`: selector de fecha con límite mínimo igual a la fecha de inicio (`min = fecha_inicio`) [RN03].
3. `Cliente comprador *`: campo de texto libre alfanumérico (`placeholder="Nombre o razón social"`, máx. 150 caracteres) [RN05].
4. `Monto de venta en pesos mexicanos (MXN) *`: campo numérico con máscara de moneda (`$ [valor] MXN`), que exige un valor positivo mayor a cero [RN04].  
**Y** en la sección de *Documentos adjuntos* despliega el requerimiento obligatorio del tipo documental **«Comprobante de pago»** con indicación de que debe adjuntarse al menos un archivo válido [RN01, RN06].

---

#### CA03 – Captura de Alternativa «Subasta»
**Dado que** el Agente de EOL seleccionó la opción **«Subasta»**  
**Cuando** se despliega el formulario de subasta  
**Entonces** el sistema presenta los siguientes campos:
1. `Fecha de inicio del proceso *`: selector de fecha (`input type="date"`) [RN02].
2. `Fecha de fin del proceso *`: selector de fecha con límite mínimo igual a la fecha de inicio (`min = fecha_inicio`) [RN03].
3. `Proveedor de subasta *`: menú desplegable de selección única poblado con el catálogo de subastadoras autorizadas (`Morton Autos y Camiones`, `Subastas Ventura`, etc.) [RN05].  
**Y** no solicita ni hace obligatorio el campo de monto de venta (asignando internamente el valor informativo *"Por definir"* hasta la liquidación final)  
**Y** en la sección de *Documentos adjuntos* despliega el requerimiento obligatorio del tipo documental **«Comprobante de subasta»** [RN01, RN06].

---

#### CA04 – Carga de Evidencia Documental Comercial
**Dado que** el Agente de EOL seleccionó una modalidad (Venta o Subasta) y visualiza el requerimiento documental correspondiente (`Comprobante de pago` o `Comprobante de subasta`)  
**Cuando** utiliza la acción de carga de archivo (`Subir`)  
**Entonces** el sistema ejecuta las validaciones y capacidades de US010 (formatos PDF, JPG, PNG; tamaño máx. 10 MB) [RN01, RN09]  
**Y** asocia el archivo al expediente de la solicitud bajo la tipología documental específica seleccionada, dejándolo registrado con estatus `"Pendiente"`  
**Y** si el Agente elimina el comprobante y no queda ningún otro archivo de esa tipología, el sistema inhabilita la confirmación y muestra el hint informativo de documento faltante.

---

#### CA05 – Consentimiento y Control de Habilitación de Envío (Gatekeeper)
**Dado que** el Agente de EOL ha capturado los campos de la etapa  
**Cuando** falta capturar algún campo obligatorio, o no existe al menos un comprobante cargado del tipo requerido, o no se ha marcado la casilla de confirmación  
**Entonces** el sistema mantiene bloqueado el botón **«Confirmar y cerrar»** y despliega el mensaje de ayuda contextual correspondiente:
- Si falta el archivo: *«Sube al menos un [comprobante de pago / comprobante de subasta] en Documentos adjuntos.»*
- Si faltan datos o validación: *«Completa todos los campos obligatorios para continuar.»*
- Si los datos y archivos están listos pero no se ha marcado la casilla: *«Confirma que la información es correcta para enviar.»*  
**Y** solo cuando todos los campos son válidos, existe el comprobante requerido y el Agente marca la casilla *"Confirmo que la información general es correcta y autorizo el envío para cerrar la solicitud"*, el botón **«Confirmar y cerrar»** se habilita plenamente.

---

#### CA06 – Confirmación Exitosa, Auditoría y Transición a Etapa 7
**Dado que** el botón **«Confirmar y cerrar»** se encuentra habilitado  
**Cuando** el Agente de EOL hace clic sobre dicho botón  
**Entonces** el sistema guarda de forma atómica en base de datos la información registrada:
- Para Venta: `modo = 'Venta'`, `inicio`, `fin`, `comprador`, `monto_mxn`.
- Para Subasta: `modo = 'Subasta'`, `inicio`, `fin`, `proveedor_subasta`, `monto = 'Por definir'`.  
**Y** genera una entrada en la bitácora de auditoría con la acción `"Inicio de venta"` o `"Inicio de subasta"`, almacenando usuario, fecha/hora, estatus anterior y nuevo estatus [RN08]  
**Y** actualiza el estatus del comprobante documental en DMS a `"Validado"` [RN09]  
**Y** avanza la solicitud en el stepper marcando la Etapa 6 como completada (icono check verde) y situando la solicitud en la **Etapa 7 («Cierre»)**  
**Y** actualiza el estatus operativo de la solicitud a `"Cierre"` y refresca el encabezado con la fecha/hora en `"Última actualización"`  
**Y** emite una notificación visual tipo toast: *«Información de [Venta / Subasta] registrada correctamente»*, habilitando a continuación la visualización consolidada y descarga de PDF correspondientes a US014.

---

#### CA07 – Manejo de Excepciones y Resiliencia en la Persistencia
**Dado que** el Agente de EOL pulsa «Confirmar y cerrar»  
**Cuando** ocurre una falla de red, caída de base de datos o timeout  
**Entonces** el sistema cancela la transacción, no aplica el cambio de estatus y no avanza el stepper  
**Y** despliega una alerta visible: *«Ocurrió un error al registrar la información de venta/subasta. Por favor, intenta nuevamente.»*  
**Y** conserva íntegros los datos capturados en el formulario en la sesión del usuario para que no deba reingresarlos al reintentar.

---

### 8.2. Reglas de Negocio Corregidas

- **RN01 – Evidencia Documental por Modalidad:** La etapa exige al menos un documento comprobatorio según la alternativa: para «Venta» el tipo documental es `Comprobante de pago`; para «Subasta» es `Comprobante de subasta`. Formatos permitidos: PDF, JPG o PNG; tamaño máximo: 10 MB.
- **RN02 – Rango de Fecha de Inicio del Proceso:** La Fecha de Inicio debe ser igual o posterior a la Fecha de Cierre de la OT de baja de placas (Etapa 5) y no puede ser posterior a la fecha actual del sistema (`fecha_inicio <= fecha_actual`).
- **RN03 – Rango de Fecha de Fin del Proceso:** La Fecha de Fin debe ser igual o posterior a la Fecha de Inicio (`fecha_fin >= fecha_inicio`) y no puede ser posterior a la fecha actual del sistema. Se admiten días inhábiles (sábados, domingos o festivos) si la subasta o venta concluyó formalmente en esa fecha natural.
- **RN04 – Validación de Monto en Venta:** El Monto de Venta aplica exclusivamente cuando `Tipo == Venta`. Debe ser un valor numérico positivo mayor a cero (`> 0`), con un máximo de 10 enteros y 2 decimales. En caso de «Subasta», este campo no se muestra ni se valida.
- **RN05 – Comprador y Proveedor de Subasta:**
  - Si `Tipo == Venta`: el campo `Cliente comprador` es obligatorio y de captura alfanumérica libre (Nombre o Razón Social, 1 a 150 caracteres).
  - Si `Tipo == Subasta`: el campo `Proveedor de subasta` es obligatorio y de selección desde el catálogo administrado de casas subastadoras (`Morton Autos y Camiones`, `Subastas Ventura`, etc.).
- **RN06 – Catálogo Documental en DMS:** Se configuran en el repositorio documental de Remarketing Tool los dos tipos específicos: `Comprobante de pago` y `Comprobante de subasta`.
- **RN07 – Datos Obligatorios de Confirmación:**
  - **Para Venta:** Fecha de inicio, Fecha de fin, Cliente comprador, Monto en MXN (> 0), al menos un archivo de `Comprobante de pago` y casilla de consentimiento marcada.
  - **Para Subasta:** Fecha de inicio, Fecha de fin, Proveedor de subasta seleccionado, al menos un archivo de `Comprobante de subasta` y casilla de consentimiento marcada.
- **RN08 – Auditoría y Bitácora:** La confirmación genera un evento en bitácora registrando: ID de usuario, fecha y hora del movimiento, estatus anterior, nuevo estatus, tipo de acción (`Inicio de venta` o `Inicio de subasta`), y el detalle de los datos capturados (`Inicio`, `Fin`, `Comprador/Proveedor`, `Monto/Por definir`).
- **RN09 – Integración Documental con US010:** La carga y eliminación se ejecutan con las validaciones de US010. Al confirmarse exitosamente la Etapa 6, el sistema marca el documento con estatus `"Validado"` para que esté listo al momento del cierre en Etapa 7.

---

### 8.3. Plan de Acción Inmediato para el Analista
1. **Subsanar el archivo DOCX / MD:**
   - Incorporar formalmente los campos de «Subasta» en CA01 y crear las reglas RN05 y RN07 diferenciadas para Venta y Subasta.
   - Corregir los identificadores erróneos `CA05_US007` y `CA06_US014` por `CA05_US013` y `CA06_US013`.
   - Limpiar el encabezado residual de `US001` y corregir el nombre de autora a *"Santos, Beatriz"*.
2. **Definir la Frontera con US014:**
   - Formalizar que US013 es responsable de la captura comercial y de avanzar la solicitud a la Etapa 7 («Cierre»).
   - Asignar a US014 la presentación consolidada final, el bloqueo de modificación de campos, el candado de no permitir subida de nuevos documentos y la descarga del reporte PDF de cierre.
3. **Adoptar la Tipología Documental del Prototipo:**
   - Reemplazar el tipo genérico por `Comprobante de pago` y `Comprobante de subasta`.
4. **Incorporar Diseños de Pantalla:**
   - Reemplazar la sección vacía de mockups con las vistas de la Etapa 6 de [Flujo Ejecutivo_v13_1.html](c:/Element/elementIA/Insumos/Flujo%20Ejecutivo_v13_1.html).
5. **Completar Metadatos:**
   - Registrar la estimación confirmada de **8 Story Points (M)** proveniente de la fila 17 del Backlog Definitivo.
