# Peer Review — US004_4: Validación de campos del archivo de carga masiva

## 1. Identificación y alcance de la revisión

| Dato | Valor |
|---|---|
| Historia revisada | `US004_4_26057_MX Returns_Module_Validacion de campos del archivo de carga masiva.doc` |
| Versión de la historia | 1.0; fecha indicada: 04-nov-2026 |
| Resultado | **Requiere refinamiento; no lista para desarrollo ni aprobación funcional** |
| Alcance revisado | Elegibilidad de VIN, coincidencia de datos contra FSP, regla del tercer carácter del breakdown, fechas de recolección, manejo de indisponibilidad de servicios, persistencia, mensajes y cifras de control |
| Fuentes contrastadas | Skill `user-story-analyst`, plantilla PEP1, historia US004_4, backlog consolidado y reglas RN-003 a RN-006, template Excel, prototipo Flujo Ejecutivo v11.1 y propuesta v2.1 de US004_3 |
| Estado de las propuestas | Los ajustes recomendados son propuestas para revisión; no convierten decisiones pendientes en reglas aprobadas |

La historia original y sus fuentes no se modificaron. El Excel se usa para contrastar nombres de campos, instrucciones y ejemplos; no se toma por sí solo como una matriz de reglas aprobada. El prototipo se usa como referencia de interfaz y no como autoridad para cambiar el flujo de validación, confirmación o registro.

## 2. Dictamen

US004_4 reúne reglas de negocio importantes, pero combina elegibilidad, validación de datos contra FSP, fechas, mensajes y persistencia sin delimitar el momento en que cada comportamiento ocurre. La brecha más importante es que los criterios dan a entender que se registran los renglones válidos mientras se excluyen los inválidos. Esto contradice PB-005/RN-005, que requiere rechazar el archivo completo si no está 100% correcto, y RN-004, que exige confirmar antes de proceder. Además, RN03 dispone explícitamente registrar solo los renglones sin error.

La historia habla de un archivo con “varias solicitudes”, pero PB-005 describe unidades cargadas para una solicitud destino y el Excel presenta una fila por unidad (41 columnas de información de unidad). Debe alinearse el objeto que contiene cada fila y la solicitud destino antes de completar la validación.

Hay reglas incompletas o inconsistentes: RN02 conserva un “estatus configurado como elegible ¿?”; CA01, CA03, CA05 y US004_3 v2.1 se superponen en las consultas de VIN y solicitudes anteriores; y CA06/CA07 no concuerdan claramente con los límites descritos en RN05. La historia también relega a “fuera de alcance” validaciones que ejecuta en sus CA.

El template contiene, entre otros, un VIN de 17 caracteres con instrucción de anteponer X si el valor es menor, datos de Grupo económico/Flota/Marca/Modelo/Versión/Año, campos de recolección y condiciones de captura como Tipo de ingreso = `RECOLECCIÓN`. Esas instrucciones ayudan a identificar reglas por campo, pero deben formalizarse en una matriz controlada y alinearse con US004_3.

## 3. Observaciones por historia

### US004_4 — Validación de campos del archivo de carga masiva

