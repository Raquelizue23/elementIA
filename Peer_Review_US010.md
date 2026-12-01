# Informe de Peer Review: US010 - Cargar documentación de la solicitud

| Metadato | Detalle |
| :--- | :--- |
| **Proyecto** | 26057 MX Vehicle Returns Module |
| **Módulo** | Devoluciones / Etapa 4 - Documentación |
| **Artefacto evaluado** | [US010_26057_MX_Returns Module_Cargar documentación de la solicitud v0.docx](c:/Element/elementIA/Insumos/US010_26057_MX_Returns%20Module_Cargar%20documentaci%C3%B3n%20de%20la%20solicitud%20v0.docx) |
| **Historia refinada revisada** | [US010_26057_MX_Returns Module_Cargar documentación de la solicitud.md](c:/Element/elementIA/Entregables/US010_26057_MX_Returns%20Module_Cargar%20documentaci%C3%B3n%20de%20la%20solicitud.md) |
| **Autor fuente** | Beatriz Santos |
| **Versión/fuente** | DOCX v1.0, cambio creado el 11/11/2026 |
| **Fecha de evaluación** | 20 de noviembre de 2026 |
| **Rol evaluador** | Revisor de Análisis / User Story Analyst |
| **Marco de referencia** | [SKILL.md](c:/Element/elementIA/.github/skills/user-story-analyst/SKILL.md), [PEP1-UserStoryTemplate.md](c:/Element/elementIA/.github/skills/user-story-analyst/assets/PEP1-UserStoryTemplate.md), criterios INVEST y Gherkin |

---

## 1. Resumen ejecutivo y dictamen

**DICTAMEN: NO APROBADO / REQUIERE REFINAMIENTO ANTES DE DESARROLLO**

El artefacto identifica una capacidad importante: carga, consulta, descarga, eliminación y validación de documentos antes de avanzar a Baja de placas. Sin embargo, la especificación contiene contradicciones que impiden estimar y probar el comportamiento sin decisiones adicionales.

Los principales bloqueantes son:

1. El catálogo documental no es uniforme: el apartado general describe un conjunto, pero el detalle exige otro conjunto y agrega `Otros documentos`.
2. El avance se define con 6 obligatorios, pero el diseño inicial presenta `"0 de 7 validados"` y carga 7 filas; no existe una regla consistente para el denominador y los documentos opcionales.
3. El DOCX permite múltiples archivos por tipo y otro tipo opcional, pero no define si deben validarse todos los archivos, cuál prevalece al reemplazar ni cómo se maneja la cardinalidad.
4. La solución refinada incorpora roles, auditoría técnica, integración DMS y escenarios técnicos no aprobados o no descritos por la fuente base.
5. La gestión anticipada desde las Etapas 2 y 3 puede utilizar la validación con mayor precisión, pero necesita reglas claras para impedir validación prematura y preservar estados al llegar a la Etapa 4.

---

## 2. Hechos confirmados y elementos pendientes

