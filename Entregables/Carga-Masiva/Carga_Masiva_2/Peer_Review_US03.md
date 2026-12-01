# Peer Review — US004_3: Validación de datos del archivo de carga masiva

## 1. Identificación y alcance de la revisión

| Dato | Valor |
|---|---|
| Historia revisada | `US004_3_26057_MX Returns_Module_Validacion de datos del archivo de carga masiva.doc` |
| Resultado | **Requiere refinamiento; no lista para desarrollo ni aprobación** |
| Alcance revisado | Validación de registros y campos del archivo, duplicidad de VIN, resumen de resultados y separación de responsabilidades con US004_2, US004_4 y US004_5 |
| Fuentes contrastadas | Skill `user-story-analyst`, plantilla PEP1, US004_3, propuesta US004_2, US004_4, US004_5, Product Backlog consolidado, Excel de referencia y prototipo Flujo Ejecutivo v11.1 (revisión actualizada el 2026-11-13) |
| Estado de las propuestas | Recomendaciones de refinamiento; no se consideran aprobadas las reglas que las fuentes mantienen abiertas |

La historia original no se modificó. La propuesta de US004_2 y el prototipo se usan como referencias, no como fuentes que por sí mismas aprueben reglas de negocio.

## 2. Dictamen

US004_3 reconoce categorías de validación útiles —obligatoriedad, longitud, tipo de dato, catálogo, estructura y duplicidad de VIN—, pero **no define un contrato suficientemente preciso para que el resultado sea predecible y comprobable**. Hay una contradicción crítica entre los criterios, que dicen no registrar solo los renglones con error, y el requisito confirmado de PB-005 de rechazar el archivo completo si cualquier dato es incorrecto. Además, RN03 habla de registrar los renglones que pasaron, aunque esta historia se presenta como validación previa a la confirmación y registro.

La definición de datos por campo depende de una “Tabla de validaciones-carga-masiva” que no queda incorporada ni identificada por versión en la historia. El Excel de referencia aporta 41 columnas, longitudes máximas, tipos, instrucciones de captura condicionales y algunas listas desplegables; no equivale por sí mismo a la matriz funcional aprobada. US004_4, a su vez, valida campos y condiciones de negocio —incluidos VIN, elegibilidad y consulta de datos—, por lo que las fronteras entre ambas historias requieren ajuste.

La revisión del prototipo v11.1 actualiza las observaciones de interfaz: el modal anuncia `.xlsx` y máximo 10 MB (alcance de US004_2); el resultado presenta “Registros leídos”, “Cargados correctamente” y “Con errores”; el detalle permite vistas por tipo o línea y filtros por campo, muestra hasta 200 errores y ofrece descargar el reporte completo, además de “Cargar otro archivo”. Sus estados también incluyen “Archivo cargado correctamente” y “Carga parcial”, con textos de registros ya registrados. Estas etiquetas y escenarios son evidencia de la maqueta, no reglas aprobadas: “Carga parcial” y el registro antes de confirmación contradicen PB-005/RN-004/RN-005. La lógica embebida de v11.1 es de demostración: procesa texto CSV con una validación simplificada y asigna resultados de ejemplo a otros archivos, incluido `.xlsx`; no acredita que el Excel real se valide ni que los resultados estén integrados a sistemas. Por ello, la propuesta conserva el rechazo integral y la no persistencia; solo incorpora los detalles visuales como opciones por aprobar.

## 3. Observaciones por historia

### US004_3 — Validación de datos del archivo de carga masiva

