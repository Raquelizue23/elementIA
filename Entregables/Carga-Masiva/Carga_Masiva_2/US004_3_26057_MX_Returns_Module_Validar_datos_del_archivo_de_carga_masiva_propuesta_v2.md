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
| Versión             | 2.1 (propuesta para revisión) |
| Fecha de Versión    | 2026-11-13 |
| Aprobado por         | Pendiente |
| Fecha de Aprobación | Pendiente |

## Historial de Cambios

| Versión | Motivo del Cambio | Realizado por | Fecha |
| -------- | ----------------- | ------------- | ----- |
| 0.1 | Refinamiento preliminar de US004_3 con base en Peer Review US03; decisiones pendientes visibles | Pendiente de confirmar | 2026-11-12 |
| 0.2 | Actualización de referencias y resultados de interfaz con base en Flujo Ejecutivo v11.1; se documenta la discrepancia con el rechazo integral confirmado | Pendiente de confirmar | 2026-11-13 |
| 2.0 | Se desglosa el CA02 en criterios independientes para longitud, tipo, formato y estructura; se precisan las reglas de negocio asociadas, sin cerrar definiciones que requieren aprobación | Pendiente de confirmar | 2026-11-13 |
| 2.1 | Se agrega el criterio para detectar VIN asociado a solicitudes de Devoluciones previamente registradas, se confirma su responsabilidad en US004_3 y se dejan pendientes la fuente de consulta y la regla de comparación | Pendiente de confirmar | 2026-11-13 |
|          |                   |               |       |

---

# Historia de Usuario

| Campo                       | Valor |
| --------------------------- | ----- |
| Enlace Jira/Azure DevOps    | Pendiente |
| Resumen                     | Validar los datos de las unidades del archivo de carga masiva antes de su confirmación |
| Título de la Historia      | US004_3_26057_MX_Returns Module_Validar datos del archivo de carga masiva |
| Requerimiento Funcional     | CMP000-RF002 |
| Estimación                 | Pendiente; no definida en las fuentes revisadas |
| Sprint                      | Pendiente; no definido |
| Nivel de Impacto de Negocio | Pendiente de priorizar |

---

# Descripción

Esta historia valida los datos de cada registro del archivo que ya superó las validaciones generales de US004_2. La propuesta limita esta historia a validaciones de contenido definidas en una matriz aprobada: obligatoriedad, longitud, tipo, formato y estructura de los valores de campo, valores de catálogo y repetición de VIN dentro del mismo archivo. También valida si cada VIN está asociado a una solicitud de Devoluciones previamente registrada, sin filtrar por estatus. Se confirma que esta consulta corresponde a US004_3; la fuente autorizada y la regla de comparación/normalización del VIN están pendientes de confirmación. Debe reportar los errores y el resultado del lote; no registra unidades ni permite aceptación parcial.

**Contexto y trazabilidad:** CMP000-RF002 y PB-005 describen la validación del contenido antes de solicitar confirmación. PB-005 y RN-005 establecen el rechazo integral del archivo si no está 100% correcto; RN-004 requiere confirmación del usuario antes de proceder. La plantilla Excel contiene información útil para revisar campos, pero no se considera por sí sola una matriz funcional aprobada. El prototipo Flujo Ejecutivo v11.1 es referencia de presentación, no una definición transaccional.

**Observación sobre el prototipo v11.1:** el modal muestra un resumen con “Registros leídos”, “Cargados correctamente” y “Con errores”; el detalle agrupa errores por tipo o línea, permite filtrar campos, muestra hasta 200 errores y ofrece descargar el reporte para consultar todos, además de “Cargar otro archivo”. Sus estados de resultado incluyen “Archivo cargado correctamente”, “Carga parcial” y “Carga no realizada”, con textos que afirman registros realizados. La opción de carga parcial y las afirmaciones de registro contradicen PB-005/RN-005 y la confirmación previa de RN-004; por ello no se incorporan como comportamiento aprobado de esta historia. El prototipo además presenta `.xlsx` y 10 MB, asuntos de validación general que corresponden a US004_2, no a US004_3.

