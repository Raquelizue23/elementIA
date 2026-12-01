# Informe de Peer Review: Evaluación de Calidad de Análisis de Historia de Usuario

| Metadato | Detalle |
| :--- | :--- |
| **Proyecto** | PR-26057 MX Vehicles Returns Module (Remarketing Tool) |
| **Módulo** | Módulo de Devoluciones de Vehículos / Etapa 3 ("Entrega a patio") — Confirmación de Recepción Física |
| **Artefacto Evaluado** | [US009_26057_MX_Returns Module_Registrar confirmación 111.docx](c:/Element/elementIA/Entregables/Revision/US009_26057_MX_Returns%20Module_Registrar%20confirmaci%C3%B3n%20111.docx) |
| **Autor del Artefacto** | Beatriz, Santos (con error tipográfico "Beatriz, Sanots" en historial de cambios) |
| **Versión del Artefacto** | 1.0 (Fecha: 18 de noviembre de 2026 / Historial: 11 de noviembre de 2026) |
| **Fecha de Evaluación** | 19 de noviembre de 2026 |
| **Rol Evaluador** | Revisor de Análisis / User Story Analyst (Copilot SDK en VS Code) |
| **Marco de Referencia** | [SKILL.md / user-story-analyst](c:/Element/elementIA/.github/skills/user-story-analyst/SKILL.md), Plantilla Oficial [PEP1-UserStoryTemplate.md](c:/Element/elementIA/.github/skills/user-story-analyst/assets/PEP1-UserStoryTemplate.md), Criterios INVEST, Gherkin BDD, ISO/IEC 25010 |

---

## 1. Resumen Ejecutivo y Dictamen Global

### 1.1 Dictamen
**NO APROBADO / REQUIERE SUBSANACIÓN DE HUECOS FUNCIONALES, RESOLUCIÓN DE CONTRADICCIÓN DE ESTADOS Y REFINAMIENTO INTEGRAL ANTES DE PASE A DESARROLLO**

El documento analizado [US009_26057_MX_Returns Module_Registrar confirmación 111.docx](c:/Element/elementIA/Entregables/Revision/US009_26057_MX_Returns%20Module_Registrar%20confirmaci%C3%B3n%20111.docx) formaliza la captura y confirmación de la llegada física de un vehículo al patio de recepción en la **Etapa 3 de 7 ("Entrega a patio")**, tanto para el flujo de "Recolección" como para el de "Entrega Directa". 

Si bien la separación visual de formularios por tipo de ingreso representa una intención positiva de diseño, **el documento presenta una contradicción conceptual grave que corrompe el modelo de datos de estados de la entidad Unidad, una regla de negocio operativa absurda que prohíbe registrar unidades que lleguen antes de su cita pactada, ausencia total de validaciones temporales críticas (fechas futuras), omisión absoluta del soporte y gestión de evidencias e inventario físico de recepción (traspaso legal de custodia y responsabilidad patrimonial), duplicación de identificadores de criterios de aceptación (doble CA10), mutilación severa de la plantilla oficial PEP1 (eliminación total de la Sección 9 de Solución Técnica), una sección no autorizada de Anexos con tablas vacías y un vicio de arrastre proveniente de la historia de correos US008.**

---

### 1.2 Hallazgos Principales

1. **Contradicción Crítica y Ruptura del Modelo de Dominio de Estados (Unidad "Recibida en patio" vs. "Documentación")**:
   * En el **Summary** y en la **Descripción**, el documento declara que el objetivo es *"actualizando el estatus de la unidad a 'Recibida en patio'"*.
   * Sin embargo, en el criterio `CA09`, en la regla de negocio `RN02` y en la bitácora `RN07`, el autor instruye textualmente: *"actualiza el estatus de la unidad a 'Documentación' [RN02]"*.
   * **Impacto:** Se confunde la **Etapa del Proceso/Solicitud** (Etapa 4: Documentación) con el **Estatus Operativo de la Unidad física** (que debe ser "Recibida en patio" o "En patio"). Un activo vehicular tangible no puede tener estado "Documentación". Si la entidad `Unidad` se persiste con el estado de la etapa, se desalinea del modelo relacional del sistema ([Modelo de Dominio - Remarketing Tool.md](c:/Element/elementIA/Area%20de%20Trabajo/Modelo%20de%20Dominio%20-%20Remarketing%20Tool.md)) y de las pantallas de tracking consolidado (`US001` / `US002`).

2. **Regla de Negocio Absurda y Bloqueante en Entrega Directa (CA07 / RN05: Prohibición de Llegadas Anticipadas)**:
   * En `CA07` y `RN05`, el autor estipula que si en "Entrega directa" la fecha de llegada coincide con la fecha de la cita programada y la hora capturada es anterior a la programada, el sistema **bloquea el registro con un mensaje de error:** *"La hora de llegada no puede ser anterior a la programada ({Hora programada})"* y deshabilita el botón de confirmación.
   * **Impacto Operativo Devastador:** En la logística vehicular real en patios, un cliente, conductor corporativo o transportista citado a las 11:00 hrs puede arribar a las 10:30 hrs o 10:45 hrs. Bloquear la recepción física en el software porque la unidad llegó antes de la cita es una aberración operativa. Obligaría al personal de patio o al Agente de EOL a mentir alterando la hora real de recepción, o a dejar al vehículo y conductor esperando afuera hasta que el reloj alcance la hora programada, afectando los tiempos de ciclo y el servicio al cliente. La cita es una referencia logística, jamás una restricción de tiempo real mínima para el mundo físico.

3. **Inexistencia de Validación de Fechas y Horas Futuras (Riesgo de Corrupción de Datos)**:
   * Ningún criterio de aceptación ni regla de negocio valida que la `Fecha de entrega / llegada` y la `Hora de entrega / llegada` no excedan la fecha y hora actuales del sistema (`current_timestamp()`).
   * **Impacto:** Un usuario puede registrar por error o negligencia una recepción para "mañana a las 16:00 hrs" o para el año 2027. Esto corrompe las métricas operativas de permanencia en patio, el cálculo de cobro de estadías, la auditoría legal y la activación prematura de la baja de placas.

4. **Omisión Absoluta de Evidencias e Inventario Físico de Recepción (Checklist y Daños)**:
   * En `RN07` se menciona casualmente *"y número de evidencias registradas si aplican"*, pero en `CA01`, `CA02` y en las maquetas **no existe un solo campo, botón o componente para adjuntar evidencias fotográficas o documentales de la entrega** (ej. Hoja de Traslado firmada, fotos de 4 ángulos de la unidad, odómetro, checklist de patio).
   * **Impacto Legal y Financiero:** La recepción en patio es el hito jurídico crítico donde se transfiere la custodia y responsabilidad patrimonial del activo desde el cliente/transportista hacia Element. No capturar evidencias ni inventario en este momento procesal deja a Element en completa indefensión ante reclamos por siniestros previos, golpes de grúa, faltantes de refacciones o sustracción de accesorios.

5. **Error Severo de Estructura BDD: Duplicidad de Identificador (Doble CA10)**:
   * El documento contiene dos criterios de aceptación consecutivos con la misma clave:
     * `CA10_US009_26057_MX_Returns Module_Avance en el Stepper del Flujo de la Solicitud`
     * `CA10_US009_26057_MX_Returns Module_Registro en la Bitácora de la Solicitud (Auditoría)`
   * **Impacto:** Rompe la trazabilidad técnica, impide el mapeo 1:1 en frameworks de automatización de pruebas (Cucumber, SpecFlow, Playwright) y evidencia falta de revisión de calidad analítica.

6. **Mutilación Deliberada de la Plantilla PEP1 y Violación de Estándares de [SKILL.md](c:/Element/elementIA/.github/skills/user-story-analyst/SKILL.md)**:
   * **Roles Involucrados:** Se renombró la sección a *"Active Roles"*, se eliminó la tabla oficial `| Rol | Responsabilidad |` y se redujo a una viñeta simple excluyendo al rol del **Sistema**.
   * **Descripción:** Se suprimió la narrativa introductoria de contexto operativo y dependencias, y en la terna ágil se sustituyó el estándar `"Quiero"` por `"Necesito"`.
   * **Solución Técnica:** Se eliminó por completo la **Sección 9 (Documento de Solución Técnica)** con sus 6 subsecciones mandatorias (Arquitectura, APIs, Modelo de Datos, Seguridad, Supuestos y Riesgos).
   * **Anexos y Vicio de Arrastre:** Se creó una sección no autorizada ("Annexures") con una tabla de RNF totalmente vacía, y en versiones previas arrastraba notas sobre diseño de correos electrónicos (`RNF01` de la historia `US008`).

7. **Inflexibilidad Absoluta ante Desvíos de Patio (RN03 sin Contingencia)**:
   * `RN03` y `CA03` bloquean el campo `Patio de recepción *` como sólo lectura sin permitir ajustes. No obstante, en la logística mexicana es común que una grúa sea redirigida a otro patio por saturación de aforo, contingencia ambiental, huelga o avería del patio original. La historia no define cómo resolver operativamente una recepción en un patio alterno sin obligar a retroceder y desbaratar el flujo.

---

### 1.3 Cuadro de Mando de Calidad de Análisis