| # | Prioridad | Hallazgo y evidencia | Ajuste recomendado / propuesta |
|---|---|---|---|
| 1 | **Bloqueante** | **Registro por renglón contradice el rechazo integral y la confirmación previa.** CA01 afirma que todos los registros se cargan y se registran; CA02–CA07 indican que no se registran los renglones con error, dejando implícita la persistencia de los válidos. RN03 prescribe registrar únicamente los registros sin errores. PB-005/RN-005 exige rechazar el archivo completo ante cualquier incumplimiento y RN-004 exige confirmación del usuario antes del registro. | Mantener US004_4 como validación sin persistencia: mostrar los errores y el resultado; si existe al menos uno, rechazar el archivo completo; si no hay errores, informar que la validación terminó y habilitar el paso definido hacia US004_5. El registro integral debe ocurrir solo después de todas las validaciones y de la confirmación. Si negocio quiere aceptar filas válidas parcialmente, debe solicitar primero un cambio explícito a PB-005 y RN-005. |
| 2 | **Bloqueante** | **No coincide el objeto de la carga.** La descripción dice “varias solicitudes”; PB-005 define carga de hasta 1000 unidades para una solicitud existente, y el Excel usa una fila para los campos de una unidad. La historia no identifica cómo se selecciona o reconoce la solicitud destino. | Alinear historia, plantilla y flujo al modelo aprobado. Si se conserva PB-005, describir cada fila como una unidad para una sola solicitud destino y definir dónde se selecciona esa solicitud. Si se pretende cargar varias solicitudes, identificar la clave de solicitud por fila, actualizar PB-005 y especificar por separado sus validaciones y resultados. Considerar RN-006: la carga se rechaza si la solicitud destino ya tiene unidades. |
| 3 | **Bloqueante** | **La validación de VIN se solapa con US004_3 y se contradice internamente.** CA01/CA03/CA05 cubren existencia del VIN, solicitudes previas, estatus y ventas; CA03 usa “no existe en FSP”; CA05 habla de VIN inexistente en Element. US004_3 v2.1 asigna a US004_3 la consulta contra solicitudes de Devoluciones previas y plantea considerar cualquier estatus. US004_4/RN02, en cambio, distingue solicitud activa y solicitud cerrada “para el mismo proceso”. | Separar las validaciones por propósito y asignarlas a una sola historia: US004_3 conserva la consulta de solicitud previamente registrada definida en su CA08; US004_4 valida existencia/elegibilidad en los sistemas fuente, consistencia con FSP y las condiciones de venta/pago que negocio confirme. Alinear explícitamente si un registro cerrado de otro proceso bloquea una nueva devolución. No repetir la consulta histórica ni presentar mensajes duplicados. |
| 4 | **Alta** | **Estados y condiciones de elegibilidad no están definidos.** RN02 deja pendiente con “¿?” qué estatus de unidad permite una devolución. También mezcla estatus de la unidad, solicitud activa/cerrada y proceso de venta EOL con pagos. CA01 y CA05 describen las condiciones con distinta redacción. | Definir una tabla de decisión aprobada por negocio que liste cada condición, fuente, estados incluidos/excluidos, resultado y mensaje. Precisar qué significa “mismo proceso de devolución”, qué evento cuenta como pago procesado y qué ocurre si se cumplen varias causas de rechazo. Eliminar el marcador “¿?” antes de aprobar la historia. |
| 5 | **Alta** | **Los criterios de fecha presentan límites contradictorios y no reproducibles.** CA06 se titula “menor a 3 días hábiles”, pero prepara una fecha igual a sistema + 3 días hábiles y espera un error; RN05 define el inicio como fecha del sistema + 3 días hábiles. CA07 se titula “mayor a 3 días hábiles”, pero usa fecha sistema + 1 mes y espera también error. CA07 calcula el final desde la fecha del sistema, mientras RN05 dice que se calcula desde la fecha inicio. | Definir un solo rango y sus límites inclusivos/exclusivos, con escenarios inmediatamente anterior, igual y posterior a cada frontera. Confirmar si el fin es un mes calendario desde la fecha inicial o desde la fecha del sistema; definir calendario de días hábiles/festivos, zona horaria y regla para fechas finales inhábiles. Corregir títulos y resultados esperados para que el día mínimo y máximo permitido no se rechacen. |
| 6 | **Alta** | **No se define cuándo aplica la fecha de recolección.** RN05 limita la regla a solicitudes de tipo “Recolección”, y el Excel indica que Fecha y Hora de recolección son obligatorias solo cuando Tipo de ingreso = `RECOLECCIÓN`. No se especifica si para `ENTREGA DIRECTA` se ignoran esos campos, se rechazan si vienen llenos o se aceptan sin validación de rango. | Incluir escenarios separados por tipo de ingreso. Aplicar obligatoriedad y rango de fechas únicamente a `RECOLECCIÓN`, si esa condición se aprueba; definir expresamente el tratamiento de Fecha/Hora cuando el tipo sea `ENTREGA DIRECTA`. Usar los valores exactos del catálogo autorizado y los campos del layout vigente. |
| 7 | **Alta** | **La comparación de campos contra FSP carece de contrato.** CA02/RN04 lista Grupo económico, Flota, Marca, Modelo, Versión y Año, pero no define la correspondencia exacta de columnas, qué hacer si FSP no devuelve un campo ni cómo comparar mayúsculas, espacios, acentos, ceros a la izquierda o variantes de catálogo. | Referenciar una matriz versionada de mapeo plantilla–FSP por campo, con fuente y regla de comparación (exacta o normalizada), tratamiento de nulos y mensajes. No convertir ni normalizar datos para hacerlos coincidir si la regla no está aprobada. Distinguir “campo no coincide” de “dato de FSP no disponible”. |
| 8 | **Alta** | **La regla del tercer carácter del breakdown no identifica el dato ni su semántica.** CA04/RN01 habla del tercer carácter del “breakdown asociado a la unidad”, pero no define qué atributo de FSP es breakdown, cómo se relaciona con VIN, cómo se cuenta el carácter, ni el comportamiento ante dato nulo o de longitud insuficiente. | Identificar el nombre técnico/funcional del atributo y su origen en FSP; establecer la secuencia exacta de caracteres y el resultado para nulo/incompleto. Confirmar que solo `E` o `L` califican y documentar el error específico por fila. Mantener esta regla separada de la validación del VIN capturado. |
| 9 | **Alta** | **El fallo de servicios mezcla validación con transacción.** CA08 pide cancelar, hacer rollback de registros “procesados o guardados” y no crear solicitudes, aunque la carga debe esperar la confirmación de US004_5 y no se deberían persistir datos durante esta validación. Tampoco enumera servicios, diferencia timeout de VIN inexistente ni define resultado ante respuesta parcial. | Definir CA08 como fallo de validación por dependencia indisponible: detener la validación que no pueda completarse, no persistir datos, informar qué servicio/validación no pudo concluir y permitir reintentar conforme a una decisión aprobada. Reservar rollback para la transacción de persistencia en US004_5, si aplica. Definir servicios cubiertos, condiciones de error y comportamiento ante respuestas parciales; no equiparar indisponibilidad con “VIN inválido/no encontrado”. |
| 10 | **Alta** | **Los mensajes tienen placeholders y no garantizan trazabilidad.** CA02–CA07 usan `N`, `C1, C2` y mensajes generales (“No cumple con las condiciones…”). RNF02 solo define `N` como fila y `C` como nombre del campo, sin especificar si deben mostrarse todos los campos/causas, ni cómo se presentan varios errores en una fila. | Especificar un contrato de error con número físico de fila, campo(s), regla incumplida y mensaje comprensible. Definir si se muestran varios errores por fila y cómo se relacionan campos con causas. Sustituir `C1/C2` por nombres del layout y crear mensajes distintos para VIN inexistente, unidad inelegible, dato no coincidente, fecha fuera de rango y servicio no disponible. |
| 11 | **Alta** | **Las cifras de control están incompletas y nombradas como si ya hubiera registro.** RNF03 enumera “Total de registros procesados”, “Registros cargados exitosamente” y “Registros con error”, pero no define si cuenta filas o errores, cómo cuenta una fila con varias causas, ni qué significa “procesado”. Con el rechazo integral, “cargados exitosamente” durante la validación es incorrecto. v11.1 muestra indicadores de carga y estados de éxito/carga parcial que no sustituyen la regla confirmada. | Definir cifras de validación: filas leídas/evaluadas, filas sin error y filas con error; distinguir filas con error de cantidad de hallazgos. Una fila cuenta una sola vez en cada categoría de filas. No llamar “cargados” a los registros antes de confirmar y persistir; presentar contadores de registro únicamente en US004_5. Aprobar etiquetas y descarga de reporte por separado del prototipo. |
| 12 | **Alta** | **RNF01 es una regla funcional de transformación, no un requisito no funcional.** La regla pide anteponer `X` a la izquierda para completar VIN de menos de 17 caracteres. El Excel contiene una instrucción equivalente, pero no queda definido qué VIN se normaliza, en qué momento, si se conserva el valor original, qué ocurre con más de 17 caracteres, ni si la comparación con FSP y las duplicidades usa el valor original o el transformado. | Mover la transformación a una regla funcional/CA de la historia responsable de validar formato del VIN, coordinada con US004_3. Aprobar longitud objetivo, caracteres permitidos, algoritmo, límites y orden respecto de duplicidad/consulta. Conservar el valor original para trazabilidad si negocio lo requiere y mostrar la regla aplicada; no asumir que la etiqueta RNF la convierte en decisión aprobada. |
| 13 | **Alta** | **La matriz citada no está identificada de forma controlada.** Los CA remiten a “Tabla de validaciones-carga-masiva Columna Condiciones”, pero la historia no incluye ubicación, versión, propietario ni fecha de aprobación. El template tiene 41 columnas, longitudes, tipos e instrucciones condicionales; no define por sí mismo todas las reglas de FSP, elegibilidad, estados o calendario laboral. | Publicar y vincular una matriz aprobada/versionada con: campo de entrada, origen/mapeo, condición, regla, catálogo/estado fuente, mensaje y criterio de rechazo. Diferenciar expresamente instrucciones de captura del Excel de validaciones que ejecuta el sistema. No cerrar los CA dependientes hasta identificar esa matriz. |
| 14 | **Media** | **La sección Fuera de alcance contradice los CA.** Declara fuera de alcance existencia de unidad, devolución o venta en proceso, aunque CA01, CA03 y CA05 ejecutan esas verificaciones. También declara fuera de alcance confirmación y registro, mientras CA01/RN03 ordenan registrar. | Reescribir Fuera de alcance una vez acordada la división de responsabilidades. Enumerar allí solo funcionalidades realmente asignadas a otras historias; alinear los CA y las reglas de negocio con esa frontera, sin repetir validaciones ni afirmar persistencia desde US004_4. |
| 15 | **Media** | **El prototipo ofrece señales de UX que no son reglas aprobadas.** v11.1 muestra el modal de carga `.xlsx` con máximo 10 MB y simula resultados con “Cargados correctamente”, “Con errores”, descarga/restricción de errores visibles y estados de éxito o carga parcial. Formato y tamaño corresponden principalmente a US004_2; carga parcial y registro antes de confirmación contradicen PB-005/RN-004/RN-005. | Mantener el prototipo como referencia visual. Acordar por historia qué pantalla muestra el resultado y cuándo; no trasladar a US004_4 el límite del modal, cantidad visible, descarga o carga parcial sin aprobación y asignación a la historia responsable. Conservar rechazo integral y confirmación previa mientras no se apruebe formalmente un cambio. |
| 16 | **Media** | **La aprobación del documento no es trazable.** Control de cambios indica versión 1.0 y fecha 04-nov-2026, registra “Aprobado por Anton, Alfonso Etian”, pero la fecha de aprobación está vacía; autoría y campo “Realizado por” también aparecen con nombres distintos. | Confirmar si la HU está aprobada formalmente. Completar aprobador, rol/fecha de aprobación y responsable de la versión; si aún es borrador, cambiar el estado/campo para no presentarla como aprobada. |

