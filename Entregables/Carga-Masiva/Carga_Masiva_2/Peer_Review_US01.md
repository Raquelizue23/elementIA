# Peer Review — US004_1: Descarga del layout para la carga

## 1. Identificación y alcance de la revisión

| Dato | Valor |
|---|---|
| Historia revisada | `US004_1_26057_MX Returns_Module_Descarga del layout para la carga.doc` |
| Resultado | **Requiere ajustes; no lista para desarrollo ni aprobación** |
| Alcance | Acceso al modal de carga masiva y descarga del archivo de plantilla |
| Fuentes contrastadas | Skill `user-story-analyst`, plantilla PEP1, historia US004_1, archivo Excel de referencia, prototipo Flujo Ejecutivo v10.2, Product Backlog consolidado, historia individual HU-PB-003 y alcance funcional detallado |
| Estado de las propuestas | Son recomendaciones de refinamiento; no sustituyen decisiones de negocio pendientes |

La revisión sigue el procedimiento de `user-story-analyst`: conservar el alcance confirmado, separar hechos de propuestas, hacer visibles las contradicciones y no inventar decisiones. Se revisó la historia como está documentada, sin modificarla.

## 2. Dictamen

La historia identifica la necesidad de descargar una plantilla y contiene escenarios útiles para el acceso al modal, el archivo descargado y el error técnico. Sin embargo, existe una **contradicción bloqueante sobre qué se carga** y el layout proporcionado no concuerda con la especificación de la historia ni con el objetivo de replicar el formulario individual. Además, el prototipo muestra un enlace de descarga visual, pero no descarga un archivo al activarlo.

Antes de construir la plantilla se requiere acordar el alcance de la carga y aprobar una única definición de columnas, obligatoriedad y catálogos. La historia puede conservarse como historia de acceso/descarga, pero debe dejar la selección, validación y registro del archivo a las historias posteriores.

## 3. Observaciones por historia

### US004_1 — Acceder a carga masiva y descargar el layout

