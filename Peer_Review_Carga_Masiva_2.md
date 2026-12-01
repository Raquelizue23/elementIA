# Informe de Peer Review: Evaluación de Historias de Usuario — Carga Masiva (Carga_Masiva_2)

| Metadato | Detalle |
| :--- | :--- |
| **Proyecto** | 26057_MX_Returns Module (Remarketing Tool) |
| **Módulo** | Carga Masiva de Solicitudes de Devolución |
| **Carpeta Evaluada** | `Entregables/Carga-Masiva/Carga_Masiva_2/` |
| **Artefactos Analizados** | 5 historias de usuario (`.doc` MHTML): `US004_1`, `US004_2`, `US004_3`, `US004_4`, `US004_5` |
| **Fecha de Evaluación** | 12 de noviembre de 2026 |
| **Rol Evaluador** | Revisor de Análisis / User Story Analyst (Copilot SDK en VS Code) |
| **Marco de Referencia** | [SKILL.md / user-story-analyst], Plantilla Oficial [PEP1-UserStoryTemplate.md], Criterios INVEST, Gherkin BDD, ISO/IEC 25010 |

---

## 1. Resumen Ejecutivo y Dictamen Global

### 1.1 Dictamen
**NO APROBADO / REQUIERE REESTRUCTURACIÓN Y REFINAMIENTO INTEGRAL ANTES DE PASE A DESARROLLO**

Las historias de usuario generadas en la carpeta [Carga_Masiva_2](c:/Element/elementIA/Entregables/Carga-Masiva/Carga_Masiva_2) representan un avance en la identificación de validaciones requeridas para el módulo de devoluciones masivas; sin embargo, **no cumplen con los estándares mínimos de calidad de análisis ni con las mejores prácticas establecidas en la plantilla oficial obligatoria [PEP1-UserStoryTemplate.md](c:/Element/elementIA/.github/skills/user-story-analyst/assets/PEP1-UserStoryTemplate.md)**. 

Presentan vicios críticos de arrastre (copy-paste), contradicciones funcionales graves entre historias (especialmente sobre el modelo transaccional atómico vs. parcial), redundancia de captura contra sistemas core (FSP), solapamiento estructural entre validación de "datos" y "campos", clonación textual entre Criterios de Aceptación y Reglas de Negocio, numeración rota de criterios y ausencia total de Requerimientos No Funcionales reales (los incluidos corresponden a especificaciones de interfaz o formato).

### 1.2 Cuadro de Mando de Calidad de Análisis

| Dimensión de Análisis | Calificación | Estado | Hallazgo Principal |
| :--- | :---: | :---: | :--- |
| **Adherencia a Plantilla Oficial** | 4.0 / 10 | 🔴 Crítico | Encabezados de US001 arrastrados por copy-paste en las 5 historias; secciones con texto placeholder sin completar. |
| **Criterios INVEST** | 4.5 / 10 | 🔴 Crítico | Violación flagrante de Independencia y Estimabilidad entre US004_3 y US004_4; tamaño desproporcionado y acoplamiento severo. |
| **Consistencia Transaccional** | 3.0 / 10 | 🔴 Crítico | Contradicción directa: US004_3 permite carga parcial, US004_4 exige rollback total y US004_5 define ambos comportamientos a la vez. |
| **Separación RN vs. CA** | 4.0 / 10 | 🔴 Crítico | Múltiples Reglas de Negocio son copias exactas palabra por palabra de los Criterios de Aceptación (ej. US004_2). |
| **Claridad y No Ambigüedad** | 5.0 / 10 | 🟠 Deficiente | Textos con interrogaciones (`¿?`), errores ortográficos que invierten la lógica de negocio y términos indefinidos. |
| **Requerimientos No Funcionales (RNF)** | 2.0 / 10 | 🔴 Crítico | Ningún RNF real documentado (se catalogaron elementos de UI, UX y formatos de mensajes erróneamente como RNF). |

---

## 2. Validación de Mejores Prácticas de Análisis y Cumplimiento de Plantilla

### 2.1 Cumplimiento de la Plantilla Obligatoria (`PEP1-UserStoryTemplate.md`)

De acuerdo con el mandato de [SKILL.md](c:/Element/elementIA/.github/skills/user-story-analyst/SKILL.md), el uso de [PEP1-UserStoryTemplate.md](c:/Element/elementIA/.github/skills/user-story-analyst/assets/PEP1-UserStoryTemplate.md) es obligatorio, exigiendo conservar exactamente sus secciones, campos, orden y formato. Se identificaron las siguientes desviaciones mayores:

1. **Error Crítico de Arrastre en el Título Superior de todos los Documentos**:
   * En las 5 historias (`US004_1`, `US004_2`, `US004_3`, `US004_4`, `US004_5`), el encabezado principal del archivo contiene exactamente el texto:
     > `US001_26057_MX_Returns Module_Consultar listado de solicitudes devolución de unidades`
   * **Impacto**: Falta de control de calidad elemental; evidencia un copy-paste masivo de la primera historia del proyecto sin actualizar el encabezado maestro del artefacto.
