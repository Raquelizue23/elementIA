# Peer Review — US004_2: Validación del archivo de carga masiva

## 1. Identificación y alcance de la revisión

| Dato | Valor |
|---|---|
| Historia revisada | `US004_2_26057_MX Returns_Module_Validacion del archivo de carga masiva.doc` |
| Resultado | **Requiere refinamiento; no lista para desarrollo ni aprobación** |
| Alcance | Selección del archivo y validaciones generales de formato, tamaño, estructura, contenido vacío y límite de registros |
| Fuentes contrastadas | Skill `user-story-analyst`, plantilla PEP1, historia US004_2, archivo Excel de referencia, prototipo Flujo Ejecutivo v10.2, Product Backlog consolidado y alcance funcional detallado |
| Estado de las propuestas | Recomendaciones de refinamiento; los detalles no confirmados quedan explícitamente pendientes |

La revisión se limita a la historia US004_2 y su frontera con la descarga de plantilla (US004_1) y las validaciones de datos por renglón (US004_3). No se modificaron las fuentes ni la historia original.

## 2. Dictamen

La historia cubre los controles de archivo más importantes, pero **mezcla reglas confirmadas con valores que solo aparecen en una maqueta**, no define cómo identificar y contar las filas procesables y fija una estructura de 42 columnas que contradice el Excel de referencia. También existe una diferencia de alcance entre “solicitudes” en la HU y “unidades para una solicitud existente” en el Product Backlog.

El límite de **1000 unidades** y el rechazo integral de un archivo inválido están confirmados en el backlog consolidado. En cambio, la extensión y el peso máximo se preguntan como pendientes en el backlog; el prototipo v10.2 muestra `.xlsx`, `.xls` y `.csv`, con máximo 10 MB, pero esa representación no los convierte en decisiones aprobadas.

## 3. Observaciones por historia

### US004_2 — Validación del archivo de carga masiva

