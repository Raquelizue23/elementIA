# Peer Review — US004_5: Confirmar la carga y registrar las solicitudes

## 1. Identificación y alcance de la revisión

| Dato | Valor |
|---|---|
| Historia revisada | `US004_5_26057_MX Returns_Module_Confirmar-la-carga-y-registrar-las-solicitudes.doc` |
| Versión de la historia | 1.0; fecha indicada: 04-nov-2026 |
| Requerimiento funcional | CMP000-RF002 (Carga masiva de solicitudes de devolución) |
| Resultado de la revisión | **Requiere refinamiento urgente; no lista para desarrollo ni aprobación funcional** |
| Alcance revisado | Paso de confirmación previa del usuario, registro y persistencia atómica en base de datos, generación y concurrencia de folios (E/R), visualización en el listado principal, cifras de control, manejo de excepciones técnicas / rollback, alineación con las 41 columnas del template Excel y contraste con el prototipo interactivo v11.2 |
| Fuentes contrastadas | Skill `user-story-analyst`, plantilla oficial PEP1, documento US004_5, Product Backlog consolidado (PB-004, PB-005 y reglas RN-003 a RN-006), Template Carga masiva solicitudes devolucion unidades.xlsx (hoja de 41 columnas), prototipo Flujo Ejecutivo v11.2 (1).html, especificación individual HU-PB-003 y Peer Reviews previos (US01 a US04) |
| Estado de las propuestas | Recomendaciones y propuestas de solución para análisis; no convierten acuerdos pendientes en definiciones definitivas sin el aval de Negocio y Product Owner |

La revisión se realiza aplicando las directrices del skill `user-story-analyst`: respetar el alcance confirmado, evitar la invención de requisitos, contrastar rigurosamente hechos frente a propuestas/inferencias, señalar huecos y contradicciones, y redactar criterios de aceptación verificables bajo la estructura estándar de la plantilla PEP1.

---

## 2. Dictamen Ejecutivo

La historia de usuario **US004_5** tiene como objetivo funcional culminar el proceso de carga masiva mediante la confirmación voluntaria del Agente de EOL y la creación en firme de las solicitudes de devolución en Remarketing Tool. Sin embargo, en su estado actual presenta **tres contradicciones bloqueantes**, **cinco huecos funcionales graves** y **severos vicios de estructura y redacción**:

1. **Omisión absoluta del paso de confirmación (Hueco funcional principal):** A pesar de que la historia se titula *"Confirmar la carga y registrar las solicitudes"* y su descripción afirma *"Necesito confirmar la carga de un archivo..."*, **no existe ningún criterio de aceptación ni acción que solicite la confirmación del usuario**. En CA02, el sistema registra automáticamente las solicitudes en cuanto concluye la validación de cada registro. Esto transgrede frontalmente la regla de negocio confirmada **RN-004** del Product Backlog consolidado: *"El usuario debe confirmar la carga masiva después de la validación previa y antes de proceder"*.
2. **Contradicción flagrante de "Carga Parcial" frente al Rechazo Integral (RN-005):** CA05 define un escenario de *"Carga parcial"* donde se guardan las filas válidas y se descartan las que tienen error, agregando además criterios para *"Descargar reporte de errores"*. Esto **contradice de raíz la regla de negocio obligatoria RN-005**: *"Un archivo que no esté 100% correcto se rechaza en su totalidad; no se define aceptación parcial"*. Asimismo, choca con el propio Resumen de la historia (*"cuando todos los renglones... son válidos"*), con la Descripción (*"archivo de devoluciones sin errores"*) y con CA08 (*"se registran todas o ninguna"*).
3. **Incompatibilidad en el modelo de persistencia y transaccionalidad:** En la misma historia coexisten tres modelos transaccionales incompatibles:
   - Persistencia fila por fila durante la validación (CA02).
   - Persistencia parcial tolerante a fallos de negocio (CA05).
   - Atomicidad estricta con rollback total ante fallos técnicos (CA08).
