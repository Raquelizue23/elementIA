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
| Autor                | Pendiente de confirmar |
| Versión             | 0.2 (propuesta para revisión) |
| Fecha de Versión    | 2026-11-17 |
| Aprobado por         | Pendiente |
| Fecha de Aprobación | Pendiente |

## Historial de Cambios

| Versión | Motivo del Cambio | Realizado por | Fecha |
| -------- | ----------------- | ------------- | ----- |
| 0.1 | Refinamiento preliminar de US004_4 con base en Peer Review US04, PB-005/RN-003 a RN-006 y referencias de layout/prototipo; decisiones pendientes visibles | Pendiente de confirmar | 2026-11-13 |
| 0.2 | Se incorporan las condiciones no vacías de la columna H de la matriz de validaciones y se explicita su discrepancia con la regla de solicitudes previas asignada a US004_3 | Pendiente de confirmar | 2026-11-17 |
| 0.3 | Se actualiza el flujo para aceptar e incorporar las filas que superan las validaciones de US004_2, US004_3 y US004_4, permitir resultados parciales y separar la carga de filas del registro final de la solicitud | Pendiente de confirmar | 2026-11-17 |

---

# Historia de Usuario

| Campo                       | Valor |
| --------------------------- | ----- |
| Enlace Jira/Azure DevOps    | Pendiente |
| Resumen                     | Validar las unidades de la carga masiva, incorporar las que superen todas las validaciones y reportar las que presenten errores, sin registrar la solicitud de devolución |
| Título de la Historia      | US004_4_26057_MX_Returns Module_Validar e incorporar registros válidos de la carga masiva |
| Requerimiento Funcional     | CMP000-RF002 |
| Estimación                 | Pendiente; no definida en las fuentes revisadas |
| Sprint                      | Pendiente; no definido |
| Nivel de Impacto de Negocio | Muy alta según la historia original; pendiente de confirmar |

---

# Descripción

Al seleccionar **Cargar archivo** en el modal de la imagen de entrada, el sistema ejecuta sobre cada registro las validaciones de las historias US004_2, US004_3 y US004_4. Esta historia define el resultado consolidado de ese flujo: incorpora a la carga únicamente los registros que superaron todas las validaciones y presenta por separado los registros no incorporados con sus errores. Por ello, un archivo puede concluir con carga parcial.

La incorporación de filas válidas **no equivale al registro ni confirmación de la solicitud de devolución**. US004_4 termina al mostrar el resultado de la carga (registros leídos, cargados correctamente y con errores); no confirma ni registra la solicitud. El momento y la historia responsable del registro final de la solicitud deben quedar definidos en el flujo posterior.

Las validaciones de negocio de US004_4 consideran la existencia y elegibilidad de la unidad en FSP/Element; la consistencia de Grupo económico, Flota, Marca, Modelo, Versión y Año contra FSP, y la de #Motor cuando se proporcione; la regla del tercer carácter del atributo denominado “breakdown”; el odómetro mayor que cero y menor o igual a 999,999; y el rango permitido para la fecha de recolección.

**Trazabilidad y separación de responsabilidades:**