| # | Prioridad | Hallazgo y evidencia | Ajuste recomendado / propuesta |
|---|---|---|---|
| 1 | **Bloqueante** | **El objeto y la unidad de conteo no coinciden.** La historia describe “varias solicitudes” y RN01 limita 1000 solicitudes. PB-005 y RN-003 del Product Backlog consolidado se refieren a un archivo de hasta 1000 **unidades para una solicitud existente**; además, PB-005 indica rechazo si la solicitud ya tiene unidades asignadas. | Resolver y reflejar de forma consistente el alcance de PB-005: cada fila sería una unidad para la solicitud destino, no una nueva solicitud, si negocio confirma esa interpretación. Hasta entonces, marcar la semántica y la referencia a la solicitud destino como pendientes; no usar “solicitud”, “unidad” y “renglón” indistintamente. |
| 2 | **Bloqueante** | **Formato y tamaño se presentan como reglas aprobadas sin evidencia de aprobación.** RN04 fija `.xlsx` y 10 MB; CA02 rechaza cualquier formato distinto de `.xlsx`. El prototipo v10.2 muestra `.xlsx`, `.xls` y `.csv`, con máximo 10 MB. El Product Backlog pregunta expresamente qué formato y validaciones se requieren y si el límite incluye encabezados; no fija esos valores. | Solicitar aprobación del conjunto de formatos y del peso máximo antes de cerrar los criterios. Tratar el texto visible del prototipo y el RN04 actual como propuestas. Una vez decidido, aplicar el mismo contrato al selector, arrastrar y soltar, validación del cliente y validación del servidor. No inferir el formato de carga solo de que la plantilla descargada sea `.xlsx`. |
| 3 | **Bloqueante** | **El esquema exige 42 columnas, pero el Excel de referencia contiene 41.** RN02 define 42 columnas y CA04 rechaza archivos con estructura distinta. La hoja `Solicitudes de devolución` del Excel tiene columnas A:AO (41), sus encabezados están en la fila 2 y existe además una hoja `Catalogos`. Por lo tanto, el archivo indicado como referencia fallaría la regla escrita actualmente. | No fijar todavía “42”. Aprobar primero, en conjunto con US004_1, una matriz de esquema que determine hojas procesables, nombres/orden de columnas, campos requeridos y fila de encabezados. Después versionar el layout y validar contra esa versión. La cantidad actual (41) tampoco debe asumirse como aprobada solo porque aparece en el Excel. |
| 4 | **Bloqueante** | **El Excel contiene filas de datos de ejemplo, aunque la validación presupone distinguirlas de registros reales.** La hoja de captura presenta encabezados en fila 2, instrucciones/tipos en filas 3–5 y registros de ejemplo en filas 6–8; el archivo también contiene una hoja de catálogos. CA05 solo pregunta si no hay ningún renglón de solicitud. Si se sube el Excel de referencia tal cual, los ejemplos pueden contarse como registros y superar o satisfacer incorrectamente la validación de archivo vacío. | Entregar desde US004_1 una plantilla limpia, sin datos de ejemplo en el rango procesable. Definir aquí el nombre de la hoja de captura, fila de encabezado, primera fila de datos, hojas auxiliares permitidas y criterio para reconocer una fila vacía. Si se decide mantener ejemplos, deben residir fuera de la hoja/rango procesable y excluirse mediante una regla explícita. |
| 5 | **Alta** | **“Archivo sin solicitudes” no define qué se considera registro.** No aclara si se rechaza un libro sin filas, uno que contiene solo encabezados, filas en blanco, celdas con espacios o filas incompletas. Tampoco establece si basta con que una celda cualquiera tenga contenido para contar una unidad. | Definir que se cuenta únicamente una fila de datos de la hoja acordada y especificar la condición que la identifica (por ejemplo, qué campo clave debe estar presente). Definir el tratamiento de filas vacías o parcialmente vacías y diferenciar un libro vacío de uno que tiene encabezados pero cero registros. No llenar esa regla con supuestos hasta acordar el esquema. |
| 6 | **Alta** | **El límite de 1000 no define cómo se cuenta ni los límites inclusivos.** RN01 dice “hasta 1000 solicitudes”; CA06 prueba solo “más de 1000”. No dice expresamente que 1000 se acepta, si cuenta solo unidades/registros de datos o también encabezados/instrucciones, ni qué hacer con filas vacías intermedias. | Mantener la regla confirmada como **máximo de 1000 unidades** y añadir escenarios verificables para 1000 (aceptado) y 1001 (rechazado). Contar solo filas de datos válidas según la definición acordada; excluir encabezados, instrucciones, catálogos y filas vacías. Confirmar con negocio si las filas incompletas cuentan para el límite o se clasifican después por US004_3. |
| 7 | **Alta** | **La validación de estructura no define la hoja, versión ni tolerancias del encabezado.** RN02 exige nombre, cantidad y orden exactos; CA04 solo menciona encabezados/columnas. No se especifica cómo tratar una hoja adicional como `Catalogos`, encabezados duplicados, una columna vacía al final, espacios al inicio/final, diferencias de mayúsculas/acentos o un archivo con encabezados en otra fila. | Especificar el contrato del layout aprobado: hoja(s) permitida(s), fila de encabezado, nombres y orden canónicos, columnas adicionales/duplicadas, y si los encabezados se comparan literalmente o con normalización definida. Rechazar con un resultado claro cuando no se cumpla. Mantener el rechazo integral confirmado, sin persistir registros. |
| 8 | **Alta** | **La división entre validación general y validación por renglón no está explícita.** US004_3 declara fuera de alcance la validación de estructura, mientras US004_2 se encarga de estructura, vacío y límite. No se define el orden: selección, controles de tipo/peso, botón “Cargar archivo”, inspección del libro y luego validaciones por renglón. | Definir el flujo: prevalidaciones de archivo al seleccionarlo (si así se acuerda), validaciones de estructura/volumen al pulsar “Cargar archivo”, y solo si pasa, continuar con US004_3. Los errores generales de archivo deben distinguirse de errores de datos de una fila; no mezclar sus mensajes o estados. |
| 9 | **Alta** | **El resultado de archivos inválidos es incompleto.** CA02 menciona que el archivo no se acepta y el botón no se habilita; CA03 solo indica que no se acepta; CA04–CA06 no dicen si el archivo queda seleccionado, se puede quitar/reemplazar, si el modal sigue abierto o cómo se muestran varias fallas simultáneas. | Para cada rechazo, definir el mensaje, el control que queda disponible, si se conserva o limpia la selección y cómo puede el usuario corregir/reemplazar el archivo. Para validaciones realizadas al pulsar “Cargar archivo”, mantener el modal abierto y ofrecer una salida recuperable, salvo que UX defina otra cosa. Especificar si se reporta el primer error general o una lista de errores de archivo. |
| 10 | **Media** | **CA01 no cubre todos los controles de selección de forma testeable.** El prototipo muestra un selector individual (`multiple=false`), acepta visualmente `.xlsx`, `.xls`, `.csv`, el máximo textual de 10 MB y el botón “Cargar archivo” deshabilitado sin selección. CA001 supone que el formato y peso ya son admitidos, pero no describe comprobación al reemplazar, selección de archivo con formato no válido mediante drag & drop ni tamaño exactamente en el límite. | Mantener como hechos del prototipo solo la presentación del selector, la carga de un archivo a la vez y el estado inicial deshabilitado. Convertir las reglas efectivas en criterios una vez que negocio apruebe los formatos/peso. Añadir que se valida la selección tanto si se elige mediante explorador como si se arrastra. Definir el comportamiento al quitar o reemplazar un archivo. |
| 11 | **Media** | **El “RNF01 Procesando archivo” no es un requerimiento no funcional.** Describe comportamiento visible y control de interacción: indicador “Procesando…”, botón deshabilitado y bloqueo de una segunda carga. Es una condición funcional/UX. Además, su numeración se usa como referencia en CA04–CA06, aunque no aporta una restricción de calidad medible. | Mover el comportamiento de procesamiento a un criterio de aceptación del flujo de carga (probablemente esta historia o la historia que coordina la validación, según el diseño acordado). Mantener en RNF solo atributos de calidad con medidas acordadas; no inventar tiempos de respuesta. Definir qué estado se presenta en éxito, rechazo y falla técnica. |
| 12 | **Media** | **Las RNs repiten los criterios de aceptación y la numeración/nomenclatura es irregular.** RN01 (1000) se vuelve a describir en CA06; RN03 (archivo vacío) en CA05; RN04 (formato/tamaño) en CA02–CA03; RN02 (estructura exacta) en CA04. El primer criterio es `CA001` y los siguientes `CA02`–`CA06`. | Mantener las RNs como políticas compactas y estables (límite, esquema aprobado, archivos vacíos, tipos/peso una vez aprobados y rechazo integral). Usar los CAs para escenarios Given/When/Then observables y referenciar la RN correspondiente, sin copiar su texto. Renumerar de forma consecutiva y uniforme: CA01…CA06. |
| 13 | **Media** | **Adherencia parcial a PEP1 y trazabilidad débil.** La HU contiene el encabezado copiado de US001, lista “Roles activos” sin responsabilidades, una sección “Anexos” ajena a la estructura de PEP1, requisito funcional y Jira vacíos, placeholders de diseño/solución técnica y aprobación sin fecha. | Corregir el identificador de documento y conservar las secciones y campos de PEP1 en su orden. Usar tabla de roles con responsabilidades. Completar trazabilidad disponible o indicar “Pendiente”; no inventar aprobaciones, estimación ni sprint. Mover la información de procesamiento a CA, no dejarla como un RNF dentro de “Anexos”. |