4. **Desconexión con las 41 columnas del layout Excel:** La historia indica vagamente que se registran solicitudes *"con los mismos datos, reglas y estructura que una solicitud individual"*, pero no define cómo se mapean las 41 columnas del layout oficial (datos de unidad, placas, ubicación detallada, programación, contactos 1, 2 y 3, daños y tenencias) hacia las entidades del modelo de dominio de Remarketing Tool, ni qué valores por defecto toman el estado inicial, la bitácora o los datos de auditoría.
5. **Ambigüedad en la unicidad y concurrencia del Folio (RN01 / CA03):** Se establece el prefijo `E` (Entrega directa) o `R` (Recolección), pero no se precisa la longitud del consecutivo, el relleno de ceros, si los contadores son independientes o compartidos, ni la reserva en bloque para evitar colisiones ante registros concurrentes.
6. **Deficiencias de control de cambios, numeración y copy-paste:** El documento conserva en su encabezado HTML el texto de otra historia (`US001_26057_MX_Returns Module_Consultar listado de solicitudes...`); existen **tres criterios distintos nombrados CA05**; la numeración salta de CA06 a CA08; contiene erratas tipográficas (ej. *"cerro la venta"* en lugar de *"cerró la ventana"*); y sitúa las cifras de control en una sección de anexos como RNF en vez de una regla funcional de interfaz.

---

## 3. Matriz de Observaciones y Propuestas de Solución