**Alcance propuesto de las validaciones:**

- US004_2 valida las condiciones generales del archivo y su layout. Esta historia recibe los registros de datos ya identificados por US004_2.
- US004_3 valida los datos de esos registros contra la matriz de validaciones aprobada, detecta VIN repetidos dentro del mismo archivo y consulta si el VIN está asociado a una solicitud de Devoluciones previamente registrada, conforme a CA08. Esta consulta corresponde a US004_3 y no debe duplicarse en US004_4.
- US004_4 debe concentrar las validaciones de negocio y las consultas de existencia/elegibilidad o consistencia contra FSP/Element. La asignación final de cada validación debe confirmarse para evitar duplicidad.
- US004_5 debe solicitar la confirmación y registrar el lote solo después de que las validaciones previas concluyan sin errores.

**Decisiones pendientes que impiden cerrar la historia:**

- Aprobar e identificar por versión la matriz por campo: obligatoriedad (incluidas condiciones), longitudes y unidades de medida, tipos y política de conversión, formatos aceptados, estructura interna de los valores, catálogo autorizado y reglas de comparación. La estructura del archivo (hojas, encabezados y layout) sigue siendo responsabilidad de US004_2.
- Confirmar qué representa cada fila. PB-005 habla de unidades para una solicitud, mientras que US004_5 describe una solicitud por renglón. La terminología y el destino del lote deben alinearse antes de aprobar el flujo.
- Acordar cómo se normaliza el VIN para comparar duplicados (por ejemplo, espacios o mayúsculas) y si todos los registros que participan en una repetición deben reportarse. La propuesta es reportar todos los registros involucrados.
- Confirmar el contrato del resultado: conteos y sus definiciones, agrupación/filtrado de errores, cantidad visible, descarga del reporte y acción “Cargar otro archivo”. En v11.1 aparecen hasta 200 errores en pantalla y se indica descargar el reporte para consultar el resto; no se considera aprobado el límite de visualización ni el formato/completitud del reporte.
- Resolver la contradicción del prototipo v11.1, que presenta estados de éxito y carga parcial con registros “cargados/registrados”, frente al rechazo integral y confirmación previa confirmados por PB-005/RN-004/RN-005. Esta HU conserva la regla confirmada: no persiste registros y rechaza el archivo completo si cualquier validación falla.
- Confirmar la definición de “registro evaluado” y el rango de filas de datos que entrega US004_2 para calcular los totales.
- La responsabilidad de ejecutar CA08 se confirma en US004_3. Quedan pendientes la fuente de datos autorizada y la regla de comparación/normalización del VIN. Peer Review US03 propone asignar las consultas de existencia/elegibilidad contra FSP/Element a US004_4; esa consulta externa debe distinguirse de CA08 y no duplicar la verificación contra solicitudes de Devoluciones.

La historia se presenta como propuesta preliminar. No se consideran aprobadas las reglas por campo, mensajes, normalización, el objeto de cada fila ni el detalle visual del reporte hasta resolver las decisiones anteriores. Las referencias “RNF01” y “RNF02” de la historia fuente describen mensajes y conteos funcionales; en esta propuesta se expresan como resultados verificables en los criterios de aceptación, no como requisitos no funcionales.

**Dependencias:** US004_2 debe entregar los registros de datos procesables; la matriz aprobada es necesaria para ejecutar las reglas de campo; US004_4 debe completar las validaciones de negocio antes de US004_5; US004_5 es responsable de confirmación y registro. La contradicción entre PB-005 y US004_5 sobre si el lote agrega unidades a una solicitud o crea solicitudes por fila permanece abierta.