2. **Inconsistencia en Trazabilidad y Metadatos de Control de Cambios**:
   * En Información General, el campo `Autor` indica `Beatriz, Santos`. Sin embargo, en el Historial de Cambios se indica `Realizado por: GGuijarroAvila`.
   * El campo `Aprobado por` indica `Anton, Alfonso Etian`, pero la `Fecha de aprobación` se encuentra **completamente vacía** en las 5 historias.
   * `Enlace de Jira` se encuentra en blanco en todas las historias.
   * `Requisitos funcionales` se encuentra en blanco en todas las historias (debería referenciar `CMP000-RF002`).
   * `Estimación` y `Sprint #` se dejaron como `Por definir`.
3. **Persistencia de Textos Placeholder de la Plantilla**:
   * En **Diseños de Pantallas**: Se dejó textualmente el placeholder de la plantilla:
     > `Diseño aprobado por: Nombre y rol de los interesados que revisaron y aprobaron el diseño final.`
   * En **Documento de Solución Técnica**: Se dejó el placeholder genérico:
     > `[EnlaceAlDocumentoTécnico]`
     No se incluyeron consideraciones de Arquitectura, APIs, Modelo de Datos ni Seguridad requeridas por la plantilla.
4. **Roles Involucrados sin Definición de Responsabilidad**:
   * La plantilla PEP1 exige una tabla con `| Rol | Responsabilidad |`. En las historias analizadas se transformó en una lista plana de nombres (`Agente de EOL`, `Sistema`) omitiendo la descripción de responsabilidades específicas en la funcionalidad.
5. **Sección No Autorizada ("Anexos")**:
   * La plantilla oficial concluye en la sección 9 (*Documento de Solución Técnica*). El analista introdujo una sección externa no contemplada llamada *Anexos* para alojar supuestos requerimientos no funcionales.

---

### 2.2 Evaluación de Criterios INVEST

| Criterio | Diagnóstico | Calificación | Justificación |
| :--- | :--- | :---: | :--- |
| **Independent (Independiente)** | **NO CUMPLE** | 🔴 Crítico | `US004_3` ("Validación de datos") y `US004_4` ("Validación de campos") no son independientes. Ambas evalúan el mismo archivo Excel en el mismo evento ("Cargar archivo"). No pueden desarrollarse, probarse ni desplegarse por separado sin una definición de orquestación previa que no existe. |
| **Negotiable (Negociable)** | **PARCIAL** | 🟡 Regular | El alcance está excesivamente encasillado en modales y textos rígidos, pero deja abiertos puntos esenciales de decisión (como la carga parcial vs. total). |
| **Valuable (Valiosa)** | **NO CUMPLE** | 🔴 Crítico | `US004_3` de forma aislada no aporta valor de negocio, ya que validar sintaxis sin cotejar la elegibilidad del vehículo en FSP (`US004_4`) dejaría el sistema en un estado inválido. Por su parte, `US004_5` carece de valor si no se resuelven las validaciones previas. |
| **Estimable (Estimable)** | **NO CUMPLE** | 🔴 Crítico | No es estimable técnicamente debido a la contradicción en la persistencia transaccional (¿se requiere rollback atómico o inserción parcial resiliente con bitácora de descartes?). |
| **Small (Pequeña)** | **DEFICIENTE** | 🟠 Deficiente | La división realizada no es vertical ni orientada al valor del usuario; es una partición horizontal arbitraria que parte la validación en dos historias desarticuladas y altamente dependientes. |
| **Testable (Testeable)** | **NO CUMPLE** | 🔴 Crítico | En `US004_5` la numeración de criterios está rota (existen tres `CA05` distintos y faltan `CA01` y `CA07`). Varios criterios contienen condiciones lógicamente invertidas (ej. `US004_4` CA06). |

---

## 3. Identificación de Huecos Funcionales Críticos (Functional Gaps)

Se identificaron **8 huecos funcionales mayores** que imposibilitan la construcción correcta del software:

### Hueco Funcional 1: Contradicción Transaccional Crítica — ¿Carga Atómica o Carga Parcial?
* **Evidencia en los documentos**:
  * En **US004_3** (CA01 a CA07 y RN03): Se establece que las filas con error no se registran, pero la regla RN03 afirma: *"El sistema únicamente registrará las devoluciones de los registros que hayan superado todas las validaciones definidas y no presenten errores"*. Esto define una **Carga Parcial** (pasan los buenos, se omiten los malos).
  * En **US004_4** (CA08): Se indica que ante una falla de servicio: *"deberá realizar rollback de todos los registros procesados o guardados durante la transacción, evitando registros parciales o inconsistentes... no registrar ninguna solicitud"*.
  * En **US004_5** (CA04 y CA05): Se definen simultáneamente dos resultados: *"Archivo cargado correctamente"* (todos válidos) y *"Carga parcial"* (solicitudes válidas registradas, solicitudes erróneas omitidas).
  * Sin embargo, en **US004_5 CA08**: Se contradice directamente a CA05 al indicar: *"el sistema no deja registros parciales (se registran todas o ninguna)... deberá realizar rollback de todos los registros procesados o guardados"*.
* **Impacto**: Arquitectura y base de datos no pueden definir la estrategia transaccional. En el Backlog original y en `HU-PB-004`, el negocio había acordado que si un solo registro fallaba, se rechazaba el archivo completo (carga atómica estricta). El analista introdujo carga parcial en algunas historias y rollback total en otras, generando un conflicto de diseño insalvable.

---

