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
| 1.0 | Generación inicial fragmentada en 8 historias horizontales separadas (HU-PB-004.02 a 004.09) | user-story-analyst | 2026-11-06 |
| 2.0 | Consolidación y reestructuración en una sola Historia de Usuario Vertical según mejores prácticas INVEST. Se unifican todas las reglas del motor de validación (estructura de archivo y las 7 secciones de datos de cada renglón). Se resuelven huecos funcionales: auditoría completa no bloqueante (evaluación de todas las filas sin detenerse al primer error), saneamiento y normalización automática (trim y mayúsculas), manejo de campos condicionales (placas de carga vs particulares, entrega directa vs recolección), tratamiento de equipos no vehiculares, y procesamiento asíncrono para lotes de hasta 1,000 registros. | user-story-analyst | 2026-11-09 |

---

# Historia de Usuario

| Campo                       | Valor |
| --------------------------- | ----- |
| Enlace Jira/Azure DevOps    | Pendiente |
| Resumen                     | Cargar archivo de solicitudes y validar consistencia estructural y reglas de negocio por renglón |
| Título de la Historia      | US004.02_26057_MX_Returns Module_Cargar archivo de solicitudes y validar consistencia estructural y reglas de negocio por renglón |
| Requerimiento Funcional     | CMP000-RF002 |
| Estimación                 | Pendiente; no definida en el backlog |
| Sprint                      | Pendiente; no definido |
| Nivel de Impacto de Negocio | Crítico |

---

# Descripción

El procesamiento masivo de devoluciones requiere auditar exhaustivamente la información contenida en el archivo cargado para garantizar que ninguna solicitud sea admitida con datos corruptos, incompletos o violando políticas de negocio de Element.

Esta historia cubre la recepción del archivo, la validación preliminar a nivel contenedor (formato, tamaño, volumen, duplicados) y la ejecución del motor integral de validaciones de negocio sobre cada renglón (las 7 secciones funcionales equivalentes al registro individual de [HU-PB-003](../HU-PB-003-Registrar-solicitud-de-devolucion-de-unidad.md)).

**Hechos confirmados (fuentes):**
- Límite máximo de 1,000 solicitudes por archivo (backlog definitivo; respuestas a dudas, punto 2).
- Rechazo atómico de todo el archivo si al menos un registro presenta error (backlog definitivo; backlog consolidado RN-003; sesión MVP 1:22:05).
- Validación de duplicidad de VIN dentro del mismo archivo cargado (backlog definitivo).
- Validación de existencia del VIN en Element/FSP, elegibilidad, estatus sin devolución previa (activa o cerrada) y sin proceso de venta EOL en curso (backlog definitivo; sesión MVP).
- Reglas de placa: longitud de 6 a 8 caracteres alfanuméricos, obligatoriedad de entidad y tipo (Carga, Particular, Federal) (prototipo v8; US003 AC012).
- Para placas de Carga: verificación de vigencia de tarjeta y pago de revista físico-mecánica; si no están vigentes, bloqueo con "Regularizar unidad" (US003 AC013).
- Dirección completa y obligatoria dividida en columnas atómicas (respuestas a dudas, punto 3; sesión MVP 1:20:00).
- Contacto obligatorio: persona y teléfono de 10 dígitos (respuestas a dudas, punto 3).
- Motivo de devolución obligatorio contra catálogo (respuestas a dudas, punto 3).

**Huecos funcionales resueltos en esta versión 2.0:**
1. **Auditoría Completa no bloqueante:** El motor de validación no se detiene al detectar la primera inconsistencia (fail-fast), sino que inspecciona las N filas y todas las columnas para compilar el inventario completo de errores en una sola corrida.
2. **Saneamiento Automático de Celdas:** Se aplica limpieza previa (`trim` de espacios en blanco al inicio/final) y conversión a mayúsculas para identificadores clave (VIN, Placas, Códigos Postales y valores de catálogo), evitando rechazos por discrepancias triviales de captura.
3. **Condicionalidad Estricta:**
   - *Sección Documentación:* Solo se valida si Tipo de Placas = `Carga`. Si es `Particular` o `Federal`, se ignoran valores en dichas columnas sin arrojar error.
   - *Sección Contacto:* Si Tipo de Ingreso = `Entrega directa`, los datos de recolección no son requeridos; si es `Recolección`, son estrictamente obligatorios.
