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
| Autor                | user-story-analyst |
| Versión             | 1.0 |
| Fecha de Versión    | 2026-11-06 |
| Aprobado por         | Pendiente |
| Fecha de Aprobación | Pendiente |

## Historial de Cambios

| Versión | Motivo del Cambio | Realizado por | Fecha |
| -------- | ----------------- | ------------- | ----- |
| 1.0 | Generación inicial (propuesta para revisión) como división de HU-PB-004, a partir de las secciones de Registro de unidad del prototipo v8; pendientes visibles | user-story-analyst | 2026-11-06 |

---

# Historia de Usuario

| Campo                       | Valor |
| --------------------------- | ----- |
| Enlace Jira/Azure DevOps    | Pendiente |
| Resumen                     | Acceder a la carga masiva y descargar el layout de solicitudes de devolución |
| Título de la Historia      | US004.01_26057_MX_Returns Module_Acceder a la carga masiva y descargar el layout de solicitudes de devolución |
| Requerimiento Funcional     | CMP000-RF002 |
| Estimación                 | Pendiente; no definida en el backlog |
| Sprint                      | Pendiente; no definido |
| Nivel de Impacto de Negocio | Pendiente; no definido |

---

# Descripción

La pantalla Devoluciones del prototipo v8 ofrece la opción **Carga masiva**, que abre una ventana con el texto "Sube un archivo de Excel con las devoluciones a registrar." y el enlace **Descargar plantilla**. Esta HU cubre el acceso a esa ventana y la entrega del layout. El principio rector es que **lo que se captura en una solicitud individual debe poder capturarse en una carga masiva**.

**Hechos confirmados (fuentes):**
- El MVP incluye carga masiva además de la individual (respuestas a dudas, punto 1).
- El layout debe estar alineado con el formulario; la dirección se divide en columnas separadas como en el formulario (código postal, calle, etc.) (sesión de definiciones MVP, 1:20:00-1:20:21).
- En el archivo ya no habrá dropdowns; el sistema valida la información y el usuario corrige su archivo (sesión MVP, 1:21:36).
- El backlog definitivo contempla "Descarga del layout para la carga".
- Campos obligatorios mínimos indicados: VIN (con prellenado de marca, modelo, año), acceso directo o recolección, dirección completa, placas, si cuenta con placas y tarjeta de circulación, motivo y contacto (persona y teléfono) (respuestas a dudas, punto 3).

**Propuestas (pendientes de validar):**
- Layout de 36 columnas derivado de las 7 secciones del formulario Registro de unidad v8 (ver propuesta de layout).
- Que el archivo descargable incluya hojas de instrucciones y de catálogos (motivos, entidades, tipos de placas, horarios) como mitigación a la ausencia de dropdowns.

**Contradicciones / pendientes:**
- La plantilla actual del prototipo solo contiene VIN, Cliente y Flota y se descarga como CSV; es un ejemplo y no cubre los datos del formulario. En v8 el formulario ya no captura Cliente ni Flota (se identifican a partir del VIN); decidir si esas columnas se eliminan.
- Formato del archivo de plantilla (.xlsx, .xls, .csv) no está confirmado.

**Dependencias:** HU-PB-003 (define los datos y reglas del registro individual); propuesta de layout; catálogos vigentes de Element.

**Estado de la propuesta:** HU propuesta para revisión del analista; no aprobada ni validada mientras existan los pendientes indicados. Subdivide el alcance de HU-PB-004 sin modificarlo.

Trazabilidad: [backlog definitivo (Historias de usuario)](../../Insumos/Backlog%20definitivo%20Remarketing%2003112026%20%281%29.xlsx); [definiciones de negocio MVP (sesión de validación)](../../Insumos/MX%20Vehicles%20Returns%20Module%20–%20Validación%20de%20Definiciones%20de%20Negocio%20para%20MVP%20%281%29.docx); [respuestas a dudas](../../Insumos/Remarketing%20Tool%20-%20Devoluciones%20-%20Dudas%20%281%29.docx); [prototipo Flujo Ejecutivo_v8 (pantallas Registro de unidad y Devoluciones/Carga masiva)](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html); [HU-PB-003](../HU-PB-003-Registrar-solicitud-de-devolucion-de-unidad.md); [HU-PB-004 (original, sin modificar)](../HU-PB-004-Registrar-masivamente-solicitudes-de-devolucion-de-unidades.md); [propuesta de layout](../../Area%20de%20Trabajo/Propuesta%20de%20Layout%20-%20Carga%20Masiva%20de%20Solicitudes.md).

## Historia

**Como** Agente de EOL

**Quiero** abrir la opción de carga masiva y descargar el layout con los mismos datos que captura el formulario individual

**Para** preparar un archivo con varias solicitudes sin omitir ninguna información que el registro individual solicita.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL | Prepara y carga el archivo; corrige y vuelve a cargar cuando el sistema reporta errores; confirma la carga, conforme a su perfil. |
| Sistema | Valida el archivo y cada renglón con las mismas reglas del registro individual, reporta errores y registra las solicitudes solo si todo el archivo es válido. |

---

# Criterios de Aceptación

## CA01 — Acceso a la ventana de carga masiva

**Dado que** el Agente de EOL con perfil autorizado se encuentra en la pantalla Devoluciones

**Cuando** selecciona la opción "Carga masiva"

**Entonces** el sistema muestra la ventana "Carga masiva" con el enlace "Descargar plantilla", la zona para arrastrar o seleccionar un archivo y los botones "Cancelar" y "Cargar archivo" (este último deshabilitado hasta que exista un archivo seleccionado).