| # | Prioridad | Hallazgo y Evidencia | Hueco Funcional / Ambigüedad | Propuesta de Solución / Ajuste Recomendado |
|---|---|---|---|---|
| 1 | **Bloqueante** | **No existe el paso de confirmación del usuario.** El título es *Confirmar la carga y registrar las solicitudes* y la descripción pide *confirmar la carga*, pero CA02 indica: *"Cuando el sistema concluye la validación de cada registro Entonces el sistema registra una solicitud por cada renglón"*. | Hueco funcional crítico: la persistencia se dispara en automático tras la validación sin requerir interacción del Agente EOL. Viola la regla confirmada **RN-004** del backlog consolidado. | Reestructurar el flujo: US004_4 entrega un lote 100% validado con cero errores. US004_5 debe iniciar presentando una pantalla/modal de resumen de validación que muestre el total de solicitudes/unidades a registrar y solicite confirmación explícita mediante un botón de acción (*"Confirmar registro"* / *"Proceder con la carga"*). Solo tras pulsar este botón se inicia la transacción de base de datos. Si el usuario cancela o cierra la ventana, no se persiste nada. |
| 2 | **Bloqueante** | **Carga Parcial contradice frontalmente la regla de Rechazo Integral (RN-005).** CA05 describe: *"Entonces el sistema informa 'Carga parcial' con el número de solicitudes registradas..."*. | Contradicción bloqueante: el backlog consolidado (CMP000-RF002, RN-005) dictamina que *un archivo que no esté 100% correcto se rechaza en su totalidad; no se define aceptación parcial*. Además contradice el resumen (*"cuando todos los renglones... son válidos"*), la descripción (*"archivo... sin errores"*) y CA08 (*"se registran todas o ninguna"*). | **Eliminar por completo el escenario de Carga Parcial de US004_5.** US004_5 solo entra en acción cuando el archivo superó con 100% de éxito las historias previas (US004_2, US004_3, US004_4). Si un archivo tiene errores, fue rechazado íntegramente en las etapas de validación previas y jamás llega a US004_5. (Si Negocio deseara en el futuro aceptar cargas parciales, debe tramitarse como un cambio formal de alcance y modificar RN-005). |
| 3 | **Bloqueante** | **Modelos transaccionales incompatibles en la misma historia.** CA02 sugiere inserción inmediata por renglón; CA05 plantea que algunas se guardaron y otras fallaron; CA08 exige atomicidad: *"no deja registros parciales (se registran todas o ninguna)... Y deberá realizar rollback de todos los registros procesados"*. | Inconsistencia técnica y funcional: no se define si la transacción de BD es unitaria por fila o atómica por lote. Si fuera por fila, no se puede garantizar el principio de lote íntegro. | Establecer formalmente que la persistencia en US004_5 es una **transacción de base de datos atómica (All-or-Nothing)**: se insertan todas las solicitudes/unidades del lote en una sola unidad de trabajo transaccional. Si ocurre un error técnico o de comunicación a mitad de la inserción, el motor de BD ejecuta rollback integral y el sistema informa que no se registró ninguna solicitud. |
| 4 | **Alta** | **Criterios de "Descargar reporte de errores" fuera de lugar en US004_5.** La historia incluye dos criterios adicionales nombrados CA05: *habilitar opción Descarga reporte de errores* y *Descargar reporte de errores*. | Error de alcance y duplicación: US004_5 trata sobre confirmar y registrar archivos válidos. La generación y descarga del reporte de errores corresponde a los escenarios de rechazo en US004_2 (estructura/archivo), US004_3 (datos) y US004_4 (negocio/FSP). Mantenerlos en US004_5 fomenta la confusión de que se pueden registrar archivos con errores. | Retirar los criterios de descarga de reporte de errores de US004_5 y consolidarlos en US004_3 y US004_4. En US004_5 no debe haber reporte de errores de validación porque el lote que llega a confirmación tiene 0 errores. |
| 5 | **Alta** | **Falta contrato de mapeo para las 41 columnas del template Excel.** CA02 afirma que se crea la solicitud con *"los mismos datos, reglas y estructura que una solicitud individual"*, pero no define cómo se desglosan las 41 columnas del layout en las tablas del sistema. | Ambigüedad de datos y persistencia: el layout contiene información agrupada en Unidad (1-10), Placas (11-15), Motivo (16-17), Ubicación (18-25), Programación (26-28), Contactos (29-37), Tenencias (38) y Daños (39-41). En el alta individual (HU-PB-003) varios campos son calculados o traídos de FSP. | Incluir como referencia normativa una matriz de persistencia que indique: columna de Excel → tabla/entidad destino (`Solicitud`, `Unidad`, `Ubicacion_Recoleccion`, `Contacto`, `Dano`). Definir campos del sistema asignados automáticamente: Estatus de Solicitud = `Programación`, Estatus de Unidad = `Pendiente de recolección/entrega`, Usuario de creación = ID del Agente EOL en sesión, Fecha/hora = Timestamp del servidor, Origen = `Carga Masiva`, Archivo_Origen = Nombre del archivo procesado. |
| 6 | **Alta** | **Ambigüedad en la estructura y asignación concurrente de Folios (RN01 / CA03).** RN01 define prefijos `E` y `R` con consecutivo numérico único, pero no especifica formato, longitud ni concurrencia. | Vacío técnico: ¿El formato es `E000001`, `E-000001` o `E1`? ¿La secuencia numérica es compartida o independiente por prefijo? ¿Cómo se asignan folios secuenciales para 1000 unidades en lote sin colisionar con otros usuarios que registran solicitudes individuales o masivas concurrentemente? | Precisar en RN01 el formato exacto: Prefijo (`E`/`R`) + longitud fija del consecutivo con ceros a la izquierda (ej. `E-00000001` o `E000001`, sujeto a definición de arquitectura). Establecer que los folios deben reservarse en bloque dentro de la transacción atómica de persistencia para garantizar secuencialidad y prevenir bloqueos o duplicidades por concurrencia. |
| 7 | **Alta** | **Mensaje de fallo técnico inadecuado y descontextualizado en CA08.** CA08 indica mostrar: *"Alguno de los servicios requeridos para la carga no está disponible, intente más tarde"*. | Ambigüedad en dependencias: En US004_5 las validaciones contra FSP/Element ya terminaron en US004_4. Si ocurre un fallo en US004_5, es típicamente un error de persistencia en la base de datos de Remarketing Tool o timeout de red. El mensaje atribuye la falla a "servicios requeridos" sin precisar cuáles son. | Definir con exactitud qué servicios externos (si alguno) se invocan sincrónicamente al registrar (ej. ¿se notifica a DMS?, ¿se genera OT en Collateral?). Si solo es persistencia local, ajustar el mensaje a: *"Ocurrió un error al registrar las solicitudes en la base de datos. Ningún registro fue guardado. Por favor, intente nuevamente más tarde."* Permitir al usuario reintentar la confirmación sin tener que subir y revalidar el archivo desde cero. |
| 8 | **Alta** | **Cifras de control mal catalogadas como RNF01 e inconsistentes.** Se ubican en Anexos como RNF e incluyen *"Registros con error"*. | Error de clasificación y lógica: Las cifras de control en pantalla son requerimientos funcionales de UI. Además, si solo se confirman archivos 100% válidos, "Registros con error" carece de sentido en el resultado exitoso. | Mover las cifras de control a un Criterio de Aceptación funcional de resultado exitoso. Los contadores en US004_5 deben ser: `Total de solicitudes registradas` (igual al total de registros válidos del archivo), `Rango de folios asignados` (desde - hasta), `Nombre del archivo` y `Fecha y hora de registro`. |
| 9 | **Alta** | **El prototipo interactivo v11.2 no es regla aprobada de negocio.** En el prototipo `Flujo Ejecutivo_v11_2 (1).html` se simulan estados de *"Carga parcial"* y *"Cargados correctamente"* sin confirmación previa intermedia. | Riesgo de diseño: el prototipo fue concebido para maquetar interacciones visuales, pero introduce contradicciones directas con las reglas de negocio aprobadas en el backlog (RN-004 y RN-005). | Aclarar que el prototipo se toma únicamente como guía de diseño visual (estilos de alerta, fuentes, botones), pero prevalecen las reglas de negocio confirmadas: **rechazo total si hay errores y confirmación previa obligatoria antes de registrar**. No arrastrar la simulación de carga parcial del prototipo a la especificación de la historia. |
| 10 | **Media** | **Falta de especificación sobre el comportamiento en el Listado de Solicitudes (CA06).** CA06 indica que las solicitudes aparecen en el listado, pero no define cómo se actualiza la grilla. | Ambigüedad de interfaz: ¿La grilla se refresca automáticamente al cerrar el modal? ¿En qué orden aparecen? ¿Existe algún mecanismo para que el usuario identifique el lote recién cargado? | Especificar que al cerrar el modal de carga exitosa, la grilla del listado de Devoluciones se actualiza automáticamente; las nuevas solicitudes se ordenan en la parte superior (orden descendente por fecha de registro); y recomendar un enlace en el modal: *"Ver solicitudes registradas en el listado"*. |
| 11 | **Media** | **Graves defectos editoriales, de numeración y trazabilidad.** Encabezado con título de US001; salto de numeración de CA06 a CA08; tres criterios llamados CA05; errata *"cerro la venta"* en CA06; Requisito Funcional y Jira vacíos; roles activos sin tabla de responsabilidades PEP1. | Falta de calidad editorial y apego al estándar: dificulta la lectura, la automatización de pruebas y la trazabilidad contractual. | Aplicar el template oficial PEP1: corregir el encabezado del documento a `US004_5...`, asociar formalmente `CMP000-RF002`, renumerar los criterios consecutivamente (CA01 a CA07), corregir errores ortográficos/tipográficos y estructurar la tabla de Roles Involucrados con sus responsabilidades específicas. |
| 12 | **Media** | **Delimitación de Fuera de Alcance y eventos posteriores.** "Fuera de alcance" menciona proveedor, calendarización, correo y Xcelerate, pero no aclara el estatus inicial con el que nacen las solicitudes ni cómo se enlazan con el siguiente paso operativo. | Ambigüedad en el ciclo de vida: No queda explícito si el registro masivo dispara validaciones batch (PB-006) o si las solicitudes pasan directo a confirmación de proveedor/patio (HU-PB-007). | Precisar en Fuera de Alcance y en las Reglas de Negocio que las solicitudes masivas se registran en estado inicial `Programación`, no envían correos automáticos al cliente/proveedor en este punto, y quedan listas para su posterior asignación de proveedor/patio (HU-PB-007) o validación batch según el flujo de negocio definido. |

