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
| Versión             | 0.1 (propuesta para revisión) |
| Fecha de Versión    | 2026-11-12 |
| Aprobado por         | Pendiente |
| Fecha de Aprobación | Pendiente |

## Historial de Cambios

| Versión | Motivo del Cambio | Realizado por | Fecha |
| -------- | ----------------- | ------------- | ----- |
| 0.1 | Refinamiento preliminar de US004_1 a partir de Peer Review US01; decisiones pendientes visibles | user-story-analyst | 2026-11-12 |
|          |                   |               |       |
|          |                   |               |       |

---

# Historia de Usuario

| Campo                       | Valor |
| --------------------------- | ----- |
| Enlace Jira/Azure DevOps    | Pendiente |
| Resumen                     | Acceder a carga masiva y descargar la plantilla vigente |
| Título de la Historia      | US004_1_26057_MX_Returns Module_Acceder a carga masiva y descargar la plantilla |
| Requerimiento Funcional     | CMP000-RF002 |
| Estimación                 | Pendiente; no definida en las fuentes revisadas |
| Sprint                      | Pendiente; no definido |
| Nivel de Impacto de Negocio | Pendiente; no definido |

---

# Descripción

Esta historia cubre el acceso al modal de Carga masiva desde la pantalla Devoluciones y la descarga de una plantilla para preparar el archivo. La selección, validación y procesamiento del archivo corresponden a historias posteriores.

**Hechos confirmados en las fuentes revisadas:**

- El prototipo Flujo Ejecutivo v10.2 muestra la acción “Carga masiva”, un modal con la acción “Descargar plantilla”, zona de selección/arrastre, “Cancelar” y “Cargar archivo”. El enlace de descarga del prototipo es `#` y no entrega un archivo; por tanto, el prototipo es referencia visual, no evidencia de una descarga implementada.
- El Product Backlog consolidado (PB-005 y RN-003 a RN-006) y el alcance funcional describen la carga de hasta 1000 unidades para una solicitud de Remarketing existente, con validación integral, confirmación previa y rechazo de todo el archivo si hay errores.
- La HU US004_1 original habla de preparar varias solicitudes de devolución. Esta diferencia con PB-005 debe resolverse antes de aprobar la estructura del layout.
- El archivo Excel de referencia tiene encabezados en las columnas A:AO (41 columnas), filas de instrucciones y ejemplos, y una hoja `Catalogos`. No representa por sí mismo un layout aprobado: sus columnas y reglas requieren conciliación con el formulario individual y con el alcance de PB-005.
- El formulario individual HU-PB-003 es una fuente para identificar los datos de la solicitud, pero no determina sin análisis cuáles deben capturarse en el archivo, cuáles obtenerse por VIN ni cuáles no aplican a la carga masiva.

**Propuestas pendientes de validación:**

- Mantener esta historia limitada al acceso y descarga; especificar la selección/carga en US004_2 para no duplicar criterios.
- Entregar una versión vigente del layout y dar instrucciones/catálogos coherentes con el esquema aprobado. La cantidad y el orden de columnas, el nombre de archivo, la extensión y el contenido de cada hoja quedan pendientes de aprobación.
- Excluir del rango de registros procesables cualquier texto de ayuda, catálogo o ejemplo. La plantilla operativa no debe contener filas de solicitudes/unidades de ejemplo.

**Dependencias y trazabilidad:** CMP000-RF002; PB-005 y RN-003 a RN-006 de [product-backlog-consolidado-remarketing.md](../../../docs/product-backlog-consolidado-remarketing.md); [alcance funcional detallado](../../../docs/ELEMENT-REMARKETING-AlcanceFuncionalDetallado-V01.00%4020261013-1800HRS%20%281%29.docx); [HU-PB-003](../../HU-PB-003-Registrar-solicitud-de-devolucion-de-unidad.md); [HU-PB-004 original](../../HU-PB-004-Registrar-masivamente-solicitudes-de-devolucion-de-unidades.md); [US004_1 original](./US004_1_26057_MX%20Returns_Module_Descarga%20del%20layout%20para%20la%20carga.doc); [Peer Review US01](./Peer_Review_US01.md); [archivo Excel de referencia](../../../Insumos/Template%20Carga%20masiva%20solicitudes%20devolucion%20unidades.xlsx); [prototipo Flujo Ejecutivo v10.2](../../../Insumos/Flujo%20Ejecutivo_v10_2.html).

## Historia

**Como** Agente de EOL con acceso autorizado a Devoluciones

