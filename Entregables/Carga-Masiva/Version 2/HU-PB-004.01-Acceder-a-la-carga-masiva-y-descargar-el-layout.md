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
| Versión             | 2.0 |
| Fecha de Versión    | 2026-11-09 |
| Aprobado por         | Pendiente |
| Fecha de Aprobación | Pendiente |

## Historial de Cambios

| Versión | Motivo del Cambio | Realizado por | Fecha |
| -------- | ----------------- | ------------- | ----- |
| 1.0 | Generación inicial como división atómica de HU-PB-004 (11 historias) | user-story-analyst | 2026-11-06 |
| 2.0 | Consolidación y reestructuración en backlog vertical de 4 HU. Se resuelven huecos funcionales: estandarización de nombre de archivo descargado, formato oficial .xlsx con tipado texto para evitar pérdida de ceros a la izquierda (códigos postales), pestaña complementaria de catálogos e instrucciones, y exclusión definitiva de Cliente/Flota al derivarse del VIN. | user-story-analyst | 2026-11-09 |

---

# Historia de Usuario

| Campo                       | Valor |
| --------------------------- | ----- |
| Enlace Jira/Azure DevOps    | Pendiente |
| Resumen                     | Acceder a la carga masiva y descargar el layout oficial de solicitudes de devolución |
| Título de la Historia      | US004.01_26057_MX_Returns Module_Acceder a la carga masiva y descargar el layout oficial de solicitudes de devolución |
| Requerimiento Funcional     | CMP000-RF002 |
| Estimación                 | Pendiente; no definida en el backlog |
| Sprint                      | Pendiente; no definido |
| Nivel de Impacto de Negocio | Alto |

---

# Descripción

En el módulo de Devoluciones de Remarketing, los Agentes de EOL gestionan devoluciones de unidades tanto de forma individual como por lotes. Para garantizar la eficiencia y evitar la captura manual repetitiva de flotillas completas, el sistema provee una interfaz modal de **Carga masiva** desde la cual el usuario puede descargar la plantilla oficial (layout) en formato Excel (`.xlsx`) y conocer la estructura requerida para preparar sus datos.

El principio rector de diseño es que **todo dato capturado en una solicitud individual debe tener su columna equivalente en la carga masiva**, asegurando simetría funcional con el formulario de [HU-PB-003](../HU-PB-003-Registrar-solicitud-de-devolucion-de-unidad.md).

**Hechos confirmados (fuentes):**
- El MVP incluye carga masiva además de la individual (respuestas a dudas, punto 1).
- El layout debe estar alineado con el formulario de registro; la dirección se divide en columnas separadas (código postal, calle, número, colonia, etc.) (sesión de definiciones MVP, 1:20:00-1:20:21).
- En el archivo Excel no habrá dropdowns embebidos que compliquen la carga masiva desde otros sistemas; el sistema valida la información al procesar el archivo y el usuario corrige inconsistencias (sesión MVP, 1:21:36).
- El backlog definitivo contempla la descarga del layout oficial para la carga.
- Campos obligatorios mínimos confirmados: VIN, acceso directo o recolección, dirección completa, placas, si cuenta con placas y tarjeta de circulación vigentes, motivo de devolución y contacto (nombre y teléfono) (respuestas a dudas, punto 3).

**Huecos funcionales resueltos en esta versión 2.0:**
1. **Formato y nomenclatura oficial:** Se define como estándar el formato `.xlsx` con nomenclatura `Plantilla_Carga_Masiva_Devoluciones_vYYYYMMDD.xlsx`.
2. **Prevención de corrupción de datos por Excel:** Las columnas como Código Postal (5 dígitos), VIN (17 caracteres) y Teléfono (10 dígitos) vienen preconfiguradas con formato celda de texto para evitar que ceros iniciales (e.g., CP `01000`) sean recortados o que números largos se conviertan a notación científica.
3. **Pestaña auxiliar de instrucciones y catálogos:** Al no existir dropdowns en la hoja de captura, el archivo contiene una segunda pestaña (`Catálogos_e_Instrucciones`) con los valores válidos admitidos por negocio (Entidades, Tipos de Placas, Motivos, Tipos de Ingreso, Horarios).
4. **Exclusión de Cliente y Flota de la captura:** Se elimina la contradicción del prototipo inicial; el cliente y la flota se determinan automáticamente en backend a partir del VIN consultado en Element/FSP, eliminando discrepancias manuales.

