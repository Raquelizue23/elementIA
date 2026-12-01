# Informe de Peer Review (Segunda Evaluación): US004_5 — Carga Masiva

| Metadato | Detalle |
| :--- | :--- |
| **Proyecto** | 26057_MX_Returns Module (Remarketing Tool) |
| **Historia Evaluada** | `US004_5_26057_MX Returns_Module_Confirmar-la-carga-y-registrar-las-solicitudes.doc` (Entregables/Carga-Masiva/Carga_Masiva_2) |
| **Artefactos de Contraste** | • Imagen aprobada de interfaz: [Hu05.png](c:/Element/elementIA/Insumos/Hu05.png)<br>• Prototipo navegable: [Flujo Ejecutivo_v11_2 (1).html](c:/Element/elementIA/Insumos/Flujo%20Ejecutivo_v11_2%20%281%29.html)<br>• Plantilla de entrada (41 columnas): [Template Carga masiva solicitudes devolucion unidades.xlsx](c:/Element/elementIA/Insumos/Template%20Carga%20masiva%20solicitudes%20devolucion%20unidades.xlsx)<br>• Plantilla oficial obligatoria: [PEP1-UserStoryTemplate.md](c:/Element/elementIA/.github/skills/user-story-analyst/assets/PEP1-UserStoryTemplate.md)<br>• Directrices de análisis: [SKILL.md](c:/Element/elementIA/.github/skills/user-story-analyst/SKILL.md) |
| **Fecha de Evaluación** | 18 de noviembre de 2026 |
| **Rol Evaluador** | User Story Analyst (Copilot SDK en VS Code) |
| **Dictamen General** | **REQUIERE REFINAMIENTO DE ALINEACIÓN A INTERFAZ Y AJUSTE EDITORIAL** |

---

## 1. Resumen Ejecutivo y Diagnóstico Global

El documento evaluado `US004_5_26057_MX Returns_Module_Confirmar-la-carga-y-registrar-las-solicitudes.doc` representa un avance positivo respecto a borradores anteriores, al incorporar formalmente la lógica de los tres estados de carga reconocidos por el negocio (**Carga parcial**, **Carga exitosa** y **Carga errónea**). Sin embargo, presenta **inconsistencias críticas de identidad, huecos funcionales frente a la pantalla real y desviaciones metodológicas**:

1. **Incongruencia entre Título/Resumen/Descripción y el Alcance Real:** El título (*"Confirmar-la-carga-y-registrar-las-solicitudes"*), el Resumen y la Descripción siguen hablando de *"confirmar la carga de un archivo sin errores"* y *"registrar una solicitud por renglón"*. Sin embargo, los Criterios de Aceptación ya no describen un flujo de confirmación ni de persistencia transaccional, sino la **presentación de resultados en ventana modal** conforme a [Hu05.png](c:/Element/elementIA/Insumos/Hu05.png).
2. **Omisión de Funcionalidad Visible en Pantalla (Descargar Plantilla):** En la esquina inferior izquierda de [Hu05.png](c:/Element/elementIA/Insumos/Hu05.png) figura de forma prominente la acción **"⤓ Descargar plantilla"**. Esta capacidad fue **completamente omitida** en los Criterios de Aceptación del documento `.doc`.
3. **Ausencia de Criterio de Aceptación para Navegación con Scroll en Errores:** La sección *"Detalle de errores"* en [Hu05.png](c:/Element/elementIA/Insumos/Hu05.png) cuenta con una barra de desplazamiento vertical (*scroll*) para contener listas extensas de inconsistencias. En el `.doc` se delegó como un requerimiento informal en anexos (`RNF04`) sin un criterio observable y verificable en BDD.
4. **Uso de Jerga Informal ("grilla"):** En `CA04` se emplea repetidamente el anglicismo *"grilla"* (*grid*) en lugar de términos formales como *"tabla de solicitudes"* o *"tabla del listado de Devoluciones"*.
5. **Estructura No Autorizada de la Plantilla PEP1:** Se introdujo una sección externa denominada *"Anexos"* con supuestos Requerimientos No Funcionales (`RNF01` a `RNF04`) que en realidad corresponden a especificaciones funcionales de interfaz y comportamiento de componentes.

---