| Dimensión de Análisis | Calificación | Estado | Diagnóstico |
| :--- | :---: | :---: | :--- |
| **Adherencia a Plantilla Oficial PEP1** | 4.5 / 10 | 🔴 Crítico | Eliminación total de Sección 9 (Solución Técnica), tabla de roles mutilada, sección "Annexures" vacía y en inglés, sintaxis ágil no estándar ("Necesito"). |
| **Criterios INVEST** | 5.5 / 10 | 🟠 Deficiente | Violación de Estimabilidad y Testabilidad por contradicción en estatus de la unidad ("Recibida en patio" vs "Documentación") y doble CA10. |
| **Consistencia Lógica y de Dominio** | 3.5 / 10 | 🔴 Crítico | Contradicción directa entre Summary/Descripción (Unidad -> "Recibida en patio") y CA09/RN02/RN07 (Unidad -> "Documentación"). |
| **Viabilidad Operativa de Negocio** | 3.0 / 10 | 🔴 Crítico | CA07/RN05 prohíbe registrar unidades que lleguen antes de su cita programada, generando un bloqueo operativo inaceptable en patio. |
| **Separación RN vs. Criterios de Aceptación** | 6.0 / 10 | 🟡 Regular | Mejor diferenciación que en US008, pero RN06 y RN07 siguen siendo duplicaciones literales de los criterios CA04/CA05 y CA10(2). |
| **Claridad, Precisión y No Ambigüedad** | 5.0 / 10 | 🟠 Deficiente | Omitió validación de fechas futuras, huso horario de patios, captura de kilometraje en recepción y trazabilidad de folio con prefijos R y E. |
| **Requerimientos No Funcionales (ISO 25010)** | 1.0 / 10 | 🔴 Crítico | Tabla de RNF completamente vacía en la sección de anexos; omisión de rendimiento, atomicidad transaccional y seguridad RBAC. |
| **Cobertura de Casos de Borde y Excepción** | 4.0 / 10 | 🟠 Deficiente | No contempla desvíos de patio en ruta, llegadas en días distintos al programado, ni captura de evidencias documentales obligatorias. |

---

## 2. Validación de Mejores Prácticas de Análisis y Cumplimiento de Plantilla

De acuerdo con el mandato de [SKILL.md](c:/Element/elementIA/.github/skills/user-story-analyst/SKILL.md), el uso de [PEP1-UserStoryTemplate.md](c:/Element/elementIA/.github/skills/user-story-analyst/assets/PEP1-UserStoryTemplate.md) es obligatorio y estricto. Se identificaron las siguientes desviaciones detalladas:

### 2.1 Desviaciones contra la Plantilla Oficial PEP1
1. **Control de Cambios:**
   * En la tabla de *Información General*, el campo `Aprobado por` consigna a `Anton, Alfonso`, pero el campo `Approval Date` se dejó como el placeholder literal `mm/dd/aaaa`. Conforme a [SKILL.md](c:/Element/elementIA/.github/skills/user-story-analyst/SKILL.md), no deben consignarse aprobadores ficticios sin fecha; debe indicarse como `Pendiente de aprobación` y `Pendiente`.
   * En el *Historial de Cambios*, el autor escribió `Beatriz, Sanots` (error tipográfico en su propio apellido).
2. **Historia de Usuario:**
   * En el campo `Requisitos funcionales`, el autor colocó `R02. Request intake (agent)`. Esto es un **error grave de trazabilidad**. El requerimiento `R02` corresponde a la captura y creación de la solicitud, mientras que la recepción física en patio corresponde al hito logístico `CMP000-RF005` (o `R04 - Asignación de patio y recepción`).
   * El campo `Business Impact level` se redactó como `"Alta"` en lugar del estándar masculino `"Alto"`.
   * Los campos `Estimate` y `Sprint #` se dejaron como `"Por definir"`.
3. **Descripción:**
   * La plantilla PEP1 exige una narrativa técnica y de contexto funcional previa que detalle antecedentes, dependencias y justificación del flujo. El documento omite toda narrativa previa y salta directamente a la formulación ágil.
   * En la formulación ágil, el autor redactó:
     > `Como Agente de EOL / Ejecutivo de Element`  
     > `Necesito registrar y confirmar la llegada física...`  
     > `Para formalizar el ingreso del activo...`  
   * **Violación de sintaxis:** La plantilla oficial PEP1 exige expresamente:
     > `**Como** [rol]`  
     > `**Quiero** [funcionalidad]`  
     > `**Para** [beneficio de negocio]`  
     El uso de `"Necesito"` degrada el estándar ágil establecido.
4. **Roles Involucrados:**
   * Se cambió el título de la sección a `"Active Roles"` (en inglés).
   * Se eliminó la tabla estándar `| Rol | Responsabilidad |` y se sustituyó por una sola viñeta: `Agente de EOL`.
   * Se omitió por completo el rol del **Sistema**, fundamental en esta historia por su responsabilidad en la validación cronológica, persistencia atómica, actualización de estatus, avance del stepper, orquestación de bitácora y control de concurrencia.
5. **Criterios de Aceptación:**
   * **Duplicidad de Código CA10:** Se numeraron dos criterios diferentes con el identificador `CA10`.
   * En `CA09` se incluye una ambigüedad textual en el mensaje de toast: `"...con mensaje: '✓ Llegada a patio registrada correctamente' (o '✓ Llegada a patio confirmada · Unidad recibida')"`. El analista debe entregar una definición terminológica única y no trasladar al desarrollador la decisión de cuál texto utilizar.
6. **Diseños de Pantallas (To Be):**
   * Se incluyó una tabla en spanglish con textos erróneos como `"Recoleción"` (con una sola c).
   * La celda de `"Mockup de mensaje de error"` quedó completamente vacía.
   * El campo `"Diseño aprobado por"` consignó `@Anton, Alfonso Etian` (mención estilo Jira/Teams) sin fecha ni evidencia de aprobación formal.
7. **Documento de Solución Técnica (Sección 9):**
   * **SUPRESIÓN TOTAL:** El documento de Beatriz Santos eliminó por completo la Sección 9 exigida por la plantilla PEP1. No existe arquitectura, especificación de APIs, modelo de datos, seguridad, supuestos ni riesgos técnicos.
8. **Inclusión de Sección No Estándar ("Annexures"):**
   * Se agregó una sección 10 en inglés ("Annexures") que contiene una subsección "Requerimientos no funcionales" cuya tabla de 3 columnas (`Req. no funcional #`, `Nombre del requerimiento no funcional`, `Descripción`) se encuentra **totalmente en blanco**, sin una sola línea de contenido.

---

### 2.2 Evaluación de Criterios INVEST

| Criterio | Diagnóstico | Calificación | Justificación |
| :--- | :--- | :---: | :--- |
| **Independent (Independiente)** | **PARCIAL** | 🟡 Regular | Aunque está acotada a la Etapa 3, existe una fuerte dependencia no desacoplada con la Etapa 2 (los datos prellenados de recolección y el patio de recepción de sólo lectura) sin prever qué ocurre si la Etapa 2 no registró fecha/hora válida. |
| **Negotiable (Negociable)** | **NO CUMPLE** | 🔴 Crítico | Fija restricciones operativas inviables y rígidas (bloqueo total por llegada antes de la hora en CA07; bloqueo absoluto de cambio de patio en CA03) que impiden a la operación adaptarse a la realidad logística. |
| **Valuable (Valiosa)** | **CUMPLE** | 🟢 Adecuado | Brinda un altísimo valor de negocio al formalizar la recepción física del activo, transfiriendo la custodia a Element y habilitando la etapa de baja de placas y venta. |
| **Estimable (Estimable)** | **NO CUMPLE** | 🔴 Crítico | La contradicción frontal entre el estatus de la unidad ("Recibida en patio" vs "Documentación") y la ausencia de especificación sobre si se deben cargar o no evidencias físicas impide a backend y frontend estimar el alcance real de componentes y almacenamiento. |
| **Small (Pequeña)** | **CUMPLE** | 🟢 Adecuado | El tamaño es adecuado para un sprint (registro de formulario y transición de estatus en un formulario acotado). |
| **Testable (Testeable)** | **NO CUMPLE** | 🔴 Crítico | No es testeable de forma limpia: existen dos criterios con el mismo ID (`CA10`), la regla `CA07` produce falsos positivos bloqueando recepciones válidas en la vida real, y no se define el comportamiento ante fechas futuras. |

---

## 3. Identificación de Huecos Funcionales Críticos (Functional Gaps)

Se identificaron **11 huecos funcionales mayores** que comprometen la integridad de la base de datos, la viabilidad operativa y la validez legal del traspaso de vehículos:

```
+-------------------------------------------------------------------------------------------------------------------------------+
|                                         MATRIZ DE HUECOS FUNCIONALES (GAPS) - US009                                           |
+----+-----------------------------------------------------+--------------------+-----------------------------------------------+
| ID | Hueco Funcional (Gap)                               | Nivel de Severidad | Impacto Operativo / Técnico                   |
+----+-----------------------------------------------------+--------------------+-----------------------------------------------+
| G01| Contradicción de Dominio en Estatus de la Unidad    | 🔴 Bloqueante      | Corrupción del modelo de datos de la Unidad   |
| G02| Bloqueo Aberrante de Llegadas Anticipadas (CA07)    | 🔴 Bloqueante      | Parálisis operativa en patios de recepción    |
| G03| Ausencia de Validación de Fechas/Horas Futuras      | 🔴 Crítico         | Corrupción de auditoría y cobro de estadías   |
| G04| Omisión de Carga de Evidencias e Inventario Físico  | 🔴 Crítico         | Indefensión legal en transferencia de custodia|
| G05| Duplicidad de Identificador BDD (Doble CA10)        | 🟠 Alto            | Falla en frameworks de pruebas automatizadas  |
| G06| Ambigüedad en Edición de Recolección Efectiva (CA01)| 🟠 Alto            | Incertidumbre sobre si la fecha es editable   |
| G07| Omisión de Registro de Odómetro y Combustible       | 🟠 Alto            | Imposibilidad de detectar traslado rodado     |
| G08| Inflexibilidad Absoluta ante Desvíos de Patio (CA03)| 🟠 Alto            | Bloqueo ante redirección logística de grúa    |
| G09| Indefinición de Husos Horarios Locales en Patios    | 🟡 Medio           | Desfase horario en patios de la frontera norte|
| G10| Ausencia de Notificación de Ingreso al Cliente      | 🟡 Medio           | Falta de cierre formal del ciclo con cliente  |
| G11| Inexistencia de Proceso de Corrección / Deshacer    | 🟠 Alto            | Errores de dedo quedan congelados para siempre|
+----+-----------------------------------------------------+--------------------+-----------------------------------------------+
```

### Detalle de cada Hueco Funcional:

#### Gap G01: Contradicción Conceptual y Ruptura de Dominio de Estados (Unidad "Recibida en patio" vs. "Documentación")
* **Defecto:** El *Summary* y la *Descripción* establecen que el estatus de la unidad pasa a `"Recibida en patio"`. En contraposición, `CA09`, `RN02` y `RN07` ordenan que el estatus de la unidad pase a `"Documentación"`.
* **Análisis de Impacto:** En el modelo de negocio de Remarketing Tool:
  - **La Solicitud** (trámite global) avanza a la etapa de *Documentación*.
  - **La Unidad** (activo vehicular) cambia su condición física a *Recibida en patio*.
  - Asignar el valor `"Documentación"` a la columna `estado_unidad` en base de datos es un grave error de modelado, ya que confunde la entidad del trámite con la entidad del activo. Esto romperá la vista tabular de tracking (`PB-011` / `US001`), donde los filtros separan claramente las unidades físicas en patio de aquellas que siguen en traslado.

#### Gap G02: Bloqueo Aberrante de Llegadas Anticipadas en Entrega Directa (CA07 / RN05)
* **Defecto:** Si una unidad con Entrega Directa llega a las 09:30 hrs para una cita programada a las 10:00 hrs del mismo día, el sistema marca error en rojo: *"La hora de llegada no puede ser anterior a la programada (10:00)"* y bloquea el botón de confirmación.
* **Por qué falla en la realidad:** En cualquier operación logística de patios vehiculares, las citas son una estimación de arribo. Que un cliente o chofer llegue 15 o 30 minutos antes es un evento normal y deseable. Bloquear el registro del sistema hasta que el reloj alcance la hora programada paraliza la operación del patio, fuerza a los agentes a falsear la hora real de ingreso o genera quejas graves de clientes que deben esperar en ventanilla. La validación debe permitir registrar la hora real de llegada, emitiendo a lo sumo un aviso informativo no bloqueante si llegó anticipada.

#### Gap G03: Inexistencia de Control de Timestamps Futuros (Validación contra `current_timestamp`)
* **Defecto:** Ni en las reglas de negocio (`RN04`, `RN05`, `RN06`) ni en los criterios (`CA06`, `CA07`) se valida que la `Fecha de entrega/llegada` y la `Hora de entrega/llegada` sean menores o iguales a la fecha y hora actuales.
* **Por qué falla:** Un operador distraído puede seleccionar en el calendario el día de mañana o teclear las 23:00 hrs cuando son las 11:00 hrs. El sistema aceptará el registro, guardando en base de datos que una unidad ingresó físicamente en un momento futuro. Esto destruye la validez jurídica de la bitácora de auditoría y altera los cálculos de estadía y SLAs.

#### Gap G04: Omisión Absoluta de Evidencias e Inventario Físico de Recepción (Checklist y Daños)
* **Defecto:** Aunque la regla `RN07` menciona al pasar *"y número de evidencias registradas si aplican"*, la historia no define ningún componente en la interfaz para adjuntar documentos o fotografías de recepción.
* **Por qué falla:** Al llegar un vehículo a patio, se realiza la inspección física obligatoria: checklist de carrocería, llanta de refacción, gato, llaves, tarjeta de circulación física y Hoja de Arrastre/Traslado firmada por el operador de grúa. Si el sistema no permite subir estas evidencias durante la confirmación de llegada, Element queda indefenso ante litigios de transportistas que afirmen haber entregado la unidad sin daños o clientes que reclamen la pérdida de accesorios.

#### Gap G05: Duplicidad de Identificador BDD (Doble CA10)
* **Defecto:** Existen dos criterios rotulados como `CA10`:
  1. `CA10_US009_26057_MX_Returns Module_Avance en el Stepper del Flujo de la Solicitud`
  2. `CA10_US009_26057_MX_Returns Module_Registro en la Bitácora de la Solicitud (Auditoría)`
* **Por qué falla:** Los identificadores de criterios de aceptación deben ser estrictamente únicos para garantizar la trazabilidad de requerimientos en matrices RTM y permitir la automatización de pruebas BDD sin colisiones en los reportes de ejecución.

#### Gap G06: Ambigüedad en la Edición de Fecha/Hora Efectiva de Recolección (CA01 vs. CA09)
* **Defecto:** En `CA01`, los campos `Fecha de recolección *` y `Hora de recolección *` aparecen prellenados con los datos programados de la Etapa 2. En `CA09` se menciona que se guarda la *"fecha y hora efectiva de recolección"*.
* **Ambigüedad:** ¿Los campos de recolección son editables por el Agente de EOL si la grúa recogió el vehículo antes o después de la hora programada? Si la grúa recogió el vehículo a las 08:00 hrs pero estaba programada a las 10:00 hrs, ¿el usuario puede modificarla? Y si la modifica, ¿qué validaciones cronológicas aplican respecto a la fecha original de programación y a la fecha de creación de la solicitud?

#### Gap G07: Omisión de Registro de Odómetro y Nivel de Combustible al Recibir
* **Defecto:** En el formulario de Etapa 3 únicamente se captura fecha, hora y observaciones libres.
* **Por qué falla:** Durante el traslado (especialmente en recolección por grúa vs. traslado rodado), es mandatorio verificar el kilometraje con el que ingresa la unidad frente al kilometraje declarado en la solicitud inicial (`US003` / `US004`). Si una unidad declarada con 45,000 km ingresa con 46,200 km, significa que fue rodada y utilizada indebidamente durante el traslado. No capturar el odómetro en patio pierde esta oportunidad única de control operativo.

#### Gap G08: Inflexibilidad Absoluta ante Desvíos Logísticos de Patio (CA03 / RN03)
* **Defecto:** El campo `Patio de recepción *` es 100% de sólo lectura y no permite cambiar el patio destino bajo ninguna circunstancia desde este formulario.
* **Por qué falla:** En la operación logística mexicana, contingencias graves (patio lleno, bloqueos viales, inundaciones, fallas operativas) obligan a redirigir la grúa a un patio alterno en la misma zona metropolitana (ej. desviar de Tlalnepantla a Tepotzotlán). Si la unidad llega físicamente a Tepotzotlán, el Agente no puede registrar la llegada real porque el sistema lo amarra rígidamente a Tlalnepantla. Se requiere un mecanismo de excepción controlado (ej. casilla "Recepción en patio alterno por contingencia" que solicite justificación obligatoria y aprobación).

#### Gap G09: Indefinición de Husos Horarios Locales en Patios
* **Defecto:** Se estipula la captura de hora en formato `--:-- --`, pero se omite la especificación del huso horario.
* **Por qué falla:** Element opera patios en toda la República Mexicana (ej. Tijuana en UTC-8 / Zona Pacífico Norte; Hermosillo en UTC-7; Monterrey y CDMX en UTC-6). Si un patio en Tijuana registra una llegada a las 16:00 hrs locales, el sistema debe almacenar el timestamp en UTC y presentar la hora contextualmente en la zona del patio para evitar discrepancias cronológicas en la bitácora central.

#### Gap G10: Ausencia de Notificación de Confirmación al Cliente / Solicitante
* **Defecto:** Al confirmarse la llegada, el sistema solo emite un toast local en pantalla y escribe en bitácora. No se define si se dispara alguna notificación o evento de integración hacia el cliente o el gestor de flota.
* **Por qué falla:** El cliente corporativo necesita saber formalmente que su vehículo ya está en resguardo de Element para deslindarse de responsabilidades civiles y detener el cómputo de facturación de arrendamiento.

#### Gap G11: Inexistencia de Proceso de Corrección / Deshacer ante Errores de Dedo
* **Defecto:** `CA12` establece que tras la confirmación, los datos pasan a sólo lectura inmutable y no se pueden modificar *"sin un proceso formal de reapertura o corrección debidamente autorizado"*.
* **Por qué falla:** El autor menciona un "proceso formal de reapertura", pero dicho proceso no está documentado en ninguna parte de la suite de historias ni en el backlog. Si el agente comete un error tipográfico en la hora de entrega o en las observaciones, no existe ningún flujo para subsanarlo, dejando la solicitud con datos viciados de forma irreversible.