| Clasificación | Elemento | Evidencia |
| :--- | :--- | :--- |
| **Confirmado en el DOCX** | Solo el rol operativo visible es Agente de EOL. | Sección Active Roles del DOCX. |
| **Confirmado en el DOCX** | Se cargan archivos PDF, JPG o PNG con máximo individual de 10 MB. | CA03, CA04, CA05 y RN04. |
| **Confirmado en el DOCX** | Los documentos cargados se asocian a solicitud y unidad/VIN. | CA03 y RN01. |
| **Confirmado en el DOCX** | Se auditan carga, eliminación, validación y desmarcado. | CA03, CA08, CA09, CA10 y RN06. |
| **Confirmado en el DOCX** | `Oficio de liberación` es opcional sin archivo y obligatorio una vez cargado. | CA11 y RN03. |
| **Pendiente** | ¿Quién puede cargar, eliminar, validar o solo consultar? | La fuente solo identifica a un rol; la historia refinada agrega roles y permisos sin fuente aprobada. |
| **Pendiente** | ¿Cuáles son exactamente los tipos obligatorios y opcionales por unidad? | Hay dos catálogos distintos y una categoría adicional no prevista originalmente. |
| **Pendiente** | ¿Se permite más de un archivo por tipo documental y cómo se valida el conjunto? | CA06 habla de “otro archivo complementario o reemplazo”; no define cardinalidad ni validación. |
| **Pendiente** | ¿Cómo se calculan contador y faltantes si el oficio u “Otros documentos” se cargan? | Las reglas no fijan un denominador ni qué archivos opcionales incrementan el avance. |
| **Pendiente** | ¿El `requestId` y el VIN son las únicas claves de asociación? | RN01 confirma ambas, pero no define integridad, unicidad ni migración. |
| **Pendiente** | ¿Qué reglas aplican en las Etapas 2 y 3? | RN09 permite carga anticipada, pero no define herencia, modificación o validación al pasar etapas. |
| **Propuesta de prototipo** | Contador de 7 documentos, estados visuales, eliminación inline y transición a Etapa 5. | Flujo Ejecutivo V13.1. El prototipo ayuda a entender UX, pero no constituye aprobación funcional. |

---

## 3. Huecos funcionales