| # | Prioridad | Hallazgo y evidencia | Ajuste recomendado / propuesta |
|---|---|---|---|
| 1 | **Bloqueante** | **Contradicción entre rechazo integral y aceptación por renglón.** Los CA01–CA07 indican que “no se registran esos renglones” que tienen error, lo que deja implícito que los válidos podrían registrarse; RN03 habla de registrar los renglones que pasaron. Además, v11.1 agrega el estado “Carga parcial” y explica que algunas devoluciones se registraron mientras otras quedaron con error. PB-005/RN-005 exige rechazar el archivo completo si no está 100% correcto, y RN-004 exige confirmación previa. | Mantener US004_3 como validación sin persistencia: reportar los errores y rechazar el archivo completo si se detecta al menos uno. Si no hay errores, informar solo que la validación concluyó; la carga espera la validación restante y la confirmación de US004_5. No adoptar “Carga parcial” ni mensajes que afirmen registro de esta etapa hasta que negocio cambie formalmente el alcance de PB-005/RN-004/RN-005. |
| 2 | **Bloqueante** | **El objeto de cada fila no está alineado con el alcance fuente.** La historia habla de “varias solicitudes” y de datos de cada solicitud. PB-005 describe cargar hasta 1000 **unidades para una solicitud existente**. El Excel está estructurado como información de unidades, no como solicitudes completas. | Alinear resumen, descripción, CA y mensajes con el modelo que confirme negocio. La propuesta basada en PB-005 es nombrar cada fila como unidad asociada a una solicitud destino; no obstante, la contradicción con US004_5 (que dice crear una solicitud por renglón) debe resolverse antes de aprobar el alcance. |
| 3 | **Bloqueante** | **La frontera con US004_4 se superpone.** US004_3 valida campos obligatorios, longitud, tipo, catálogo, estructura y VIN duplicado/previamente registrado. US004_4 valida VIN existente/elegible, datos de unidad coincidentes con FSP, condiciones de devolución y reglas de fecha. En ambas se habla del mismo archivo, del mismo botón “Cargar archivo” y de mostrar errores por fila. | Definir un solo flujo orquestado: US004_2 valida archivo/layout; US004_3 ejecuta validaciones estructurales del contenido según la matriz de campos (presencia, tipo, longitud y listas); US004_4 ejecuta validaciones de negocio/consulta externa (existencia y elegibilidad del VIN, consistencia con FSP, reglas de fecha y otras condiciones); US004_5 presenta confirmación y registra el lote completo solo si todas las validaciones pasan. Asignar cada validación a una sola historia y referenciarla desde las otras. |
| 4 | **Alta** | **La tabla/matriz que define las validaciones no es trazable.** Los CA remiten a “Tabla de validaciones-carga-masiva” y a columnas como Obligatorio, Longitud, Tipo de dato, Valores de catálogo y Estructura, pero la historia no identifica ubicación, versión ni propietario de esa tabla. El Excel contiene instrucciones, pero no es explícitamente la matriz aprobada. | Incorporar una referencia controlada y versionada a la matriz aprobada. Para cada campo, definir encabezado, tipo lógico, longitud y unidad de medida, obligatoriedad y condición, formato, catálogo/fuente y regla asociada. Si la matriz aún no está aprobada, marcar los CA dependientes como pendientes y no presentar el Excel de referencia como decisión. |
| 5 | **Alta** | **La obligatoriedad condicional no queda especificada en los CA.** CA01 agrupa los campos obligatorios, pero el Excel distingue obligaciones condicionales: por ejemplo, N/O si el tipo de placas es “Carga”; Q si el motivo es “OTRO MOTIVO”; AA/AB si el tipo de ingreso es “RECOLECCIÓN”; y AN/AO según “¿Tiene daños?”. Algunos encabezados con asterisco no reflejan por sí solos estas condiciones. | Evitar una regla genérica de “obligatorios”. Aprobar la matriz campo–condición y referirla desde CA01. Añadir escenarios para las ramas condicionales principales y validar que un campo se exija solo cuando la condición aplica. Mantener el valor exacto de cada condición conforme al catálogo aprobado. |
| 6 | **Alta** | **Longitudes y tipos se describen sin criterio de evaluación completo.** CA02/CA03 usan `C1, C2` y remiten a la tabla, sin decir si la longitud es máxima o exacta, cómo se interpretan valores de Excel, ni cómo se manejan ceros a la izquierda. El Excel indica, entre otros, código postal numérico con ceros a la izquierda, fecha `dd/mm/aaaa`, VIN con instrucción de anteponer X si tiene menos de 17 caracteres y números/teléfonos con longitudes específicas. | Definir validaciones de aplicación sobre valores interpretados, no confiar solo en formato/celdas del Excel. Acordar por campo longitud mínima/máxima o exacta, representación, redondeo/rango cuando aplique, preservación de ceros iniciales y tratamiento de fechas almacenadas como serial de Excel. Resolver explícitamente la instrucción de anteponer X al VIN frente a las reglas de existencia y longitud de US004_4; no convertirla silenciosamente en una transformación. |
| 7 | **Alta** | **Validación de catálogo no aclara fuente ni vigencia.** CA04 habla de catálogos definidos, pero el Excel mezcla listas desplegables con instrucciones de “seleccionar un valor de opciones sugeridas”. Solo se observan validaciones de Excel para determinados campos; no se aclara si la aplicación contrasta contra esa lista, una hoja `Catalogos` o catálogos del sistema, ni qué hacer con un valor que cambió desde que se descargó la plantilla. | Definir por campo la fuente de valores autorizada y el momento de consulta. La validación debe ocurrir en el sistema al cargar, además de cualquier lista en Excel. Determinar cómo se comunica un valor obsoleto y si la plantilla se actualiza; no inferir que las validaciones del cliente Excel son suficientes. |
| 8 | **Alta** | **Duplicidad de VIN dentro del archivo es ambigua.** CA06 dice que no se registran “esos renglones” pero no determina si se reportan todas las apariciones duplicadas o solo las posteriores, ni cómo se identifica el par/grupo duplicado. RN02 exige que ningún VIN aparezca más de una vez por archivo. | Establecer que todo registro involucrado en una repetición se marque con error, si esa es la interpretación aprobada de RN02; referir las filas relacionadas en el mensaje/reporte. Acordar si la comparación normaliza espacios o mayúsculas antes de comparar. Separar esta regla de la existencia/duplicidad contra solicitudes ya registradas. |
| 9 | **Alta** | **Duplicidad histórica de VIN solapa con validaciones de US004_4 y no define estados.** CA07 indica que el VIN ya fue cargado en otra carga o registro individual; RN01 prohíbe duplicados en general. US004_4 también verifica devolución previa activa/cerrada y otros estados de venta. No se define el sistema fuente ni si registros cancelados, rechazados o inactivos bloquean el VIN. | Asignar una sola historia al control de unicidad contra registros existentes. Si se mantiene en US004_3, definir la fuente consultada y alcance de estados; si forma parte de elegibilidad de negocio, trasladarlo a US004_4. Alinear RN01 con esas condiciones y evitar duplicar mensajes o consultas. |
| 10 | **Alta** | **El resumen de cifras de control mezcla validación con registro y no define qué cuentan los indicadores.** En v11.1 aparecen “Registros leídos”, “Cargados correctamente” y “Con errores”; el código de demostración deriva “Con errores” de filas distintas que tienen errores, mientras que “Cargados correctamente” se muestra como cantidad registrada en los textos de resultado. PB-005/RN-004/RN-005 separan validación, confirmación y registro, y exigen rechazo integral si hay errores. | Definir el total de filas realmente evaluadas, los registros sin errores y los registros con al menos un error como cantidades distintas; si se necesita el total de hallazgos, mostrarlo como otro conteo. Proponer “Registros sin errores” en lugar de “Cargados correctamente” durante validación. Reservar “cargados/registrados” para US004_5 tras confirmar y registrar. |
| 11 | **Media** | **El prototipo v11.1 concreta opciones de consulta, pero no el contrato completo del error.** Presenta errores por tipo o por línea, filtros por campo, un mensaje asociado a la fila y un máximo visible de 200 con indicación para descargar el resto. Los criterios originales no definen fila física frente a índice, etiqueta del campo, agrupación ni alcance del reporte; el prototipo anterior v10.2 ya no es la referencia más reciente. | Actualizar la especificación tomando v11.1 como referencia visual: fila física del Excel, campo(s) involucrado(s), causa, conteos de filas afectadas y acceso a todos los hallazgos. Confirmar si se conservan las vistas/filtros y el umbral de 200; si se truncan resultados, informar cuántos quedan fuera y asegurar que el archivo descargable incluya todos. No tratar el límite ni el formato como aprobados. |
| 12 | **Media** | **El prototipo v11.1 muestra resultados de UX que no son reglas aprobadas y contiene validación simulada.** El modal anuncia `.xlsx`/10 MB (US004_2), muestra “Carga parcial” y “Archivo cargado correctamente”, descarga de errores y “Cargar otro archivo”. La lógica embebida analiza CSV con reglas simplificadas; para otros archivos devuelve escenarios de ejemplo. | Usar la versión v11.1 únicamente como referencia de UX y separar en el backlog decisiones que correspondan a US004_2 (formato/tamaño). Mantener en US004_3 el resultado de validación sin persistencia. Acordar formalmente el texto del resultado, los filtros/descarga y la recuperación; no derivar del prototipo una regla de carga parcial, una validación real de `.xlsx` ni un contrato de integración. |
| 13 | **Media** | **“RNF01” y “RNF02” no son requerimientos no funcionales.** Una define la forma del mensaje y otra campos/cantidades del resumen; ambas son requisitos funcionales de presentación/datos. Además, CA01–CA07 repiten la misma referencia RNF01/RNF02. | Reubicar la estructura del mensaje y el resumen en criterios de aceptación o en una especificación de reporte trazable. Reservar RNF para atributos de calidad con medidas aprobadas. No inventar tiempos, volúmenes adicionales ni disponibilidad; el máximo confirmado de 1000 unidades corresponde a PB-005. |
| 14 | **Media** | **Los criterios repiten precondiciones y no son completamente observables.** Cada CA repite rol, acceso al módulo, selección del archivo y botón, aunque son pasos comunes. Las frases “Espero que se muestre” y “no se registran esos renglones” no especifican estado final ni resultado integral. También hay inconsistencias de ortografía y referencias `[RNF01]`/`[RN01]` en los mismos CA. | Reducir precondiciones repetidas; redactar cada caso Given/When/Then con el dato de entrada, regla concreta y resultado verificable. Usar “el sistema presenta…” y nombrar el estado final (validado, archivo rechazado, pendiente de confirmación); normalizar numeración, acentos y referencia exacta de RN. |
| 15 | **Media** | **La historia no sigue íntegramente PEP1 ni completa la trazabilidad disponible.** El encabezado superior está copiado de US001; los roles son lista y no tabla de responsabilidades; hay un apartado “Anexos” fuera del formato oficial. Requerimiento funcional/enlace Jira están vacíos, se marca “Muy alta” sin evidencia en el backlog consolidado y el documento técnico queda como placeholder. | Corregir el identificador, respetar secciones/campos/orden PEP1, usar tabla de roles y registrar `CMP000-RF002` como trazabilidad disponible. Mantener Jira, estimación, sprint, autoría, aprobación e impacto como pendientes cuando no haya fuente. No completar el diseño técnico con suposiciones. |