**Quiero** abrir la opción de carga masiva y descargar la plantilla vigente

**Para** preparar un archivo conforme a la estructura que se defina para la carga masiva.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL | Accede a la opción de carga masiva y descarga la plantilla para preparar el archivo. |
| Sistema | Muestra la interfaz de carga masiva y entrega la versión vigente de la plantilla cuando la descarga está disponible. |
| Product Owner / responsable de negocio | Pendiente de asignación: confirmar el objeto de carga y aprobar el esquema, las instrucciones y los catálogos del layout antes de liberar la plantilla. |

---

# Criterios de Aceptación

## CA01 — Acceso al modal de carga masiva

**Dado que** el Agente de EOL tiene acceso autorizado y se encuentra en la pantalla Devoluciones

**Cuando** selecciona “Carga masiva”

**Entonces** el sistema muestra el modal “Carga masiva” con la acción “Descargar plantilla”

**Y** muestra las acciones y controles de selección de archivo que se especifican en la historia de validación/carga correspondiente, sin duplicar aquí sus reglas de habilitación.

---

## CA02 — Descarga de la plantilla vigente

**Dado que** el modal “Carga masiva” está visible y existe una versión aprobada de la plantilla

**Cuando** el Agente de EOL selecciona “Descargar plantilla”

**Entonces** el navegador inicia la descarga del archivo correspondiente a la versión vigente aprobada

**Y** el archivo usa el nombre y la extensión aprobados para la plantilla.

**Pendiente de aprobación:** nombre, extensión, versión y mecanismo de actualización del archivo. El archivo de referencia y el prototipo no constituyen aprobación de estos datos.

---

## CA03 — Estructura e instrucciones de la plantilla

**Dado que** el Agente de EOL abre la plantilla descargada

**Cuando** consulta la hoja de captura y las instrucciones disponibles

**Entonces** puede identificar los encabezados aprobados y, para cada campo, el formato y la condición de captura que hayan sido definidos

**Y** cualquier hoja o fila de instrucciones/catálogos queda distinguible de los registros que procesará la carga

**Y** el rango destinado a registros no contiene filas de datos de ejemplo.

**Pendiente de aprobación:** objeto representado por cada fila (unidad para una solicitud existente o solicitud de devolución), nombres y orden de columnas, hojas y fila de encabezados. La matriz de campos debe aprobarse antes de fijar estos valores.

---

## CA04 — Valores permitidos e instrucciones de catálogo

**Dado que** la plantilla contiene campos cuyo valor se limita a catálogos

**Cuando** el usuario consulta las instrucciones o catálogos incluidos en la versión aprobada

**Entonces** encuentra los valores permitidos vigentes mediante el mecanismo aprobado: listas desplegables en la hoja de captura o catálogo/instrucciones de consulta

**Y** los valores presentados corresponden a las fuentes vigentes aprobadas.

**Pendiente de aprobación:** determinar si se usarán listas desplegables, una hoja de consulta o únicamente instrucciones; confirmar además las fuentes y vigencia de cada catálogo.

---

## CA05 — Error al descargar la plantilla

**Dado que** el Agente de EOL solicita descargar la plantilla

**Y** el sistema no puede entregar el archivo

**Cuando** finaliza el intento de descarga

**Entonces** el sistema informa que la descarga no se completó y no presenta el archivo como descargado correctamente

**Y** mantiene disponible el modal para que el usuario pueda reintentar o cancelar.

**Texto propuesto, pendiente de aprobación:** “No fue posible descargar la plantilla. Intente nuevamente más tarde.”

---

## CA06 — Cierre del modal sin iniciar una carga

**Dado que** el modal de Carga masiva está abierto

**Cuando** el Agente de EOL selecciona “Cancelar” o la acción de cierre

**Entonces** el sistema cierra el modal y regresa a la pantalla Devoluciones

**Y** no inicia la carga ni registra información.

---

# Fuera de Alcance