## 4. Propuesta de separación de responsabilidades

| Historia | Responsabilidad propuesta | Resultado esperado |
|---|---|---|
| US004_2 | Validar archivo, formato, tamaño, hoja, encabezados, layout y límite general de unidades; establecer qué registros entrega a las validaciones posteriores. | Archivo/layout apto o rechazo integral antes de validar campos y reglas de negocio. |
| US004_3 | Validar estructura de datos/campos conforme a la matriz y VIN duplicado; su propuesta v2.1 asigna a US004_3 la búsqueda de VIN asociado a solicitudes previas, considerando cualquier estatus. | Resultado detallado por fila/campo; sin persistencia. Alinear con US004_4 la consulta contra FSP y elegibilidad para no repetir consultas. |
| US004_4 | Validar elegibilidad y reglas de negocio que requieren comparar contra FSP/Element: campos de unidad, breakdown, condiciones de devolución/venta y rango de recolección, según matriz aprobada. | Resultado de elegibilidad y errores por fila; sin persistencia. Evitar duplicar la consulta histórica de solicitudes ya asignada a US004_3, salvo que negocio cambie formalmente esa asignación. |
| US004_5 | Solicitar confirmación y registrar el lote completo cuando todas las validaciones terminan sin errores y la solicitud destino cumple RN-006. | Confirmación previa y registro integral o rechazo explícito; nunca aceptación parcial no aprobada. |