| # | Prioridad | Hallazgo y evidencia | Ajuste recomendado / propuesta |
|---|---|---|---|
| 1 | **Bloqueante** | **El objeto de la carga no está alineado entre fuentes.** US004_1 habla de preparar varias solicitudes de devolución. En cambio, PB-005 del backlog consolidado y el alcance funcional describen cargar hasta 1000 **unidades dentro de una solicitud de Remarketing existente**, rechazar si esa solicitud ya tiene unidades y pedir confirmación antes de cargar. | Solicitar una decisión de negocio antes de fijar el layout: **(A)** cada fila crea una nueva solicitud, o **(B)** cada fila agrega una unidad a una solicitud existente. Actualizar título, beneficio, campos y enlaces de las historias conforme a la decisión. No presentar el prototipo como resolución de esta diferencia. |
| 2 | **Bloqueante** | **El número y composición de columnas no están definidos.** CA002 dice “layout aprobado por negocio” y deja `[PROPUESTA: 42 columnas]`. El Excel de referencia contiene encabezados de `A` a `AO` (**41 columnas**), no 42. Tampoco es equivalente al formulario individual descrito en HU-PB-003: incluye grupo económico, flota, número de unidad, marca, modelo, versión, año y número de motor; no incluye telemetría instalada/retirada ni quién administra la baja de placas. | Construir y aprobar una matriz de trazabilidad **campo de HU-PB-003 → columna del archivo → fuente/derivación → obligatoriedad/condición → validación**. Definir cuáles datos se capturan y cuáles se consultan por VIN; entonces actualizar el total de columnas y eliminar el placeholder de 42. No declarar 41 como diseño aprobado solo porque así está el archivo de referencia. |
| 3 | **Alta** | **El Excel contradice CA003.** La hoja `Solicitudes de devolución` contiene encabezados en la fila 2, límites/tipos/instrucciones en las filas 3–5 y tres filas de datos de ejemplo en las filas 6–8. CA003 pide que no haya filas de ejemplo que puedan procesarse. | Distribuir una plantilla limpia sin filas de solicitudes de ejemplo. Puede conservar una hoja de instrucciones/catálogos o filas de metadatos si la validación del archivo las excluye explícitamente. Definir junto con US004_2 qué fila contiene los encabezados, desde dónde comienzan los registros y qué hojas/filas se procesan. |
| 4 | **Alta** | **Las indicaciones del layout son contradictorias o incompletas.** RN02 enumera campos con listas desplegables, pero el Excel solo define validaciones de datos para tipo de placas, indicadores Sí/No, administración de tenencias, tipo de daño, tipo de ingreso, motivo y horario. La hoja `Catalogos` contiene entidades federativas, pero no se observó una validación de lista asociada en la hoja de captura. El horario sí tiene lista en el Excel y no aparece en RN02. | Decidir si el archivo tendrá listas desplegables o solo instrucciones y validación posterior. Después, mantener una sola fuente de catálogo y documentar por columna los valores exactos y el comportamiento para valores inválidos. Si se conservan catálogos de consulta, no describirlos como dropdowns sin confirmar que lo son. |
| 5 | **Alta** | **El Excel de referencia necesita depuración editorial/funcional.** La columna `Versión` tiene como instrucción “Modelo de la unidad”; filas de datos de ejemplo incluyen VIN que no corresponden a la longitud de 17 indicada, y varios campos/catálogos no reflejan de forma consistente su obligatoriedad. | Corregir encabezado, definición, formato y ejemplos de cada columna; después retirar las filas de ejemplo de la plantilla distribuida. Usar valores de prueba claramente identificados solo en un artefacto de QA separado, no en la plantilla operativa. |
| 6 | **Alta** | **La descarga no está implementada en el prototipo v10.2.** El modal muestra “Descargar plantilla”, pero el enlace tiene `href="#"`, no declara archivo descargable y al activarlo no se obtuvo ninguna descarga. Es evidencia de una maqueta visual, no del comportamiento final ni del archivo entregado. | Mantener el prototipo como referencia visual del modal, no como prueba de descarga. En la historia, definir como resultado comprobable que la acción entrega el archivo aprobado; señalar que el artefacto y su contenido deben aprobarse antes de cerrar el criterio. |
| 7 | **Alta** | **El contrato de descarga es incompleto y se mezcla un requerimiento funcional con uno no funcional.** RNF01 especifica nombre y carpeta local, pero no fija un contrato verificable de extensión, contenido, versión del layout o resultado del clic. El prototipo acepta `.xlsx`, `.xls` y `.csv` para **carga**; eso no determina el formato de la plantilla descargada. | Tratar nombre, formato y contenido del archivo como resultado funcional/criterio de aceptación. Mantener como propuesta el nombre existente `Template Carga masiva solicitudes devolucion unidades.xlsx` y confirmar nombre/extensión con negocio. En una aplicación web, especificar que el navegador inicia la descarga; no garantizar una carpeta local concreta que puede depender de la configuración del navegador. |
| 8 | **Media** | **CA001 incluye comportamiento de historias posteriores.** Además de abrir el modal y mostrar el enlace, define zona de selección/arrastre, botones Cancelar y Cargar archivo y la habilitación de este último. Eso amplía el foco de descarga y puede duplicar criterios de US004_2. | Conservar en esta historia solo la entrada al modal y la disponibilidad de la acción de descarga. Referenciar US004_2 para selección y carga; si se necesita probar el modal completo, mantenerlo como precondición o dependiente, evitando duplicar reglas de habilitación del archivo. |
| 9 | **Media** | **El escenario de error CA006 no define recuperación.** El texto “El servicio no está disponible intente más tarde” no especifica si se conserva el modal, si puede reintentarse, ni qué sucede si el archivo no llega a descargarse. | Especificar que, ante fallo de descarga, se informa el error sin indicar éxito, el modal permanece disponible y el usuario puede reintentar o cancelar. Confirmar con UX el texto final y si se ofrece una acción de reintento. |
| 10 | **Media** | **El alcance/roles y los metadatos no siguen la plantilla PEP1.** La historia usa “Roles activos” como lista sin responsabilidades, agrega “Anexos”, deja requisito funcional/enlace Jira vacíos y conserva un encabezado superior de `US001...`; el autor y el responsable en el historial tampoco coinciden. | Corregir el identificador/título arrastrado y completar los datos trazables o marcarlos “Pendiente” si no existen. En la versión refinada, usar la tabla de Roles Involucrados de PEP1 (Agente de EOL / Sistema con su responsabilidad) y conservar sus secciones y orden. No inventar aprobación, estimación ni sprint. |
| 11 | **Media** | **Fuera de alcance es circular.** “Las funcionalidades de Carga masiva y Crear registro se encuentran documentadas en sus correspondientes historias de usuario” incluye la capacidad de esta misma historia y no aclara el límite entre descargar, cargar y registrar. | Reemplazar por exclusiones concretas, por ejemplo: “validación del archivo, validación de registros y catálogos, confirmación y registro de solicitudes/unidades”, condicionadas a que la descomposición de historias quede alineada con la decisión de alcance del hallazgo 1. |