**Fuentes:** [Product Backlog consolidado](../../../docs/product-backlog-consolidado-remarketing.md) — CMP000-RF002, PB-005 y RN-003 a RN-006; [alcance funcional detallado](../../../docs/ELEMENT-REMARKETING-AlcanceFuncionalDetallado-V01.00%4020261013-1800HRS%20%281%29.docx); [Peer Review US03](./Peer_Review_US03.md); [US004_2 propuesta](./US004_2_26057_MX_Returns_Module_Validar_archivo_de_carga_masiva_propuesta.md); [US004_4](./US004_4_26057_MX%20Returns_Module_Validacion%20de%20campos%20del%20archivo%20de%20carga%20masiva.doc); [US004_5](./US004_5_26057_MX%20Returns_Module_Confirmar-la-carga-y-registrar-las-solicitudes.doc); [Excel de referencia](../../../Insumos/Template%20Carga%20masiva%20solicitudes%20devolucion%20unidades.xlsx); [prototipo Flujo Ejecutivo v11.1](../../../Insumos/Flujo%20Ejecutivo_v11_1.html); [plantilla PEP1](../../../.github/skills/user-story-analyst/assets/PEP1-UserStoryTemplate.md) y [skill user-story-analyst](../../../.github/skills/user-story-analyst/SKILL.md).

## Historia

**Como** Agente de EOL

**Quiero** que el sistema valide los datos de las unidades incluidas en un archivo de carga masiva

**Para** conocer los errores antes de confirmar y registrar el lote.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL | Inicia la carga y consulta el resultado de la validación y los errores reportados. |
| Sistema | Valida los registros recibidos contra las reglas aprobadas, informa el resultado y evita registrar datos durante esta etapa. |

---

# Criterios de Aceptación

## CA01 — Campos obligatorios

**Dado que** US004_2 entregó registros de datos y existe una matriz aprobada que identifica los campos obligatorios y sus condiciones  

**Cuando** el sistema valida los registros y detecta que un campo obligatorio aplicable está vacío  

**Entonces** incluye en el resultado un error asociado al número físico de fila del archivo y al nombre del campo indicado en la matriz  

**Y** aplica la obligatoriedad condicional únicamente cuando se cumple la condición definida para ese campo.

---

## CA02 — Longitud del valor

**Dado que** US004_2 entregó el registro y la matriz aprobada y versionada define la validación de longitud aplicable al campo  

**Cuando** el sistema evalúa la longitud del valor y esta incumple la regla definida para el campo  

**Entonces** reporta el incumplimiento asociado al número físico de fila y al campo, conforme al catálogo de errores aprobado  

**Y** aplica las definiciones de medición, límites y tratamiento del valor establecidas en RN05.

---

## CA03 — Tipo de dato

**Dado que** US004_2 entregó el registro y la matriz aprobada y versionada define la validación de tipo aplicable al campo  

**Cuando** el valor no cumple el tipo esperado conforme a la política aprobada para el campo  

**Entonces** reporta el incumplimiento asociado al número físico de fila y al campo, conforme al catálogo de errores aprobado  

**Y** interpreta el tipo y cualquier conversión de acuerdo con RN06.

---

## CA04 — Formato del valor

**Dado que** US004_2 entregó el registro y la matriz aprobada y versionada define la validación de formato aplicable al campo  

**Cuando** la representación del valor incumple el formato aceptado para el campo  

**Entonces** reporta el incumplimiento asociado al número físico de fila y al campo, conforme al catálogo de errores aprobado  

**Y** aplica las definiciones de formato y su distinción respecto al tipo conforme a RN07.

---

## CA05 — Estructura interna del valor

**Dado que** US004_2 entregó el registro y la matriz aprobada y versionada define la validación de estructura interna aplicable al campo  

**Cuando** el valor incumple la estructura interna definida para el campo  

**Entonces** reporta el incumplimiento asociado al número físico de fila y al campo, conforme al catálogo de errores aprobado  

**Y** valida únicamente la estructura interna del valor del campo conforme a RN08; la estructura general del archivo corresponde a US004_2.

---

## CA06 — Valores de catálogo

**Dado que** la matriz aprobada identifica los campos sujetos a catálogo y la fuente autorizada de sus valores  

**Cuando** el sistema valida un valor que no pertenece a la fuente vigente definida para ese campo  

**Entonces** reporta el error con la fila y el campo correspondientes  