---

## 4. Análisis Profundo de Huecos Funcionales y Ambigüedades

### 4.1 El hueco de la confirmación previa (RN-004)
En la arquitectura del flujo de carga masiva, la confirmación es el cortafuegos transaccional entre la **fase de inspección/validación** y la **fase de persistencia**:
- **Problema actual:** CA02 señala: *"Cuando el sistema concluye la validación de cada registro Entonces el sistema registra una solicitud..."*. Si la persistencia ocurre automáticamente al terminar la validación, el usuario no tiene oportunidad de revisar el volumen de unidades que van a impactar la operación, ni de retractarse si cargó un archivo por equivocación.
- **Riesgo operativo:** En flotas corporativas, disparar en firme hasta 1000 solicitudes de devolución de forma involuntaria satura la base de datos, asigna 1000 folios irreversibles y compromete la trazabilidad.
- **Solución propuesta:** Interponer formalmente el paso de confirmación:
  1. El sistema concluye las validaciones de US004_4 sin errores.
  2. Muestra la pantalla/modal de resumen: *"Validación exitosa: Se encontraron [X] registros listos para procesar. Ningún error detectado."*
  3. Muestra dos botones de decisión: `[Confirmar y Registrar Solicitudes]` y `[Cancelar Carga]`.
  4. La persistencia en base de datos es desencadenada exclusivamente por el evento de confirmación.