## 2. Matriz Detallada de Observaciones, Huecos Funcionales y Ambigüedades

A continuación se enlistan las observaciones identificadas en el documento `.doc`, clasificadas por severidad, con su diagnóstico frente a [Hu05.png](c:/Element/elementIA/Insumos/Hu05.png), [Flujo Ejecutivo_v11_2 (1).html](c:/Element/elementIA/Insumos/Flujo%20Ejecutivo_v11_2%20%281%29.html) y la propuesta exacta de solución:

| # | Severidad | Ubicación en `.doc` | Texto Original Observado | Diagnóstico (Hueco Funcional / Ambigüedad) | Propuesta de Solución Concreta |
| :-: | :---: | :--- | :--- | :--- | :--- |
| **OBS-01** | **Bloqueante** | Título, Resumen y Descripción | **Título:** *“Confirmar-la-carga-y-registrar-las-solicitudes”*<br>**Resumen:** *“...cuando todos los renglones... son válidos, el sistema registra una solicitud por renglón...”*<br>**Descripción:** *“Necesito confirmar la carga de un archivo de devoluciones sin errores...”* | **Desalineación total de alcance e identidad:** Los metadatos afirman que la historia trata sobre *confirmar y registrar*, pero el cuerpo de criterios (`CA01` a `CA05`) cubre la **presentación visual de resultados** (parcial, exitosa, errónea) mostrada en [Hu05.png](c:/Element/elementIA/Insumos/Hu05.png). El registro y las validaciones ya ocurrieron previamente en backend (`US004_1` a `US004_4`). | • Actualizar título a: `US004_5_26057_MX_Returns Module_Visualización del resultado de la carga masiva de devoluciones`.<br>• Reescribir el Resumen: *"Visualizar el resultado consolidado del procesamiento del archivo de carga masiva en ventana modal con cifras de control, desglose de errores y opciones de continuidad operativa"**.<br>• Actualizar Descripción (Como / Quiero / Para) orientada a la revisión de resultados. |
| **OBS-02** | **Alta** | Acciones en `CA01`, `CA02`, `CA03` y Footer | *“Y muestra habilitadas las opciones: botón 'Cerrar', botón primario 'Cargar otro archivo' y el icono de cierre 'X'”* | **Hueco funcional frente a diseño aprobado:** En la esquina inferior izquierda de [Hu05.png](c:/Element/elementIA/Insumos/Hu05.png) existe el enlace/botón **"Descargar plantilla"** (con icono de descarga `⤓`). El documento `.doc` omitió por completo esta acción, impidiendo al usuario descargar el layout limpio ([Template Carga masiva solicitudes devolucion unidades.xlsx](c:/Element/elementIA/Insumos/Template%20Carga%20masiva%20solicitudes%20devolucion%20unidades.xlsx)) para corregir filas fallidas. | • Agregar a `CA01`, `CA02` y `CA03` la opción *"Descargar plantilla"*.<br>• Crear un criterio de aceptación dedicado (`CA05`): *"Dado que el Agente de EOL se encuentra en el modal... Cuando hace clic en 'Descargar plantilla'... Entonces el navegador inicia la descarga del archivo oficial .xlsx en blanco..."*. |
| **OBS-03** | **Alta** | Criterios de Aceptación y Anexos | `RNF04` en Anexos: *“La ventana modal debe conservar dimensiones fijas... Cuando existan más de 5 inconsistencias... Detalle de errores deberá habilitar scroll vertical...”* | **Hueco funcional en BDD / Criterio faltante:** La navegación con scroll vertical y la estructura de errores se relegaron a un texto auxiliar de anexo (`RNF04`). En la imagen [Hu05.png](c:/Element/elementIA/Insumos/Hu05.png) se observa claramente la barra de desplazamiento vertical a la derecha del contenedor. Al no ser un CA formal, queda fuera del alcance directo de pruebas QA automatizadas. | • Crear un Criterio de Aceptación formal (`CA04 — Estructura, formato y navegación con scroll en el Detalle de Errores`).<br>• Especificar el orden ascendente por fila física, la sintaxis `Fila: [N] - [Causa]: [Campos]` y la activación obligatoria de scroll cuando supere 5 renglones. |
| **OBS-04** | **Alta** | `CA04` | *“...incorporando las nuevas solicitudes creadas en la parte superior de la grilla con su respectivo folio generado... si no se registraron devoluciones... la grilla del listado... mantiene su contenido...”* | **Ambigüedad y lenguaje informal:** El término *"grilla"* es un calco del inglés (*grid*) no estandarizado en la documentación funcional de Element. Puede prestarse a confusión técnica (ej. sistema de layout CSS Grid vs. tabla de datos). | Reemplazar *"grilla"* por la denominación formal: **"tabla de solicitudes"** o **"tabla del listado de Devoluciones"**. |
| **OBS-05** | **Alta** | Sección Anexos (`RNF01` a `RNF04`) | Tabla de *“Requerimientos No Funcionales”* conteniendo nombre de archivo, refresco de tabla, reinicio de dropzone y scroll de errores. | **Violación de Plantilla PEP1 y Falsos RNF:** [PEP1-UserStoryTemplate.md](c:/Element/elementIA/.github/skills/user-story-analyst/assets/PEP1-UserStoryTemplate.md) no contiene la sección *"Anexos"*. Además, ninguno de los 4 elementos listados es un RNF bajo la norma ISO/IEC 25010; son **reglas funcionales de interfaz y comportamiento de componentes**. | • Eliminar la sección no autorizada *"Anexos"*.<br>• Reubicar `RNF01` a `RNF03` como Reglas de Negocio funcionales de interfaz (`RN05`, `RN06`, `RN07`).<br>• Si se documenta un RNF real, estructurarlo bajo métricas de usabilidad (ej. tiempo de sincronización visual $\le 1.0$ s). |
| **OBS-06** | **Media** | Nomenclatura de Estados en `CA02` y `CA03` | En `CA02`: título *“Archivo cargado correctamente”* y mensaje *“Todos los registros se validaron y se registraron...”*<br>En `CA03`: título *“Carga no realizada”*. | **Inconsistencia de diseño con la suite de pantallas:** Mientras que en `CA01` se usa el término estándar **"Carga parcial"**, en `CA02` se cambia a *"Archivo cargado correctamente"* y en `CA03` a *"Carga no realizada"*. En los lineamientos de UX de Element y en el prototipo v11.2 se busca simetría terminológica. | Estandarizar la tríada de estados en reglas y criterios:<br>1. **Carga parcial** (alerta amarilla `⚠️`).<br>2. **Carga exitosa** (éxito verde `✔️`).<br>3. **Carga errónea** (error rojo `❌`). |
| **OBS-07** | **Media** | Roles Activos | Texto plano: *“Agente de EOL”* | **Incumplimiento de formato PEP1:** La plantilla oficial exige una tabla con dos columnas: `| Rol | Responsabilidad |`. Omite además el rol del *Sistema (Remarketing Tool)*. | Incorporar la tabla oficial detallando las responsabilidades del *Agente de EOL* y del *Sistema*. |
| **OBS-08** | **Media** | Fuera de Alcance | *“Confirmación de proveedor, calendarización y envío de correo. Integración con Xcelerate y registro por el cliente”* | **Delimitación incompleta de fronteras:** No aclara que la validación técnica (`US004_2`), la sintáctica (`US004_3`), la de FSP (`US004_4`), la persistencia en base de datos y la edición de campos en pantalla están fuera de alcance. | Explicitar taxativamente que las etapas previas de validación/persistencia y la corrección de campos en línea están fuera de alcance de esta historia de visualización. |
| **OBS-09** | **Menor** | Control de Cambios y Encabezado HTML | • Encabezado residual: *“US001_26057_MX_Returns Module_Consultar listado...”*<br>• Versión indica `1.0` (04 Nov 2026).<br>• Enlace Jira y Requisitos Funcionales vacíos. | **Defectos editoriales y de trazabilidad:** Arrastre por copy-paste de la historia 1; campos clave sin completar (debe trazar a `CMP000-RF002`). | Corregir el encabezado del artefacto, registrar versión actualizada (v2.5) y asociar formalmente el requerimiento funcional `CMP000-RF002`. |