- El alcance actualizado indicado para esta propuesta permite incorporar los registros que superen las validaciones y reportar errores en las demás filas. Esto contradice PB-005/RN-005 del backlog vigente, que dispone rechazo total y no define aceptación parcial; se requiere alinear el backlog y la historia que cubra la confirmación/registro final. Hasta esa actualización, este documento refleja el nuevo contexto solicitado y no debe interpretarse como aprobación del cambio de backlog.
- El Excel de referencia contiene una hoja “Solicitudes de devolución” con 41 columnas de información de unidad, además de la hoja “Catalogos”. La columna H de [Tabla de validaciones-carga-masiva.xlsx](../../../Area%20de%20Trabajo/Tabla%20de%20validaciones-carga-masiva.xlsx) especifica condiciones para VIN y breakdown, comparación de Marca, Modelo, Versión y Año con FSP, comparación condicional de #Motor, límites del odómetro y rango de fecha de recolección. Esta matriz se incorpora como fuente funcional de esta propuesta; las condiciones cuya redacción sea incompleta, contradictoria o dependa de una definición externa se conservan como pendientes de aclaración, no como decisiones aprobadas.
- US004_2 valida las condiciones generales del archivo y layout y determina los registros que entrega a las siguientes etapas. US004_3 valida los datos de campo y su propuesta v2.1 consulta si el VIN está asociado a una solicitud de Devoluciones previamente registrada, sin filtrar por estatus. La matriz agrega reglas distintas para solicitudes activas y cerradas del mismo proceso; se debe acordar si US004_3 se ajusta para cubrirlas o si US004_4 recibe un resultado suficiente, sin repetir la misma consulta.
- La historia original de US004_4 describe un archivo con “varias solicitudes”, distinto de PB-005 y del Excel, que describen unidades para una solicitud destino. Esta propuesta sigue PB-005/Excel y considera una fila como una unidad para la solicitud destino; el modelo y la forma de identificar la solicitud destino requieren confirmación antes de aprobar la historia.
- La imagen [Historia_04_Imagen1](../../../Area%20de%20Trabajo/Historia_04_Imagen1.png) muestra la selección del archivo y las acciones “Cancelar” y “Cargar archivo”, que inicia el flujo de validaciones. La imagen [Historia_04](../../../Area%20de%20Trabajo/Historia_04.png) muestra el resultado consolidado posterior a US004_2, US004_3 y US004_4: registros leídos, cargados correctamente, con errores, detalle y descarga del reporte. Estas imágenes son la referencia visual proporcionada para el nuevo alcance; no definen por sí solas el mecanismo de persistencia ni el registro final de la solicitud.
- El prototipo Flujo Ejecutivo v11.1 es una referencia visual adicional. Sus cifras o etiquetas no sustituyen los conteos de las imágenes aprobadas para esta propuesta ni definen por sí solas el mecanismo de carga.

**Decisiones pendientes para aprobación funcional:**

- Aprobar la fuente autoritativa para VIN y breakdown y los estados de unidad elegibles. Resolver la discrepancia entre la columna H de la matriz, que bloquea una solicitud de devolución activa y una previamente cerrada para el mismo proceso, y el CA08 de US004_3 v2.1, que consulta si el VIN aparece en una solicitud previamente registrada sin filtrar por estatus. Definir “activa”, “cerrada” y “mismo proceso”, además de cuál resultado prevalece; no ejecutar ambas consultas ni rechazar con reglas potencialmente distintas sin acuerdo.
- Definir el mapeo plantilla–FSP para Grupo económico, Flota, Marca, Modelo, Versión, Año y #Motor; la matriz H especifica comparación con FSP para Marca, Modelo, Versión y Año, y para #Motor solo si el usuario proporciona un valor. Las condiciones H para Grupo económico y Flota no indican una comparación de igualdad; las columnas de catálogo indican que deben existir en Element dentro de FSP. Confirmar la regla para esos campos y las reglas de comparación, normalización, campos nulos y mensajes.
- Confirmar qué atributo de FSP se denomina “breakdown”, cómo se obtiene, cómo se identifica su tercer carácter y qué hacer si el atributo es nulo o tiene menos de tres caracteres. La regla original propone aceptar `E` o `L`.
- Aprobar el calendario de días hábiles y festivos, la zona horaria, la inclusividad de los extremos y qué significa sumar 1 mes (por ejemplo, el ajuste aplicable cuando el día no existe en el mes de destino). La columna H define inicio = fecha del sistema + 3 días hábiles; fin = fecha de inicio + 1 mes, y si la fecha final cae en día inhábil se traslada al siguiente día hábil. Se conserva esa fórmula, sin asumir si ambos límites son inclusivos.
- Confirmar qué comportamiento aplica cuando el odómetro es nulo o no numérico; US004_3 valida los tipos y campos que le corresponden, mientras que US004_4 verifica que el valor sea mayor que 0 y menor o igual a 999,999.
- Identificar los servicios requeridos y sus contratos, y acordar qué se considera indisponibilidad o respuesta incompleta. La fuente de US004_4 propone un mensaje, pero no define servicios, timeout, reintentos o SLA.
- Confirmar la definición y el alcance del término “cargado correctamente”: esta propuesta lo usa para una fila que superó las validaciones de US004_2, US004_3 y US004_4 y fue incorporada a la carga, sin implicar registro final de la solicitud. Confirmar también cómo se conservan esos registros y cómo se recuperan para el paso posterior.
- Aprobar la fórmula de conteos y el contenido del reporte. La referencia visual muestra total de registros leídos, cargados correctamente y con errores, así como detalle por fila y descarga del reporte; falta acordar tratamiento de filas con múltiples errores, errores técnicos y cantidad máxima de errores mostrados.