### 4.2 La incompatibilidad de la "Carga Parcial" frente a la regla RN-005
- **Origen de la desviación:** En el prototipo `Flujo Ejecutivo_v11_2 (1).html`, se diseñó una maqueta de alerta amarilla con el texto *"Carga parcial: Se registraron 18 devoluciones. 2 registros tienen errores y no se cargaron"*. Los redactores de la historia trasladaron esta maqueta como si fuera una regla aprobada en CA05.
- **Contradicción con el Backlog:** El Product Backlog consolidado (aprobado y confirmado en CMP000-RF002 / RN-005) establece taxativamente:
  > *"RN-005: Un archivo que no esté 100% correcto se rechaza en su totalidad; no se define aceptación parcial."*
- **Consecuencias de la carga parcial no aprobada:** Si se permitiera carga parcial, un cliente o ejecutivo que sube un lote de 100 unidades de las cuales fallan 10 generaría desalineación de inventario: tendría que editar el Excel para eliminar manualmente las 90 que sí pasaron y reintentar con las 10 restantes, arriesgando dobles devoluciones si se equivoca. El negocio definió la regla estricta de rechazo integral justamente para obligar a que el archivo esté íntegro y limpio.
- **Solución propuesta:** Descartar en US004_5 cualquier lógica de carga parcial. US004_5 únicamente registra el lote cuando `Total Registros con Error == 0`.

### 4.3 Mapeo y persistencia de las 41 columnas del Template Excel
El archivo [Template Carga masiva solicitudes devolucion unidades.xlsx](Insumos/Template%20Carga%20masiva%20solicitudes%20devolucion%20unidades.xlsx) contiene 41 columnas organizadas en 8 bloques temáticos. La historia US004_5 no detalla cómo se persisten estos datos:
1. **Datos de la Unidad (Cols 1–10):** Grupo económico, Flota, Unidad, VIN, Marca, Modelo, Versión, Año, # Motor, Correo electrónico.
   - *Regla de persistencia:* Deben asociarse a la entidad `Unidad` y `Solicitud`. Se debe clarificar si prevalece el valor capturado en el Excel o el dato maestro recuperado de FSP durante la validación de US004_4.
2. **Información de Placas (Cols 11–15):** Placas, Tipo de placas, Entidad federativa, Pago de revista físico-mecánica, Placas y tarjeta vigentes.
3. **Motivo de Devolución (Cols 16–17):** Motivo de devolución y Descripción del motivo Otro.
4. **Ubicación de la Unidad (Cols 18–25):** Código postal, Entidad federativa, Municipio/Alcaldía, Colonia, Calle, Número, Referencias, Odómetro (km).
   - *Regla de persistencia:* Alimenta la entidad `Ubicacion_Recoleccion` vinculada a la solicitud.
5. **Programación de Recolección / Entrega (Cols 26–28):** Tipo de ingreso (`RECOLECCIÓN` o `ENTREGA DIRECTA`), Fecha de recolección y Horario de recolección.
   - *Regla de persistencia:* Determina el prefijo del Folio (`R` o `E`). Para Entrega Directa, Fecha y Horario se persisten como nulos o vacíos.
6. **Contactos (Cols 29–37):** Contacto principal (Nombre, Teléfono, Correo obligatorio), Contacto 2 (opcional) y Contacto 3 (opcional).
   - *Regla de persistencia:* Alimenta la entidad `Contacto_Solicitud`.
7. **Administración de Tenencias (Col 38):** Quien administra tenencias (`ELEMENT` o `CLIENTE`).
8. **Daños (Cols 39–41):** ¿Tiene daños? (`SÍ`/`NO`), Tipo de daño y Descripción del daño.
   - *Regla de persistencia:* Alimenta la entidad `Inspeccion_Dano` o atributos de condición física.

### 4.4 Concurrencia y unicidad en la asignación de Folios (RN01)
- **Riesgo de colisión:** Si dos ejecutivos suben archivos masivos simultáneamente (por ejemplo, 500 unidades cada uno), o si se registra una solicitud individual en paralelo mientras corre la carga masiva, la consulta de `MAX(folio) + 1` en bucle generaría bloqueos de base de datos o colisiones de clave duplicada (`Duplicate Key Exception`).
- **Solución técnica/funcional:** El sistema debe emplear una secuencia nativa de base de datos (`SEQUENCE` o tabla de control con bloqueo pesimista/atómico) para reservar en un solo paso el bloque de [N] folios requeridos por el lote antes de realizar el bulk insert.

---

## 5. Propuesta de Separación de Responsabilidades en Carga Masiva