### Hueco Funcional 2: Descomposición Artificial y Conflicto de Orquestación entre US004_3 y US004_4
* **Evidencia en los documentos**:
  * `US004_3` se titula *"Validación de datos del archivo"* (valida obligatoriedad, longitud, tipo de dato, catálogo, estructura, VIN duplicado).
  * `US004_4` se titula *"Validación de campos del archivo"* (valida elegibilidad de VIN, datos contra FSP, tercer carácter del breakdown, estatus, fechas).
* **Problema Funcional**:
  * En ambas historias, la precondición y el disparador de los Criterios de Aceptación es idéntico: *"Cuando el Agente selecciona 'Cargar archivo' y el sistema valida los renglones..."*.
  * No se define el flujo de ejecución: ¿Se ejecutan las validaciones de `US004_3` primero en memoria y, si pasan, se consume la API de FSP en `US004_4`? ¿O se ejecuta todo en un único pipeline?
  * Si un renglón tiene un VIN con longitud incorrecta (error en `US004_3`), ¿se invoca a FSP para validar si existe (consumo innecesario de red/API)?
  * Si se encuentran errores de ambas historias, ¿se muestran dos modales independientes o una sola consolidada?

---

### Hueco Funcional 3: Captura Manual Redundante de Datos Maestros de FSP (42 vs. 36 Columnas)
* **Evidencia en los documentos**:
  * En `US004_1` (CA002) y `US004_2` (RN02), se exige un layout de **42 columnas**.
  * En `US004_4` (CA02 y RN04), se obliga al usuario a capturar en el Excel: `Grupo económico`, `Flota`, `Marca`, `Modelo`, `Versión` y `Año`. Si alguno difiere de FSP, el registro es rechazado con el error: *"Los siguientes campos no coinciden con lo registrado en FSP"*.
* **Problema Funcional y Operativo**:
  * En el registro individual (`HU-PB-003` / `HU-PB-003_1`), el Agente captura únicamente el **VIN**, y el sistema consulta FSP para **autopoblar** automáticamente Grupo Económico, Flota, Marca, Modelo, Versión y Año.
  * Forzar al usuario a capturar manualmente 6 campos descriptivos en un Excel de 1000 filas para luego rechazárselo si escribió una abreviatura distinta a FSP genera una fricción operativa extrema y contradice el principio de diseño fijado en el Backlog: *"todo lo que se hace para una solicitud individual debe existir para la carga masiva"*.
  * La propuesta de layout original definida en el área de trabajo constaba de **36 columnas**, donde estos 6 datos no se capturaban, sino que se recuperaban de FSP.

---

### Hueco Funcional 4: Ausencia del Paso Explícito de "Confirmación" en US004_5
* **Evidencia en los documentos**:
  * El título de `US004_5` es: *"Confirmar-la-carga-y-registrar-las-solicitudes"*.
  * Sin embargo, al revisar sus Criterios de Aceptación (`CA02` a `CA08`), **no existe ningún paso de confirmación por parte del usuario**. En cuanto el sistema termina de validar, procede inmediatamente al registro en base de datos.
* **Problema Funcional**:
  * Si el proceso incluye carga parcial o si el usuario desea revisar el resumen de lo que se va a procesar antes de impactar la base de datos operativa, debe existir un estado o modal intermedio: *"Resumen de validación: X registros válidos, Y con error. ¿Desea confirmar el registro de las X solicitudes?"*. Al no existir este paso, el título de la historia es engañoso y no hay control de confirmación.

---

### Hueco Funcional 5: Indefinición del Estatus Inicial y Trazabilidad de las Solicitudes
* **Evidencia en los documentos**:
  * En `US004_5` (CA06), se indica que las solicitudes creadas aparecen en el listado de Devoluciones.
* **Problema Funcional**:
  * No se especifica cuál es el **Estatus Inicial** con el que nacen las solicitudes creadas por carga masiva (ej. `Solicitud Registrada`, `Pendiente de Asignación`, etc.).
  * No se define el campo de origen o trazabilidad: no se especifica si se almacena el `ID de Lote / Batch ID`, el nombre del archivo origen ni el usuario que realizó la carga masiva para efectos de auditoría y consultas agrupadas.

---

### Hueco Funcional 6: Ausencia de Gestión de Casos Borde en el Archivo Excel
* **Evidencia en los documentos**:
  * `US004_2` solo valida extensión `.xlsx`, tamaño <= 10 MB, presencia de encabezados y cantidad de filas entre 1 y 1000.
* **Problema Funcional Omitido**:
  * **Múltiples pestañas**: ¿Qué hoja procesa el sistema? ¿La primera pestaña activa o una pestaña con un nombre específico (ej. `Solicitudes`)? ¿Qué ocurre si el usuario agrega hojas de notas o cálculos auxiliares?
  * **Filas intermedias vacías**: Si el usuario deja 3 renglones en blanco entre la fila 10 y la 14, ¿se ignoran o marcan error de validación?
  * **Celdas con fórmulas**: Si una celda contiene `=CONCATENAR(...)` en lugar de texto plano, ¿el parser lee el valor calculado o genera error?
  * **Espacios en blanco en encabezados**: ¿Se realiza `trim()` a los nombres de las columnas o fallará si el usuario introdujo un espacio al final del encabezado?
  * **Archivos con contraseña o protegidos contra lectura**: No se especifica el rechazo controlado de archivos cifrados.