## 4. Huecos funcionales y ambigüedades por resolver

1. **Transacción:** si un solo registro falla, ¿se rechaza y no se persiste todo el archivo, como confirma PB-005, o se cargan los registros válidos? La fuente consolidada respalda rechazo integral; los CA/RN locales deben alinearse.
2. **Objeto de carga:** ¿cada fila representa una unidad agregada a una solicitud existente o una solicitud nueva? PB-005 y US004_5 no coinciden.
3. **Frontera de validaciones:** ¿qué comprobaciones exactas son sintácticas/de formato (US004_3) y cuáles consultan FSP/Element o evalúan elegibilidad (US004_4)?
4. **Reglas por campo:** ¿cuál es la matriz aprobada/versionada con obligatoriedad condicional, tipos, longitudes, formato y validaciones cruzadas?
5. **VIN corto:** ¿el usuario debe capturar exactamente 17 caracteres, o el sistema debe anteponer X según la instrucción del Excel? ¿La normalización se hace antes de validar duplicidad y buscar en FSP?
6. **Catálogos:** ¿cuáles se consultan en la hoja `Catalogos`, cuáles son listas de captura y cuáles se validan contra parámetros vigentes del sistema?
7. **Duplicidad:** ¿todos los registros de un VIN repetido en el archivo se marcan con error? ¿Qué registros históricos bloquean: activos, cerrados, cancelados o solo determinados estados?
8. **Cifras:** ¿qué conceptos exactos se muestran durante validación y cuáles solo después del registro? ¿El total excluye encabezados, instrucciones y filas vacías? ¿“Con errores” cuenta filas afectadas o hallazgos individuales?
9. **Errores y reporte:** v11.1 muestra hasta 200 errores y permite descargar el reporte completo. ¿Se aprueba ese límite y la descarga? ¿Qué formato/columnas tendrá el reporte y cómo se conserva mientras se corrige?
10. **Servicios de consulta:** cuando no es posible validar contra FSP/Element, ¿se detiene la validación del lote y qué mensaje/acción se presenta? US004_4 tiene un CA de servicio no disponible; evitar duplicar el escenario aquí.
11. **Trazabilidad fila/campo:** ¿la fila reportada es física en el Excel o número secuencial de registro, y qué etiqueta oficial se usa para cada columna?