Para erradicar la duplicidad de criterios y delimitar las fronteras de cada historia, se ratifica la siguiente separación de responsabilidades:

```
[ US004_1: Descarga ] ──> [ US004_2: Archivo/Layout ] ──> [ US004_3: Estructura/VIN ] ──> [ US004_4: Negocio/FSP ] ──> [ US004_5: Confirmación y Registro ]
  - Acceso al modal         - Formato .xlsx               - Tipos y longitudes             - Existencia en FSP           - Resumen de validación previa
  - Descarga de plantilla   - Límite <= 1000 filas        - Obligatoriedad campos          - Estatus elegible            - Acción voluntaria de confirmar
  - Modal informativo       - Cabeceras correctas         - VIN no duplicado en archivo    - Breakdown (3er car)         - Transacción atómica All-or-Nothing
                            - Rechazo integral si falla   - Rechazo integral si falla      - Fechas de recolección       - Generación secuencial de folios
                                                                                           - Rechazo integral si falla   - Resultado exitoso y actualización
```

| Historia | Responsabilidad Única | Resultado / Salida |
|---|---|---|
| **US004_1** | Acceso al modal y descarga del layout oficial aprobado. | Plantilla descargada en el navegador. |
| **US004_2** | Validación física del archivo: extensión, tamaño (hasta 10 MB), hoja correspondiente, cabeceras intactas y límite de hasta 1000 unidades. | Archivo aceptado o rechazo integral por layout inválido. |
| **US004_3** | Validación de estructura sintáctica: tipos de datos, longitudes, campos obligatorios por columna y ausencia de VINs duplicados dentro del archivo. | Lote sintácticamente válido o rechazo integral con reporte de errores descargable. |
| **US004_4** | Validación semántica de negocio y cruce contra FSP/Element: elegibilidad de la unidad, estatus del VIN, coincidencia de datos maestros, regla del breakdown y rango de fechas. | Lote 100% elegible o rechazo integral con reporte de errores descargable. |
| **US004_5** | **Presentación del resumen de validación, solicitud de confirmación del Agente EOL y persistencia atómica en BD con asignación de folios.** | **Lote 100% registrado en firme con folios E/R y visible en el listado, o cancelación/rollback absoluto sin persistencia.** |

---

## 6. Recomendaciones para Mejorar Reglas de Negocio y Criterios de Aceptación

### 6.1 Formalización de Reglas de Negocio

A continuación se presenta la matriz de reglas de negocio que deben quedar formalizadas en la historia:

| ID | Nombre de la Regla | Definición Refinada |
|---|---|---|
| **RN01** | Estructura y asignación del Folio | Toda solicitud creada generará un folio único irrepetible. Estructura: Prefijo de 1 carácter (`E` para Entrega Directa, `R` para Recolección) seguido de un guion `-` y un consecutivo numérico de 7 dígitos con relleno de ceros a la izquierda (ej. `E-0000001`, `R-0000001`). Los consecutivos son independientes por cada prefijo y su asignación en carga masiva se realiza mediante reserva en bloque dentro de la misma transacción atómica. |
| **RN02** | Confirmación previa obligatoria (Alineada a RN-004) | Ninguna solicitud ni unidad será registrada o persistida en la base de datos de forma automática. El sistema debe presentar previamente al usuario un resumen de la validación exitosa y requerir su confirmación explícita mediante la acción *"Confirmar registro"*. |
| **RN03** | Transaccionalidad Atómica y Cero Aceptación Parcial (Alineada a RN-005) | La persistencia de las solicitudes de carga masiva se rige bajo el principio de atomicidad (All-or-Nothing). Solo se procesan archivos con cero errores de validación. Si ocurre cualquier interrupción técnica o error de base de datos durante la inserción, se ejecuta un rollback total: no se admite el registro parcial de solicitudes. |
| **RN04** | Estado Inicial y Mapeo de Solicitudes Registradas | Toda solicitud registrada mediante carga masiva ingresa al sistema con el estatus inicial `Programación` y cada unidad con el estatus operativo inicial correspondiente. Los datos de las 41 columnas del archivo se mapean íntegramente a las entidades operativas del sistema conforme a la matriz técnica de persistencia aprobada. |
| **RN05** | Trazabilidad y Auditoría de Carga Masiva | Cada solicitud y unidad registrada debe guardar en su registro de auditoría: Usuario de creación (Agente EOL autenticado), Fecha y hora de registro (timestamp del servidor), Origen de la solicitud (`Carga Masiva`) y Nombre del archivo fuente procesado. |