---

### Hueco Funcional 7: Indefinición Técnica y Estructural del Reporte de Errores CSV
* **Evidencia en los documentos**:
  * En `US004_5` (CA05 bis y ter), se especifica que el sistema permite descargar un reporte de errores con nombre `Reporte de errores carga masiva aaaammdd_hhmm.CSV`.
* **Problema Funcional**:
  * No se define la **estructura de columnas del archivo CSV** (ej. `Número de Fila`, `VIN`, `Columna / Campo con Error`, `Valor Recibido`, `Descripción del Error`).
  * Si un renglón tiene 3 errores simultáneos (ej. placa inválida, código postal inexistente y correo mal formado), ¿se emite una fila por error o una fila consolidada?
  * No se especifica la codificación del archivo (debe ser UTF-8 con BOM para que Microsoft Excel en español reconozca acentos y caracteres especiales sin corromper la visualización).

---

### Hueco Funcional 8: Inconsistencia en la Regla de Normalización del VIN
* **Evidencia en los documentos**:
  * En `US004_4` (RNF01), se describe: *"Al seleccionar el botón 'Validar VIN', el sistema deberá completar automáticamente con el carácter 'X' a la izquierda cualquier VIN con longitud menor a 17 caracteres..."*.
* **Problema Funcional**:
  * En la carga masiva **no existe ningún botón llamado 'Validar VIN'**; esto fue copiado textualmente del formulario individual de la historia `HU-PB-003_1`.
  * Además, existe una colisión funcional directa con `US004_3 CA02`: si `US004_3` valida la longitud de campos en el Excel y rechaza cualquier VIN que no tenga 17 caracteres, la regla de auto-completar con 'X' jamás se ejecutaría o entraría en conflicto directo.

---

## 4. Matriz de Ambigüedades e Imprecisiones Encontradas

A continuación se enlistan las ambigüedades, inconsistencias textuales y cabos sueltos detectados en las historias:

| # | Historia | Ubicación | Texto Original del Analista | Tipo de Defecto | Diagnóstico y Pregunta de Negocio Pendiente |
| :-: | :--- | :--- | :--- | :--- | :--- |
| **A-01** | `US004_4` | RN02 | *"La unidad se encuentre en un estatus configurado como elegible para devolución. ¿?"* | **Duda no resuelta en documento formal** | El analista dejó textualmente signos de interrogación `¿?`. No se definen cuáles son los estatus exactos de FSP elegibles para devolución (ej. `Activo`, `Por vencer`, etc.). |
| **A-02** | `US004_4` | CA01 | *"...en estatus posteriores o posteri9re o iguales a la recepción de pagos."* | **Error tipográfico / Redacción confusa** | Error sintáctico ("posteri9re"). Además, no se enumeran los nombres exactos de los estatus del proceso de venta EOL en FSP que bloquean la devolución. |
| **A-03** | `US004_4` | CA06 | **Título**: *"Fecha de recolección menor a 3 días habliles"*<br>**Cuerpo**: *"...capturé registros con fecha inicio de recolección, igual a la fecha del sistema más 3 días hábiles."* | **Contradicción lógica interna** | Error ortográfico ("habliles"). Lógicamente, si la fecha es **igual** a fecha + 3 días hábiles, cumple perfectamente la regla RN05. Para probar el error, el escenario debió capturar una fecha con **1 o 2 días hábiles**. |
| **A-04** | `US004_4` | CA07 | **Título**: *"Fecha de recolección mayor a 3 días habliles"*<br>**Cuerpo**: *"...fecha del sistema más 1 mes, trasladado a la fecha siguiente hábil si al sumar el mes..."* | **Título incongruente con el escenario** | El título dice "mayor a 3 días hábiles", pero el cuerpo evalúa la fecha límite superior (mayor a 1 mes). El título correcto debe ser: *"Fecha de recolección excede el plazo máximo de 1 mes"*. |
| **A-05** | `US004_1` | CA004 | *"...el sistema le informa, por cada columna, si es obligatoria... [Instrucciones en las columnas de cada renglón, catálogos]."* | **Ambigüedad de implementación** | No define el mecanismo: ¿El Excel descargado tiene comentarios en las celdas de encabezado? ¿Una segunda fila de ayuda? ¿Una pestaña separada llamada "Instrucciones"? ¿Validación de datos nativa de Excel? |
| **A-06** | `US004_1` | RN02 | *"...Estado (Entidad federative)"* | **Error tipográfico** | Se introdujo "federative" (anglicismo/error de tipeo). |
| **A-07** | `US004_3` | CA01 a CA05 | *"...Fila: N - Los siguientes campos tienen un valor inválido: C1, C2 [RNF01]"* | **Ambigüedad en representación de errores** | No define si C1 y C2 son las letras de las columnas de Excel (A, B, C...) o el nombre del encabezado (VIN, Placas...). |
| **A-08** | `US004_3` | CA04 | *"capturé 2 unidades en las cuales algunos campos tienen un valor inválido en los catálogos definidos"* | **Dato hardcodeado innecesario** | Se hardcodeó "2 unidades" en el criterio cuando la prueba de aceptación debe ser genérica para N registros. |
| **A-09** | `US004_5` | Criterios CA02 a CA08 | `CA02`, `CA03`, `CA04`, `CA05`, `CA06`, `CA08`, `CA05` (bis), `CA05` (ter) | **Numeración rota y desorden severo** | Faltan `CA01` y `CA07`. Existen **TRES** criterios distintos con el identificador `CA05`. Esto bloquea la trazabilidad en herramientas de pruebas como Jira / Xray / Azure Test Plans. |
| **A-10** | `US004_5` | CA08 | *"Entonces el sistema no deja registros parciales (se registran todas o ninguna)..."* | **Contradicción con CA05** | En la misma historia, CA05 define el resultado de "Carga parcial" y CA08 afirma que "se registran todas o ninguna". |