| ID | Hueco / severidad | Evidencia e impacto | Acción requerida |
| :--- | :--- | :--- | :--- |
| **G01 - Bloqueante** | Catálogo documental contradictorio | La descripción general menciona tarjeta, factura, verificación, tenencias, póliza e identificación de quien entrega; CA01 sustituye esos conceptos por placas delantera/trasera, factura, tenencias, evidencia de entrega y oficio. RN02 usa seis obligatorios equivalentes a CA01. El catálogo visible al usuario no coincide con la descripción general ni con el nombre real de las pólizas/evidencias. | Aprobar un único catálogo maestro por tipo documental, nombre visible, obligatoriedad y condición de aplicabilidad. |
| **G02 - Bloqueante** | Cardinalidad y definición de sustitución documental sin cerrar | CA06 permite subir “otro archivo complementario o de reemplazo”, pero CA13 rechaza nombres idénticos en el mismo tipo y solicitud. RN08 permite nombres únicos, RN05 solo protege archivos validados. No se define límite de archivos por tipo, reemplazo aprobado ni cuándo queda validado todo el renglón si existen varios. | Definir: 0/1/N archivos por tipo, regla de reemplazo, si el checkbox valida el tipo completo o un archivo específico, y si se permite eliminar cada archivo no validado. |
| **G03 - Bloqueante** | El contador y la regla de completitud son ambiguos | CA01 muestra “0 de 7 validados” y 6 faltantes. RN02 exige validar 6 obligatorios. CA12 agrega “Otros documentos” opcional con validación si tiene archivo. Existe “Otros documentos” en prototipo, pero no en el catálogo inicial ni en la tabla de RN. | Separar contador obligatorio y opcional, fijar el denominador visible y expresar una fórmula única de completitud. |
| **G04 - Crítico** | `Otros documentos` aparece sin definición contractual | CA12 lo convierte en tipo opcional que exige validación cuando tiene archivo. No define qué documentos admite, quién determina la necesidad, si se permiten varios archivos ni si modifica el catálogo por unidad. | Eliminarlo del MVP o aprobarlo como categoría formal con definición, catálogo, reglas de carga y contador. |
| **G05 - Crítico** | Carga anticipada sin estado persistente completo | RN09 permite carga/descarga/eliminación en Etapas 2 y 3 y muestra que los estados posibles son Pendiente y Por validar, pero no define cómo se conserva el estado al llegar a Etapa 4 ni si el archivo subido debe presentar un nuevo flujo de revisión. | Definir persistencia y versionado entre etapas; fijar cuándo se habilita el checkbox y cómo se muestran los datos ya cargados. |
| **G06 - Crítico** | Validación solo por rol no definida en la fuente | La fuente identifica a Agente de EOL como actor, pero no define perfiles adicionales ni permisos. La historia refinada agrega Ejecutivos, Administradores y lectura sólo sin autorización visible. | Aprobar la matriz RBAC y usar solamente la fuente aprobada para construir los criterios de permisos. |
| **G07 - Crítico** | La descripción general no coincide con los documentos exigidos | CA01 exige dos fotografías de placas, evidencia de entrega y oficio de liberación; el texto general exige verificación vehicular, póliza de seguro e identificación de quien entrega. | Corregir el texto general o incorporarlo al catálogo como documentos obligatorios/condicionales. No pueden coexistir como si fueran el mismo conjunto. |
| **G08 - Alto** | Tipo MIME no se valida de forma inequívoca | CA05 rechaza extensión o MIME no admitido, RN04 fija formatos y peso. El prototipo filtra por extensión y el código observado usa un filtro de nombres; no verifica el MIME real ni el contenido. | Definir validación de extensión y MIME, comportamiento ante discrepancia, sanitización y cuánto peso admite exactamente. |
| **G09 - Alto** | Mensajes y cancelación de carga son incompletos | CA13 pide indicar nombre duplicado y opciones, pero no define cómo opera “Cerrar” o “Seleccionar otro documento”; CA04/05 no especifican preservación del renglón ni reintentos. | Agregar criterios para cerrar/cancelar, conservar datos, reseleccionar archivo y mantener auditoría. |
| **G10 - Alto** | Eliminación y reemplazo validado no tienen historia completa | RN05 oculta el botón al validar y exige desmarcar. Pero no define quién puede desmarcar, si quedan archivos históricos, si se genera auditoría al desmarcar y si existe confirmación especial. | Cerrar permisos, confirmación, auditar desmarcado y definir si el reemplazo crea una nueva versión o elimina la anterior. |
| **G11 - Alto** | Auditoría incompleta respecto a reintentos y archivos | RN06 exige registrar acciones, pero no define contenido mínimo por evento fallido, resultado, IP, VIN, tipo documental ni si se registra cancelación/descarga. | Definir eventos y datos de auditoría, incluyendo descarga si es un evento requerido, carga rechazada y reintentos. |
| **G12 - Alto** | Avance a Etapa 5 mezcla responsabilidades entre historias | CA15 especifica transición e interfaz de OT de Baja de placas. El propio Out of Scope dice que la solicitud/consulta/estatus de OT corresponde a US011/US012. | Limitar US010 a cerrar validación documental y emitir éxito; delegar renderizado, integración y operación de OT a las historias sucesoras. |
| **G13 - Alto** | Duplicado no contempla otros tipos | RN08 define unicidad dentro de tipo, solicitud y unidad. La lógica del prototipo detecta el mismo nombre en todos los archivos de la solicitud, no solo dentro del tipo. | Alinear la regla con el alcance aprobado y especificar si el nombre debe ser único globalmente o por tipo. |
| **G14 - Alto** | Validación de archivos cargados no individualizada | Si existen varios archivos en un mismo tipo, no se indica si el checkbox valida todo el tipo o uno específico. A la vez CA06 usa singular “1 archivo”. | Definir granularidad: validar el archivo individual, el renglón completo o todos los archivos; mostrar estado por archivo si se exige individual. |
| **G15 - Medio** | Peso decimal/no binario no cerrado | RN04 usa 10 MB y 10,485,760 bytes; ambos coinciden en binario, pero no se especifica cómo se mide un archivo de exactamente 10 MB ni errores de lectura. | Confirmar inclusive/exclusive y validar límites antes de solicitar el archivo. |
| **G16 - Medio** | Calidad, vigencia y autenticidad sin criterio verificable | La descripción exige documentos vigentes y completos, pero no define qué campos se revisan, vigencias por tipo, certificados o evidencia visual. | Definir checklist o criterios mínimos por tipo documental y cómo registrar observaciones/rechazos. |
| **G17 - Medio** | Reemplazo de documentos validados tiene efecto sobre completitud | RN05 exige desmarcar antes de eliminar/reemplazar, pero CA10 podría habilitar el botón tras desmarcar; no define transacción/rollback si falla eliminación. | Definir secuencia atómica, confirmación y estado de recuperación ante errores del DMS. |
| **G18 - Medio** | Descarga no especifica seguridad ni disponibilidad | El archivo debe conservar nombre/formato, pero no se definen permisos, expiración de URL, nombre generado o descarga si fue eliminado/validado. | Acordar permisos, uso de enlace temporal y tratamiento de archivos no disponibles. |
| **G19 - Medio** | Administración durante cancelación/cierre no definida | Out of Scope excluye cancelación, pero no define si documentos pueden cargarse/eliminarse después de cancelar o cerrar. RN09 limita por etapa, no por solicitud cancelada/cerrada. | Definir bloqueo posterior a cancelación/cierre y cómo se muestran documentos históricos. |
| **G20 - Medio** | Contrato DMS/API no aprobado | RN01 habla de asociación permanente y RN04 de almacenamiento; no hay contrato de carga, descarga, eliminación, errores, reintentos, antivirus ni consistencia. | Adjuntar contrato técnico o confirmar reutilización de capacidades existentes con responsables e interfaces. |