---

## 3. Análisis de Huecos Funcionales frente a los Insumos Oficiales

### 3.1 El Hueco de la Acción "Descargar plantilla"
* **Evidencia en [Hu05.png](c:/Element/elementIA/Insumos/Hu05.png):** En la parte inferior izquierda del pie del modal se visualiza un enlace interactivo con icono de descarga (`⤓`) rotulado **"Descargar plantilla"**.
* **Problema en `US004_5.doc`:** Los criterios `CA01`, `CA02`, `CA03` y las reglas omiten este elemento.
* **Impacto operativo:** Cuando un Agente de EOL recibe un resultado de *Carga parcial* (ej. 18 correctas y 4 con error) o *Carga errónea*, el mensaje del banner le instruye: *"corrígelos y súbelos en un archivo nuevo"*. Si el sistema no ofrece la descarga directa de la plantilla limpia ([Template Carga masiva solicitudes devolucion unidades.xlsx](c:/Element/elementIA/Insumos/Template%20Carga%20masiva%20solicitudes%20devolucion%20unidades.xlsx)), el usuario se ve obligado a cerrar el modal, navegar a otra pantalla o recurrir a archivos locales no controlados, aumentando el riesgo de errores en la reanudación.

### 3.2 La Separación entre Persistencia y Presentación
* En el flujo end-to-end de carga masiva:
  * `US004_1`: Descarga y estructura del layout.
  * `US004_2`: Validación de archivo, tamaño y límite de filas.
  * `US004_3`: Validación sintáctica de campos y catálogos.
  * `US004_4`: Validación de reglas de negocio contra FSP e inserción en base de datos de los registros válidos.
  * `US004_5`: **Recepción del resultado consolidado y renderizado del modal visual ([Hu05.png](c:/Element/elementIA/Insumos/Hu05.png)).**