---

## 5. Validación de Reglas de Negocio (RN) vs. Criterios de Aceptación (CA)

### 5.1 Principio de Buenas Prácticas de Análisis
* **Regla de Negocio (RN)**: Es una directriz, política, cálculo o restricción intrínseca del negocio. Es atemporal, independiente de la interfaz gráfica y describe el **qué** debe cumplirse como invariante.
* **Criterio de Aceptación (CA)**: Es una condición de satisfacción observable y verificable que describe el comportamiento del sistema ante un escenario específico (formato Given-When-Then).
* **Vicio Detectado**: En las historias evaluadas existe una **clonación redundante 1 a 1**, donde las Reglas de Negocio se redactaron como criterios de aceptación disfrazados o viceversa.

### 5.2 Matriz de Duplicidad y Desalineación

```
[Regla de Negocio en Documento]  <==== DUPLICACIÓN TEXTUAL ====>  [Criterio de Aceptación en Documento]
US004_2: RN01 (Límite 1000)      ------------------------------>  US004_2: CA06 (Archivo > 1000 solicitudes)
US004_2: RN02 (Rechazo integral) ------------------------------>  US004_2: CA04 (Estructura no corresponde)
US004_2: RN03 (Sin solicitudes)  ------------------------------>  US004_2: CA05 (Archivo sin solicitudes)
US004_2: RN04 (Formato y tamaño) ------------------------------>  US004_2: CA02 y CA03 (.xlsx y 10 MB)
US004_4: RN01 (Tercer carácter)  ------------------------------>  US004_4: CA04 (Tercer carácter no válido)
US004_4: RN04 (Datos FSP)        ------------------------------>  US004_4: CA02 (Datos no coinciden con FSP)
US004_4: RN05 (Rango fecha)      ------------------------------>  US004_4: CA06 y CA07 (Rango fecha recolección)
US004_5: RN01 (Estructura folio) ------------------------------>  US004_5: CA03 (Folio por solicitud E/R)
```

#### Análisis detallado de las duplicidades:
1. **En US004_2 (Validación del archivo)**:
   * **RN01** afirma: *"Un archivo incluye hasta 1000 solicitudes; si excede el límite se rechaza."*
   * **CA06** afirma: *"Dado que el archivo contiene más de 1000 solicitudes... Entonces el sistema rechaza el archivo completo, informa que se excedió el límite de 1000 solicitudes..."*
   * **RN03** afirma: *"Un archivo sin renglones de solicitud se rechaza."*
   * **CA05** afirma: *"Dado que el archivo no contiene ningún renglón... Entonces el sistema rechaza el archivo, informa que no contiene solicitudes..."*
   * **RN04** afirma: *"Formato válido .xlsx/ y 10 MB máximo."*
   * **CA02/CA03** dividen textualmente la RN04 en dos criterios idénticos.
2. **En US004_4 (Validación de campos)**:
   * **RN01** describe la regla de breakdown ("E" o "L"). **CA04** copia la misma condición sin aportar valor adicional.
   * **RN04** enuncia que Grupo económico, Flota, Marca, Modelo, Versión y Año deben coincidir con FSP. **CA02** repite exactamente los mismos campos y mensaje.
   * **RN05** enuncia el cálculo de días hábiles (+3 días a +1 mes). **CA06** y **CA07** intentan repetir la fórmula matemática.
3. **En US004_5 (Confirmar y registrar)**:
   * **RN01** describe que el folio lleva prefijo "E" o "R" seguido del consecutivo secuencial.
   * **CA03** repite textualmente: *"Entonces genera su folio con el prefijo 'E' si el tipo de ingreso es Entrega directa o 'R' si es Recolección, seguido del consecutivo. [RN01]"*.

---

## 6. Catálogo de Requerimientos No Funcionales (RNF) Omitidos

### 6.1 Crítica a los Falsos RNF Incluidos por el Analista
El analista catalogó erróneamente en la sección de "Anexos" requerimientos de comportamiento funcional y de interfaz como si fueran RNF:
* `US004_1 RNF01` (*Nombre del archivo descargado*): **Es Requerimiento Funcional de UI / Descarga**, no RNF.
* `US004_2 RNF01` (*Estado "Procesando..." y deshabilitar botón*): **Es Requerimiento Funcional de UX / Frontend**, no RNF.
* `US004_3 RNF01` y `US004_4 RNF02` (*Estructura de mensajes N y C*): **Es Requerimiento Funcional de Formato de Datos / UI**, no RNF.
* `US004_3 RNF02`, `US004_4 RNF03`, `US004_5 RNF01` (*Cifras de control*): **Es Requerimiento Funcional de Reporte**, no RNF.
* `US004_4 RNF01` (*Normalización con 'X' a la izquierda*): **Es una Regla de Transformación Funcional de Datos**, no RNF.