La propuesta no resuelve por inferencia las decisiones anteriores ni amplía la carga a varias solicitudes. La evaluación de elegibilidad se considera pendiente de cerrar hasta que negocio apruebe los estados, fuentes y reglas citados.

## Historia

**Como** Agente de EOL

**Quiero** que el sistema valide la elegibilidad de las unidades y las reglas de negocio de sus datos contra las fuentes autorizadas

**Para** incorporar las unidades que superen todas las validaciones y conocer cuáles deben corregirse, antes de registrar la solicitud de devolución.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL | Inicia la carga masiva y consulta el resultado de las validaciones y los errores por fila. |
| Sistema | Ejecuta y consolida las validaciones de US004_2, US004_3 y US004_4; incorpora los registros que superan todas las validaciones; presenta los errores de los registros no incorporados; no registra la solicitud de devolución. |
| Propietario de FSP/Element | Proporciona, sujeto a contrato por aprobar, los datos de unidad usados para comprobar existencia, elegibilidad y consistencia. |

---

# Criterios de Aceptación

## CA01 — VIN localizado en la fuente de unidades

**Dado que** US004_2 entregó una fila y US004_3 terminó las validaciones de datos que le corresponden

**Cuando** US004_4 consulta la fuente autorizada de unidades definida en la matriz aprobada usando el VIN validado

**Entonces** si encuentra la unidad, continúa con las validaciones de elegibilidad y consistencia que apliquen

**Y** si no encuentra la unidad, reporta un error asociado al número físico de fila y al campo VIN, con el mensaje aprobado para “unidad no encontrada”

**Y** no incorpora la fila como registro cargado si no supera todas las validaciones de las historias US004_2, US004_3 y US004_4.

**Pendiente de aprobación:** fuente autoritativa, nombre final del mensaje y regla de normalización del VIN. La columna H también define condiciones de elegibilidad del VIN, que se detallan en CA02. La discrepancia sobre solicitudes activas/cerradas frente a cualquier solicitud previa se debe resolver según lo indicado en CA02; una vez resuelta, la consulta del historial deberá ejecutarse una sola vez.

---

## CA02 — Estatus y condiciones de elegibilidad

**Dado que** la unidad fue localizada en los registros de Element dentro de FSP

**Cuando** el sistema evalúa el estatus de la unidad y el historial de solicitudes de devolución conforme a las condiciones 2, 3 y 4 de la columna H de la matriz

**Entonces** si la unidad tiene un estatus configurado como elegible, no existe una solicitud de devolución activa para el VIN y no existe una solicitud previamente cerrada para el mismo proceso de devolución, continúa con las validaciones restantes

**Y** si una o más condiciones no se cumplen, reporta para la fila física cada condición incumplida, el dato relacionado y la causa correspondiente conforme al catálogo de mensajes aprobado