---

## 4. Ambigüedades y decisiones bloqueantes

### A01 - Catálogo único documental

El DOCX contiene dos conjuntos incompatibles:

- Conjunto general: tarjeta de circulación, factura, verificación vehicular, comprobantes de tenencias, póliza de seguro e identificación de quien entrega.
- Conjunto operativo: tarjeta de circulación, fotografía de placa delantera, fotografía de placa trasera, factura del vehículo, comprobantes de tenencias, evidencia de entrega y oficio de liberación.

**Pregunta:** ¿Qué documentos son obligatorios por unidad y cuál es su nombre oficial, aplicabilidad y regla de obligatoriedad?

### A02 - Denominador del progreso

**Pregunta:** ¿El contador será de documentos obligatorios (por ejemplo “0 de 6”) o incluirá opcionales cargados/validados (por ejemplo “0 de 7”)?

El prototipo usa “de 7” incluyendo oficio de liberación y excluye “Otros documentos” del contador. Esto no coincide con un conjunto de 6 obligatorios.

### A03 - Otros documentos

**Pregunta:** ¿“Otros documentos” forma parte del MVP y qué documentos admite?

Si no se aprueba, debe quitarse el renglón. Si se aprueba, debe definirse si es opcional y cómo interviene en el contador y en la completitud.

### A04 - Múltiples archivos por rubro

**Pregunta:** ¿Un renglón admite uno o varios archivos?

Debe definirse si cargar una factura y una copia constituye dos archivos de “Factura” o reemplazo. También debe especificarse si validar un renglón valida todos sus archivos.

### A05 - Validación, autenticidad y vigencia

**Pregunta:** ¿Qué criterios permiten marcar “Validado”: solo revisión visual del usuario, vigencia, legibilidad, coincidencia VIN/placa o una integración externa?

No se puede verificar autenticidad solo con un checkbox si no hay criterios y observaciones.

### A06 - Permisos

**Pregunta:** ¿Qué perfiles pueden cargar, descargar, eliminar, desmarcar y validar; y qué ocurre con un archivo cargado por un perfil distinto?

La fuente no menciona perfiles ni prohibiciones por perfil.

### A07 - Etapas y anticipo

**Pregunta:** ¿Los documentos cargados en las Etapas 2 y 3 aparecen en la Etapa 4 y quedan listos para validar sin volver a cargar?

Se necesita definir si el cambio de etapa actualiza estados, mantiene adjuntos, bloquea eliminación, o exige una nueva revisión.

### A08 - Nombres duplicados

**Pregunta:** ¿La unicidad es por nombre dentro del tipo, por nombre dentro de la solicitud o por nombre dentro de VIN/solicitud?