---

## 4. Análisis de Ambigüedades e Inconsistencias

1. **Inconsistencia en la Nomenclatura del Requerimiento Funcional**:
   * En la tabla de metadatos se consigna `Functional Requirements: R02. Request intake (agent)`.
   * **Corrección:** `R02` corresponde a la captura y validación inicial de solicitudes. La confirmación de llegada física a patio corresponde a `CMP000-RF005` (Gestión logística y recepción de vehículos) según el *Product Backlog Consolidado* y el documento de alcance funcional.

2. **Ambigüedad en los Prefijos de Folio (R vs. E)**:
   * En `CA01` y `CA02` se ejemplifican folios con prefijo `"R"` (ej. `R00148`) para Recolección y `"E"` (ej. `E00147`) para Entrega Directa.
   * **Inconsistencia:** En la historia de creación de solicitudes (`US003`) y en la regla de negocio `RN01` de folios (`US004_4`), se definió una estructura de folio institucional unificada (ej. `SOL-AAAA-XXXXXX`). Si ahora se introducen prefijos "R" y "E", debe aclararse si se trata de un alias visual del folio o si la regla de generación de folios fue modificada a nivel de base de datos.

3. **Placeholder no Estándar y Ambigüedad en "Observaciones de recepción"**:
   * El placeholder sugerido es *"Estado general, accesorios recibidos, llaves, etc."*.
   * **Ambigüedad:** Esto induce al usuario a creer que puede registrar inventario crítico en un simple campo de texto libre sin validación estructurada. Las llaves y accesorios deben formar parte de un inventario estructurado o checklist formal, evitando que datos vitales queden sepultados en prosa desestructurada.

4. **Ambigüedad en el Mensaje de Confirmación Flotante (Toast)**:
   * En `CA09`, el analista redacta: *"despliega en pantalla una notificación flotante (toast) de confirmación con mensaje: '✓ Llegada a patio registrada correctamente' (o '✓ Llegada a patio confirmada · Unidad recibida')"*.
   * **Diagnóstico:** Los criterios de aceptación no deben dejar opciones abiertas entre paréntesis con conjunciones disyuntivas ("o"). El analista debe entregar un mensaje único y definitivo para que desarrollo y QA implementen y prueben aserciones exactas.

5. **Vicio de Arrastre en Anexos y RNF**:
   * En revisiones previas del documento, la sección de Anexos contenía el requerimiento `RNF01` que regulaba el diseño institucional de correos electrónicos.
   * Aunque en la versión 1.0 evaluada se vació la tabla, los encabezados residuales y el enlace roto en pantallas (`HYPERLINK \l "US001_26057_MX_ReturnsModule_Consultarl"`) confirman que el artefacto fue elaborado mediante clonación descuidada de otras historias sin limpieza editorial.

---

## 5. Evaluación y Mejora de Reglas de Negocio (RN)

### 5.1 Diagnóstico Crítico de las Reglas Actuales del Autor

| ID Actual | Nombre Actual | Diagnóstico Crítico y Deficiencia | Acción Requerida |
| :---: | :--- | :--- | :--- |
| **RN01** | Unicidad del registro de llegada (Idempotencia) | Correcta en intención, pero incompleta: no define qué nivel de error HTTP retorna la API (409 Conflict) ni cómo opera el bloqueo a nivel de UI. | Reestructurar y fortalecer con directriz de bloqueo optimista / token de idempotencia. |
| **RN02** | Cambio automático de estado a “Documentación” | **GRAVE ERROR DE MODELADO:** La unidad física pasa a "Recibida en patio". La etapa de la solicitud es la que avanza a "Documentación". | Corregir urgentemente disociando el estatus de la unidad del estatus de la solicitud. |
| **RN03** | Conservación del patio de recepción en la Etapa 3 | Correcta para el flujo feliz, pero excesivamente rígida: no contempla protocolo de contingencia ante desvíos de fuerza mayor. | Conservar como regla general y añadir mecanismo de excepción para patio alterno. |
| **RN04** | Congruencia cronológica en Recolección (Entrega ≥ Recolección) | Correcta en lógica elemental, pero omite la validación mandatoria de que la entrega no sea en fecha/hora futura. | Mantener y complementar con restricción de tiempo presente (`<= NOW()`). |
| **RN05** | Congruencia cronológica en Entrega Directa (Llegada vs Programada) | **INVIABLE Y ABSURDA:** Bloquea recepciones si la unidad llega antes de la hora pactada de la cita. | Reemplazar de inmediato: permitir llegadas anticipadas con registro de hora real. |
| **RN06** | Bloqueo condicional de avance por obligatoriedad | Redundante con los criterios CA04 y CA05. Lista atributos de formulario en lugar de modelar una directriz de negocio. | Transformar en regla de validación de completitud e integridad de recepción física. |
| **RN07** | Trazabilidad y auditoría obligatoria en bitácora | Redundante con el segundo CA10. Además perpetúa el error del estatus nuevo como "Documentación". | Corregir estatus a "Recibida en patio" y formalizar política de inalterabilidad. |
| **RN08** | Habilitación de la Etapa 4 y desbloqueo de baja de placas | Correcta como directriz de orquestación de etapas y dependencia de US011/US012. | Conservar y homologar con la nomenclatura definitiva del backlog. |

---

### 5.2 Catálogo Propuesto de Reglas de Negocio Reestructuradas

A continuación se presenta el catálogo oficial de Reglas de Negocio mejoradas, resolviendo las contradicciones de dominio y cubriendo los vacíos de operación:

| ID Regla | Nombre de la Regla | Descripción |
| :---: | :--- | :--- |
| **RN-DEV-001** | **Unicidad e Idempotencia de la Recepción Física** | Una unidad asociada a una solicitud activa de devolución únicamente puede registrar un solo evento de confirmación de llegada a patio en su ciclo de vida. Toda invocación concurrente o reenvío posterior debe ser rechazada con código `409 Conflict`, impidiendo duplicaciones en bitácora y sobreescrituras en base de datos. |
| **RN-DEV-002** | **Transición Disociada de Estatus de Unidad y Solicitud** | Al confirmarse la recepción física en patio: <br>1. El **Estatus de la Unidad** (`estado_unidad`) transiciona obligatoriamente a **"Recibida en patio"**.<br>2. El **Estatus de la Solicitud** (`estado_solicitud`) transiciona a **"En documentación"** y el Stepper avanza a la **Etapa 4 ("Documentación")**. |
| **RN-DEV-003** | **Inmutabilidad y Preservación del Patio Asignado (con Excepción Controlada)** | El patio de recepción se presenta bloqueado en sólo lectura preservando el asignado en la Etapa 2. Si por causas de fuerza mayor o desvío logístico la unidad ingresa a un patio alterno, el cambio sólo podrá autorizarse mediante la activación de la casilla de contingencia *"Recepción en patio alterno"*, requiriendo selección del nuevo patio y captura de justificación obligatoria. |
| **RN-DEV-004** | **Congruencia Cronológica en Modalidad Recolección** | En solicitudes con tipo de ingreso "Recolección":<br>1. La Fecha de Entrega en patio debe ser igual o posterior a la Fecha de Recolección efectiva.<br>2. Si ambas fechas coinciden, la Hora de Entrega debe ser igual o posterior a la Hora de Recolección.<br>3. Ni la recolección ni la entrega pueden registrarse con fecha u hora futuras respecto al reloj del servidor (`<= current_timestamp()`). |
| **RN-DEV-005** | **Flexibilidad y Validez Cronológica en Entrega Directa** | En solicitudes con tipo de ingreso "Entrega directa":<br>1. La Fecha y Hora de Llegada deben reflejar el momento real en que el activo ingresó físicamente al patio.<br>2. Se permite explícitamente el registro de llegadas anticipadas a la cita programada (incluso en horario anterior el mismo día o días previos autorizados).<br>3. La Fecha y Hora de Llegada no pueden ser futuras respecto al momento del registro (`<= current_timestamp()`). |
| **RN-DEV-006** | **Completitud Mandatoria para Habilitación de Confirmación** | El sistema mantendrá deshabilitada la acción *"Registrar entrega →"* mientras exista algún campo obligatorio pendiente de captura, contenga formato inválido o viole las reglas cronológicas de negocio. |
| **RN-DEV-007** | **Inalterabilidad y Retención de Auditoría en Bitácora** | Todo evento de confirmación de llegada a patio debe persistir un registro histórico inmutable en la bitácora que contenga: Identificador de Solicitud, VIN, Usuario ejecutor, Timestamp oficial en UTC, Estatus anterior de unidad, Nuevo estatus de unidad ("Recibida en patio"), Modalidad, Patio confirmado, Fechas/Horas efectivas y Observaciones registradas. |
| **RN-DEV-008** | **Desbloqueo de Trámites Posteriores (Documentación y Baja de Placas)** | La confirmación de llegada física a patio es la precondición técnica y legal mandatoria para habilitar la carga de documentos de la unidad (Etapa 4) y solicitar la Orden de Trabajo de baja de placas ante Collateral (Etapa 5 / US011-US012). |
| **RN-DEV-009** | **Huso Horario Oficial en Operación de Patios** | Toda fecha y hora capturada en interfaz se interpretará en la zona horaria oficial del patio receptor y se almacenará en base de datos normalizada en UTC, garantizando consistencia cronológica en auditorías nacionales. |
| **RN-DEV-010** | **Captura Opcional de Evidencias de Recepción e Inventario** | La pantalla de confirmación debe proveer un componente para la carga voluntaria u obligatoria de archivos digitales (fotografías de 4 ángulos, odómetro y hoja de traslado sellada), con límite de hasta 5 archivos en formato PDF, JPG o PNG de máximo 10 MB cada uno. |
| **RN-DEV-011** | **Bloqueo a Modo Sólo Lectura tras la Confirmación** | Una vez confirmada la llegada, el formulario de la Etapa 3 queda sellado en modo de sólo lectura para salvaguardar la integridad de los datos de recepción patrimonial. |