**Y** la consulta del historial de solicitudes se ejecuta una sola vez; la historia responsable y el resultado que debe aplicar quedan sujetos a la resolución de la discrepancia descrita a continuación.

**Pendiente de aprobación:** valores de estatus elegibles; definiciones de “activa”, “cerrada” y “mismo proceso”; y precedencia entre estas condiciones de la matriz y el CA08 de US004_3 v2.1, que rechaza un VIN registrado previamente en cualquier estatus. La matriz y US004_3 no son equivalentes: hasta que negocio determine cuál regla prevalece, este criterio no está listo para aprobación ni desarrollo. El marcador “estatus configurado como elegible ¿?” de la matriz no constituye una lista de estados aprobados.

---

## CA03 — Código de breakdown elegible

**Dado que** la unidad fue localizada y la matriz aprobada identifica el atributo de FSP denominado “breakdown” y su fuente

**Cuando** el sistema evalúa el tercer carácter de ese atributo

**Entonces** si el tercer carácter es `E` o `L`, considera cumplida esta regla

**Y** si es distinto de `E` y `L`, reporta un error para la fila física asociado a la validación de elegibilidad

**Y** si el atributo es nulo o tiene menos de tres caracteres, reporta que no fue posible cumplir la regla conforme al mensaje aprobado, sin tratarlo como un valor válido.

**Pendiente de aprobación:** identificación del atributo, origen exacto en FSP, sensibilidad a mayúsculas/minúsculas y texto final de los mensajes.

---

## CA04 — Consistencia de atributos de unidad contra FSP

**Dado que** la unidad fue localizada y la matriz mapea los campos aplicables del archivo con atributos de FSP

**Cuando** el sistema compara Marca, Modelo, Versión y Año contra los valores de esos campos registrados en FSP, y compara #Motor contra FSP únicamente si se proporcionó un valor en el archivo

**Entonces** si uno o más valores no coinciden conforme a la regla de comparación aprobada, reporta para la fila física cada campo discrepante y su nombre de layout

**Y** si #Motor no fue proporcionado, no ejecuta la comparación de ese campo

**Y** para Grupo económico y Flota verifica que los valores existan en los registros de Element dentro de FSP, de acuerdo con la condición indicada en la columna “Valores de catálogo”; no los trata como comparación de igualdad hasta que se apruebe esa regla

**Y** si un atributo requerido no está disponible en FSP, reporta que no fue posible comparar ese atributo; no lo presenta como discrepancia del archivo.

**Pendiente de aprobación:** confirmar el mapeo de cada campo, y si Grupo económico y Flota solo requieren existencia o también igualdad contra un valor relacionado de FSP; reglas de comparación/normalización para mayúsculas, espacios, acentos y valores nulos, y mensajes finales.

---

## CA05 — Venta EOL con pago procesado

**Dado que** la unidad fue localizada y la matriz aprobada define la fuente y el indicador de pago de una venta EOL

**Cuando** el sistema evalúa si ya se procesó un pago para una venta EOL asociada a la unidad

**Entonces** si el pago cumple la condición aprobada para bloquear la devolución, reporta un error para la fila física e identifica la causa conforme al mensaje aprobado

**Y** si no se ha procesado el pago, esta condición no genera un error

**Pendiente de aprobación:** fuente, significado del evento “pago procesado”, relación entre estatus del proceso y pago, y tratamiento de una respuesta sin dato. No se infiere que un estatus nominal implique por sí solo un pago.

---

## CA06 — Rango de fecha para tipo de ingreso Recolección

**Dado que** el tipo de ingreso de la fila es `RECOLECCIÓN` y US004_3 validó la presencia y el formato de la fecha de recolección

**Cuando** el sistema compara la fecha capturada contra el rango calculado conforme a RN05

**Entonces** calcula el límite inicial como la fecha del sistema más 3 días hábiles