---

### 6.2 Listado de Requerimientos No Funcionales Reales Omitidos (Norma ISO/IEC 25010)

El analista omitió por completo las dimensiones no funcionales críticas para un procesamiento batch masivo de archivos:

```
                                  REQUERIMIENTOS NO FUNCIONALES (ISO/IEC 25010)
┌─────────────────────────┬─────────────────────────┬─────────────────────────┬─────────────────────────┐
│     1. RENDIMIENTO      │      2. SEGURIDAD       │    3. RESILIENCIA Y     │     4. AUDITORÍA Y      │
│         Y SLA           │     Y PROTECCIÓN        │      INTEGRACIÓN        │       INTEGRIDAD        │
├─────────────────────────┼─────────────────────────┼─────────────────────────┼─────────────────────────┤
│ • Tiempo máx. validación│ • Antivirus / Antimalware│ • Circuit Breaker FSP   │ • Batch ID único        │
│ • Modo asíncrono/Worker │ • CSV/Formula Injection │ • Timeout API (<= 5s)   │ • Bitácora de operaciones│
│ • Consumo de memoria    │ • RBAC en endpoints     │ • Retry con Backoff exp.│ • Aislamiento ACID      │
└─────────────────────────┴─────────────────────────┴─────────────────────────┴─────────────────────────┘
```

#### RNF-01: Rendimiento y Tiempos de Respuesta (Performance Efficiency & SLA)
* **RNF-01.1 (Validación Estructural)**: El análisis estructural previo (formato, tamaño, número de columnas y conteo de filas) de un archivo de hasta 10 MB y 1,000 registros no deberá exceder de **3.0 segundos**.
* **RNF-01.2 (Tiempo Total de Procesamiento)**: El procesamiento y validación integral de un archivo con el tope de 1,000 registros (incluyendo consultas de servicio) no deberá exceder de **45.0 segundos**.
* **RNF-01.3 (Arquitectura Asíncrona en Background)**: Si el tiempo de procesamiento estimado supera los **10 segundos**, la carga debe procesarse en un worker/job en segundo plano (asíncrono) para no bloquear la conexión HTTP del usuario (evitando errores de red `HTTP 504 Gateway Timeout`), proporcionando un indicador de progreso porcentual (`polling` o `WebSockets`).

#### RNF-02: Concurrencia, Control Transaccional e Idempotencia
* **RNF-02.1 (Prevención de Doble Envío - Idempotencia)**: La interfaz y el backend deberán implementar un mecanismo de token de idempotencia para asegurar que clics repetidos o reenvíos accidentales del formulario no generen duplicidad de solicitudes en proceso.
* **RNF-02.2 (Concurrencia entre Usuarios)**: Si dos Agentes de EOL cargan simultáneamente archivos distintos que contienen el mismo VIN, el motor de base de datos deberá utilizar bloqueos transaccionales (*row-level locking* o aislamiento transaccional *Read Committed / Serializable*) para garantizar que solo uno de los dos registros sea aceptado, rechazando el segundo por duplicidad.

#### RNF-03: Seguridad de la Información y Validación de Archivos (Security)
* **RNF-03.1 (Escaneo Antimalware / Antivirus)**: Todo archivo cargado en el servidor debe ser analizado en memoria o en zona de cuarentena por un servicio antimalware antes de ser procesado por el parser de OpenXML.
* **RNF-03.2 (Mitigación de Inyección de Fórmulas en CSV/Excel - DDE Injection)**: Al generar el layout o exportar el reporte de errores en formato CSV, cualquier campo de texto que comience con caracteres de ejecución (`=`, `+`, `-`, `@`, `\t`, `\r`) deberá ser sanitizado o prefijado con comilla simple (`'`) para evitar ataques de ejecución remota en las hojas de cálculo de los usuarios.
* **RNF-03.3 (Control de Acceso Basado en Roles - RBAC)**: Tanto la descarga del layout como la ejecución del endpoint de carga masiva y descarga de errores deberán validar a nivel de API el rol autenticado de `Agente de EOL` con permisos activos en el módulo de Remarketing.

#### RNF-04: Resiliencia, Disponibilidad y Timeouts de Integración (FSP API)
* **RNF-04.1 (Timeouts en Llamadas Externas)**: Las peticiones de validación hacia el servicio FSP deberán tener un timeout estricto de máximo **5 segundos** por petición/lote.
* **RNF-04.2 (Llamadas en Lote / Bulk Query)**: La consulta hacia FSP para validar 1,000 VINs debe realizarse mediante endpoint de lote (*batch request* de hasta 100 VINs por llamada) y no en bucles individuales de 1,000 llamadas HTTP secuenciales para no saturar el bus de servicios.
* **RNF-04.3 (Circuit Breaker y Política de Reintentos)**: El sistema deberá contar con un patrón de Circuit Breaker. Si el servicio de FSP devuelve errores `HTTP 5xx` consecutivos o timeout en 3 intentos, el circuito se abrirá notificando inmediatamente la indisponibilidad temporal sin degradar la base de datos local.