**Y** no considera suficiente una lista desplegable o validación local de la plantilla para aceptar el valor.

---

## CA07 — VIN repetido en el archivo

**Dado que** dos o más registros del mismo archivo contienen el mismo VIN conforme al criterio de comparación aprobado  

**Cuando** el sistema valida la unicidad dentro del archivo  

**Entonces** reporta el error de duplicidad para todos los registros involucrados e identifica sus filas  

**Pendiente de aprobación:** criterio de normalización/comparación del VIN y texto final del mensaje.

---

## CA08 — VIN asociado a una solicitud de Devoluciones previamente registrada

**Dado que** US004_2 entregó el registro y este cumplió el CA07 de unicidad de VIN dentro del archivo

**Cuando** el sistema consulta, en la fuente autorizada pendiente de confirmar, si el VIN está asociado a una solicitud de Devoluciones previamente registrada, sin excluir solicitudes por su estatus

**Entonces** si encuentra una solicitud asociada al VIN, reporta un error para la fila física del registro e identifica el campo VIN con el mensaje: “El VIN está asociado a una solicitud de Devoluciones registrada previamente”

**Y** presenta el error en la ventana de resultado de la validación, junto con las cifras de control definidas en CA09

**Y** si encuentra al menos un VIN asociado, rechaza el archivo completo y no persiste ningún registro, conforme a RN01 y RN03

**Pendiente de confirmación:** fuente de datos autorizada, regla de normalización/comparación del VIN y texto final del mensaje.

---

## CA09 — Resumen y consulta de errores

**Dado que** el sistema terminó de validar los registros recibidos de US004_2  

**Cuando** el sistema presenta el resultado de la validación  

**Entonces** presenta un resumen que distingue el total de registros leídos, los registros validados sin error y los registros con al menos un error  

**Y** si detectó errores, presenta cada hallazgo asociado a la fila física del archivo y un mensaje que identifica la causa y los campos involucrados  

**Y** si detectó errores, permite consultarlos por tipo o por fila y filtrarlos por campo, si se aprueba conservar la interacción mostrada en v11.1  

**Y** si el detalle en pantalla no muestra todos los errores, informa cuántos están visibles y permite descargar el reporte completo para consultarlos  

**Y** si detectó errores, permite iniciar la selección de otro archivo mediante la acción “Cargar otro archivo”, sujeto a la definición de interacción de US004_2

Los conteos se calculan sobre las filas que US004_2 entrega a esta historia: el total leído debe corresponder a las filas efectivamente validadas; los registros sin error y con error son categorías excluyentes, y una fila con varios errores se cuenta una sola vez entre los registros con error. El total de errores (hallazgos) se distingue del total de registros con error.

**Pendiente de aprobación UX/producto:** texto final de los indicadores y mensajes; conservación de las vistas/filtros por tipo o fila y campo; si el límite visible será de 200; el contenido, formato y disponibilidad del reporte descargable. Se propone sustituir “Cargados correctamente” por “Registros sin errores”, pues esta historia no registra unidades. No mostrar éxito de carga ni carga parcial en esta etapa.

---

## CA10 — Rechazo integral ante errores

**Dado que** el archivo contiene al menos un registro con error de validación  

**Cuando** el sistema termina de validar los registros  

**Entonces** informa que el archivo completo fue rechazado  

**Y** no registra ningún registro, incluidos los que no tengan errores  

**Y** no permite que el lote avance a confirmación y registro en US004_5.

---

## CA11 — Validación sin errores

**Dado que** todos los registros cumplen las reglas asignadas a esta historia en la matriz aprobada  

**Cuando** el sistema termina la validación de datos  

**Entonces** informa que esta etapa concluyó sin errores y permite continuar con las validaciones de negocio asignadas a US004_4  

**Y** no registra todavía las unidades ni informa que el archivo ya fue cargado  

**Y** la confirmación y el registro quedan sujetos al resultado de las validaciones previas y a la acción del usuario definida en US004_5.

---

# Fuera de Alcance