**Y** calcula el límite final un mes después del límite inicial y, si esa fecha cae en un día inhábil, lo desplaza al siguiente día hábil

**Y** reporta un error asociado a la fila física y al campo “Fecha de recolección” cuando la fecha quede fuera del rango aprobado

**Y** no aplica el rango de recolección a filas cuyo tipo de ingreso sea `ENTREGA DIRECTA`.

**Pendiente de aprobación:** inclusividad de ambos límites, calendario de días hábiles/festivos, zona horaria, cálculo del mes en fin de mes y tratamiento de fecha/hora de recolección en `ENTREGA DIRECTA`. La regla fuente de la columna H no especifica si los límites son inclusivos.

---

## CA07 — Rango permitido para el odómetro

**Dado que** US004_3 entregó una fila que superó las validaciones de datos que le corresponden

**Cuando** el sistema valida el odómetro conforme a la condición de la columna H de la matriz

**Entonces** considera válido únicamente un valor numérico mayor que 0 y menor o igual a 999,999

**Y** si el valor es 0, menor que 0 o mayor que 999,999, reporta un error asociado al número físico de fila y al campo “Odómetro (km)”

**Y** no repite las validaciones de obligatoriedad y tipo de dato asignadas a US004_3

**Pendiente de aprobación:** confirmar que US004_3 bloquea los valores ausentes o no numéricos antes de esta etapa. El límite inferior es estrictamente mayor que cero y el límite superior es inclusivo según la matriz.

---

## CA08 — Resultado consolidado y carga parcial de registros válidos

**Dado que** el usuario seleccionó un archivo y el sistema terminó las validaciones de US004_2, US004_3 y US004_4 para sus registros

**Cuando** presenta el resultado consolidado de la carga masiva

**Entonces** muestra el total de registros leídos, el total de registros cargados correctamente y el total de registros con errores, de acuerdo con la referencia visual [Historia_04](../../../Area%20de%20Trabajo/Historia_04.png)

**Y** incorpora a la carga cada registro que superó todas las validaciones de US004_2, US004_3 y US004_4

**Y** excluye de la carga cada registro que presentó uno o más errores y muestra su número de fila, los campos involucrados y los errores encontrados

**Y** cuando algunos registros pasan todas las validaciones y otros presentan errores, informa un resultado de “Carga parcial” y conserva los registros válidos cargados

**Y** cuando todos los registros pasan las validaciones, informa que todos fueron cargados correctamente; cuando ninguno las pasa, informa que no hubo registros cargados correctamente y presenta los errores

**Y** permite consultar el detalle de errores y descargar el reporte de errores, según las acciones representadas en [Historia_04](../../../Area%20de%20Trabajo/Historia_04.png)

**Y** no registra ni confirma la solicitud de devolución; la carga de registros válidos no equivale al registro final de la solicitud.

**Regla de conteo propuesta:** cada registro se cuenta una sola vez; los registros cargados correctamente más los registros con errores deben ser iguales a los registros leídos, una vez que todos tengan resultado. Si un registro contiene varios errores, se incluye una vez en el conteo “Con errores” y todos sus errores aparecen en el detalle.

**Pendiente de aprobación:** si el registro aceptado se guarda como borrador, en una lista temporal o en otra entidad antes del registro de la solicitud; qué ocurre al cerrar el modal o cargar otro archivo; y el límite de errores visibles. La persistencia debe conservar las filas aprobadas sin marcar la solicitud como registrada.

---

## CA09 — Servicio requerido no disponible

**Dado que** una regla de este flujo requiere consultar un servicio identificado en el contrato aprobado

**Cuando** el servicio no responde o devuelve una respuesta que impide completar la validación

**Entonces** informa que no fue posible completar la validación dependiente y no incorpora como cargado ningún registro cuya validación esté incompleta

**Y** no clasifica la condición como VIN inexistente, atributo discrepante o unidad no elegible

**Y** no registra ni confirma la solicitud de devolución