#### RNF-05: Auditoría, Trazabilidad Operativa y Logs (Traceability)
* **RNF-05.1 (Registro de Bitácora de Carga - Batch Audit Log)**: El sistema deberá almacenar una bitácora inmutable por cada evento de carga masiva con los siguientes datos mínimos: `ID_Lote` (UUID), `Usuario_ID`, `Fecha_Hora_Inicio`, `Fecha_Hora_Fin`, `Nombre_Archivo_Original`, `Hash_SHA256_Archivo`, `Total_Registros`, `Registros_Exitosos`, `Registros_Fallidos`, `Estatus_Carga`.
* **RNF-05.2 (Trazabilidad en Solicitudes Creadas)**: Cada solicitud individual registrada en el sistema a través de carga masiva deberá incluir una columna `Lote_Carga_ID` y `Tipo_Origen = 'MASIVO'` que vincule la solicitud a la bitácora de carga.

#### RNF-06: Compatibilidad, Estándares de Formato y Codificación
* **RNF-06.1 (Compatibilidad OpenXML)**: La plantilla generada y los archivos admitidos deben apegarse estrictamente al estándar **ISO/IEC 29500 (OpenXML .xlsx)**, siendo plenamente compatibles con Microsoft Excel 2016+, Microsoft 365, Google Sheets y LibreOffice Calc.
* **RNF-06.2 (Codificación de Exportación CSV)**: El archivo de reporte de errores descargable en formato CSV deberá emitirse con codificación **UTF-8 con BOM (Byte Order Mark)** y delimitador por comas (o punto y coma configurable según locale de México) para garantizar la correcta visualización de caracteres en español (acentos, ñ, signos de puntuación).

#### RNF-07: Gestión de Almacenamiento y Purga de Temporales
* **RNF-07.1 (Limpieza de Archivos Temporales)**: Los archivos `.xlsx` cargados por los usuarios y los archivos `.csv` de errores generados no deberán persistir indefinidamente en el sistema de archivos del servidor. Deberán eliminarse de las carpetas temporales tras un período máximo de **24 horas** o una vez concluida la sesión de auditoría correspondiente.

---

## 7. Plan de Mejoras y Reescritura para Reglas de Negocio y Criterios de Aceptación

Para que los artefactos alcancen nivel de producción y puedan ser entregados al equipo de desarrollo y QA, se proponen las siguientes reescrituras y mejoras estructurales:

### 7.1 Mejora Estructural: Fusión / Recomposición de HU
Se recomienda fuertemente **fusionar o reestructurar** `US004_3` y `US004_4` bajo una arquitectura de validación en dos fases bien orquestada:
* **Fase 1 (Sintaxis y Estructura en Memoria)**: Campos obligatorios, tipos de datos, longitudes, catálogos locales, formato de fecha, duplicados en archivo.
* **Fase 2 (Semántica y Negocio contra Core FSP)**: Existencia de VIN en FSP, coincidencia de datos de unidad, breakdown "E"/"L", estatus elegible, sin devolución previa, sin venta con pago, rango de fecha de recolección.

---

### 7.2 Propuestas de Reescritura Detallada por Historia

#### Propuesta para US004_1: Descarga del layout
* **Regla de Negocio RN01 (Estructura y Contenido del Layout)**:
  > El layout oficial de carga masiva está compuesto por exactamente **36 columnas** organizadas en 7 secciones equivalentes al formulario individual: 1. Datos de la unidad (VIN, correo, placas, entidad, tipo de placa); 2. Documentación de placas de carga; 3. Motivo de devolución; 4. Ubicación de recolección (desglosada); 5. Odómetro y telemetría; 6. Tipo de ingreso y recolección; 7. Tenencias y daños. Los datos maestros del vehículo (Grupo Económico, Flota, Marca, Modelo, Versión y Año) no forman parte de la captura del layout, ya que se recuperan de forma automatizada desde FSP mediante el VIN.
* **Regla de Negocio RN02 (Mecanismo de Ayuda y Valores Permitidos)**:
  > La plantilla Excel descargable incluye validación de datos en celdas con listas desplegables para campos de catálogo fijo y una pestaña de consulta de catálogos e instrucciones de llenado que indica obligatoriedad, tipos de datos y formatos admitidos.
* **Criterio de Aceptación CA002 (Descarga exitosa)**:
  > **Dado que** el Agente de EOL se encuentra en la ventana modal de Carga Masiva,<br>
  > **Cuando** hace clic en el enlace "Descargar plantilla",<br>
  > **Entonces** el sistema descarga el archivo `Template_Carga_Masiva_Devoluciones_v1.0.xlsx` con las 36 columnas oficiales, fila de encabezados congelada, validaciones de listas desplegables activas y pestaña de instrucciones.

---

#### Propuesta para US004_2: Validación del archivo
* **Regla de Negocio RN01 (Invariantes Estructurales del Archivo)**:
  > Un archivo de carga masiva es admisible únicamente si cumple simultáneamente con: formato Microsoft Excel (.xlsx), tamaño menor o igual a 10 MB, exactamente 36 columnas con los nombres y orden oficial vigentes, y una volumetría de datos de mínimo 1 y máximo 1,000 renglones de solicitudes.