- Selección del archivo y validación general de su formato, tamaño, hoja, encabezados, estructura y cantidad de unidades: US004_2.
- Descarga y definición del layout: US004_1.
- Consulta de existencia/elegibilidad de VIN contra FSP/Element, consistencia con sistemas externos y otras reglas de negocio: se propone asignarlas a US004_4. La consulta de CA08 contra solicitudes de Devoluciones previamente registradas corresponde a US004_3 y no debe duplicarse en US004_4.
- Confirmación del usuario, persistencia y registro de unidades/solicitudes: US004_5.
- Aceptación o registro parcial de renglones válidos cuando existan errores en el mismo archivo; PB-005/RN-005 dispone rechazo integral.
- Definición o administración de la matriz de validaciones, catálogos y mensajes, que requiere aprobación y trazabilidad como insumo controlado.

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01 | Rechazo integral del archivo | Si uno o más registros incumplen las reglas aplicables, se rechaza el archivo completo y no se registra ningún registro. Trazabilidad: PB-005 y RN-005 del Product Backlog consolidado. |
| RN02 | VIN único dentro del archivo | Un VIN solo puede aparecer una vez en el archivo. La propuesta es reportar como error todas las filas involucradas en una repetición; el criterio de comparación/normalización queda pendiente de aprobación. |
| RN03 | Validación previa a la persistencia | La validación de esta historia no persiste registros. El registro solo puede ocurrir después de las validaciones requeridas y de la confirmación del usuario, conforme a PB-005/RN-004 y US004_5. |
| RN04 | Validaciones de campos según matriz aprobada | Cada campo sujeto a validación debe estar identificado en una matriz funcional aprobada y versionada. La matriz debe indicar qué validaciones aplican y contener las definiciones necesarias para obligatoriedad y condición (CA01), longitud y medición (CA02/RN05), tipo y conversión (CA03/RN06), formatos aceptados (CA04/RN07), estructura interna (CA05/RN08) y catálogo/fuente autorizada (CA06). El sistema no inferirá reglas ausentes ni considerará la plantilla Excel como sustituto de la matriz. La matriz por campo sigue pendiente de aprobación. |
| RN05 | Medición de longitud del valor | Para cada campo sujeto a longitud, la matriz debe especificar una longitud exacta o límites mínimo y máximo, la unidad de medida y el tratamiento de espacios. Si define una longitud exacta, el valor debe coincidir con ella; si define límites, ambos son inclusivos. El sistema no recorta, rellena ni normaliza el valor salvo que la matriz aprobada defina expresamente ese tratamiento. Aplica al CA02. |
| RN06 | Interpretación del tipo de dato | Para cada campo sujeto a tipo, la matriz debe especificar el tipo esperado, las representaciones de entrada admitidas y las conversiones permitidas. El sistema no inferirá ni convertirá el tipo a partir del formato visual o del valor, salvo autorización explícita en la matriz. Aplica al CA03. |
| RN07 | Validación del formato | Para cada campo sujeto a formato, la matriz debe especificar las representaciones o patrones aceptados y las convenciones regionales necesarias para evaluarlos. La validación de formato es independiente de la validación del tipo y no altera el valor, salvo que la matriz aprobada defina expresamente una normalización. Aplica al CA04. |
| RN08 | Estructura interna del valor | Para cada campo sujeto a estructura, la matriz debe especificar los componentes, su orden, los separadores y cuáles son obligatorios u opcionales. Esta regla se aplica a la composición del valor de un campo; no sustituye las validaciones generales de hojas, encabezados, columnas o layout asignadas a US004_2. Aplica al CA05. |
| RN09 | VIN asociado a solicitud previamente registrada | Para cada registro recibido, US004_3 debe verificar si el VIN está asociado a una solicitud de Devoluciones previamente registrada, considerando solicitudes de cualquier estatus y sin filtrar por estatus. Si encuentra una coincidencia, el registro incumple la regla y se reporta conforme al CA08; si hay al menos una coincidencia, RN01 determina el rechazo integral y RN03 impide la persistencia en esta etapa. La fuente autorizada y el criterio de normalización/comparación del VIN están pendientes de confirmación. US004_4 no debe duplicar esta consulta. |