## 4. Ambigüedades y preguntas que bloquean la aprobación

1. ¿Cada renglón representa una unidad que se agrega a una solicitud de Remarketing existente, como dice PB-005, o una solicitud nueva, como sugiere la HU?
2. Si el destino es una solicitud existente, ¿cómo se selecciona/identifica y qué condición de “solicitud sin unidades” debe comprobarse antes de validar el archivo?
3. ¿Qué formatos de carga se admiten: solo `.xlsx` o también `.xls` y `.csv`? ¿El prototipo v10.2 representa la decisión o solo una maqueta?
4. ¿Está aprobado el máximo de 10 MB? ¿“MB” usa unidad decimal o binaria y se acepta exactamente el límite?
5. ¿El máximo de 1000 aplica a unidades de datos? ¿Se cuentan filas incompletas? Confirmar que encabezados, instrucciones, catálogos y filas vacías no cuentan.
6. ¿Cuál es la hoja procesable, el encabezado oficial, la fila de inicio de datos y la cantidad/orden/nombre aprobado de columnas?
7. ¿Se permiten hojas auxiliares como `Catalogos`? ¿Se rechaza un libro que las omita o añada hojas?
8. ¿Cómo se comparan los encabezados: coincidencia literal o con reglas aprobadas para espacios, mayúsculas y acentos?
9. ¿Cómo se clasifica una fila con una sola celda, espacios o algunos campos capturados: fila vacía, registro incompleto (US004_3) o error de estructura?
10. ¿Cómo se comunica y recupera el usuario de cada error? ¿Se reportan varios errores generales o solo el primero?
11. ¿Qué formatos de archivo corrupto, protegido con contraseña o no legible se rechazan y con qué mensaje?
12. ¿Qué duración/umbral se espera para procesar hasta 1000 unidades? No hay SLA cuantificado en las fuentes; se requiere definición del responsable de producto/arquitectura si aplica.