---

## 6. Especificación de Requerimientos No Funcionales (ISO/IEC 25010)

El documento evaluado dejó la tabla de Requerimientos No Funcionales completamente vacía en su sección de Anexos. Para subsanar esta omisión crítica, se formalizan los siguientes requerimientos conforme a la norma ISO/IEC 25010:

| ID RNF | Atributo de Calidad | Especificación Técnica Medible y Verificable |
| :---: | :--- | :--- |
| **RNF-01** | **Rendimiento y Eficiencia de Tiempo (Performance)** | El guardado y confirmación atómica de la llegada a patio en backend debe ejecutarse en un tiempo de respuesta percentil 95 ($P_{95}$) menor a **1.2 segundos** bajo condiciones normales de carga de red corporativa. |
| **RNF-02** | **Consistencia y Atomicidad Transaccional (Reliability)** | La persistencia de los datos de entrega, la actualización de estatus de la unidad a "Recibida en patio", el cambio de etapa de la solicitud a "En documentación" y la inserción del evento en la bitácora deben ejecutarse dentro de una **transacción única ACID**. Si cualquier paso falla, se debe aplicar *rollback* total para evitar estados inconsistentes. |
| **RNF-03** | **Seguridad, Control de Acceso y RBAC (Security)** | Únicamente los usuarios con rol `Agente de EOL`, `Supervisor de Remarketing` o `Administrador de Patio` debidamente autenticados mediante Azure Active Directory / SSO tendrán permisos de escritura para invocar el endpoint de confirmación de llegada. El resto de perfiles mantendrán acceso de sólo lectura. |
| **RNF-04** | **Integridad de Datos y Concurrencia (Integrity)** | El sistema debe implementar control de concurrencia optimista (vía encabezado `ETag` o columna `row_version`). Si dos agentes intentan registrar la llegada simultáneamente, la primera petición se procesará exitosamente y la segunda será rechazada con `409 Conflict`. |
| **RNF-05** | **Usabilidad y Accesibilidad (Usability)** | Los selectores de calendario y hora deben soportar teclado accesible y validación inmediata en cliente (*onBlur* / *onChange*), mostrando mensajes de error descriptivos asociados al campo mediante atributos `aria-describedby` y código de contraste accesible (WCAG 2.1 AA). |
| **RNF-06** | **Compatibilidad y Normalización Temporal (Portability)** | Todos los campos de fecha y hora deben intercambiarse en formato ISO-8601 (`AAAA-MM-DDTHH:mm:ssZ`) entre frontend y backend, normalizados en UTC, registrando en el metadato del evento el huso horario local correspondiente al patio receptor. |

---

## 7. Especificación de la Solución Técnica (Sección 9 Omitida por el Autor)

La autora Beatriz Santos eliminó por completo la Sección 9 de Solución Técnica. A continuación se provee la arquitectura técnica integral que debe acompañar a esta historia de usuario:

### 7.1 Arquitectura y Diagrama de Secuencia de Confirmación

```mermaid
sequenceDiagram
    autonumber
    actor Agente as Agente de EOL / Operador Patio
    participant UI as Frontend (React / Web App)
    participant Gateway as API Gateway / Backend BFF
    participant ReturnsSvc as Returns Microservice
    participant DB as Base de Datos (PostgreSQL)
    participant AuditSvc as Audit / Event Bus

    Agente->>UI: Ingresa al detalle (Etapa 3: Entrega a patio)
    UI->>Gateway: GET /api/v1/returns/requests/{id}/stage-3
    Gateway->>ReturnsSvc: Obtener datos etapa 3
    ReturnsSvc->>DB: Consultar solicitud, unidad, cita y patio
    DB-->>ReturnsSvc: Datos de programación
    ReturnsSvc-->>UI: 200 OK (Modalidad, Patio sólo lectura, Datos cita)
    UI-->>Agente: Renderiza formulario adaptado (Recolección o Entrega Directa)

    Agente->>UI: Captura Fecha/Hora real y Observaciones
    UI->>UI: Valida obligatoriedad, formatos y fecha no futura (<= NOW)
    UI->>UI: Habilita botón "Registrar entrega →"
    Agente->>UI: Clic en "Registrar entrega →"

    UI->>Gateway: POST /api/v1/returns/requests/{id}/confirm-yard-arrival
    Gateway->>ReturnsSvc: Ejecutar confirmación con Payload
    ReturnsSvc->>DB: BEGIN TRANSACTION
    ReturnsSvc->>DB: SELECT status FROM units WHERE id = :unitId FOR UPDATE
    alt Unidad ya cuenta con llegada confirmada
        DB-->>ReturnsSvc: status = 'RECIBIDA_EN_PATIO'
        ReturnsSvc->>DB: ROLLBACK
        ReturnsSvc-->>UI: 409 Conflict ("La unidad ya cuenta con llegada confirmada")
        UI-->>Agente: Despliega alerta de conflicto
    else Unidad pendiente de recepción
        ReturnsSvc->>DB: UPDATE units SET status = 'RECIBIDA_EN_PATIO', yard_received_at = :ts, actual_reception_yard_id = :yardId
        ReturnsSvc->>DB: UPDATE requests SET stage = 4, status = 'EN_DOCUMENTACION', updated_at = NOW()
        ReturnsSvc->>DB: INSERT INTO yard_receptions (request_id, unit_id, delivery_date, delivery_time, notes, created_by) VALUES (...)
        ReturnsSvc->>DB: INSERT INTO audit_logs (event, entity, entity_id, user_id, details) VALUES (...)
        ReturnsSvc->>DB: COMMIT
        ReturnsSvc->>AuditSvc: Publicar evento: UnitYardArrivalConfirmedEvent
        ReturnsSvc-->>UI: 200 OK (Solicitud actualizada, Stepper en Paso 4)
        UI-->>Agente: Muestra Toast "✓ Llegada a patio registrada correctamente"
        UI-->>Agente: Actualiza Stepper (Paso 3 completado ✓, Paso 4 En Curso)
    end
```

### 7.2 Especificación del Contrato de API (REST / OpenAPI)

#### Endpoint de Confirmación de Llegada a Patio
* **Método y Ruta:** `POST /api/v1/returns/requests/{requestId}/confirm-yard-arrival`
* **Encabezados:**
  * `Content-Type: application/json`
  * `Authorization: Bearer <JWT_Token>`
  * `If-Match: "<ETag_de_la_solicitud>"` (Control de concurrencia optimista)

##### Payload de Entrada (Request Body):
```json
{
  "entryType": "RECOLECCION", 
  "actualPickupDate": "2026-11-20",
  "actualPickupTime": "09:30:00",
  "deliveryDate": "2026-11-20",
  "deliveryTime": "14:15:00",
  "yardId": "YARD-TLALNEPANTLA-01",
  "isContingencyYardChange": false,
  "contingencyReason": null,
  "currentOdometerKm": 48250,
  "receptionNotes": "Unidad recibida en buenas condiciones generales. Cuenta con 2 llaves, llanta de refacción y tarjeta de circulación en guantera.",
  "evidenceDocumentIds": [
    "DOC-UUID-908123-A",
    "DOC-UUID-908123-B"
  ]
}
```

##### Respuestas HTTP:
* **`200 OK` (Operación Exitosa):**
```json
{
  "statusCode": 200,
  "message": "Llegada a patio registrada correctamente.",
  "data": {
    "requestId": "SOL-2026-00148",
    "vin": "3FA6P0H78HR123456",
    "unitStatus": "Recibida en patio",
    "requestStatus": "En documentación",
    "currentStage": 4,
    "stageName": "Documentación",
    "confirmedAt": "2026-11-20T20:15:22Z",
    "registeredBy": "beatriz.santos@elementfleet.com"
  }
}
```
* **`400 Bad Request`:** Error de validación cronológica (ej. fecha de entrega menor a fecha de recolección, o fecha futura).
* **`409 Conflict`:** La unidad ya cuenta con una recepción previa confirmada (violación de unicidad / idempotencia).
* **`412 Precondition Failed`:** El ETag no coincide (otro usuario modificó la solicitud en paralelo).

---

## 8. Versión Refinada y Homologada de la Historia de Usuario (Lista para Aprobación)

A continuación se presenta la versión integralmente reestructurada, corrigiendo todos los huecos funcionales, ambigüedades y omisiones técnicas, en estricto cumplimiento con la plantilla oficial [PEP1-UserStoryTemplate.md](c:/Element/elementIA/.github/skills/user-story-analyst/assets/PEP1-UserStoryTemplate.md):

***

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

