# Comparación de Prototipos: Flujo Ejecutivo v10.2 vs. Flujo Ejecutivo v11

| Metadato | Detalle |
| :--- | :--- |
| **Proyecto** | 26057_MX_Returns Module (Remarketing Tool) |
| **Módulo Principal** | Carga Masiva de Solicitudes de Devolución & Registro de Unidad |
| **Archivos Analizados** | `Area de Trabajo/Flujo Ejecutivo_v10_2.html`<br>`Area de Trabajo/Flujo Ejecutivo_v11.html` |
| **Fecha de Análisis** | 13 de noviembre de 2026 |
| **Objetivo** | Documentar diferencias funcionales (reglas de negocio, validaciones, reportes) y técnicas (vistas, componentes, colores, estilos) para revisión y toma de decisiones con el cliente. |

---

## 1. Resumen Ejecutivo del Hallazgo Principal

* **Versión 10.2 (Modelo Atómico - "Todo o Nada"):**
  Diseñada bajo una premisa transaccional estricta: **si un solo registro del archivo contiene errores, el lote completo es rechazado**. El sistema no persiste ninguna fila válida en base de datos e informa expresamente al usuario que las líneas correctas no fueron registradas.
* **Versión 11 (Modelo Resiliente - "Carga Parcial"):**
  Evoluciona hacia un esquema de tolerancia a fallos: **los registros válidos sí se dan de alta en el sistema**, mientras que únicamente las filas con inconsistencias son descartadas para su posterior corrección y reintento. Incorpora tarjetas métricas (KPIs) de procesamiento y tipificación formal de errores.

---

## 2. Tabla Comparativa de Funcionalidad y Reglas de Negocio