* El documento `.doc` mezclaba la responsabilidad de "registrar solicitudes" dentro de la historia 5. La persistencia ya fue realizada por el backend antes de entregar el payload JSON al frontend; la historia 5 es la capa de presentación que informa dicho estado al Agente EOL.

---

## 4. Guía para Mejorar Reglas de Negocio y Criterios de Aceptación

Para asegurar que las historias de usuario cumplan con los principios **INVEST** y las buenas prácticas de BDD:

### 4.1 Principio de Separación: Reglas de Negocio (RN) vs. Criterios de Aceptación (CA)
* **Regla de Negocio (El "Qué"):** Define la política, directriz o invariante del sistema independientemente de cómo se dibuje en pantalla. Es atemporal y describe la lógica subyacente.
* **Criterio de Aceptación (El "Cómo se verifica"):** Define un escenario de prueba observable y verificable mediante el formato `Dado que / Cuando / Entonces`.

### 4.2 Matriz de Reglas de Negocio Optimizadas para US004_5

| ID Regla | Nombre de la Regla | Descripción Refinada |
| :--- | :--- | :--- |
| **RN01** | Determinación del Estado de Carga | El componente modal determina el tipo de banner, estilo cromático e icono evaluando los contadores del resultado:<br>• **Carga parcial:** Si `Cargados correctamente > 0` y `Con errores > 0` (alerta ámbar `⚠️`).<br>• **Carga exitosa:** Si `Cargados correctamente > 0` y `Con errores = 0` (éxito verde `✔️`).<br>• **Carga errónea:** Si `Cargados correctamente = 0` y `Con errores > 0` (error rojo `❌`). |
| **RN02** | Invariante Matemática de Cifras de Control | El valor de `Registros leídos` debe ser estrictamente igual a la suma aritmética de `Cargados correctamente` más `Con errores`. No puede existir discrepancia entre el total leído y sus componentes. |
| **RN03** | Nomenclatura Estándar del Detalle de Errores | Cada línea de error debe estructurarse con el formato: `Fila: [N] - [Causa de error]: [Campos involucrados]`, usando los nombres exactos de las columnas del layout oficial. |
| **RN04** | Visibilidad Condicional del Detalle de Errores | El contenedor de detalle de errores solo es visible cuando `Con errores > 0`. En caso de carga exitosa (`Con errores = 0`), la sección se oculta para no saturar la interfaz. |
| **RN05** | Trazabilidad del Archivo Procesado | La tarjeta de archivo debe mostrar el nombre del archivo cargado por el usuario y su tamaño formateado en KB (o MB si $\ge 1024$ KB), con la barra de progreso en verde al 100%. |
| **RN06** | Sincronización Automática de la Vista Principal | Al ejecutarse el cierre del modal (`Cerrar` o `X`), el sistema debe sincronizar automáticamente la pantalla principal de Devoluciones sin requerir recarga manual (`F5`), mostrando las nuevas solicitudes al inicio de la tabla en orden cronológico descendente y con estatus inicial `Programación`. |
| **RN07** | Reusabilidad de Cargar Otro Archivo | La acción *"Cargar otro archivo"* no debe recargar el navegador (`F5`), sino transicionar el componente modal internamente hacia la vista de selección de archivo (*dropzone*). |
| **RN08** | Disponibilidad de Descarga de Plantilla Oficial | El enlace *"Descargar plantilla"* debe entregar directamente el archivo oficial limpio [Template Carga masiva solicitudes devolucion unidades.xlsx](c:/Element/elementIA/Insumos/Template%20Carga%20masiva%20solicitudes%20devolucion%20unidades.xlsx) sin cerrar ni reiniciar el modal de resultados. |