---

## CA02 — Descarga del layout

**Dado que** la ventana de carga masiva está abierta

**Cuando** selecciona "Descargar plantilla"

**Entonces** el sistema descarga el layout aprobado por negocio, con una columna por cada dato que captura el formulario individual de Registro de unidad, en el orden de sus secciones y con la dirección dividida en columnas separadas. [PROPUESTA: 36 columnas, ver propuesta de layout; pendiente de aprobación.]

---

## CA03 — Layout sin datos de ejemplo registrables

**Dado que** el Agente de EOL descargó el layout

**Cuando** abre el archivo

**Entonces** el layout contiene únicamente los encabezados (y, en su caso, hojas de instrucciones y catálogos) y ninguna fila de ejemplo que pudiera contarse como solicitud. [PROPUESTA; pendiente de validar.]

---

## CA04 — Indicaciones de obligatoriedad y valores permitidos

**Dado que** el Agente de EOL necesita llenar el layout sin listas desplegables

**Cuando** consulta el layout descargado

**Entonces** el sistema le informa, por cada columna, si es obligatoria, condicional u opcional y cuáles son los valores permitidos (por ejemplo motivos, tipos de placas, horarios). [PROPUESTA: hoja de instrucciones/catálogos; pendiente de validar.]

---

## CA05 — Cierre de la ventana sin cargar

**Dado que** la ventana de carga masiva está abierta

**Cuando** selecciona "Cancelar", "Cerrar" o hace clic fuera de la ventana

**Entonces** el sistema cierra la ventana, no registra ninguna solicitud y conserva la pantalla Devoluciones.

---

# Fuera de Alcance

- Selección, validación y registro del archivo (HU-PB-004.02 a HU-PB-004.11).
- Mantenimiento de los catálogos incluidos en el layout.
- Registro individual de una solicitud (HU-PB-003); integración con Xcelerate y registro por el cliente (fuera del primer alcance según la sesión de definiciones MVP).

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01 | Alineación con el formulario | El layout contiene todos los datos del formulario individual; la dirección se desglosa en columnas separadas. Confirmado en la sesión de definiciones MVP. |
| RN02 | Sin listas desplegables | Los valores del archivo se validan contra catálogos al cargar; el usuario corrige su archivo. Confirmado en la sesión de definiciones MVP. |
| RN03 | Datos prellenados desde el VIN | Marca, modelo, año y demás datos de la unidad se prellenan a partir del VIN y no se capturan en el archivo. Confirmado en respuestas a dudas; columnas Cliente/Flota del prototipo actual pendientes de decisión. |
| RN04 | Formato del layout | El formato del archivo descargable no está confirmado; el prototipo descarga un CSV de ejemplo. Pendiente. |
| RN05 | Layout vigente | Un solo layout aprobado por negocio; control de versiones del layout pendiente de definir. |

---

# Diseños de Pantallas

## Pantalla Principal

Diseño o maqueta de la pantalla principal relacionada con la funcionalidad.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v8 (1).html](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html) — pantalla Devoluciones, opción Carga masiva; escenario "Modal vacío".

---

## Vista de Detalle

Diseño o maqueta que muestra el detalle de la información.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: No se define una vista de detalle específica para esta historia.

---

## Ventanas Modales

Representación de ventanas emergentes, confirmaciones o formularios secundarios.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v8 (1).html](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html) — pantalla Devoluciones, ventana modal Carga masiva: escenarios "Modal vacío" y "Arrastrando archivo".

---

## Exportaciones

Ejemplo de salida esperada para archivos exportados (Excel, PDF, CSV, etc.).

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v8 (1).html](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html) — enlace "Descargar plantilla" (descarga plantilla-devoluciones.csv con VIN, Cliente y Flota). Es un ejemplo de maqueta; el layout propuesto se documenta aparte.

---

## Estado Sin Información

Diseño que se mostrará cuando no existan datos disponibles.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: No se define.

---

## Mensajes de Error y Validaciones

Diseño de mensajes de error, advertencias y validaciones del sistema.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: No se define para esta historia.

---

## Aprobación de Diseño

| Campo                | Valor |
| -------------------- | ----- |
| Aprobado por         |       |
| Rol                  |       |
| Fecha de Aprobación |       |

---

# Documento de Solución Técnica

## Enlace al Documento Técnico

* URL:
* Repositorio:
* Documento:

---

## Consideraciones Técnicas

### Arquitectura

Reutilizar los templates y la arquitectura existentes de Front-End y Back-End y el mecanismo existente de carga masiva (RNF-001, RNF-003); detalle técnico pendiente. Las validaciones de cada renglón deben reutilizar las mismas reglas del registro individual (HU-PB-003) para evitar divergencias.

### APIs e Integraciones

Servicio de descarga del layout vigente; catálogos de motivos, entidades y tipos de placas. Contratos pendientes.

### Modelo de Datos

Archivo de carga, filas, errores por renglón/columna y solicitudes; esquema pendiente. Se reutilizan las entidades del registro individual (HU-PB-003).

### Seguridad

Reutilizar autenticación, perfilamiento y controles existentes (RNF-002); no se crean roles. La matriz de permisos para la carga masiva está pendiente.

### Supuestos

Cada renglón del archivo equivale a una solicitud individual de devolución (una unidad/VIN por solicitud).

### Riesgos

Si el layout no refleja el formulario v8, los usuarios tendrán que capturar manualmente lo que el archivo no admite o el archivo será rechazado por columnas faltantes.