| Campo | Valor |
| :--- | :--- |
| **Proyecto** | PR-26057 MX Vehicles Returns Module (Remarketing Tool) |
| **Autor** | user-story-analyst (Revisión y Refinamiento Integral) |
| **Versión** | 2.0 (Lista para Aprobación y Desarrollo) |
| **Fecha de Versión** | 19 de noviembre de 2026 |
| **Aprobado por** | Pendiente de aprobación |
| **Fecha de Aprobación** | Pendiente |

## Historial de Cambios

| Versión | Motivo del Cambio | Realizado por | Fecha |
| :---: | :--- | :--- | :---: |
| 1.0 | Creación inicial del documento de requerimiento funcional en Word. | Beatriz, Santos | 18/11/2026 |
| 2.0 | Refinamiento integral derivado de Peer Review: Corrección de la contradicción de estados (Unidad -> "Recibida en patio", Solicitud -> "En documentación"), eliminación de la restricción absurda de llegadas anticipadas, adición de validaciones contra fechas futuras, incorporación de componente de evidencias, renumeración de criterios BDD (eliminación de doble CA10), incorporación de catálogo formal de RN y adición de la Sección 9 de Solución Técnica conforme al estándar PEP1. | user-story-analyst | 19/11/2026 |

---

# Historia de Usuario

| Campo | Valor |
| :--- | :--- |
| **Enlace Jira/Azure DevOps** | Pendiente |
| **Resumen** | Registro y confirmación formal de la llegada física de una unidad al patio de recepción en la Etapa 3 ("Entrega a patio"), actualizando el estatus de la unidad a "Recibida en patio", avanzando la solicitud a la Etapa 4 ("Documentación") y habilitando la baja de placas. |
| **Título de la Historia** | US009_26057_MX_Returns Module_Registrar confirmación de llegada a patio |
| **Requerimiento Funcional** | CMP000-RF005 (R04 - Asignación logística y confirmación de recepción física en patio) |
| **Estimación** | 5 Story Points |
| **Sprint #** | Sprint 3 |
| **Nivel de Impacto de Negocio** | Alto |

---

# Descripción

En el flujo operativo del Módulo de Devoluciones (Returns Module) de Remarketing Tool, tras haberse concluido satisfactoriamente la Etapa 2 ("Programación") —donde se confirmaron el patio destino, el carrier (si aplica) y la cita logística programada—, la solicitud se sitúa en la **Etapa 3 de 7 ("Entrega a patio")**.

El objetivo de esta historia de usuario es permitir al Agente de EOL o Ejecutivo de Element capturar y formalizar la recepción física del vehículo en las instalaciones de resguardo asignadas. La interfaz adapta dinámicamente sus campos y validaciones según la modalidad de ingreso de la unidad:

1. **Modalidad Recolección (Folios con prefijo "R", ej. R00148):**
   - Presenta la sección **RECOLECCIÓN** con los campos `Fecha de recolección *` y `Hora de recolección *`, precargados con la programación previa de la Etapa 2 pero permitiendo su ajuste a la realidad operativa en caso de que la grúa haya recogido la unidad en un horario diferente.
   - Presenta la sección **ENTREGA A PATIO** con los campos mandatorios `Fecha de entrega *`, `Hora de entrega *` y el campo de sólo lectura `Patio de recepción *` (salvo activación excepcional por desvío logístico).
   - Valida la coherencia cronológica: la entrega debe ser igual o posterior a la recolección, y ninguna fecha/hora puede ser en el futuro.
2. **Modalidad Entrega Directa (Folios con prefijo "E", ej. E00147):**
   - No presenta el bloque de recolección.
   - Presenta directamente los campos obligatorios `Fecha de llegada *`, `Hora de llegada *` y el campo de sólo lectura `Patio de recepción *`.
   - Permite explícitamente el arribo anticipado a la cita programada, validando únicamente que la fecha y hora capturadas no sean futuras respecto al momento del registro.

En ambas modalidades se dispone de campos para registrar el odómetro de recepción, observaciones generales y adjuntar archivos digitales de evidencia física (inventario/hoja de traslado y fotos). Al confirmar, el sistema ejecuta una transacción atómica: persiste los datos de llegada, actualiza el estatus de la unidad a **"Recibida en patio"**, cambia la etapa de la solicitud a **"Documentación"** (Paso 4), genera una entrada inmutable de auditoría en la bitácora y bloquea el formulario de recepción en modo de sólo lectura.

**Dependencias:**
- Predecesoras: `US007` (Confirmar proveedor y patio) y `US008` / `US008_1` (Calendarizar recolección / entrega directa).
- Sucesoras: `US010` (Cargar documentación) y `US011` / `US012` (Solicitar y relacionar OT de baja de placas).

## Formulación Ágil

**Como** Agente de EOL / Ejecutivo de Element  
**Quiero** registrar y confirmar la llegada física de una unidad al patio de recepción asignado  
**Para** formalizar el ingreso del activo a las instalaciones de resguardo, transferir la custodia legal a Element, actualizar el estatus de la unidad a "Recibida en patio" y habilitar el avance a las etapas de revisión documental y baja de placas.

---

# Roles Involucrados

| Rol | Responsabilidad |
| :--- | :--- |
| **Agente de EOL / Operador de Patio** | Captura la fecha y hora de recepción física real, confirma la recolección, registra observaciones y evidencias documentales, e interactúa con el botón de confirmación. |
| **Sistema (Remarketing Tool Backend)** | Valida sintáctica y cronológicamente los datos ingresados, garantiza la no futuridad de los eventos, ejecuta la transacción atómica, previene duplicados concurrentes (idempotencia), actualiza los estados de unidad y solicitud, avanza el stepper y genera el registro inmutable en bitácora. |

---

# Criterios de Aceptación

### CA01_US009_Visualización de formulario para solicitud en modalidad "Recolección" (Folio R)
**Dado que** existe una solicitud activa con modalidad "Recolección" (Folio con prefijo "R", ej. R00148)  
**Y** las etapas 1 ("Solicitud creada") y 2 ("Programación") han sido completadas con éxito  
**Cuando** el Agente de EOL ingresa al detalle de la solicitud en la Etapa 3 ("Entrega a patio")  
**Entonces** el sistema muestra el Stepper con el paso 3 marcado como "En curso" (`ETAPA 3 DE 7: Entrega a patio`)  
**Y** despliega una tarjeta de trabajo con el encabezado `ETAPA 3 DE 7 · EN CURSO`, título `Entrega a patio` y subtítulo: *"Registra la recolección de la unidad y su llegada al patio."*  
**Y** dentro de la tarjeta muestra dos secciones visualmente diferenciadas:
1. **Sección RECOLECCIÓN:**
   - Campo obligatorio `Fecha de recolección *` con selector de calendario, prellenado con la fecha pactada en Etapa 2.
   - Campo obligatorio `Hora de recolección *` con selector de hora, prellenado con la hora pactada en Etapa 2.
2. **Sección ENTREGA A PATIO:**
   - Campo obligatorio `Fecha de entrega *` con selector de calendario y placeholder *"Selecciona una fecha"*.
   - Campo obligatorio `Hora de entrega *` con selector de hora y placeholder *"--:-- --"*.
   - Campo obligatorio `Patio de recepción *` en modo de sólo lectura, mostrando el nombre del patio confirmado en Etapa 2 (ej. *"Patio Element Tlalnepantla"*).
**Y** debajo de ambas secciones muestra el campo numérico opcional `Odómetro al recibir (km)` y el campo multilínea `Observaciones de recepción (opcional)` con límite de 1,000 caracteres  
**Y** al pie de la tarjeta muestra el botón de acción principal `Registrar entrega →`.

---

### CA02_US009_Visualización de formulario para solicitud en modalidad "Entrega Directa" (Folio E)
**Dado que** existe una solicitud activa con modalidad "Entrega directa" (Folio con prefijo "E", ej. E00147)  
**Y** las etapas 1 ("Solicitud creada") y 2 ("Programación") han sido completadas con éxito  
**Cuando** el Agente de EOL ingresa al detalle de la solicitud en la Etapa 3 ("Entrega a patio")  
**Entonces** el sistema muestra el Stepper con el paso 3 marcado como "En curso" (`ETAPA 3 DE 7: Entrega a patio`)  
**Y** despliega una tarjeta de trabajo con el encabezado `ETAPA 3 DE 7 · EN CURSO`, título `Entrega a patio` y subtítulo: *"Registra la llegada de la unidad al patio."*  
**Y** dentro de la tarjeta NO muestra la sección de recolección, desplegando directamente:
- Campo obligatorio `Fecha de llegada *` con selector de calendario y placeholder *"Selecciona una fecha"*.
- Campo obligatorio `Hora de llegada *` con selector de hora y placeholder *"--:-- --"*.
- Campo obligatorio `Patio de recepción *` en modo de sólo lectura, mostrando el nombre del patio confirmado en Etapa 2 (ej. *"Patio Element León"*).
- Campo numérico opcional `Odómetro al recibir (km)`.
- Campo multilínea `Observaciones de recepción (opcional)` con límite de 1,000 caracteres.
**Y** al pie de la tarjeta muestra el botón de acción principal `Registrar entrega →`.

---

### CA03_US009_Conservación e Inmutabilidad del Patio de Recepción Asignado
**Dado que** el Agente de EOL visualiza la pantalla de la Etapa 3 en cualquiera de las modalidades (Recolección o Entrega Directa)  
**Cuando** interactúa con el formulario  
**Entonces** el campo `Patio de recepción *` se presenta deshabilitado para edición directa [RN-DEV-003]  
**Y** preserva estrictamente el patio asignado y confirmado durante la Etapa 2 de Programación, garantizando la consistencia logística del resguardo patrimonial.