---

### 4.3 Estructura Oficial de Criterios de Aceptación Recomendada

Para cubrir el 100% de la funcionalidad de [Hu05.png](c:/Element/elementIA/Insumos/Hu05.png) sin huecos funcionales, la historia debe componerse de **7 criterios de aceptación atómicos**:

* **CA01 — Presentación del resultado de Carga Parcial (Registros exitosos y registros con error)**:
  * *Verifica:* Banner ámbar `⚠️` con texto dinámico, 3 tarjetas de cifras (leídos, cargados en verde, errores en rojo), tarjeta de archivo y sección de detalle de errores visible.
* **CA02 — Presentación del resultado de Carga Exitosa (100% de registros válidos)**:
  * *Verifica:* Banner verde `✔️`, cifras de control con `Con errores = 0`, tarjeta de archivo y ocultamiento automático de la sección de detalle de errores.
* **CA03 — Presentación del resultado de Carga Errónea (100% de registros con error)**:
  * *Verifica:* Banner rojo `❌`, `Cargados correctamente = 0`, `Con errores = Registros leídos` y listado completo de fallas.
* **CA04 — Estructura, formato y navegación con scroll en el Detalle de Errores**:
  * *Verifica:* Ordenamiento ascendente por número físico de fila, estructura `Fila: [N] - [Causa]: [Campos]` y activación obligatoria de barra de desplazamiento vertical (*scroll*) para listas con más de 5 errores, preservando las dimensiones fijas del modal.
* **CA05 — Acción Descargar plantilla desde la ventana de resultados**:
  * *Verifica:* Clic en *"Descargar plantilla"*, inicio de descarga del layout oficial `.xlsx` en blanco y permanencia del modal abierto sin perder el estado de la revisión.
* **CA06 — Acción Cerrar modal y actualización del listado de Devoluciones**:
  * *Verifica:* Clic en *"Cerrar"* o *"X"*, cierre del modal y refresco automático de la tabla principal de Devoluciones mostrando las solicitudes creadas al inicio con estatus `Programación`.
* **CA07 — Acción Cargar otro archivo**:
  * *Verifica:* Clic en *"Cargar otro archivo"* y reinicialización interna del modal hacia la vista de carga (*dropzone*) sin recarga de página.

---

## 5. Artefacto de Referencia Generado

Todos los ajustes, correcciones de huecos funcionales, eliminación de ambigüedades y apego estricto a la plantilla oficial [PEP1-UserStoryTemplate.md](c:/Element/elementIA/.github/skills/user-story-analyst/assets/PEP1-UserStoryTemplate.md) han sido integrados en la versión refinada:

📄 **[US004_5_26057_MX_Returns_Module_Visualizacion_resultado_carga_masiva_v2.5.md](c:/Element/elementIA/Entregables/Carga-Masiva/Carga_Masiva_2/US004_5_26057_MX_Returns_Module_Visualizacion_resultado_carga_masiva_v2.5.md)**

Se recomienda utilizar dicho archivo como la base oficial aprobada para el pase a diseño técnico y desarrollo frontend.