## 5. Propuesta de separación de responsabilidades

| Historia | Responsabilidad propuesta | Resultado esperado |
|---|---|---|
| US004_2 | Aceptar/rechazar preliminarmente el archivo por formato, peso, estructura general, hoja y volumen. | Archivo apto para revisión detallada o rechazo por condición general; sin persistencia. |
| US004_3 | Validar la forma/contenido de los campos contra la matriz aprobada: obligatoriedad condicional, tipo, longitud, formato, catálogo y duplicidad dentro del archivo, si se confirma esta asignación. | Resultado detallado por fila/campo; no persistir. Un error debe hacer que el lote quede rechazado según PB-005, aunque v11.1 simule “Carga parcial”. |
| US004_4 | Validar reglas de negocio que requieren existencia, elegibilidad, consistencia con sistemas fuente y condiciones del proceso. Definir aquí la unicidad contra registros existentes si negocio la asigna a esta historia. | Resultado de elegibilidad y errores de negocio; no persistir. |
| US004_5 | Solicitar confirmación y registrar el conjunto completo solo cuando pasó todas las validaciones y la solicitud destino satisface RN-006. | Confirmación del usuario y registro integral o resultado explícito de fallo; nunca carga parcial no aprobada. |

La separación anterior es una propuesta de análisis. La decisión final debe resolver la diferencia entre PB-005 (una solicitud destino) y US004_5 (solicitud por fila).