**Mensaje existente en la HU fuente, sujeto a aprobación:** “Alguno de los servicios requeridos para la carga no está disponible, intente más tarde”.

**Pendiente de aprobación:** servicios cubiertos, criterios para timeout/respuesta inválida, si se conservan otros registros que sí completaron todas las validaciones, el tratamiento de los conteos y posibilidad de reintentar. No se define SLA ni política de reintentos en las fuentes.

---

# Fuera de Alcance

- Seleccionar el archivo, validar extensión/tamaño, hoja, encabezados, layout, filas vacías y límite de 1000 unidades: US004_2.
- Validar obligatoriedad, longitud, tipo, formato, estructura de campos, catálogos y VIN repetidos dentro del archivo: US004_3.
- Ejecutar más de una consulta al historial de solicitudes para validar las condiciones de la matriz: la asignación y precedencia frente al CA08 de US004_3 v2.1 deben resolverse; la misma consulta no debe duplicarse entre historias.
- Confirmar o registrar la solicitud de devolución; esta historia termina después de incorporar los registros válidos a la carga y mostrar el resultado consolidado.
- Definir el mecanismo técnico exacto de persistencia de los registros válidos aceptados (borrador, temporal u otro), pendiente de decisión técnica; esta historia sí requiere que dichos registros queden incorporados a la carga.
- Definir o administrar estados, catálogos, matriz de elegibilidad, contratos de APIs o reglas de configuración que no estén aprobados como insumos para esta historia.
- Aplicar un límite de errores visibles o definir el formato de exportación del reporte; se mantienen pendientes de aprobación funcional/UX.

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01 | Aceptación por registro y resultado parcial | Una vez finalizadas las validaciones de US004_2, US004_3 y US004_4, se incorporan a la carga los registros que superaron todas las validaciones y se excluyen los que presentan uno o más errores. Si existen registros aceptados y registros con errores, el resultado es una carga parcial. La carga de registros válidos no registra ni confirma la solicitud de devolución. Esta regla corresponde al alcance actualizado informado para esta propuesta y contradice PB-005/RN-005 vigente, que debe actualizarse o confirmarse antes de aprobar la historia. |
| RN02 | Elegibilidad de unidad y VIN | La unidad debe existir en los registros de Element dentro de FSP y cumplir un estatus configurado como elegible para devolución. Además, la columna H de la matriz indica que no debe existir una solicitud activa para el VIN ni una solicitud previamente cerrada para el mismo proceso de devolución. La verificación de solicitudes previas se ejecuta una sola vez; su asignación a US004_3 y la precedencia frente al CA08 de US004_3 v2.1 (que verifica cualquier registro sin filtrar por estatus) requieren resolución funcional. Los estados y definiciones permanecen pendientes. Aplica a CA01 y CA02. |
| RN03 | Carácter del atributo breakdown | El tercer carácter del atributo de FSP denominado “breakdown” debe ser `E` o `L` para que se cumpla la regla de elegibilidad. El atributo, su fuente y el tratamiento de datos nulos o incompletos deben identificarse en la matriz aprobada. Aplica a CA03. |
| RN04 | Consistencia de atributos de unidad contra FSP | Marca, Modelo, Versión y Año deben ser iguales a los valores registrados para esos mismos campos en FSP. Si #Motor fue proporcionado, también debe ser igual al valor registrado para ese campo en FSP. Para Grupo económico y Flota, la columna “Valores de catálogo” establece que deben existir en los registros de Element dentro de FSP; la columna H no establece comparación de igualdad para estos dos campos. El mapeo, la normalización y el tratamiento de datos no disponibles requieren definición. Aplica a CA04. |
| RN05 | Rango de fecha de recolección | Para una unidad cuyo tipo de ingreso sea `RECOLECCIÓN`, la fecha debe estar entre una fecha inicial igual a la fecha del sistema más 3 días hábiles y una fecha final igual a la fecha inicial más 1 mes. Si la fecha final cae en día inhábil, se traslada al siguiente día hábil. La inclusividad de límites, calendario laboral, festivos, zona horaria y significado/cálculo de sumar 1 mes requieren aprobación. Aplica a CA06. |
| RN06 | Venta EOL con pago procesado | No es elegible para devolución la unidad asociada a un proceso de venta EOL para el cual ya se procesó el pago, de acuerdo con la fuente e indicador autorizados. No se infiere el procesamiento del pago a partir del nombre de un estatus. La fuente, definición de pago procesado y tratamiento de datos faltantes quedan pendientes. Aplica a CA05. |
| RN07 | Rango permitido para el odómetro | El odómetro debe ser numérico, mayor que 0 y menor o igual a 999,999. La obligatoriedad y el tipo de dato se validan en US004_3; debe confirmarse que los valores ausentes o no numéricos no sean entregados a US004_4. Aplica a CA07. |
| RN08 | Indisponibilidad de servicio de validación | Si un servicio necesario no permite completar una regla, el sistema informa que no pudo completarse y no interpreta el fallo técnico como incumplimiento de negocio. No incorpora registros cuya validación esté incompleta. Si se conservan registros que ya completaron todas las validaciones dependerá de la política de continuidad aprobada. Servicios, errores técnicos cubiertos, reintentos y esa política requieren contrato aprobado. Aplica a CA09. |