* **Desacople de Criterios de Aceptación (ejemplo CA04 - Validación de Columnas)**:
  > **Dado que** el Agente de EOL seleccionó un archivo `.xlsx` de 2 MB,<br>
  > **Cuando** hace clic en "Cargar archivo" y el sistema detecta que el archivo cuenta con una cantidad de columnas distinta a 36 o los encabezados difieren del layout oficial,<br>
  > **Entonces** el sistema rechaza el archivo en su totalidad sin procesar solicitudes, muestra el mensaje de alerta *"Estructura no válida: El archivo no coincide con las columnas del layout oficial"* y mantiene habilitada la opción de reemplazar el archivo.

---

#### Propuesta para US004_3 y US004_4: Validaciones de Renglón
* **Corrección de la Regla de Negocio de Rango de Fechas (RN05 en US004_4)**:
  > Para solicitudes con tipo de ingreso "Recolección", la fecha programada de recolección debe situarse estrictamente en una ventana temporal que inicia a partir de `Fecha_Actual + 3 días hábiles` y concluye como máximo en `Fecha_Inicio + 1 mes calendario` (recorriéndose al siguiente día hábil si la fecha límite resulta inhábil o fin de semana).
* **Corrección de Criterios de Aceptación (Fechas de Recolección)**:
  > **CA06 (Fecha de recolección inferior al umbral mínimo de 3 días hábiles)**:<br>
  > **Dado que** en el archivo cargado existen renglones de tipo "Recolección" con fecha programada menor a 3 días hábiles respecto a la fecha actual (ej. programada para mañana),<br>
  > **Cuando** el sistema ejecuta la validación de reglas de negocio,<br>
  > **Entonces** marca dichos renglones con error, indicando: *"Fila [N] - La fecha de recolección debe programarse con al menos 3 días hábiles de anticipación"*, no registra dichas solicitudes y contabiliza los renglones como fallidos en las cifras de control.
* **Resolución del signo de interrogación en RN02 de US004_4**:
  > Se deben especificar de común acuerdo con el Product Owner los códigos de estatus válidos en FSP (ej. `Estatus FSP in ('ACTIVE', 'EXPIRING_SOON')`). Se prohíbe pasar a desarrollo historias con `¿?`.

---

#### Propuesta para US004_5: Confirmar y Registrar Solicitudes
* **Corrección de Numeración de Criterios de Aceptación**:
  * Renumerar estrictamente de `CA01` a `CA07` de forma secuencial sin duplicar códigos:
    * `CA01`: Modal de Resumen y Confirmación de Carga.
    * `CA02`: Registro Exitoso de Solicitudes y Asignación de Folios E/R.
    * `CA03`: Resultado de Carga Completa (100% exitosa).
    * `CA04`: Resultado de Carga Parcial (solicitudes creadas y errores identificados).
    * `CA05`: Habilitación y Descarga del Reporte de Errores en CSV.
    * `CA06`: Visibilidad y Estatus Inicial de Solicitudes en el Listado de Devoluciones.
    * `CA07`: Manejo de Excepción / Falla de Base de Datos y Rollback Integral.
* **Inclusión del Criterio de Confirmación Explícita (Nuevo CA01)**:
  > **CA01_US004_5_Confirmación previa al registro en base de datos**:<br>
  > **Dado que** el sistema concluyó la validación de todos los registros del archivo,<br>
  > **Cuando** existen registros válidos para procesar,<br>
  > **Entonces** el sistema muestra una ventana modal de confirmación con las cifras de control (*Total evaluados, Listos para registro, Con error*) y los botones "Cancelar carga" y "Confirmar y Registrar Solicitudes", requiriendo la acción explícita del Agente antes de persistir los datos en base de datos.
* **Especificación de las Columnas del Reporte de Errores CSV (CA05)**:
  > El reporte descargable `Reporte_Errores_Carga_Masiva_YYYYMMDD_HHMM.csv` contendrá exactamente los siguientes encabezados: `Numero_Fila`, `VIN`, `Placa`, `Campo_Con_Error`, `Valor_Detectado`, `Mensaje_Error`, `Accion_Sugerida`.

---

## 8. Conclusiones y Próximos Pasos Recomendados

1. **Reunión de Alineación de Negocio (PO y Arquitectura)**:
   * **Decisión 1**: Definir formalmente la política transaccional: ¿Carga Atómica estricta (rechazo total si 1 registro falla) o Carga Parcial resiliente?
   * **Decisión 2**: Confirmar el layout de 36 columnas (eliminando los 6 campos redundantes de FSP que el sistema debe autopoblar a partir del VIN).
   * **Decisión 3**: Definir la lista formal de estatus de FSP elegibles para devolución (eliminando el `¿?` de la RN02).
2. **Reingeniería de los Documentos de Usuario**:
   * Corregir el encabezado de copy-paste (`US001`) en todos los archivos.
   * Fusionar la validación de `US004_3` y `US004_4` en una historia coherente o dividirla limpiamente en Fase 1 (Sintaxis) y Fase 2 (Negocio/FSP).
   * Desacoplar las Reglas de Negocio de los Criterios de Aceptación.
   * Corregir la numeración rota en `US004_5`.
   * Integrar la sección formal de Requerimientos No Funcionales reales (SLA, seguridad, concurrencia, bitácora).
3. **Aprobación Formal**:
   * Someter la versión 2.0 corregida a revisión técnica y firma de aprobación por el Product Owner antes de incluirla en el Sprint Backlog.