## 5. Mejora de reglas de negocio y criterios de aceptación

### 5.1 Reglas de negocio propuestas

Los detalles de formato, tamaño y esquema se marcan como pendientes, no como decisiones confirmadas.

| ID sugerido | Regla refinada | Estado |
|---|---|---|
| RN01 | El archivo contiene como máximo 1000 unidades de datos para una solicitud destino. Encabezados, instrucciones, hojas de catálogo y filas vacías no forman parte del conteo. | El tope de 1000 unidades está confirmado; solicitud destino y definición de fila procesable requieren alineación con PB-005. |
| RN02 | La hoja de captura y su estructura deben coincidir con una versión aprobada del layout: hoja procesable, encabezados, orden y cantidad de columnas, fila de encabezado y primera fila de datos. | Pendiente aprobar layout con US004_1; no fijar 42 columnas mientras el Excel de referencia presenta 41. |
| RN03 | Se rechaza el archivo completo cuando no contiene filas de datos procesables o incumple una validación general obligatoria. No se inicia el registro de ninguna unidad a partir de un archivo rechazado. | Rechazo integral confirmado en RN-005 del backlog. Precisar frontera del registro con la historia de procesamiento. |
| RN04 | Solo se admiten los formatos de archivo y el tamaño máximo aprobados por negocio. | Pendiente: `.xlsx` frente a `.xlsx/.xls/.csv`; límite de 10 MB aparece en el prototipo, no en una regla confirmada. |
| RN05 | Las validaciones generales de archivo preceden a las validaciones de contenido por renglón de US004_3; un archivo que no las supere no avanza a procesamiento de datos. | Propuesta de orden/orquestación que debe validarse con las historias relacionadas. |

La regla actual RN02 “rechazo integral” mezcla política y detalles de implementación. Se recomienda separar el rechazo sin parcialidad (RN03) de la definición concreta de estructura (RN02).

### 5.2 Criterios de aceptación sugeridos

Usar los siguientes criterios como base tras confirmar los parámetros entre corchetes. La selección de un archivo puede validar de inmediato su tipo/tamaño si se decide así; el botón “Cargar archivo” debe ser el disparador inequívoco de la revisión del contenido del libro.

**CA01 — Selección de un archivo**

> **Dado que** el modal de Carga masiva está abierto  
> **Cuando** el Agente de EOL selecciona o arrastra un único archivo que cumple el formato y tamaño aprobados  
> **Entonces** el sistema muestra el nombre y tamaño del archivo, permite retirarlo o reemplazarlo y habilita “Cargar archivo”.

**CA02 — Formato no permitido**

> **Dado que** el usuario intenta seleccionar o arrastrar un archivo con una extensión o contenido no admitidos  
> **Cuando** el sistema valida el archivo  
> **Entonces** no habilita su carga, informa el formato permitido vigente y permite seleccionar otro archivo.

Formatos permitidos y mensaje: **pendientes de aprobación**. La validación no debe depender únicamente del nombre/extensión declarados por el usuario.

**CA03 — Tamaño excedido**

> **Dado que** el usuario selecciona un archivo cuyo tamaño supera el máximo aprobado de `[LÍMITE]`  
> **Cuando** el sistema valida el archivo  
> **Entonces** no habilita su carga, informa el límite vigente y permite seleccionar otro archivo.

El valor del límite y la aceptación del caso de tamaño exactamente igual al límite deben confirmarse.

**CA04 — Estructura válida/inválida**

> **Dado que** el usuario seleccionó un archivo y pulsa “Cargar archivo”  
> **Cuando** el sistema valida la hoja y estructura contra la versión aprobada del layout  
> **Entonces**, si coinciden hoja, encabezados, cantidad y orden de columnas, el archivo puede continuar a las validaciones por renglón de US004_3  
> **Y**, si existe una diferencia, se rechaza el archivo completo, se informa el motivo y no se inicia el registro de unidades.