El prototipo bloquea nombres duplicados en toda la solicitud; RN08 solo es inequívoca dentro del mismo tipo documental.

### A09 - Errores de carga

**Pregunta:** ¿Qué ocurre ante error de antivirus, timeout, almacenamiento indisponible, archivo corrupto o falta de permisos?

Los criterios actuales solo cubren tamaño y formato.

### A10 - Avance de etapa

**Pregunta:** ¿Qué servicio actualiza la etapa, qué ocurre si falla y qué garantiza que no haya una carrera entre validación y transición?

No se define idempotencia ni consistencia en la operación de transición.

---

## 5. Comentario específico del prototipo Flujo Ejecutivo V13.1

El prototipo aporta una UX razonable para el expediente:

- Presenta cada tipo documental con un estado único y acciones inline.
- Permite carga múltiple desde el renglón.
- Permite descarga y eliminación de archivos no validados.
- Deshabilita la eliminación al marcar validado.
- Permite desmarcar validación y recalcular completitud.
- Define estados visuales Pendiente, Por validar, Validado y Opcional.
- Registra usuario/fecha en validación dentro del estado local.

Pero se observaron decisiones que no están aprobadas:

1. El prototipo incluye `Otros documentos` como un renglón opcional adicional.
2. El prototipo incluye comprobante de baja de placas en una vista posterior, lo cual corresponde a fuera de alcance de US010.
3. La carga múltiple existe en el prototipo, pero no coincide con el singular de varios criterios.
4. La detección de archivos duplicados se hace por nombre en toda la solicitud, mientras RN08 limita la regla al mismo tipo documental.
5. El prototipo filtra archivos por extensión y tamaño en el navegador; no demuestra validación real de MIME ni escaneo antivirus.
6. El prototipo usa estados locales; no demuestra persistencia, concurrencia, reintentos ni auditoría inmutable.
7. El prototipo calcula faltantes como filas incompletas; esto puede incluir un optional cargado y no valida el conjunto de múltiples archivos.
8. El prototipo permite cargar durante Etapa 4 y etapas anteriores según código, pero no demuestra la prohibición de validar fuera de Etapa 4.
9. Los botones y estilos visuales son demostrativos; no deben convertirse en contrato hasta aprobación formal de diseño.

---

## 6. Evaluación contra PEP1

| Sección | Estado | Observación |
| :--- | :--- | :--- |
| Control de Cambios | **Parcial** | La fuente tiene versión 1.0 y fecha, pero aprobación en blanco. El refinamiento modifica estimación y sprint sin respaldo. |
| Historia de Usuario | **Parcial** | Resumen y título existen; estimación, sprint e impacto requieren trazabilidad aprobada. |
| Descripción | **No aprobada** | Mezcla documentos generales con catálogo operativo y agrega comportamiento del prototipo como supuesto. |
| Roles | **No aprobado** | Solo Agente de EOL está confirmado; Ejecutivo/Administrador/Sólo lectura requieren decisión. |
| Criterios de Aceptación | **No aprobados** | Hay contradicciones de catálogo, cardinalidad, contador y alcance de validación. |
| Fuera de Alcance | **Parcial** | Bien delimitado respecto a otras historias, pero agrega integración/peritaje sin trazabilidad aprobada. |
| Reglas de Negocio | **No aprobadas** | RN02, RN03, RN04, RN05, RN08 y RN09 requieren decisiones o corrección de texto. |
| Diseños de Pantallas | **Parcial** | Las imágenes/v13 son referencias útiles, pero no están aprobadas formalmente ni cubren todos los estados y errores. |
| Documento de Solución Técnica | **Pendiente** | Contiene endpoints, Azure Blob Storage y antivirus como propuesta técnica; no hay contrato ni aprobación documentada. |

---

## 7. Evaluación INVEST