4. **Manejo de Equipos no vehiculares:** Para montacargas, cajas secas, dollys o remolques cuyo número de serie/VIN posea menos de 17 caracteres, el sistema admite que vengan completados con caracteres 'X' a la izquierda hasta sumar 17 caracteres.
5. **Comportamiento Asíncrono de Carga:** Para lotes de hasta 1,000 registros, el sistema provee un indicador de progreso ("Validando archivo...") evitando bloqueos o timeouts de sesión HTTP.

**Dependencias:** [HU-PB-004.01](./HU-PB-004.01-Acceder-a-la-carga-masiva-y-descargar-el-layout.md) (layout descargado); [HU-PB-003](../HU-PB-003-Registrar-solicitud-de-devolucion-de-unidad.md) (motor de reglas de validación de unidad y catálogos de Element); servicios de consulta de VIN a FSP/Element.

Trazabilidad: [backlog definitivo (Historias de usuario)](../../Insumos/Backlog%20definitivo%20Remarketing%2003112026%20%281%29.xlsx); [definiciones de negocio MVP](../../Insumos/MX%20Vehicles%20Returns%20Module%20–%20Validación%20de%20Definiciones%20de%20Negocio%20para%20MVP%20%281%29.docx); [respuestas a dudas](../../Insumos/Remarketing%20Tool%20-%20Devoluciones%20-%20Dudas%20%281%29.docx); [prototipo Flujo Ejecutivo_v8](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html); [HU-PB-003](../HU-PB-003-Registrar-solicitud-de-devolucion-de-unidad.md).

## Historia

**Como** Agente de EOL

**Quiero** subir un archivo de solicitudes para que el sistema valide exhaustivamente su estructura y todas las reglas de negocio de cada renglón

**Para** tener la certeza de que solo se registrarán solicitudes de unidades legítimas, elegibles y con datos íntegros, previniendo errores operativos posteriores.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL | Selecciona y carga el archivo Excel; recibe el diagnóstico integral del resultado de la validación. |
| Sistema | Recibe el archivo, audita estructura global, sanea cadenas, verifica reglas de negocio por celda contra catálogos y servicios maestros de Element, y determina si el archivo es 100% válido o rechazado. |

---

# Criterios de Aceptación

## CA01 — Validación de formato y peso del archivo contenedor

**Dado que** la ventana de Carga masiva está abierta

**Cuando** el Agente de EOL selecciona o arrastra un archivo

**Entonces** el sistema valida:
1. *Formato:* Si la extensión no es `.xlsx`, `.xls` o `.csv`, rechaza la selección y muestra el mensaje: `"Formato no válido. Sube un archivo .xlsx, .xls o .csv."`.
2. *Tamaño:* Si el peso excede los 10 MB, rechaza el archivo y muestra: `"El archivo supera el máximo de 10 MB."`.
3. Si el formato y tamaño son correctos, muestra el nombre del archivo, su peso, el botón para quitarlo y habilita el botón "Cargar archivo".

---

## CA02 — Validación de encabezados y estructura de columnas

**Dado que** el usuario hace clic en "Cargar archivo"

**Cuando** el sistema procesa la fila 1 de la hoja principal

**Entonces** el sistema verifica que existan las 36 columnas oficiales requeridas del layout. Si falta alguna columna o los encabezados fueron renombrados/modificados, el sistema detiene el procesamiento, marca el archivo como inválido y muestra: `"Estructura de archivo inválida. Los encabezados no coinciden con la plantilla oficial. Descarga la plantilla más reciente y vuelve a intentarlo."`.

---

## CA03 — Validación de volumen de registros (Límites 1 a 1,000)

**Dado que** el archivo tiene la estructura de columnas correcta

**Cuando** el sistema cuantifica las filas de datos (a partir de la fila 2)

**Entonces** evalúa:
1. *Archivo vacío:* Si contiene 0 renglones con datos, rechaza el archivo con el mensaje: `"El archivo no contiene solicitudes para procesar."`.
2. *Límite superior:* Si contiene más de 1,000 renglones con datos, rechaza el archivo con el mensaje: `"El archivo excede el límite máximo de 1000 solicitudes (contiene N solicitudes)."`.
En ambos casos no se ejecuta la validación de celdas.

---

## CA04 — Validación de duplicidad interna de VIN en el archivo

**Dado que** el archivo contiene entre 1 y 1,000 renglones de datos

**Cuando** el sistema audita la columna VIN en todo el archivo

**Entonces** identifica si un mismo VIN aparece registrado en más de una fila. Por cada ocurrencia duplicada, genera un error específico indicando: `"VIN duplicado en el archivo; ya aparece en la línea X."`.