La separación es una propuesta para eliminar duplicidad. Requiere alinear el modelo de “una solicitud destino con unidades” de PB-005 con la descripción de US004_4 de “varias solicitudes”.

## 5. Recomendaciones para mejorar reglas de negocio y criterios

### 5.1 Reglas de negocio

| Regla actual | Problema | Recomendación |
|---|---|---|
| RN01 — Tercer carácter del VIN | Describe un carácter del breakdown, no necesariamente del VIN, y no identifica el atributo de origen. | Renombrar la regla para referir el atributo correcto; identificar fuente, posición, valores permitidos y resultado para nulos/incompletos. |
| RN02 — Validación de VIN para generar solicitudes | Incluye condiciones mezcladas y un estatus sin resolver (`¿?`); no delimita estados ni proceso de devolución. | Convertirla en tabla de decisión por condición, estatus, fuente y resultado. Resolver con negocio qué estados activos/cerrados bloquean y alinear la regla de VIN histórico con US004_3. |
| RN03 — Registro de solicitudes | Permite registrar filas válidas incluso si otras fallan, contradiciendo rechazo integral/confirmación previa. | Sustituirla en US004_4 por “No persistencia durante validación”. El registro integral se especifica en US004_5 después de confirmación. |
| RN04 — Datos de unidad | Lista campos a comparar, pero no define mapeo ni equivalencia de valores. | Referir matriz plantilla–FSP por campo y reglas de comparación/normalización aprobadas. |
| RN05 — Rango de fecha | “Sistema + 3 días hábiles” y “fecha inicio + 1 mes” se contradicen con los CA; falta calendario y límite inclusivo. | Precisar fecha base, calendario, fecha inicial/final, inclusión de fronteras y desplazamiento de festivos; cubrir al menos el día anterior, el límite y el día posterior. |
| RNF01 — Normalización automática de VIN | Comportamiento funcional que altera el valor capturado y afecta búsqueda/comparación. | Reubicar como RN/CA y definir origen, orden, preservación del dato original y uso del valor normalizado. |
| RNF02 — Estructura de mensajes | Formato de salida funcional, no atributo de calidad no funcional. | Definirlo como contrato de errores en CA o como catálogo/matriz de mensajes controlado. |
| RNF03 — Cifras de control | Conteos y etiquetas funcionales; “cargados exitosamente” contradice la etapa de validación sin persistencia. | Reubicar a CA de resultado y definir filas leídas, sin error, con error y hallazgos; reservar “cargado” para persistencia confirmada. |