---

# Diseños de Pantallas

## Pantalla Principal

Diseño o maqueta de la pantalla principal relacionada con la funcionalidad.

**Referencia:**

* Enlace: Pendiente de referencia navegable
* Imagen: No disponible
* Archivo: [Flujo Ejecutivo v11.1](../../../Insumos/Flujo%20Ejecutivo_v11_1.html) — referencia visual del flujo de carga; no especifica la lógica de validación contra FSP. [Tabla de validaciones-carga-masiva.xlsx](../../../Area%20de%20Trabajo/Tabla%20de%20validaciones-carga-masiva.xlsx) — fuente de reglas y condiciones; columna H incorporada en esta propuesta.

---

## Vista de Detalle

Diseño o maqueta que muestra el detalle de la información.

**Referencia:**

* Enlace: Pendiente de aprobación funcional/UX
* Imagen: No disponible
* Archivo: No definido

---

## Ventanas Modales

Representación de ventanas emergentes, confirmaciones o formularios secundarios.

**Referencia:**

* Enlace: Pendiente de aprobación funcional/UX
* Imagen: No disponible
* Archivo: [Historia_04_Imagen1](../../../Area%20de%20Trabajo/Historia_04_Imagen1.png) — referencia del modal para seleccionar y cargar el archivo. [Historia_04](../../../Area%20de%20Trabajo/Historia_04.png) — referencia del modal de resultado con registros leídos, cargados correctamente, con errores, detalle y descarga del reporte. [Flujo Ejecutivo v11.1](../../../Insumos/Flujo%20Ejecutivo_v11_1.html) — referencia visual adicional.

---

## Exportaciones

Ejemplo de salida esperada para archivos exportados (Excel, PDF, CSV, etc.).

**Referencia:**

* Enlace: Pendiente de aprobación
* Imagen: No disponible
* Archivo: No definido; el formato, contenido y disponibilidad de un reporte descargable quedan pendientes.

---

## Estado Sin Información

Diseño que se mostrará cuando no existan datos disponibles.

**Referencia:**

* Enlace: Pendiente
* Imagen: No disponible
* Archivo: No definido

---

## Mensajes de Error y Validaciones

Diseño de mensajes de error, advertencias y validaciones del sistema.

**Referencia:**

* Enlace: Pendiente de aprobación del catálogo de mensajes y matriz de validaciones
* Imagen: No disponible
* Archivo: [Flujo Ejecutivo v11.1](../../../Insumos/Flujo%20Ejecutivo_v11_1.html) — referencia visual no normativa; el detalle por fila/campo, causas y cifras requiere aprobación.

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