| Funcionalidad / Módulo | Prototipo v10.2 | Prototipo v11 | Diferencia Funcional / Impacto en Negocio |
| :--- | :--- | :--- | :--- |
| **Carga Masiva — Modelo Transaccional de Persistencia** | **Transacción Atómica (Todo o Nada):**<br>Si un archivo contiene 24 registros y 4 tienen error, **ninguno se registra** (`ok = 0`). Las 20 filas válidas son descartadas. | **Carga Parcial Resiliente:**<br>Permite registrar exitosamente las filas válidas (`ok = 18`) y rechazar únicamente las filas con error (`bad = 4`). | **Decisión Clave de Negocio:** En v10.2 el cliente debe corregir el archivo completo y reenviarlo. En v11 el cliente procesa lo válido de inmediato y genera un archivo complementario solo con las correcciones. |
| **Carga Masiva — Regla de Afectación de Registros Válidos** | **Aviso Explícito de Descarte de Válidos:**<br>Informa al usuario: `"(X líneas sin error no se registraron)"`. | **No existe descarte:**<br>Las filas válidas quedan formalmente dadas de alta como solicitudes en el sistema. | En v10.2 se previene el riesgo de duplicidad accidental por reenvío de archivos completos. En v11 se optimiza el tiempo de registro pero exige control de duplicados si reenvían el archivo original. |
| **Carga Masiva — Tipificación y Clasificación de Errores** | **Errores Puntuales Descriptivos:**<br>Informa mensajes libres atados a la celda/columna (ej. `"El VIN es obligatorio"`, `"VIN duplicado; ya aparece en la línea 9"`). | **Catálogo Formal de Tipos de Error (`ERR_T`):**<br>Clasifica formalmente en 5 categorías:<br>1. *Datos obligatorios* (`obl`)<br>2. *Longitud de campos* (`lon`)<br>3. *Tipo de dato* (`tipo`)<br>4. *Valores inválidos* (`val`)<br>5. *Valores con estructura incorrecta* (`est`) | En v11 el cliente recibe errores estandarizados y agrupados (ej. `"No cuenta con los siguientes campos obligatorios: Cliente, Flota"`), permitiendo diagnósticos masivos y métricas de calidad de datos. |
| **Carga Masiva — Alcance de Campos Validados (Data Set)** | **Validación Sintáctica Reducida:**<br>Valida primordialmente cabeceras, `VIN`, `Cliente` y `Flota`. | **Validación Multicampo Extendida:**<br>Extiende las reglas de validación en datos de prueba a: `Placa`, `Código postal`, `Teléfono`, `Fecha de recolección`, `Kilometraje`, `Estado`, `Tipo de entrega` y `Correo electrónico`. | v11 anticipa las 7 secciones del formulario de devolución en la carga masiva, alineándose al backlog de carga masiva completa. |
| **Carga Masiva — Estructura del Reporte de Errores (CSV)** | **Columnas del CSV:**<br>`Línea,Columna,Mensaje`<br>Nombre del archivo: `errores-carga-masiva.csv`. | **Columnas del CSV:**<br>`Fila,Tipo de error,Mensaje`<br>Nombre del archivo: `errores-carga-masiva.csv`. | v10.2 reporta la columna exacta afectada; v11 sustituye la columna por la **clasificación formal del error** (`Tipo de error`), agrupando campos con la misma falla. |
| **Carga Masiva — Descarga de Plantilla en Resultados** | **Plantilla Siempre Disponible:**<br>El enlace *"Descargar plantilla"* permanece siempre habilitado y descargable sin importar el estado del modal. | **Bloqueo de Plantilla tras Carga:**<br>Una vez que el archivo fue evaluado y existen resultados, el enlace se inhabilita para forzar al usuario a revisar el reporte de errores o cerrar el flujo. | En v10.2 se permite la descarga en cualquier momento. En v11 se evita que el usuario confunda la plantilla vacía con su archivo procesado. |
| **Carga Masiva — Eliminación / Sustitución de Archivo** | **Permisivo:**<br>El botón de papelera (*Quitar archivo*) permanece visible mientras haya un archivo, permitiendo retirarlo incluso tras ver los errores. | **Restricción por Estado:**<br>El botón *Quitar archivo* se oculta si ya se ejecutó la validación o si existen resultados (`!validating && !result`). Solo se puede reiniciar mediante *"Cerrar"*. | v11 evita que el usuario altere el archivo en pantalla cuando parte de su información ya fue procesada e impactada en base de datos. |
| **Carga Masiva — Acción del Botón de Cierre / Salida** | **Dual:**<br>Muestra `"Cerrar"` únicamente si la carga fue 100% exitosa (`uploadDone`). Si hubo errores, el botón sigue diciendo `"Cancelar"`. | **Consistente con Resultados:**<br>Muestra `"Cerrar"` tanto en éxito total como si existen resultados parciales o de error (`uploadDone || result`). Solo dice `"Cancelar"` si no se ha ejecutado la carga. | En v11, al existir registros ya procesados, la acción ya no es cancelable; se concluye el proceso formalmente. |
| **Registro Individual de Unidad — Nomenclatura** | **Sección "Telemetría":**<br>La sección 5 del formulario de registro individual se denomina textualmente **"Telemetría"** (`const SECTIONS = [..., ['telemetria', 'Telemetría'], ...]`). | **Sección "Odometría":**<br>La sección 5 del formulario se renombra a **"Odometría"** (`const SECTIONS = [..., ['telemetria', 'Odometría'], ...]`). | Ajuste de concepto de negocio: se prioriza la captura del odómetro/kilometraje sobre dispositivos de telemetría remota. |

---

## 3. Tabla Comparativa de Aspectos Técnicos, Vista, Estilos y UX