---

## CA05 — Validación de datos de la unidad por renglón (Sección 1)

**Dado que** el sistema evalúa cada renglón de datos

**Cuando** procesa las columnas de identificación de la unidad

**Entonces** valida:
1. *VIN:* Exactamente 17 caracteres alfanuméricos (excluyendo letras I, O, Q según norma estándar). El tercer carácter debe ser 'E' o 'L'. Se admite relleno con 'X' a la izquierda para equipos especiales menores a 17 caracteres.
2. *Existencia y Elegibilidad en Element/FSP:* El VIN debe existir en la base de datos de Element y encontrarse en estatus elegible para devolución. Si no existe: `"La unidad no existe en el sistema Element."`. Si está restringida: `"No es posible continuar con esta unidad; consulte al administrador."`.
3. *Sin proceso previo:* El VIN no debe tener una solicitud de devolución previa activa o cerrada ([HU-PB-005](../HU-PB-005-Validar-solicitudes-activas-de-devolucion-de-unidades.md)): `"La unidad ya cuenta con una solicitud de devolución registrada."`.
4. *Sin venta EOL en curso:* El VIN no debe estar en proceso de venta EOL: `"La unidad se encuentra en proceso de venta EOL y no puede ser devuelta."`.
5. *Correo electrónico:* Formato válido de correo (`nombre@dominio.ext`).
6. *Placas:* Longitud de 6 a 8 caracteres alfanuméricos sin espacios ni guiones.
7. *Entidad y Tipo de Placas:* Pertenecientes a los catálogos oficiales (`Particular`, `Carga`, `Federal`). La estructura de la placa debe ser congruente con la entidad federativa y tipo según reglas de [HU-PB-003](../HU-PB-003-Registrar-solicitud-de-devolucion-de-unidad.md).

---

## CA06 — Validación condicional de documentación de placas de carga (Sección 2)

**Dado que** el sistema evalúa el renglón de datos

**Cuando** el campo Tipo de placas es igual a `Carga`

**Entonces** valida obligatoriamente:
1. *Revista físico-mecánica:* Debe contener valor `Sí` o `No`.
2. *Placas y tarjeta de circulación vigentes:* Debe contener valor `Sí` o `No`. Si el valor es `No`, genera el error bloqueante: `"Placas y tarjeta no vigentes. Regularizar unidad antes de solicitar devolución."`.
*Nota condicional:* Si el Tipo de placas es `Particular` o `Federal`, estas columnas no son obligatorias y cualquier valor capturado en ellas es omitido sin marcar error.

---

## CA07 — Validación de motivo de devolución (Sección 3)

**Dado que** el sistema evalúa el renglón de datos

**Cuando** procesa la columna Motivo de devolución

**Entonces** verifica:
1. Que el campo no esté vacío (obligatorio).
2. Que el texto coincida exactamente con un motivo activo del catálogo maestro.
3. El campo Comentarios del motivo es opcional, con longitud máxima de 500 caracteres.

---

## CA08 — Validación de ubicación geográfica (Sección 4)

**Dado que** el sistema evalúa el renglón de datos

**Cuando** procesa los campos de domicilio de la unidad

**Entonces** valida:
1. *Código Postal:* Exactamente 5 dígitos numéricos. Debe existir en el catálogo postal oficial SEPOMEX/Element.
2. *Estado y Municipio/Alcaldía:* Deben coincidir con los datos geográficos vinculados al Código Postal capturado.
3. *Colonia:* Obligatoria y perteneciente a las colonias válidas asociadas al Código Postal.
4. *Calle y Número Exterior:* Cadenas de texto obligatorias no vacías.
5. *Número Interior y Referencias:* Campos opcionales.

---

## CA09 — Validación de odómetro y telemetría (Sección 5)

**Dado que** el sistema evalúa el renglón de datos

**Cuando** procesa los campos de kilometraje

**Entonces** valida:
1. Si el campo "Odómetro no visible" es `Sí`, el odómetro numérico es opcional.
2. Si "Odómetro no visible" es `No` o está vacío:
   - El campo Odómetro es obligatorio, numérico entero mayor o igual a 0.
   - Unidad de medida debe ser `km` o `mi`.
   - Si la unidad cuenta con última telemetría registrada en Element y el odómetro capturado es menor en más de 100 km a la telemetría, genera advertencia/error de inconsistencia según regla de negocio RN08.

---

## CA10 — Validación de tipo de ingreso, recolección y contactos (Sección 6)