**Dependencias:** [HU-PB-003](../HU-PB-003-Registrar-solicitud-de-devolucion-de-unidad.md) (formulario individual y reglas de negocio); [Propuesta de Layout](../../Area%20de%20Trabajo/Propuesta%20de%20Layout%20-%20Carga%20Masiva%20de%20Solicitudes.md).

Trazabilidad: [backlog definitivo (Historias de usuario)](../../Insumos/Backlog%20definitivo%20Remarketing%2003112026%20%281%29.xlsx); [definiciones de negocio MVP](../../Insumos/MX%20Vehicles%20Returns%20Module%20–%20Validación%20de%20Definiciones%20de%20Negocio%20para%20MVP%20%281%29.docx); [respuestas a dudas](../../Insumos/Remarketing%20Tool%20-%20Devoluciones%20-%20Dudas%20%281%29.docx); [prototipo Flujo Ejecutivo_v8](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html).

## Historia

**Como** Agente de EOL

**Quiero** acceder a la funcionalidad de carga masiva y descargar la plantilla oficial con su guía de llenado

**Para** preparar un archivo con múltiples solicitudes de devolución sin omitir datos requeridos ni generar inconsistencias de formato.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL | Consulta y descarga la plantilla oficial de carga masiva para capturar la información de las unidades a devolver. |
| Sistema | Provee la interfaz modal de carga masiva, genera y entrega el archivo `.xlsx` estandarizado con sus hojas de captura y de catálogos de referencia. |

---

# Criterios de Aceptación

## CA01 — Acceso a la interfaz de carga masiva

**Dado que** el Agente de EOL con permisos vigentes se encuentra en la pantalla principal de Devoluciones ([HU-PB-001](../HU-PB-001-Consultar-listado-de-solicitudes-devolucion-de-unidades.md))

**Cuando** hace clic en el botón o acción "Carga masiva"

**Entonces** el sistema despliega la ventana modal "Carga masiva de solicitudes" que contiene:
- Texto descriptivo explicativo ("Sube un archivo de Excel con las devoluciones a registrar.").
- Enlace / botón de acción "Descargar plantilla".
- Área de colocación (drag & drop) y botón de exploración local de archivos.
- Indicador de formatos admitidos (.xlsx, .xls, .csv) y peso límite (hasta 10 MB).
- Botones de acción "Cancelar" (habilitado) y "Cargar archivo" (deshabilitado mientras no exista archivo seleccionado).

---

## CA02 — Descarga de la plantilla oficial (.xlsx)

**Dado que** la ventana modal de Carga masiva está visible

**Cuando** el Agente de EOL hace clic en "Descargar plantilla"

**Entonces** el sistema descarga de inmediato un archivo Excel con extensión `.xlsx` nombrado con el patrón `Plantilla_Carga_Masiva_Devoluciones.xlsx` (o sufijo de versión/fecha).

---

## CA03 — Estructura de la hoja de captura de solicitudes

**Dado que** el usuario abre la plantilla oficial descargada

**Cuando** visualiza la primera pestaña nombrada `Solicitudes`

**Entonces** el archivo presenta en la fila 1 exactamente las 36 columnas aprobadas de negocio distribuidas en las 7 secciones de captura:
1. *Datos de la unidad:* VIN, Correo electrónico, Placa, Entidad de la placa, Tipo de placas.
2. *Documentación placas de carga:* Pago de revista físico-mecánica, Placas y tarjeta de circulación vigentes.
3. *Motivo de devolución:* Motivo de devolución, Comentarios del motivo.
4. *Ubicación del vehículo:* Código postal, Estado, Municipio o Alcaldía, Colonia, Calle, Número exterior, Número interior, Referencias de ubicación.
5. *Odómetro y telemetría:* Odómetro, Unidad de medida, Odómetro no visible.
6. *Tipo de ingreso y contactos:* Tipo de ingreso, Patio de entrega directa, Nombre de contacto, Teléfono de contacto, Correo de contacto, Horario de contacto, Nombre de contacto secundario, Teléfono de contacto secundario, Correo de contacto secundario, Horario de contacto secundario, Días hábiles de contacto, Indicaciones de acceso.
7. *Tenencias y daños:* Tenencias pagadas, ¿Tiene daños?, Tipo de daño, Nivel de gravedad, Descripción de daños.
Y la fila 2 y subsiguientes están completamente vacías, sin filas de ejemplo prellenadas que puedan inducir a registros accidentales.