### 5.2 Ejemplos de criterios a adoptar después de resolver las decisiones

Los siguientes textos son propuestas de estructura; los campos, fuentes, estados, mensajes y calendario requieren aprobación.

**CA — Rechazo integral por incumplimiento**

> **Dado que** el archivo superó las validaciones generales de US004_2 y contiene al menos una fila que incumple una regla de elegibilidad o comparación contra la matriz aprobada  
> **Cuando** US004_4 termina las validaciones de negocio  
> **Entonces** presenta el error asociado a la fila física, campo y causa definidos  
> **Y** informa que el archivo completo fue rechazado  
> **Y** no registra ninguna fila y no permite avanzar a confirmación, conforme a PB-005/RN-005.

**CA — Validación completa sin persistencia**

> **Dado que** todas las filas entregadas por las historias previas cumplen las reglas asignadas a US004_4  
> **Cuando** el sistema termina la validación de negocio  
> **Entonces** informa que la validación de esta etapa concluyó sin errores y permite continuar al paso de confirmación definido en US004_5  
> **Y** no registra solicitudes ni unidades hasta que el usuario confirme la carga.

**CA — Dependencia de validación no disponible**

> **Dado que** la validación requiere consultar un servicio identificado en el contrato aprobado  
> **Cuando** el servicio no responde o devuelve un error que impide validar  
> **Entonces** el sistema informa que no pudo completar la validación, identifica la dependencia según el mensaje aprobado y no persiste datos  
> **Y** no presenta la condición como VIN inexistente ni como unidad inelegible.