**Dado que** el sistema evalúa el renglón de datos

**Cuando** procesa el Tipo de ingreso

**Entonces** valida:
1. *Tipo de ingreso:* Obligatorio, valores permitidos: `Entrega directa` o `Recolección`.
2. *Si es Entrega directa:* El campo "Patio de entrega directa" es obligatorio contra el catálogo de patios activos de Element. Los datos de contacto de recolección son opcionales.
3. *Si es Recolección:*
   - Nombre de contacto: Obligatorio, texto alfabético.
   - Teléfono de contacto: Obligatorio, exactamente 10 dígitos numéricos.
   - Correo de contacto: Obligatorio, formato de correo válido.
   - Horario de recolección: Obligatorio, perteneciente al catálogo de horarios.
   - Contacto secundario e indicaciones de acceso son opcionales.

---

## CA11 — Validación de tenencias y daños (Sección 7)

**Dado que** el sistema evalúa el renglón de datos

**Cuando** procesa la información de tenencias y condiciones físicas

**Entonces** valida:
1. *Tenencias pagadas:* Obligatorio, valor `Sí` o `No`.
2. *¿Tiene daños?:* Obligatorio, valor `Sí` o `No`.
3. Si "¿Tiene daños?" es `Sí`:
   - El campo "Tipo de daño" es obligatorio (Mecánico, Carrocería, Cristales, Llantas, Interiores).
   - "Descripción de daños" es obligatoria (mínimo 10 caracteres, máximo 500).
4. Si "¿Tiene daños?" es `No`: Tipo de daño y descripción son ignorados.

---

## CA12 — Resultado de la auditoría y regla de atomicidad ("Todo o Nada")

**Dado que** el motor de validación concluyó la auditoría de los N renglones del archivo

**Cuando** se computa el resultado total

**Entonces**:
1. *Si se detectó al menos 1 error en cualquier celda de cualquier renglón:* Toda la carga queda en estado **RECHAZADA**. Ninguna solicitud es registrada, y el sistema transiciona a la vista de reporte de errores ([HU-PB-004.03](./HU-PB-004.03-Consultar-y-descargar-reporte-de-errores.md)).
2. *Si el archivo tiene 0 errores en todos los renglones:* La carga queda en estado **VALIDADA EXITOSAMENTE**, y el sistema habilita el paso de confirmación y registro ([HU-PB-004.04](./HU-PB-004.04-Confirmar-carga-masiva-y-registrar-solicitudes.md)).

---

# Fuera de Alcance

- Generación, renderizado y descarga del reporte detallado de errores en pantalla y CSV (cubierto en [HU-PB-004.03](./HU-PB-004.03-Consultar-y-descargar-reporte-de-errores.md)).
- Confirmación final del usuario y persistencia de las solicitudes en base de datos con asignación de folios (cubierto en [HU-PB-004.04](./HU-PB-004.04-Confirmar-carga-masiva-y-registrar-solicitudes.md)).
- Descarga de la plantilla de captura (cubierto en [HU-PB-004.01](./HU-PB-004.01-Acceder-a-la-carga-masiva-y-descargar-el-layout.md)).
- Validación de documentos adjuntos binarios (se realiza en [HU-PB-010](../HU-PB-010-Cargar-documentacion-de-la-solicitud.md)).

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01 | Atomicidad de Carga Masiva | La carga se procesa de forma atómica: se aceptan todas las solicitudes del archivo o se rechazan todas. No se permite la inserción parcial de lotes para evitar estados inconsistentes en la flota. |
| RN02 | Auditoría Completa Exhaustiva | El motor de validación no interrumpe el análisis al encontrar el primer error; debe procesar las N filas del archivo recopilando la totalidad de inconsistencias para que el usuario pueda corregir su archivo en un solo ciclo. |
| RN03 | Saneamiento y Normalización | Se aplica limpieza automática de espacios en blanco (`trim`) en todos los campos de texto, y conversión a mayúsculas para VIN, placas y códigos postales antes de evaluar las reglas de negocio. |
| RN04 | Regla de Unicidad de VIN | Un VIN no puede aparecer más de una vez en el mismo archivo cargado, ni puede existir una solicitud activa o en proceso previo para ese VIN en el sistema ([HU-PB-005](../HU-PB-005-Validar-solicitudes-activas-de-devolucion-de-unidades.md)). |
| RN05 | Longitud y Composición de Placas | Toda placa debe contener entre 6 y 8 caracteres alfanuméricos, sin guiones ni caracteres especiales, y su estructura debe corresponder al estado y tipo declarado. |
| RN06 | Bloqueo por Placas de Carga Irregulares | Si una unidad con placas de tipo Carga tiene placas o tarjeta de circulación vencidas, la solicitud es rechazada de inmediato requiriendo regularización previa. |
| RN07 | Validación Geográfica Postal | El código postal es el eje de validación geográfica; el estado y municipio deben ser consistentes con el catálogo SEPOMEX/Element. |
| RN08 | Coherencia de Odómetro vs Telemetría | El odómetro capturado no puede ser significativamente menor que la última lectura telemática reportada en Element/FSP sin justificación documentada. |
| RN09 | Condicionalidad de Recolección | En tipo de ingreso "Recolección", los datos del contacto responsable (nombre, teléfono a 10 dígitos y horario) son mandatorios para coordinar al proveedor logístico ([HU-PB-007](../HU-PB-007-Confirmar-proveedor-de-recoleccion-y-patio.md)). |