---

## CA04 — Tipado de texto en columnas sensibles

**Dado que** el usuario ingresa datos en la hoja `Solicitudes`

**Cuando** captura valores numéricos con ceros iniciales en Código Postal (ej. `01000`) o secuencias de 17 caracteres en VIN

**Entonces** las celdas conservan el formato de texto preconfigurado, impidiendo que Excel elimine ceros a la izquierda, trunque valores o los convierta a formato científico (`1.23E+16`).

---

## CA05 — Pestaña complementaria de instrucciones y catálogos

**Dado que** el layout no utiliza listas desplegables obligatorias en las celdas

**Cuando** el usuario consulta la segunda pestaña nombrada `Catálogos_e_Instrucciones`

**Entonces** el sistema provee:
1. Una tabla guía que indica para cada columna: Tipo de dato, Si es Obligatorio / Condicional / Opcional, y Regla de formato.
2. Tablas de referencia con los valores textuales exactos permitidos para:
   - Entidad Federativa (32 estados oficiales).
   - Tipo de Placas (`Particular`, `Carga`, `Federal`).
   - Motivos de Devolución vigentes (Fin de arrendamiento, Siniestro, Robo, Cancelación anticipada, etc.).
   - Tipo de Ingreso (`Entrega directa`, `Recolección`).
   - Horarios de Recolección (`Matutino (09:00 - 14:00)`, `Vespertino (14:00 - 18:00)`, `Jornada completa (09:00 - 18:00)`).
   - Opciones Sí/No (`Sí`, `No`).

---

## CA06 — Cancelación y cierre de la modal

**Dado que** la ventana modal de carga masiva está abierta

**Cuando** el usuario hace clic en "Cancelar", en el icono de cierre (X) o fuera de la modal

**Entonces** la ventana se cierra sin alterar el listado de solicitudes y sin conservar ningún archivo en memoria o almacenamiento temporal.

---

# Fuera de Alcance

- Procesamiento, validación y persistencia de las solicitudes del archivo (cubiertos en [HU-PB-004.02](./HU-PB-004.02-Cargar-archivo-y-validar-consistencia-y-reglas-de-negocio.md) y [HU-PB-004.04](./HU-PB-004.04-Confirmar-carga-masiva-y-registrar-solicitudes.md)).
- Módulo de administración para modificar dinámicamente los catálogos de la plantilla.
- Carga individual de solicitudes mediante el formulario manual ([HU-PB-003](../HU-PB-003-Registrar-solicitud-de-devolucion-de-unidad.md)).
- Subida de archivos adjuntos binarios (tarjetas de circulación físicas, pólizas), los cuales se gestionan posteriormente en la fase documental ([HU-PB-010](../HU-PB-010-Cargar-documentacion-de-la-solicitud.md)).

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01 | Simetría con Registro Individual | El layout contiene todos los atributos que captura el formulario de registro individual de [HU-PB-003](../HU-PB-003-Registrar-solicitud-de-devolucion-de-unidad.md). Lo que es requerido en individual es requerido en masivo. |
| RN02 | Desglose Atómico de Dirección | La dirección del vehículo no se captura en una sola cadena libre; debe estar dividida en Código Postal, Estado, Municipio/Alcaldía, Colonia, Calle, Números y Referencias para estandarización geográfica. |
| RN03 | Ausencia de Dropdowns en Plantilla | La plantilla no incorpora validación de datos Excel con dropdowns rígidos, facilitando la exportación automatizada desde sistemas ERP de clientes. La validación se delega al motor de carga del sistema. |
| RN04 | Exclusión de Cliente y Flota | Las columnas Cliente y Flota no forman parte de la captura del layout, ya que se resuelven en servidor consultando el VIN en los sistemas maestros de Element. |
| RN05 | Plantilla Limpia sin Registros Mock | El archivo entregado al usuario no contiene filas de prueba o datos falsos que puedan ser procesados como solicitudes reales por descuido del usuario. |