| Criterio | Resultado | Observación |
| :--- | :--- | :--- |
| Independent | **No cumple** | Depende de llegada a patio, catálogo documental, permisos, DMS y transición a baja de placas. |
| Negotiable | **No cumple** | Catálogo, contador y reglas están escritos como hechos cerrados pese a ambigüedad. |
| Valuable | **Cumple** | Protege la baja documental y permite continuar con la operación. |
| Estimable | **No cumple** | No se puede estimar con precisión por cardinalidad, reglas, API y roles pendientes. |
| Small | **Parcial** | Es una historia grande: carga, descarga, eliminación, validación, contador, auditoría y transición. Conviene dividir. |
| Testable | **No cumple** | Reglas ambiguas impiden Gherkin determinista, especialmente catálogo, duplicados y completitud. |

---

## 8. Recomendaciones de refinamiento

1. Aprobar un único catálogo documental con nombre técnico, nombre visible, obligación, condición y máximo de archivos por tipo.
2. Separar validación de archivo individual y validación del tipo documental; si hay varios, definir una regla inequívoca.
3. Fijar la fórmula de completitud y el texto exacto del contador/alerta.
4. Eliminar `Otros documentos` o aprobarlo formalmente como categoría y definir su alcance.
5. Definir permisos por operación y rol, y dejar fuera de US010 cualquier rol no confirmado.
6. Definir la transición de estados en etapas:
   - Etapa 2: carga permitida, validación prohibida.
   - Etapa 3: carga/consulta/eliminación permitidas, validación prohibida.
   - Etapa 4: validación habilitada.
7. Especificar reemplazo, duplicados, auditoría y manejo de errores DMS.
8. Separar la transición funcional de US010 y dejar la operación de OT a US011/US012.
9. Tratar el DMS, los endpoints y Azure como decisiones técnicas sujetas a arquitectura, no como aceptación aprobada.
10. Mantener V13.1 como referencia de UX y comportamiento visual, no como fuente de contratos o reglas de negocio.

---

## 9. Preguntas para Negocio/Técnica

1. ¿Cuál es el catálogo oficial: el de la descripción general, el de CA01/RN02 o una versión nueva?
2. ¿El oficio de liberación es el único condicional y “Otros documentos” queda fuera del MVP?
3. ¿Cuántos archivos se permiten por tipo documental?
4. ¿La validación se realiza por archivo o por tipo/renglón documental completo?
5. ¿El contador debe ser “X de 6 obligatorios validados” o “X de 7 incluyendo opcionales cargados”?
6. ¿Puede el usuario reemplazar un archivo no validado y cómo se registra la sustitución?
7. ¿Qué validación se permite: vigencia, autenticidad, legibilidad, coincidencia con VIN/placa o aprobación informada?
8. ¿Qué perfiles tienen permiso para validar y quién puede desmarcar una validación?
9. ¿Qué sucede si se carga un archivo antes de Etapa 4 y después cambia su estado o se reemplaza?
10. ¿El nombre de archivo debe ser único dentro de solicitud, tipo documental o archivo del sistema?
11. ¿Se valida MIME real además de extensión y qué respuesta se muestra ante discrepancias?
12. ¿Qué ocurre ante antivirus, DMS caído, timeout, archivo corrupto o almacenamiento parcial?
13. ¿La descarga se audita y qué ocurre si el usuario no tiene permiso?
14. ¿Se permite cargar/eliminar/consultar documentos después de cancelar o cerrar la solicitud?
15. ¿US010 solo completa revisión y habilita US011, sin mostrar ni operar la OT en esta historia?
16. ¿Qué documentos aplican a unidad con robo recuperado y qué información acredita esa condición?

---

## 10. Dictamen final

La historia tiene valor funcional y una UX identificable, pero no es estimable ni testeable en el estado actual.

**Estado recomendado:** **NO APROBADO PARA DESARROLLO**

**Condición para aprobación:** cerrar G01-G12 como mínimo, aprobar el catálogo, la cardinalidad, los permisos, la completitud, el contrato DMS y la separación US010/US011/US012.