---

### 6.2 Especificación Refinada de Criterios de Aceptación (Gherkin)

A continuación se redacta la propuesta de Criterios de Aceptación observables, verificables y libres de ambigüedades conforme al estándar de la plantilla PEP1:

#### CA01_US004_5 — Resumen de validación exitosa y solicitud de confirmación
> **Dado que** el Agente de EOL cargó un archivo de devoluciones  
> **Y que** el archivo superó satisfactoriamente todas las validaciones de formato, estructura y reglas de negocio de US004_2, US004_3 y US004_4 con 0 errores detectados  
> **Cuando** el sistema concluye la fase de validación  
> **Entonces** el sistema muestra en el modal el resumen de validación exitosa indicando:
> - Nombre del archivo procesado  
> - Total de registros leídos y validados como correctos  
> - Cero registros con error  
> **Y** habilita las opciones *"Confirmar registro"* y *"Cancelar"*  
> **Y** no realiza ninguna inserción en las tablas operativas de la base de datos hasta que el usuario decida confirmar.

#### CA02_US004_5 — Cancelación voluntaria de la carga masiva
> **Dado que** el sistema muestra la pantalla de confirmación con el resumen de registros válidos  
> **Cuando** el Agente de EOL selecciona la opción *"Cancelar"* o cierra la ventana modal  
> **Entonces** el sistema suspende el proceso de carga masiva  
> **Y** no registra ninguna solicitud ni unidad en la base de datos  
> **Y** no reserva folios  
> **Y** retorna al Agente de EOL a la pantalla principal del módulo de Devoluciones en el estado en que se encontraba.

#### CA03_US004_5 — Confirmación y persistencia atómica de solicitudes
> **Dado que** el Agente de EOL visualiza el resumen de validación exitosa  
> **Cuando** selecciona la opción *"Confirmar registro"*  
> **Entonces** el sistema inicia una transacción de base de datos atómica  
> **Y** registra una solicitud individual en Remarketing Tool por cada renglón del archivo cargado, mapeando las 41 columnas a las entidades correspondientes  
> **Y** asigna a cada solicitud el estatus inicial `Programación` [RN04]  
> **Y** registra los metadatos de auditoría: Agente EOL en sesión, fecha/hora del servidor, canal `Carga Masiva` y nombre del archivo [RN05].

#### CA04_US004_5 — Generación de Folios por tipo de ingreso
> **Dado que** el sistema está registrando las solicitudes dentro de la transacción atómica  
> **Cuando** persiste cada una de las solicitudes del archivo  
> **Entonces** genera para cada registro un folio único con la estructura establecida en [RN01]:
> - Prefijo `E-` seguido de consecutivo numérico secuencial si la columna *Tipo de ingreso* es `ENTREGA DIRECTA`  
> - Prefijo `R-` seguido de consecutivo numérico secuencial si la columna *Tipo de ingreso* es `RECOLECCIÓN`  
> **Y** garantiza la unicidad y correlatividad de los folios generados sin colisiones ante concurrencia.

#### CA05_US004_5 — Resultado exitoso del registro y cifras de control
> **Dado que** la transacción de persistencia en base de datos concluyó exitosamente para la totalidad de los registros  
> **Cuando** el sistema presenta la pantalla final de resultado  
> **Entonces** muestra el mensaje *"Archivo cargado correctamente"*  
> **Y** presenta las cifras de control:
> - Nombre del archivo cargado  
> - Total de solicitudes registradas (igual al número de filas válidas procesadas)  
> - Rango de folios asignados generados en la operación  
> **Y** proporciona las acciones *"Aceptar / Cerrar"* y *"Cargar otro archivo"*.

#### CA06_US004_5 — Actualización y visualización en el listado de Devoluciones
> **Dado que** las solicitudes fueron registradas exitosamente  
> **Cuando** el Agente de EOL cierra el modal de carga masiva o pulsa *"Aceptar"*  
> **Entonces** el sistema actualiza automáticamente el listado de solicitudes de Devoluciones  
> **Y** muestra las nuevas solicitudes creadas ordenadas cronológicamente al inicio de la lista (orden descendente por fecha de registro)  
> **Y** cada solicitud es visible y editable exactamente igual que una solicitud creada mediante el formulario individual.