## 4. Ambigüedades y decisiones pendientes

1. **Qué representa cada renglón:** ¿una nueva solicitud de devolución o una unidad asociada a una solicitud existente?
2. **Identidad de la solicitud destino:** si es carga de unidades a una solicitud, ¿cómo se selecciona o identifica esa solicitud antes de descargar/preparar la plantilla?
3. **Esquema de columnas:** ¿qué campos son obligatorios, condicionales y opcionales? ¿Qué campos se obtienen del VIN y cuáles deben capturarse?
4. **Número oficial de columnas:** 42 es una propuesta escrita en CA002; la plantilla compartida tiene 41. No hay evidencia de aprobación de ninguno de esos números.
5. **Catálogos en el archivo:** ¿listas desplegables, hoja de consulta de catálogos o texto de instrucciones sin dropdowns? ¿Cuáles son los valores vigentes?
6. **Filas y hojas procesables:** ¿se procesa la hoja `Solicitudes de devolución` y se ignoran `Catalogos` e instrucciones? ¿Dónde empiezan los registros?
7. **Formato descargado:** confirmar extensión y nombre oficial. `.xlsx/.xls/.csv` aparece en el prototipo como formatos de carga, no como definición aprobada del archivo descargado.
8. **Correspondencia con el formulario individual:** el archivo incluye datos maestros adicionales y omite datos de telemetría y administración de baja de placas; falta decidir captura, consulta o exclusión.
9. **Autorización:** “perfil autorizado” no identifica el permiso requerido ni dónde se valida. Reutilizar el perfil existente si esa es la decisión de seguridad, y documentar la autorización sin inventar un rol nuevo.
10. **Error de descarga:** definir el texto aprobado, posibilidad de reintento y estado del modal tras el fallo.

## 5. Revisión de reglas de negocio y criterios de aceptación

### 5.1 Separación recomendada

- **Reglas de negocio (RN):** invariantes independientes de la pantalla: relación entre filas y solicitudes/unidades; campos que debe cubrir el layout; reglas de obligatoriedad/condicionalidad; valores de catálogo aprobados.
- **Criterios de aceptación (CA):** comportamiento verificable de la opción de menú, modal, descarga, contenido del archivo y manejo de errores.
- **Requerimiento de archivo descargado:** el nombre y la extensión no son por sí solos un RNF; conviene expresarlos como parte del CA de descarga. La carpeta de descarga local debe depender del comportamiento estándar del navegador salvo decisión técnica distinta.

### 5.2 Mejora propuesta para las reglas de negocio

La redacción siguiente es una **base para revisión**, no una decisión aprobada:

| ID sugerido | Regla refinada | Estado |
|---|---|---|
| RN01 | El layout debe representar los campos definidos para el alcance aprobado de la carga masiva y conservar la relación entre cada fila y su objeto de negocio (solicitud o unidad), según la decisión de negocio registrada. | Pendiente: resolver primero el objeto/caso de carga y aprobar el mapeo de campos. |
| RN02 | El layout debe identificar para cada campo su nombre, tipo/formato y condición de captura (obligatorio, condicional u opcional). Los valores de catálogo y su mecanismo de consulta deben corresponder a catálogos aprobados. | Pendiente: confirmar catálogo y si se permiten dropdowns. |
| RN03 | Las instrucciones, catálogos y encabezados no deben confundirse con filas de datos procesables; la definición de hoja, fila de encabezado y primera fila de datos debe ser consistente con la validación de archivo. | Pendiente: acordar contrato con US004_2. |

En RN01 y RN02 debe reemplazarse la expresión “al menos todos los datos” por una especificación verificable (campos y origen). Evitar fijar 42 o 41 columnas hasta que se apruebe la matriz de mapeo.

### 5.3 Reescritura sugerida de criterios de aceptación

Los siguientes criterios son una **propuesta de refinamiento**. Los campos marcados “pendiente” deben resolverse antes de aprobar la historia:

**CA01 — Abrir modal de carga masiva**