* URL: Pendiente
* Repositorio: Pendiente
* Documento: Pendiente

---

## Consideraciones Técnicas

### Arquitectura

La solución debe integrarse con la arquitectura y mecanismos existentes de Remarketing Tool. El flujo ejecuta las validaciones generales de US004_2, las validaciones de datos de US004_3 y las validaciones de negocio de US004_4; después incorpora los registros que superaron las tres etapas y presenta un resultado consolidado. La confirmación y el registro final de la solicitud quedan fuera de esta historia; la historia responsable y el mecanismo se deben confirmar.

### APIs e Integraciones

La fuente y el contrato de consulta de unidades, atributos de FSP/Element, breakdown y proceso de venta EOL están pendientes de identificación con sus propietarios. No se infieren nombres de API, SLA, tiempos de espera ni reintentos. US004_4 no consulta el historial de solicitudes de Devoluciones que corresponde a US004_3.

### Modelo de Datos

Los registros que superen todas las validaciones deben quedar incorporados a la carga para que puedan consultarse en el resultado y utilizarse en el flujo posterior, sin crear ni registrar la solicitud de devolución. La ubicación, duración y mecanismo de persistencia (por ejemplo, borrador o almacenamiento temporal) están pendientes de definición técnica. El contrato de entrada debe conservar el registro y su número físico de fila para correlacionar el resultado y los errores; el esquema de respuesta de las consultas y el contrato de errores están pendientes de especificación.

### Seguridad

Reutilizar los mecanismos existentes de autenticación, perfilamiento y control de acceso de Remarketing Tool. La autorización para acceder a las fuentes de consulta debe verificarse con los mecanismos existentes; los permisos concretos y las pruebas de acceso se deben acordar con arquitectura/seguridad. No se propone crear roles nuevos.

### Supuestos

- US004_2 entrega únicamente filas identificadas como registros de unidades y su número físico en el archivo.
- US004_3 concluye sus validaciones antes de iniciar las validaciones de negocio de US004_4.
- US004_3 contiene en su propuesta v2.1 una consulta de VIN asociado a solicitudes de Devoluciones previamente registradas. Debe acordarse si esa historia se ajusta para implementar las condiciones de la matriz o si entrega a US004_4 un resultado que permita evaluarlas sin duplicar la consulta.
- La matriz de validaciones-carga-masiva.xlsx es referencia de condiciones de negocio para esta propuesta. La discrepancia entre sus condiciones de solicitudes activas/cerradas y la búsqueda general de US004_3 debe resolverse antes de aprobar/desarrollar CA02.
- El propietario de FSP/Element confirmará la fuente autoritativa, el mapeo de campos y las condiciones/estados de elegibilidad.
- El límite de 1000 unidades permanece como regla del backlog. El alcance comunicado para esta propuesta permite aceptar parcialmente registros; esto contradice RN-005 vigente y requiere su actualización/aprobación. El modelo de una solicitud destino también requiere alineación con la descripción de la HU original.

### Riesgos

- Implementar antes de aprobar estados elegibles, fuente de datos, mapeo FSP y política de pago procesado puede producir rechazos incorrectos o inconsistentes.
- Duplicar en US004_4 la consulta de solicitudes previas asignada a US004_3 puede arrojar resultados distintos o mensajes contradictorios.
- El mecanismo para conservar los registros aceptados aún no está definido; si no se acuerda, no podrá garantizarse que estén disponibles en el flujo posterior. La carga parcial requiere actualizar RN-005 antes de aprobar la historia.
- Interpretar distinto los límites/calendario de RN05 puede aceptar o rechazar fechas de recolección incorrectamente.
- Sin contrato de servicios, una falla técnica puede mostrarse erróneamente como VIN inexistente o unidad no elegible.