La regla exacta de comparación, nombre de hoja, fila del encabezado y versión de layout deben quedar documentados.

**CA05 — Archivo sin datos**

> **Dado que** el archivo cumple la estructura y contiene los encabezados requeridos  
> **Y** no contiene ninguna fila que cumpla la definición aprobada de “unidad de datos”  
> **Cuando** el sistema valida el archivo  
> **Entonces** rechaza el archivo, informa que no contiene unidades para procesar y no inicia el registro.

**CA06 — Límite máximo de unidades**

> **Dado que** el archivo contiene `[1000]` filas de datos de unidades en la hoja procesable  
> **Cuando** el sistema valida el volumen  
> **Entonces** acepta el volumen máximo y continúa la validación.

> **Dado que** el archivo contiene `[1001]` filas de datos de unidades  
> **Cuando** el sistema valida el volumen  
> **Entonces** rechaza el archivo completo, informa que excede el máximo de 1000 unidades y no inicia el registro.

La cifra de 1000 está confirmada para unidades; definir si filas incompletas se cuentan en este paso o en US004_3.

**CA07 — Estado durante el procesamiento**

> **Dado que** el Agente de EOL inicia la validación del archivo  
> **Cuando** el procesamiento está en curso  
> **Entonces** el sistema comunica el estado “Procesando…” y evita iniciar una segunda carga hasta que finalice la operación.

Este comportamiento proviene del RNF01 actual y debería clasificarse como criterio funcional/UX. Texto final y alcance de bloqueo quedan por confirmar.

## 6. Recomendaciones para completar la definición

1. Alinear US004_2 con PB-005 y establecer si procesa unidades para una solicitud existente; actualizar “solicitudes” por “unidades” donde corresponda.
2. Acordar formato y tamaño máximo. No tomar los 10 MB ni los formatos de v10.2 como aprobados sin decisión de negocio.
3. Aprobar el esquema único junto con US004_1. La historia actual pide 42 columnas y el Excel tiene 41; el Excel también contiene instrucciones, filas de ejemplo y una hoja de catálogo.
4. Publicar una plantilla operativa limpia y determinar cómo identificar encabezados, hojas, datos reales, filas vacías y registros incompletos.
5. Separar las validaciones generales de US004_2 de las validaciones de campos/reglas de negocio por fila en US004_3; documentar el orden del proceso y el estado/mensajes en cada resultado.
6. Reescribir las RNs como invariantes y los CAs como escenarios observables; corregir identificadores de CA y conformar roles/metadatos a PEP1.

## 7. Referencias examinadas

- [Historia US004_2](./US004_2_26057_MX%20Returns_Module_Validacion%20del%20archivo%20de%20carga%20masiva.doc)
- [Template Carga masiva solicitudes devolucion unidades.xlsx](../../../Insumos/Template%20Carga%20masiva%20solicitudes%20devolucion%20unidades.xlsx) — hoja `Solicitudes de devolución`, encabezados A:AO (41), instrucciones y ejemplos; hoja `Catalogos`.
- [Prototipo Flujo Ejecutivo v10.2](../../../Insumos/Flujo%20Ejecutivo_v10_2.html) — modal, selector individual, `accept` para `.xlsx/.xls/.csv`, texto de máximo 10 MB, carga deshabilitada sin archivo. Se toma como referencia de UI, no como fuente de aprobación de reglas.
- [Product Backlog consolidado](../../../docs/product-backlog-consolidado-remarketing.md) — PB-005, RN-003 a RN-006 y preguntas pendientes de layout/formato.
- [Alcance funcional detallado](../../../docs/ELEMENT-REMARKETING-AlcanceFuncionalDetallado-V01.00%4020261013-1800HRS%20%281%29.docx) — consideraciones de carga, validación, confirmación y rechazo.
- [Historia US004_3](./US004_3_26057_MX%20Returns_Module_Validacion%20de%20datos%20del%20archivo%20de%20carga%20masiva.doc) — frontera con validación de datos por renglón.
- [Plantilla oficial PEP1](../../../.github/skills/user-story-analyst/assets/PEP1-UserStoryTemplate.md) y [skill user-story-analyst](../../../.github/skills/user-story-analyst/SKILL.md).