> **Dado que** el usuario con el perfil/permisos definidos se encuentra en la pantalla Devoluciones  
> **Cuando** selecciona “Carga masiva”  
> **Entonces** el sistema muestra el modal “Carga masiva” y la acción “Descargar plantilla”.  
> **Y** los controles de selección y carga de archivos se especifican en US004_2 para evitar duplicidad.

**CA02 — Descargar plantilla**

> **Dado que** el modal “Carga masiva” está visible y existe una versión aprobada del layout  
> **Cuando** el usuario selecciona “Descargar plantilla”  
> **Entonces** el navegador inicia la descarga del archivo aprobado con el nombre y extensión definidos  
> **Y** el archivo corresponde a la versión vigente del layout aprobada por negocio.

Nombre, extensión y versión: **pendientes de confirmación**. El nombre propuesto actualmente en RNF01 puede conservarse si negocio lo aprueba.

**CA03 — Estructura e instrucciones de la plantilla**

> **Dado que** el usuario abre el archivo descargado  
> **Cuando** consulta la plantilla  
> **Entonces** identifica los encabezados oficiales y, para cada campo, su formato y condición de captura  
> **Y** las hojas/filas de instrucciones o catálogos no se confunden con registros  
> **Y** no hay filas de ejemplo en el rango que US004_2 procese como solicitudes/unidades.

**CA04 — Valores permitidos**

> **Dado que** un campo depende de un catálogo  
> **Cuando** el usuario consulta la plantilla  
> **Entonces** encuentra los valores permitidos o una referencia a la fuente aprobada del catálogo  
> **Y** el mecanismo coincide con la decisión acordada (dropdown o catálogo/instrucciones de consulta).

No enumerar los valores hasta confirmar el catálogo fuente y su vigencia.

**CA05 — Error de descarga**

> **Dado que** ocurre un error al solicitar la plantilla  
> **Cuando** el sistema no puede entregar el archivo  
> **Entonces** informa que la descarga no se completó, no presenta un resultado exitoso y mantiene disponible el modal para reintentar o cancelar.

Confirmar el texto definitivo con negocio/UX.

**CA06 — Cerrar sin descargar/cargar**

> **Dado que** el modal de carga masiva está abierto  
> **Cuando** el usuario selecciona “Cancelar” o “Cerrar”  
> **Entonces** el modal se cierra y vuelve a la pantalla Devoluciones sin iniciar ninguna carga ni crear registros.

## 6. Recomendación de refinamiento y orden sugerido

1. Resolver el objeto de negocio de la carga (nuevas solicitudes vs. unidades para una solicitud existente) con Product Owner/negocio.
2. Aprobar la matriz de campos usando el formulario individual y el Excel compartido, y corregir el archivo de referencia (41 columnas, instrucciones incongruentes y filas de ejemplo).
3. Acordar si la plantilla lleva dropdowns o catálogos de consulta y cuál es su fuente vigente.
4. Definir el contrato de descarga: nombre/extensión/versión y comportamiento de error.
5. Actualizar US004_1 con esos acuerdos, corregir metadatos/plantilla PEP1 y coordinar criterios de selección/validación con US004_2.

## 7. Referencias examinadas

- [Historia US004_1](./US004_1_26057_MX%20Returns_Module_Descarga%20del%20layout%20para%20la%20carga.doc)
- [Template de referencia](../../../Insumos/Template%20Carga%20masiva%20solicitudes%20devolucion%20unidades.xlsx)
- [Prototipo Flujo Ejecutivo v10.2](../../../Insumos/Flujo%20Ejecutivo_v10_2.html) — modal “Carga masiva”; acción de descarga visual sin archivo asociado en el prototipo revisado.
- [Product Backlog consolidado](../../../docs/product-backlog-consolidado-remarketing.md) — PB-005 y RN-003 a RN-006.
- [Alcance funcional detallado](../../../docs/ELEMENT-REMARKETING-AlcanceFuncionalDetallado-V01.00%4020261013-1800HRS%20%281%29.docx) — función y consideraciones del proceso de carga masiva.
- [HU-PB-003: Registrar solicitud de devolución](../../HU-PB-003-Registrar-solicitud-de-devolucion-de-unidad.md) — campos del formulario individual usados en la comparación.
- [Plantilla oficial PEP1](../../../.github/skills/user-story-analyst/assets/PEP1-UserStoryTemplate.md) y [skill user-story-analyst](../../../.github/skills/user-story-analyst/SKILL.md).