## 6. Recomendaciones para reglas de negocio y criterios de aceptación

### 6.1 Reglas de negocio

| Regla actual | Problema | Recomendación |
|---|---|---|
| RN01 — Unidades duplicadas | Prohíbe duplicidad por VIN en la misma carga, entre cargas y por captura individual, pero no define estados o repositorio de referencia. Se solapa con US004_4. | Definir la unicidad por ámbito y estados. Si aplica a registros existentes, asignar una sola historia responsable de consultarlos y referenciar esa regla desde la otra. |
| RN02 — Duplicidad de VIN en el archivo | La regla es clara en intención, pero CA06 no define qué ocurrencia/grupo se reporta. | Mantenerla como política “cada VIN puede aparecer una sola vez por archivo”; agregar en el CA el comportamiento observable para todos los registros implicados conforme a la decisión de negocio. |
| RN03 — Registro de solicitudes | Está fuera de la responsabilidad de validación y sugiere registro de filas válidas, en conflicto con PB-005/RN-005 y con confirmación previa. | Retirarla de US004_3 o reemplazarla por una regla de no persistencia durante la validación. En US004_5 establecer que el registro ocurre solo después de validaciones completas y confirmación; rechazar el archivo íntegro ante cualquier error, según PB-005. |
| RNF01 — Estructura de mensajes | Formato de salida, no atributo no funcional. | Trasladar a criterio/contrato de reporte; definir número de fila, columna, mensaje y relación de errores. |
| RNF02 — Cifras de control | Conceptos funcionales; v11.1 etiqueta “Cargados correctamente” y sus estados afirman registro previo a la confirmación. Tampoco se distingue con claridad el número de filas afectadas del número total de hallazgos. | Sustituir durante validación por conteos definidos de filas leídas, sin error y con error; identificar por separado el total de hallazgos si es necesario. “Cargados/registrados” se reserva para US004_5. |

### 6.2 Criterios de aceptación sugeridos

Estos ejemplos requieren que se aprueben previamente el layout y la matriz de validaciones. No presuponen reglas particulares de VIN o catálogo que no estén confirmadas.