- Selección o arrastre de archivos, validación de formato/tamaño/estructura, validación de datos y presentación de errores; deben especificarse en la historia de carga y validación correspondiente.
- Confirmación y procesamiento del archivo, creación de solicitudes o asociación de unidades a una solicitud existente.
- Definición o mantenimiento de catálogos y aprobación del contenido del layout.
- Carga individual de una solicitud mediante el formulario descrito en HU-PB-003.

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01 | Correspondencia con el alcance aprobado | El layout debe corresponder al objeto y proceso de carga aprobados por negocio. La decisión entre registrar nuevas solicitudes o asociar unidades a una solicitud existente está pendiente y bloquea la aprobación de las columnas. |
| RN02 | Esquema del layout | Los encabezados, orden, formato y condición de captura de cada campo deben provenir de una matriz de campos aprobada. No se fija aquí un número de columnas hasta que se apruebe esa matriz. |
| RN03 | Instrucciones y catálogos | Los valores e instrucciones de los campos sujetos a catálogo deben coincidir con las fuentes vigentes aprobadas y con el mecanismo decidido para consultar dichos valores. |
| RN04 | Separación de instrucciones y registros | Los datos de ayuda, catálogos o ejemplos no deben confundirse con filas de registros procesables. La ubicación de encabezados, instrucciones y datos debe acordarse con la historia que valide el archivo. |

---

# Diseños de Pantallas

## Pantalla Principal

Pantalla Devoluciones con la acción “Carga masiva”.

**Referencia:**

* Enlace: No definido
* Imagen: Pendiente
* Archivo: [Flujo Ejecutivo v10.2](../../../Insumos/Flujo%20Ejecutivo_v10_2.html)

---

## Vista de Detalle

No aplica directamente a esta historia.

**Referencia:**

* Enlace: No aplica
* Imagen: No aplica
* Archivo: No aplica

---

## Ventanas Modales

Modal “Carga masiva” con la acción “Descargar plantilla”, zona para seleccionar/arrastrar archivo, “Cancelar” y “Cargar archivo”, conforme al prototipo. Las reglas de selección y carga se detallan en la historia correspondiente.

**Referencia:**

* Enlace: No definido
* Imagen: Pendiente
* Archivo: [Flujo Ejecutivo v10.2](../../../Insumos/Flujo%20Ejecutivo_v10_2.html)

---

## Exportaciones

Plantilla de carga masiva; el nombre, la extensión y su esquema están pendientes de aprobación. El archivo Excel compartido se toma como insumo para depuración, no como layout aprobado.

**Referencia:**

* Enlace: No definido
* Imagen: No aplica
* Archivo: [Template Carga masiva solicitudes devolucion unidades.xlsx](../../../Insumos/Template%20Carga%20masiva%20solicitudes%20devolucion%20unidades.xlsx)

---

## Estado Sin Información

La hoja/rango de captura de la plantilla no debe incluir registros de ejemplo. Las filas de catálogos o instrucciones, si se aprueban, deben quedar fuera del rango que procese la carga.

**Referencia:**

* Enlace: No definido
* Imagen: No aplica
* Archivo: Pendiente de definir en el layout aprobado.

---

## Mensajes de Error y Validaciones

En caso de que la descarga no se complete, informar el error sin indicar éxito y permitir reintentar o cancelar. El texto exacto queda pendiente de aprobación.

**Referencia:**

* Enlace: No definido
* Imagen: Pendiente
* Archivo: [Flujo Ejecutivo v10.2](../../../Insumos/Flujo%20Ejecutivo_v10_2.html)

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

La aplicación cuenta con mecanismos y templates existentes de Front-End y Back-End, así como controles de acceso. La solución debe reutilizarlos. El componente y el flujo técnico específico de descarga están pendientes de definición técnica.

### APIs e Integraciones

Pendiente definir si la plantilla se entrega como archivo estático versionado o se genera dinámicamente. No se especifica endpoint ni integración nueva en las fuentes revisadas.

### Modelo de Datos

La descarga no debe registrar solicitudes ni unidades. No se identifica una modificación de entidades de negocio asociada únicamente a este comportamiento.

### Seguridad

Reutilizar los mecanismos existentes de autenticación, perfilamiento y acceso por perfil. Confirmar qué perfiles tienen permiso para abrir la opción y descargar la plantilla; no se propone crear perfiles nuevos.

### Supuestos

- La opción está disponible en la pantalla Devoluciones para el rol/perfil autorizado.
- El archivo de referencia requiere depuración y aprobación antes de considerarse la plantilla oficial.
- La decisión sobre el objeto de carga y la matriz de campos precede a la aprobación del layout.

### Riesgos

- Publicar un layout antes de resolver si cada fila es una unidad de una solicitud existente o una solicitud nueva puede generar un archivo incompatible con el proceso.
- Diferencias entre el Excel de referencia (41 columnas, instrucciones y filas de ejemplo) y la historia/formulario pueden provocar rechazos o captura incorrecta.
- El prototipo v10.2 solo representa la interfaz; la acción actual de descarga no tiene un archivo asociado.