---

# Diseños de Pantallas

## Pantalla Principal

Diseño o maqueta de la pantalla principal relacionada con la funcionalidad.

**Referencia:**

* Enlace: Pendiente de referencia navegable
* Imagen: No disponible
* Archivo: [Flujo Ejecutivo v11.1](../../../Insumos/Flujo%20Ejecutivo_v11_1.html) — referencia visual del flujo de carga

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
* Archivo: [Flujo Ejecutivo v11.1](../../../Insumos/Flujo%20Ejecutivo_v11_1.html) — simulación del resultado de validación y consulta de errores

---

## Exportaciones

Ejemplo de salida esperada para archivos exportados (Excel, PDF, CSV, etc.).

**Referencia:**

* Enlace: Pendiente de aprobación
* Imagen: No disponible
* Archivo: [Flujo Ejecutivo v11.1](../../../Insumos/Flujo%20Ejecutivo_v11_1.html) sugiere descargar el reporte completo cuando el detalle visible se limita; formato, columnas, completitud y disponibilidad pendientes de aprobación.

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

* Enlace: Pendiente de aprobación del contrato de mensajes
* Imagen: No disponible
* Archivo: [Flujo Ejecutivo v11.1](../../../Insumos/Flujo%20Ejecutivo_v11_1.html) — referencia de resumen, errores por tipo/fila, filtros y descarga; las etiquetas que afirman registro parcial o exitoso contradicen el alcance confirmado.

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

Pendiente de definición por el equipo técnico. La solución debe respetar la separación propuesta entre validación general de US004_2, validación de datos de esta historia, validaciones de negocio de US004_4 y persistencia de US004_5.

### APIs e Integraciones

Esta historia no define consultas a APIs externas. US004_3 consulta el repositorio autorizado de solicitudes de Devoluciones previamente registradas conforme a CA08; la fuente concreta está pendiente de confirmación. US004_4 u otra historia que se confirme será responsable de consultas externas de VIN, clientes, FSP/Element u otras fuentes, sin duplicar la verificación contra solicitudes de Devoluciones.

### Modelo de Datos

No se define persistencia en esta historia. El contrato de entrada de registros desde US004_2 y el formato de salida de errores quedan pendientes de especificación técnica.

### Seguridad

Reutilizar los mecanismos existentes de autenticación, perfilamiento y control de acceso de Remarketing Tool. El detalle técnico aplicable a la ejecución y visualización del resultado debe validarse con la arquitectura existente; no se propone un control nuevo.

### Supuestos

- US004_2 entrega los registros identificados y el número de fila original para que los errores sean trazables al archivo.
- El equipo de producto/negocio aprobará una matriz de validaciones por campo antes de considerar completos los criterios dependientes de ella.
- La propuesta de identificar todos los registros involucrados en un VIN repetido y contar los registros con error una sola vez requiere aprobación.
- El flujo solo continúa a US004_4 y US004_5 según las responsabilidades que se confirmen para esas historias.

### Riesgos

- Implementar sin resolver la diferencia entre PB-005 (unidades para una solicitud) y US004_5 (solicitudes por fila) puede producir un flujo incompatible.
- Sin matriz versionada, distintos equipos pueden interpretar de forma diferente obligatoriedad condicional, tipos, longitudes, catálogos, formatos y tratamiento de valores de Excel.
- Si no se define la fuente autorizada o la normalización del VIN para CA08, la consulta contra solicitudes de Devoluciones puede omitir coincidencias o generar resultados inconsistentes.
- Si se implementan los estados “Carga parcial” o “Archivo cargado correctamente” del prototipo v11.1 en esta etapa, se contradicen el rechazo integral y la confirmación previa establecidos por PB-005/RN-004/RN-005.
- Si el resumen o el reporte visual se implementan solo con base en el prototipo, se pueden convertir decisiones de UX no aprobadas (incluido el límite de 200 errores en pantalla) en reglas funcionales implícitas.