| Elemento Técnico / Vista | Implementación en Prototipo v10.2 | Implementación en Prototipo v11 | Detalle Técnico de Vista, Reglas y Colores |
| :--- | :--- | :--- | :--- |
| **Resumen Superior de Resultados** | **Banner único de Éxito / Error:**<br>• Si tiene éxito: Banner verde centrado con icono de check grande.<br>• Si tiene error: Banner rojo con título `"No se pudo cargar el archivo"` y subtítulo. | **Panel de Estado Dinámico de 3 Niveles (`hasResult`):**<br>Evalúa 3 estados semánticos mediante el objeto de vista `rs`:<br>1. `isOk` (Éxito total)<br>2. `isWarn` (Carga parcial)<br>3. `isErr` (Formato incorrecto / rechazo) | **Colores y Estilos en v11:**<br>• **Éxito:** Fondo `#D8FFEE`, Borde `#9FE3C6`, Texto `#0E7A55`.<br>• **Parcial:** Fondo `#FFF6DB`, Borde `#F2D27A`, Texto `#8A5A00`.<br>• **Error:** Fondo `#FBEAEA`, Borde `#F1C0C0`, Texto `#C93B3B`. |
| **Tarjetas Métricas / KPIs de Carga** | **Inexistentes:**<br>No cuenta con tablero de métricas numéricas. Solo muestra texto descriptivo. | **Grid de 3 Métricas Numéricas:**<br>Contenedor `display:grid; grid-template-columns: repeat(3, 1fr); gap: 8px` con tarjetas en fondo blanco `#FFFFFF`: | **Indicadores en v11:**<br>1. **Registros leídos:** Valor `20px, font-weight: 600`, color neutro `#222432`.<br>2. **Cargados correctamente:** Valor `20px, font-weight: 600`, color verde `#0E7A55`.<br>3. **Con errores:** Valor `20px, font-weight: 600`, color condicional (`#6E6F78` si es 0, `#C93B3B` si es > 0). |
| **Iconografía de Estado** | Un solo icono de check verde para éxito y un círculo con signo de admiración para error. | Tres iconos SVG específicos en caja circular blanca (`36x36px`, borde redondeado `18px`): | • **Check:** Stroke `#0E7A55` (Éxito)<br>• **Triángulo de advertencia:** Stroke `#8A5A00` (Parcial)<br>• **Círculo con X:** Stroke `#C93B3B` (Error total) |
| **Lista de Detalle de Errores** | **Encabezado por celda:**<br>`Línea {{ er.line }}, columna {{ er.col }}: {{ er.msg }}` | **Encabezado por fila:**<br>Agrega título superior: `Detalle de errores` (`13px, font-weight: 600, color: #222432`).<br>Línea de error: `Fila: {{ er.line }} - {{ er.msg }}` | En v11 se limpia la redundancia de la palabra "columna" al agrupar los campos dentro del mensaje. |
| **Alerta de Error de Lectura (`uploadError`)** | **Span plano simple:**<br>`<span role="alert" style="background:#E4EBF3; color:#223650">` | **Banner estructurado con icono SVG:**<br>`<div role="alert" style="background:#FBEAEA; border:1px solid #F1C0C0; color:#C93B3B">`<br>Contiene icono X en círculo, título en negrita `"No se pudo leer el archivo"` y mensaje `"No se leyó ningún registro."`. | Cambio de severidad visual en v11: pasa de un azul neutro/informativo (`#E4EBF3`) a un rojo de alerta de sistema con borde (`#FBEAEA`, `#F1C0C0`, `#C93B3B`). |
| **Enlace de Descarga de Plantilla** | Estilo estático:<br>`font-size: 13px; font-weight: 500; color: #00B4E1; cursor: pointer` | Estilo dinámico con propiedades computadas:<br>`color: {{ tplColor }}; pointer-events: {{ tplPE }}; cursor: {{ tplCursor }}` | Si existen resultados: `tplColor = '#A9AAAF'`, `pointer-events = 'none'`, `cursor = 'not-allowed'`. En caso contrario: color activo `#00B4E1`. |
| **Escenarios de Simulación en Prototipo** | • `simularCarga`: Opciones `['auto', 'Éxito', 'Con errores']`.<br>• Valor por defecto en vista principal: `"Con errores"`. | • `simularCarga`: Opciones `['auto', 'Éxito', 'Carga parcial', 'Con errores']`.<br>• Valor por defecto en vista principal: `"Carga parcial"`.<br>• Agrega escenario `'Formato incorrecto'`. | Permite al cliente alternar entre la vista de éxito, carga parcial (18 ok, 4 errores) y error de estructura directamente desde los selectores del prototipo. |

---

## 4. Recomendaciones y Puntos de Decisión para la Reunión con el Cliente

1. **Definición del Comportamiento Transaccional (Atómico vs. Parcial):**
   * *Si el cliente elige v10.2 (Atómico):* Garantiza que nunca existan solicitudes huérfanas o cargas incompletas; sin embargo, si un archivo de 500 unidades tiene 1 error ortográfico, las otras 499 unidades quedan bloqueadas.
   * *Si el cliente elige v11 (Parcial):* Agiliza la operación diaria y no detiene la logística de las unidades correctas; no obstante, requiere capacitar al usuario para que **no reenvíe el archivo original completo** (para no generar rechazos por VIN duplicado), sino únicamente el archivo con las filas corregidas.
2. **Estructura del Reporte de Errores (CSV):**
   * Validar si el equipo operativo del cliente prefiere identificar los errores mediante el nombre de la **Columna física** (v10.2: `Línea, Columna, Mensaje`) o mediante la **Tipología de error** (v11: `Fila, Tipo de error, Mensaje`).
3. **Terminología en Formulario Individual:**
   * Confirmar si para el negocio es más claro el término **"Odometría"** (v11) enfocado en kilometraje de entrega, o **"Telemetría"** (v10.2) en caso de que cuenten con integración automatizada a dispositivos GPS/FMS.