#### CA07_US004_5 — Manejo de falla técnica durante el registro (Rollback Atómico)
> **Dado que** el Agente de EOL confirmó el registro de las solicitudes  
> **Cuando** ocurre un fallo técnico imprevisto, interrupción de conectividad o error de base de datos durante la persistencia  
> **Entonces** el sistema cancela inmediatamente la operación  
> **Y** ejecuta un rollback completo de la transacción de base de datos, garantizando que no se guarde ningún registro parcial ni inconsistente [RN03]  
> **Y** no consume ni asigna los folios reservados  
> **Y** muestra una alerta con el mensaje: *"Ocurrió un error al registrar las solicitudes en el sistema. Ningún registro fue guardado. Por favor, intente nuevamente."*  
> **Y** permite al usuario reintentar la acción de confirmación o cancelar la operación.

---

## 7. Preguntas Abiertas para Negocio y Producto

Para cerrar definitivamente la especificación de US004_5, se deben someter a validación las siguientes preguntas clave:

1. **Ratificación de la regla de Cero Aceptación Parcial (RN-005):** ¿Se confirma de manera definitiva que ante cualquier error en el archivo se rechaza el 100% del lote y que jamás se registrará una carga parcial? *(De confirmarse, se descarta definitivamente el diseño de alerta amarilla de carga parcial del prototipo v11.2).*
2. **Definición técnica del Folio (RN01):** ¿Cuál es el formato oficial aprobado para el folio? ¿Se aprueba `E-0000001` / `R-0000001` (con guion y 7 dígitos), o cuál es la máscara de caracteres definida en la base de datos de Remarketing Tool? ¿Los contadores de `E` y `R` son independientes entre sí?
3. **Prevalencia de datos en el mapeo:** Para los campos maestros de la unidad (Grupo Económico, Flota, Marca, Modelo, Versión, Año), al persistir en la tabla de Solicitud/Unidad: ¿se guardan los valores capturados en el Excel o se sobreescriben con los datos maestros oficiales devueltos por FSP en la validación?
4. **Estado inicial de la solicitud:** ¿Todas las solicitudes registradas masivamente nacen con el estatus `Programación`, o existe algún estatus diferenciado para cargas masivas?
5. **Comportamiento ante fallo técnico:** Si ocurre un error técnico durante la transacción en base de datos, ¿se desea permitir un botón de *"Reintentar registro"* inmediato aprovechando los datos ya validados en memoria, o el usuario debe reiniciar el flujo subiendo el archivo de nuevo?

---

## 8. Fuentes Revisadas

- [Historia original US004_5](Entregables/Carga-Masiva/Carga_Masiva_2/US004_5_26057_MX%20Returns_Module_Confirmar-la-carga-y-registrar-las-solicitudes.doc) — documento evaluado.
- [Template Carga masiva solicitudes devolucion unidades.xlsx](Insumos/Template%20Carga%20masiva%20solicitudes%20devolucion%20unidades.xlsx) — layout oficial de 41 columnas e instrucciones de captura.
- [Prototipo interactivo Flujo Ejecutivo v11.2 (1).html](Insumos/Flujo%20Ejecutivo_v11_2%20%281%29.html) — referencia de maquetación de pantalla y modales de carga masiva.
- [Product Backlog consolidado](docs/product-backlog-consolidado-remarketing.md) — historias PB-004, PB-005 y reglas obligatorias RN-003, RN-004, RN-005 y RN-006.
- [HU-PB-003 Registrar solicitud de devolución de unidad](Entregables/HU-PB-003-Registrar-solicitud-de-devolucion-de-unidad.md) — especificación funcional de la solicitud individual.
- [HU-PB-004 Registrar masivamente solicitudes de devolución](Entregables/HU-PB-004-Registrar-masivamente-solicitudes-de-devolucion-de-unidades.md) — especificación consolidada de carga masiva.
- [Peer Review US004_1](Entregables/Carga-Masiva/Carga_Masiva_2/Peer_Review_US01.md), [Peer Review US004_2](Entregables/Carga-Masiva/Carga_Masiva_2/Peer_Review_US02.md), [Peer Review US004_3](Entregables/Carga-Masiva/Carga_Masiva_2/Peer_Review_US03.md) y [Peer Review US004_4](Entregables/Carga-Masiva/Carga_Masiva_2/Peer_Review_US04.md) — dictámenes previos de la suite de carga masiva.
- [Plantilla oficial PEP1](.github/skills/user-story-analyst/assets/PEP1-UserStoryTemplate.md) y [Skill user-story-analyst](.github/skills/user-story-analyst/SKILL.md).