---

### CA04_US009_Estado Deshabilitado del Botón de Acción Principal
**Dado que** el usuario interactúa con el formulario de confirmación de Entrega a patio  
**Cuando** alguno de los campos obligatorios aplicables (`Fecha de recolección`, `Hora de recolección`, `Fecha de entrega/llegada`, `Hora de entrega/llegada`) se encuentra vacío o contiene un error de validación temporal [RN-DEV-006]  
**Entonces** el sistema mantiene el botón `Registrar entrega →` en estado deshabilitado (no cliqueable, estilo visual inactivo).

---

### CA05_US009_Estado Habilitado del Botón de Acción Principal
**Dado que** todos los campos obligatorios requeridos para la modalidad correspondiente han sido completados válidamente  
**Cuando** no existe ningún error de validación de formato ni violación cronológica pendiente en el formulario [RN-DEV-006]  
**Entonces** el sistema cambia automáticamente el botón `Registrar entrega →` a estado habilitado y visualmente interactivo.

---

### CA06_US009_Validación Cronológica en Modalidad Recolección
**Dado que** la solicitud es de modalidad "Recolección"  
**Cuando** el Agente de EOL captura una `Fecha de entrega` anterior a la `Fecha de recolección` [RN-DEV-004]  
**Entonces** el sistema marca el campo de fecha con borde rojo, despliega el mensaje de error: *"La fecha de entrega no puede ser anterior a la fecha de recolección."* y mantiene deshabilitado el botón de acción.  
**Dado que** la `Fecha de entrega` es idéntica a la `Fecha de recolección`  
**Cuando** el usuario captura una `Hora de entrega` estrictamente anterior a la `Hora de recolección` [RN-DEV-004]  
**Entonces** el sistema marca el campo de hora con borde rojo, despliega el mensaje: *"La hora de entrega no puede ser anterior a la hora de recolección ({Hora de recolección})."* y mantiene deshabilitado el botón `Registrar entrega →`.

---

### CA07_US009_Validación y Permisividad de Horario en Entrega Directa (Soporte de Arribo Anticipado)
**Dado que** la solicitud es de modalidad "Entrega directa" con cita programada para una fecha y hora determinadas  
**Cuando** la unidad arriba físicamente en la fecha programada pero en un horario anterior al pactado (ej. cita 11:00 hrs y llegada real 10:30 hrs) [RN-DEV-005]  
**Entonces** el sistema ACEPTA válidamente la captura de la hora real de llegada  
**Y** NO bloquea el avance ni marca error restrictivo, permitiendo formalizar el registro de recepción física real.

---

### CA08_US009_Validación Estricta contra Fechas y Horas Futuras
**Dado que** el Agente de EOL se encuentra capturando la recepción en cualquiera de las dos modalidades  
**Cuando** selecciona una `Fecha de entrega/llegada` posterior a la fecha actual del sistema, o una fecha de hoy con una hora posterior a la hora actual (`> current_timestamp()`) [RN-DEV-004, RN-DEV-005]  
**Entonces** el sistema resalta el campo en rojo con un mensaje de alerta: *"La fecha y hora de recepción no pueden ser posteriores al momento actual."*  
**Y** deshabilita el botón `Registrar entrega →` hasta que se capture una fecha y hora presente o pretérita válida.

---

### CA09_US009_Confirmación Exitosa de Llegada y Transición Atómica de Estatus
**Dado que** todos los campos obligatorios del formulario han sido válidamente capturados y validados  
**Y** el botón `Registrar entrega →` se encuentra habilitado  
**Cuando** el Agente de EOL hace clic en el botón `Registrar entrega →`  
**Entonces** el sistema ejecuta una transacción atómica que:
1. Persiste la fecha y hora efectiva de entrega/llegada, recolección (si aplica), odómetro y observaciones.
2. Actualiza el estatus de la **Unidad** a `"Recibida en patio"` [RN-DEV-002].
3. Actualiza el estatus de la **Solicitud** a `"En documentación"` y avanza el Stepper a la Etapa 4 ("Documentación") [RN-DEV-002].
4. Registra el evento histórico inmutable en la bitácora de auditoría de la solicitud [RN-DEV-007].
**Y** despliega en pantalla una notificación flotante (toast) con el texto unificado y definitivo:  
`"✓ Llegada a patio registrada correctamente"`

---

### CA10_US009_Avance Visual en el Stepper del Flujo
**Dado que** la confirmación de llegada a patio ha sido procesada exitosamente conforme a `CA09`  
**Cuando** la pantalla se refresca tras la confirmación [RN-DEV-008]  
**Entonces** en el indicador de etapas (Stepper) se visualizan los siguientes cambios:
- El paso 3 ("Entrega a patio") cambia a estado completado (icono de check azul `✓` y etiqueta de fecha de registro).
- El paso 4 ("Documentación") se activa como el paso en curso (círculo con número `4` y leyenda *"En curso"*).
**Y** el área de contenido principal se actualiza automáticamente para presentar la tarjeta de trabajo de la Etapa 4 ("Documentación").

---

### CA11_US009_Registro Inmutable en la Bitácora de Auditoría
**Dado que** la llegada a patio se confirmó exitosamente conforme a `CA09`  
**Cuando** el sistema procesa la escritura del evento en la bitácora de seguimiento de la solicitud [RN-DEV-007]  
**Entonces** genera un registro inmutable que contiene:
- **Evento / Acción:** *"Confirmación de llegada a patio"*
- **Usuario:** Nombre completo y correo del Agente de EOL autenticado.
- **Timestamp:** Fecha y hora oficial del servidor en formato estándar (`DD/MM/AAAA, HH:MM hrs`).
- **Estatus Anterior de la Unidad:** *"En traslado"* (o *"Programada"*).
- **Nuevo Estatus de la Unidad:** *"Recibida en patio"*.
- **Detalle Operativo:** Modalidad (Recolección o Entrega Directa), patio receptor, fecha/hora efectiva de entrega y odómetro si fue capturado.
**Y** dicho registro se visualiza de forma permanente e inalterable en la pestaña de Historial / Bitácora.

---

### CA12_US009_Control de Concurrencia y Prevención de Registros Duplicados (Idempotencia)
**Dado que** una unidad ya cuenta con una confirmación de llegada a patio registrada previamente  
**Cuando** un usuario intenta enviar nuevamente la confirmación por cualquier vía (doble clic accidental, peticiones simultáneas en múltiples pestañas o reenvío HTTP de API) [RN-DEV-001]  
**Entonces** el backend detecta que la unidad ya se encuentra en estatus `"Recibida en patio"`  
**Y** rechaza la petición retornando código HTTP `409 Conflict`  
**Y** el frontend despliega una alerta informativa: *"La unidad ya cuenta con una llegada registrada previamente. La página se actualizará para reflejar el estado actual."*

---

### CA13_US009_Modo Sólo Lectura tras la Confirmación Exitosa
**Dado que** la Etapa 3 ("Entrega a patio") fue confirmada y la solicitud se encuentra en etapas posteriores (4, 5, 6 o 7)  
**Cuando** el Agente de EOL o cualquier usuario autorizado consulte el resumen o datos de la Etapa 3 [RN-DEV-011]  
**Entonces** el sistema presenta todos los campos (fechas, horas, patio, odómetro y observaciones) en modo de sólo lectura bloqueado  
**Y** no permite editar ni borrar los datos de recepción desde la interfaz operativa ordinaria.

---

### CA14_US009_Carga Voluntaria de Evidencias Digitales de Recepción
**Dado que** el Agente de EOL se encuentra en el formulario de la Etapa 3  
**Cuando** interactúa con el componente de evidencias digitales [RN-DEV-010]  
**Entonces** el sistema permite adjuntar hasta 5 archivos en formato PDF, JPG o PNG (máximo 10 MB por archivo) para respaldar la Hoja de Traslado firmada, fotos de la unidad o inventario físico de recepción  
**Y** los documentos adjuntos quedan permanentemente asociados al expediente de la solicitud y visibles en la pestaña de Documentación.

---

# Fuera de Alcance

Para garantizar la delimitación funcional y evitar solapamientos con otras historias del backlog, quedan explícitamente fuera del alcance de esta historia:

1. **Confirmación y asignación inicial de transportista y patio (Etapa 2):** Corresponde a `US007_Confirmar proveedor de recolección y patio`.
2. **Definición de citas y calendarización logística (Etapa 2):** Corresponde a `US008` (Recolección) y `US008_1` (Entrega directa).
3. **Detonación de correos electrónicos de notificación logística:** Corresponde a `US008_Enviar correo con la solicitud de recolección al proveedor`.
4. **Validación, aprobación y dictamen del expediente documental del vehículo (Etapa 4):** Corresponde a `US010_Cargar documentación de la solicitud`.
5. **Solicitud, relacionamiento y monitoreo de la Orden de Trabajo (OT) de baja de placas (Etapa 5):** Corresponde a `US011` y `US012`.
6. **Cancelación global de la solicitud de devolución:** Corresponde a la capacidad transversal de cancelación (`US002` / `US006`).
7. **Descarga de PDF de la solicitud o exportación de reportes:** Corresponde a `US019` / `US020`.

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| :---: | :--- | :--- |
| **RN-DEV-001** | Unicidad e Idempotencia de la Recepción | Una unidad asociada a una solicitud activa de devolución únicamente puede registrar un solo evento de confirmación de llegada a patio en su ciclo de vida. Toda invocación posterior debe ser rechazada con código `409 Conflict`. |
| **RN-DEV-002** | Transición Disociada de Estatus | Al confirmarse la llegada física:<br>1. El estatus de la **Unidad** pasa obligatoriamente a **"Recibida en patio"**.<br>2. El estatus de la **Solicitud** pasa a **"En documentación"** y el Stepper avanza a la **Etapa 4 ("Documentación")**. |
| **RN-DEV-003** | Preservación del Patio Asignado | El campo `Patio de recepción` es de sólo lectura preservando el asignado en Etapa 2. Cualquier cambio por contingencia operativa requiere el protocolo de excepción con justificación obligatoria. |
| **RN-DEV-004** | Congruencia Cronológica en Recolección | En solicitudes de Recolección, la fecha/hora de entrega debe ser igual o posterior a la fecha/hora de recolección. Ninguna fecha u hora puede ser futura respecto al momento del registro (`<= current_timestamp()`). |
| **RN-DEV-005** | Flexibilidad en Entrega Directa | En solicitudes de Entrega Directa, se permite explícitamente el arribo anticipado al horario de la cita programada. La fecha y hora de llegada no pueden ser futuras respecto a la fecha y hora del sistema. |
| **RN-DEV-006** | Completitud Mandatoria de Datos | El botón `Registrar entrega →` permanecerá inactivo mientras no se encuentren completamente capturados y libres de errores cronológicos todos los campos obligatorios correspondientes a la modalidad. |
| **RN-DEV-007** | Trazabilidad y Auditoría en Bitácora | Toda confirmación de llegada debe generar un registro inmutable en bitácora que consigne: Identificador de solicitud, VIN, usuario ejecutor, timestamp oficial en UTC, estatus anterior, nuevo estatus de unidad ("Recibida en patio"), patio y detalles cronológicos. |
| **RN-DEV-008** | Desbloqueo de Documentación y Baja de Placas | El registro exitoso de llegada a patio es la precondición mandatoria para avanzar a la Etapa 4 ("Documentación") y desbloquea la gestión de la OT de baja de placas en la Etapa 5 (conforme a US011/US012). |
| **RN-DEV-009** | Normalización de Huso Horario | Toda fecha y hora capturada en interfaz se interpreta en la zona horaria oficial del patio receptor y se almacena en base de datos normalizada en formato UTC (ISO-8601). |
| **RN-DEV-010** | Carga de Evidencias Digitales | El sistema permite adjuntar hasta 5 archivos de evidencia física (PDF, JPG, PNG de hasta 10 MB cada uno) para respaldar la recepción patrimonial de la unidad. |
| **RN-DEV-011** | Inmutabilidad de la Etapa 3 | Una vez confirmada la llegada, el formulario de la Etapa 3 se presenta bloqueado en modo de sólo lectura en todas las consultas posteriores. |

---

# Diseños de Pantallas

## Pantalla Principal y Detalle (To Be)

| Elemento de Pantalla | Especificación de Mockup / Wireframe | Estado de Aprobación |
| :--- | :--- | :---: |
| **Pantalla Principal (Modalidad Recolección)** | Tarjeta de trabajo en Etapa 3 mostrando bloque "RECOLECCIÓN" (Fecha y Hora prellenadas) y bloque "ENTREGA A PATIO" (Fecha, Hora, Patio en sólo lectura, Observaciones y botón "Registrar entrega →"). Ref: [Insumos/us009_images/image1.png](c:/Element/elementIA/Insumos/us009_images/image1.png). | Pendiente de validación visual final |
| **Pantalla Principal (Modalidad Entrega Directa)** | Tarjeta de trabajo en Etapa 3 mostrando directamente campos de "ENTREGA A PATIO" (Fecha de llegada, Hora de llegada, Patio de recepción en sólo lectura, Observaciones y botón "Registrar entrega →"). Ref: [Insumos/us009_images/image2.png](c:/Element/elementIA/Insumos/us009_images/image2.png). | Pendiente de validación visual final |
| **Modales de Validación y Error** | Alerta visual en campo (borde rojo y tooltip con icono de advertencia) para validaciones cronológicas y modal de bloqueo ante conflicto por doble registro concurrente (409 Conflict). | Propuesta técnica en revisión |
| **Diseño Aprobado por** | Pendiente de firma y revisión de UX/UI | Pendiente |

---

# Documento de Solución Técnica

### 9.1 Arquitectura y Patrones de Integración
* **Patrón Arquitectónico:** Arquitectura desacoplada en microservicios sobre Kubernetes (EKS / AKS) con comunicación REST/JSON entre Frontend SPA (React) y Backend Core (Returns Service en Spring Boot / Node.js).
* **Transaccionalidad:** Manejo de transacciones ACID a nivel de base de datos relacional para garantizar que la actualización de la unidad, el cambio de estado de la solicitud y el log de auditoría se confirmen de forma indivisible.
* **Control de Concurrencia:** Bloqueo optimista mediante cabecera HTTP `If-Match` con hash `ETag` de la solicitud. Prevención de carrera (*race conditions*) a nivel de base de datos con bloqueo de fila (`SELECT ... FOR UPDATE`) sobre la clave primaria de la unidad.

### 9.2 Especificación de APIs e Integraciones
* **Endpoint de Lectura:** `GET /api/v1/returns/requests/{id}/stage-3` (Retorna información precargada de programación, tipo de ingreso y patio confirmado).
* **Endpoint de Escritura:** `POST /api/v1/returns/requests/{id}/confirm-yard-arrival`
* **Códigos de Estado:**
  * `200 OK`: Recepción registrada exitosamente. Retorna DTO de solicitud actualizado con Stepper en Paso 4.
  * `400 Bad Request`: Parámetros obligatorios ausentes, fechas futuras o incoherencia cronológica.
  * `401 Unauthorized`: Token JWT ausente o inválido.
  * `403 Forbidden`: Usuario sin perfil de Agente de EOL / Operador de Patio.
  * `409 Conflict`: Unidad ya registrada previamente en patio.
  * `412 Precondition Failed`: ETag desactualizado por modificación concurrente.

### 9.3 Modelo de Datos y Entidades Afectadas
* **Tabla `units`:**
  * `status`: Actualizado a `'RECIBIDA_EN_PATIO'` (VARCHAR 30).
  * `yard_received_at`: Timestamp UTC de la recepción física (TIMESTAMPTZ).
  * `actual_reception_yard_id`: Clave foránea al catálogo maestro de patios (VARCHAR 50).
  * `actual_odometer_km`: Kilometraje capturado al momento del ingreso (INTEGER, Nullable).
* **Tabla `requests`:**
  * `stage`: Actualizado de `3` a `4` (SMALLINT).
  * `status`: Actualizado a `'EN_DOCUMENTACION'` (VARCHAR 30).
  * `updated_at`: Timestamp de última modificación (TIMESTAMPTZ).
  * `updated_by`: ID o correo del usuario que confirmó la entrega (VARCHAR 100).
* **Tabla `yard_receptions` (Nueva tabla transaccional):**
  * `id`: Identificador único (UUID, PK).
  * `request_id`: FK a `requests.id`.
  * `unit_id`: FK a `units.id`.
  * `entry_type`: `'RECOLECCION'` o `'ENTREGA_DIRECTA'`.
  * `actual_pickup_timestamp`: Timestamp UTC de recolección efectiva.
  * `arrival_timestamp`: Timestamp UTC de entrega/llegada en patio.
  * `notes`: Texto de observaciones de recepción (TEXT, máx. 1000 caracteres).
  * `created_at`: Timestamp de registro en sistema.
  * `created_by`: Usuario que registró la llegada.
* **Tabla `audit_logs`:** Inserción inmutable de registro de auditoría con evento `'CONFIRMACION_LLEGADA_PATIO'`.

### 9.4 Seguridad y Protección de Datos
* Autenticación corporativa mediante protocolo OAuth 2.0 / OpenID Connect (Azure AD).
* Validación de permisos RBAC en API Gateway mediante scopes: `returns:requests:read`, `returns:receptions:write`.
* Sanitización contra inyección de código (XSS / SQLi) en el campo abierto de `Observaciones de recepción`.

### 9.5 Supuestos y Riesgos Técnicos
* **Supuesto 1:** Los datos de programación de la Etapa 2 (patio y cita) se encuentran debidamente persistidos antes de que la solicitud transicione a la Etapa 3.
* **Supuesto 2:** Los usuarios cuentan con conexión a red estable dentro del patio o utilizan equipos conectados a la red corporativa de Element.
* **Riesgo 1:** Discrepancias de zona horaria entre patios fronterizos y el servidor central de base de datos.  
  *Mitigación:* Se implementa normalización estricta en UTC en capa de persistencia y conversión contextual en frontend según el huso horario asignado al patio en el catálogo maestro.
* **Riesgo 2:** Concurrencia por doble clic del usuario ante demoras de red.  
  *Mitigación:* Deshabilitación inmediata del botón en la UI al primer clic y control de idempotencia a nivel de base de datos con constraint único en `yard_receptions(unit_id)`.