---

# Diseños de Pantallas

## Pantalla Principal

Pantalla general de Devoluciones ([HU-PB-001](../HU-PB-001-Consultar-listado-de-solicitudes-devolucion-de-unidades.md)) que muestra la barra de acciones superior con el botón "Carga masiva" junto al botón "Crear solicitud individual".

**Referencia:**
* Enlace: Prototipo Flujo Ejecutivo v8 - Pantalla Devoluciones
* Imagen: [Area de Trabajo/Documentación (Flujo happy path) .png](../../Area%20de%20Trabajo/Documentaci%C3%B3n%20%28Flujo%20happy%20path%29%20.png)
* Archivo: `Insumos/Flujo Ejecutivo_v8 (1).html`

---

## Vista de Detalle

No aplica directamente a esta historia.

---

## Ventanas Modales

Modal emergente con título "Carga masiva", área de arrastre de archivos con borde punteado, hipervínculo "Descargar plantilla", barra de acciones con "Cancelar" y "Cargar archivo".

**Referencia:**
* Enlace: Prototipo Flujo Ejecutivo v8 - Modal Carga masiva
* Imagen: `Insumos/imagenes/Imagen1 .png`
* Archivo: `Insumos/Flujo Ejecutivo_v8 (1).html`

---

## Exportaciones

Archivo generado `Plantilla_Carga_Masiva_Devoluciones.xlsx` compuesto por las hojas `Solicitudes` y `Catálogos_e_Instrucciones`.

**Referencia:**
* Archivo: [Area de Trabajo/propuesta-layout-carga-masiva.csv](../../Area%20de%20Trabajo/propuesta-layout-carga-masiva.csv) y [Propuesta de Layout](../../Area%20de%20Trabajo/Propuesta%20de%20Layout%20-%20Carga%20Masiva%20de%20Solicitudes.md)

---

## Estado Sin Información

Cuando el usuario abre la plantilla recién descargada, la hoja de solicitudes muestra únicamente los 36 encabezados sin registros.

---

## Mensajes de Error y Validaciones

- Si ocurre un error de comunicación al descargar la plantilla: "No fue posible generar la plantilla de carga masiva. Intente nuevamente o contacte al administrador del sistema."

---

## Aprobación de Diseño

| Campo                | Valor |
| -------------------- | ----- |
| Aprobado por         | Pendiente |
| Rol                  | Product Owner / UX Lead |
| Fecha de Aprobación | Pendiente |

---

# Documento de Solución Técnica

## Enlace al Documento Técnico

* URL: Pendiente
* Repositorio: `Raquelizue23/elementIA`
* Documento: `docs/Templates/IMI-TSD — Plantilla por Feature _ Technical Solution Design-211026-180942.pdf`

---

## Consideraciones Técnicas

### Arquitectura
- Componente frontend React (modal de carga masiva reutilizable).
- Endpoint REST para descarga estática o dinámica de plantilla Excel generada mediante biblioteca de backend (ej. OpenXML, Apache POI o SheetJS) para garantizar tipado de celdas como texto.

### APIs e Integraciones
- `GET /api/v1/remarketing/devoluciones/plantilla-carga-masiva`: Devuelve el binario `.xlsx` con MIME type `application/vnd.openxmlformats-officedocument.spreadsheetml.sheet`.

### Modelo de Datos
- No altera tablas transaccionales de base de datos.
- Lee catálogos activos de base de datos para poblar la pestaña `Catálogos_e_Instrucciones` asegurando vigencia de las opciones.

### Seguridad
- Requiere token JWT con rol autorizado (Agente de EOL / Supervisor de Remarketing).
- Encabezados HTTP `Content-Disposition` seguros para prevenir vulnerabilidades de descarga forzada.

### Supuestos
- Los clientes y usuarios internos utilizan software compatible con formato Office Open XML (.xlsx) versión 2010 o superior.

### Riesgos
- Que usuarios abran el archivo en versiones obsoletas de herramientas ofimáticas que conviertan automáticamente textos numéricos sin consultar al usuario. Mitigado mediante el preformateo estricto de celdas tipo texto.