**CA — Reportar errores por fila y rechazar el lote íntegro**

> **Dado que** el archivo superó las validaciones generales de US004_2 y contiene al menos un registro que incumple una regla de la matriz aprobada  
> **Cuando** el sistema valida los registros del archivo  
> **Entonces** presenta cada error asociado a la fila física del archivo, los campos involucrados y la causa conforme al formato aprobado  
> **Y** informa el resultado como archivo rechazado  
> **Y** no registra ningún registro del archivo  
> **Y** presenta los conteos de filas leídas, sin error y con error conforme a las definiciones aprobadas  
> **Y** si limita la lista visible, informa cuántos hallazgos se muestran y permite consultar el reporte completo, si se aprueba la descarga sugerida por v11.1.

**CA — Validación completa sin errores**

> **Dado que** el archivo superó las validaciones generales y todos sus registros cumplen la matriz y reglas asignadas a esta historia  
> **Cuando** el sistema termina la validación  
> **Entonces** informa que la validación de US004_3 concluyó sin errores y permite continuar con la validación de negocio definida en US004_4  
> **Y** no registra todavía la información ni informa que ya fue cargada.

**CA — VIN duplicado dentro del mismo archivo**

> **Dado que** dos o más registros del mismo archivo contienen el mismo VIN según la regla de comparación aprobada  
> **Cuando** el sistema valida la duplicidad  
> **Entonces** identifica en el resultado las filas involucradas y las marca con el error de duplicidad  
> **Y** el archivo queda rechazado íntegramente conforme a PB-005.

El texto final de mensajes, los conteos y la regla de normalización del VIN deben aprobarse antes de convertir estos ejemplos en criterios cerrados.

## 7. Referencias examinadas

- [Historia US004_3](./US004_3_26057_MX%20Returns_Module_Validacion%20de%20datos%20del%20archivo%20de%20carga%20masiva.doc)
- [Propuesta US004_3 actualizada](./US004_3_26057_MX_Returns_Module_Validar_datos_del_archivo_de_carga_masiva_propuesta.md) — v0.2; incorpora las observaciones de v11.1 sin adoptar sus estados de carga parcial/registro.
- [Historia US004_4](./US004_4_26057_MX%20Returns_Module_Validacion%20de%20campos%20del%20archivo%20de%20carga%20masiva.doc)
- [Historia US004_5](./US004_5_26057_MX%20Returns_Module_Confirmar-la-carga-y-registrar-las-solicitudes.doc)
- [Propuesta US004_2](./US004_2_26057_MX_Returns_Module_Validar_archivo_de_carga_masiva_propuesta.md)
- [Product Backlog consolidado](../../../docs/product-backlog-consolidado-remarketing.md) — PB-005, RN-003 a RN-006.
- [Alcance funcional detallado](../../../docs/ELEMENT-REMARKETING-AlcanceFuncionalDetallado-V01.00%4020261013-1800HRS%20%281%29.docx) — CMP000-RF002 describe validación previa, hasta 1000 unidades, confirmación y rechazo integral.
- [Template Carga masiva solicitudes devolución unidades.xlsx](../../../Insumos/Template%20Carga%20masiva%20solicitudes%20devolucion%20unidades.xlsx) — hoja `Solicitudes de devolución` con 41 columnas (A:AO), filas de instrucciones y ejemplos, hoja `Catalogos`, longitudes, tipos e instrucciones condicionales; sus listas de validación no sustituyen la matriz aprobada del sistema.
- [Prototipo Flujo Ejecutivo v11.1](../../../Insumos/Flujo%20Ejecutivo_v11_1.html) — referencia visual del modal, indicadores, vistas por tipo/línea, filtros por campo, límite de 200 errores visibles, descarga y nuevo archivo. Sus estados “Carga parcial”/“Archivo cargado correctamente” contradicen PB-005/RN-004/RN-005; la lógica embebida es de demostración y no valida archivos `.xlsx` reales ni prueba integración.
- [Plantilla oficial PEP1](../../../.github/skills/user-story-analyst/assets/PEP1-UserStoryTemplate.md) y [skill user-story-analyst](../../../.github/skills/user-story-analyst/SKILL.md).