---

# Diseños de Pantallas

## Pantalla Principal

Modal de Carga masiva con archivo seleccionado y botón "Cargar archivo" activo.

**Referencia:**
* Enlace: Prototipo Flujo Ejecutivo v8 - Modal Carga masiva
* Archivo: `Insumos/Flujo Ejecutivo_v8 (1).html`

---

## Vista de Detalle

Estado intermedio de procesamiento: La ventana muestra un indicador de carga "Validando solicitudes..." con spinner o barra de progreso y botón de acción deshabilitado.

---

## Ventanas Modales

Ventana emergente de validación en progreso con botón "Cancelar validación" si el lote es grande.

---

## Exportaciones

No aplica directamente a esta historia (la exportación de errores corresponde a [HU-PB-004.03](./HU-PB-004.03-Consultar-y-descargar-reporte-de-errores.md)).

---

## Estado Sin Información

Cuando el usuario selecciona un archivo con 0 líneas de datos, se muestra mensaje de advertencia y no se procede.

---

## Mensajes de Error y Validaciones

- "Formato no válido. Sube un archivo .xlsx, .xls o .csv."
- "El archivo supera el máximo de 10 MB."
- "Estructura de archivo inválida. Los encabezados no coinciden con la plantilla oficial."
- "El archivo excede el límite máximo de 1000 solicitudes."
- "Línea {X}, Columna {Y}: {Mensaje específico de validación de campo}."

---

## Aprobación de Diseño

| Campo                | Valor |
| -------------------- | ----- |
| Aprobado por         | Pendiente |
| Rol                  | Product Owner / Arquitecto de Software |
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
- Patrón **Validator Pipeline** o **Chain of Responsibility**: Cada fila del archivo pasa por una cadena de validadores independientes: `FileStructureValidator` → `UnitIdentificationValidator` → `DocumentationValidator` → `GeographicValidator` → `TelemetryValidator` → `LogisticsValidator` → `DamageValidator`.
- Procesamiento en streaming o buffers por lotes (ej. chunks de 100 filas) para no saturar memoria del servidor Node.js / .NET / Java.

### APIs e Integraciones
- `POST /api/v1/remarketing/devoluciones/carga-masiva/validar`: Recibe `multipart/form-data` con el archivo, ejecuta la auditoría y retorna payload JSON con el resumen y la lista completa de errores `[{ linea, columna, campo, valor, error }]`.
- `POST /api/v1/integraciones/fsp/unidades/validar-lote`: Consulta por lote de hasta 1,000 VINs contra la base de datos de Element/FSP para validar existencia y elegibilidad en una sola llamada de red.

### Modelo de Datos
- Tabla temporal o de caché (Redis / tabla `staging_carga_masiva`) que almacena el lote validado con un `batch_id` y tiempo de expiración (TTL de 30 minutos) para agilizar la confirmación posterior.

### Seguridad
- Sanitización de archivos en servidor para evitar inyección de fórmulas CSV/Excel (CSV Formula Injection / DDE attacks).
- Escaneo de malware/antivirus sobre el archivo binario recibido.
- Validación estricta de extensiones y Magic Numbers (MIME real).

### Supuestos
- El servicio de consulta de VINs en Element/FSP soporta consultas por lote (batch lookup) de hasta 1,000 unidades con tiempos de respuesta menores a 3 segundos.

### Riesgos
- Tiempos de espera elevados en archivos de 1,000 filas si las consultas a FSP se realizan secuencialmente VIN por VIN. Se mitiga mediante consulta agregada en batch.