## 6. Preguntas abiertas para negocio/producto

1. ¿La carga corresponde a varias unidades para una única solicitud destino (PB-005/Excel) o a varias solicitudes identificadas por fila?
2. ¿Qué estados exactos de unidad permiten devolución? ¿Un cierre previo de otro proceso también bloquea la carga? ¿Qué significa “mismo proceso de devolución”?
3. ¿La consulta de solicitudes previamente registradas queda en US004_3 v2.1, incluso para cualquier estatus, y US004_4 se limita a FSP/Element y elegibilidad?
4. ¿Qué fuente de FSP/Element es autoritativa para VIN, breakdown, estado de la unidad y atributos comparados? ¿Cómo se distinguen “no encontrado” y “servicio no disponible”?
5. ¿El VIN corto se completa con `X`? Si sí, ¿la transformación aplica antes de duplicidad y consultas, qué hacer con un valor mayor a 17 caracteres y cuál valor se conserva/muestra?
6. ¿Cuáles son las fechas mínima y máxima permitidas para `RECOLECCIÓN`, qué calendario de días hábiles aplica y qué debe ocurrir con fecha/hora para `ENTREGA DIRECTA`?
7. ¿Cuáles son los nombres finales de mensajes y los conceptos/cálculos de las cifras de control? ¿Se aprueba límite visible o descarga de todos los errores?
8. ¿La versión 1.0 está formalmente aprobada? Si es así, ¿cuál es su fecha de aprobación?

## 7. Fuentes revisadas

- [Historia original US004_4](./US004_4_26057_MX%20Returns_Module_Validacion%20de%20campos%20del%20archivo%20de%20carga%20masiva.doc)
- [Template Carga masiva solicitudes devolución unidades](../../../Insumos/Template%20Carga%20masiva%20solicitudes%20devolucion%20unidades.xlsx) — hoja `Solicitudes de devolución`, 41 columnas, instrucciones de captura, tipos/longitudes y hoja `Catalogos`.
- [Prototipo Flujo Ejecutivo v11.1](../../../Insumos/Flujo%20Ejecutivo_v11_1.html) — referencia de pantalla y carga; no sustituye reglas aprobadas.
- [Product Backlog consolidado](../../../docs/product-backlog-consolidado-remarketing.md) — PB-005 y RN-003 a RN-006; el backlog declara pendientes de definición el layout y reglas detalladas de carga.
- [Propuesta US004_3 v2.1](./US004_3_26057_MX_Returns_Module_Validar_datos_del_archivo_de_carga_masiva_propuesta_v2.md) — CA08 asigna a US004_3 la consulta de VIN asociado a solicitudes previas, sujeto a fuente y normalización por confirmar.
- [Peer Review US03](./Peer_Review_US03.md) — referencia para la separación de validaciones y la interpretación del prototipo.
- [Alcance funcional detallado](../../../docs/ELEMENT-REMARKETING-AlcanceFuncionalDetallado-V01.00%4020261013-1800HRS%20%281%29.docx).
- [Plantilla oficial PEP1](../../../.github/skills/user-story-analyst/assets/PEP1-UserStoryTemplate.md) y [skill user-story-analyst](../../../.github/skills/user-story-analyst/SKILL.md).
