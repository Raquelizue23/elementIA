# Informe de Peer Review: Evaluación de Calidad de Análisis de Historia de Usuario

| Metadato | Detalle |
| :--- | :--- |
| **Proyecto** | PR-26057 MX Vehicles Returns Module (Remarketing Tool) |
| **Módulo** | Módulo de Devoluciones de Vehículos / Programación de Recolección y Notificaciones |
| **Artefacto Evaluado** | [US008_26057_MX_Returns Module_Enviar correo con la solicitud de recolección al proveedor (1).docx](c:/Element/elementIA/Entregables/US008_26057_MX_Returns%20Module_Enviar%20correo%20con%20la%20solicitud%20de%20recolecci%C3%B3n%20al%20proveedor%20(1).docx) |
| **Autor del Artefacto** | Guijarro, Gabriel |
| **Versión del Artefacto** | 1.0 (Fecha: 19 de noviembre de 2026) |
| **Fecha de Evaluación** | 19 de noviembre de 2026 |
| **Rol Evaluador** | Revisor de Análisis / User Story Analyst (Copilot SDK en VS Code) |
| **Marco de Referencia** | [SKILL.md / user-story-analyst](c:/Element/elementIA/.github/skills/user-story-analyst/SKILL.md), Plantilla Oficial [PEP1-UserStoryTemplate.md](c:/Element/elementIA/.github/skills/user-story-analyst/assets/PEP1-UserStoryTemplate.md), Criterios INVEST, Gherkin BDD, ISO/IEC 25010 |

---

## 1. Resumen Ejecutivo y Dictamen Global

### 1.1 Dictamen
**NO APROBADO / REQUIERE SUBSANACIÓN DE HUECOS FUNCIONALES, REESTRUCTURACIÓN Y REFINAMIENTO INTEGRAL ANTES DE PASE A DESARROLLO**

El documento analizado [US008_26057_MX_Returns Module_Enviar correo con la solicitud de recolección al proveedor (1).docx](c:/Element/elementIA/Entregables/US008_26057_MX_Returns%20Module_Enviar%20correo%20con%20la%20solicitud%20de%20recolecci%C3%B3n%20al%20proveedor%20(1).docx) formaliza la notificación automatizada por correo electrónico al proveedor de transporte/grúa al confirmarse o reprogramarse la recolección de un activo. Si bien el objetivo de negocio está correctamente identificado, **el documento presenta deficiencias metodológicas severas, inconsistencias arquitectónicas críticas entre el comportamiento síncrono y asíncrono, un hueco operativo de alto impacto financiero por riesgo de "falso flete" ante cambio de transportista, solapamiento masivo entre Reglas de Negocio y Criterios de Aceptación, abandono total de la sección técnica y maquetas de correo, y mutilación deliberada de secciones obligatorias de la plantilla oficial PEP1.**

---

### 1.2 Hallazgos Principales

1. **Riesgo Operativo y Financiero Crítico de "Falso Flete" (Gap Operativo Mayor en CA07)**:
   * Al reprogramar una recolección, el criterio `CA07` y la regla `RN06` consideran únicamente el caso donde se actualiza la fecha/horario o patio con el *mismo* proveedor.
   * **El gran vacío funcional:** Si el Agente de EOL reasigna la recolección al **Proveedor B** (tras haber estado asignada al **Proveedor A**), el sistema notifica al Proveedor B, pero **omite por completo enviar un correo de cancelación al Proveedor A**.
   * **Impacto:** El Proveedor A enviará la grúa al domicilio en la fecha original pactada. Al no encontrar el activo o disputarse el retiro, el transportista cobrará a Element el costo de **arrastre en falso / falso flete** y penalizaciones contractuales.

2. **Inconsistencia y Contradicción Arquitectónica Asíncrona vs. Síncrona (CA01 vs. CA04)**:
   * En `CA01`, el analista estipula que el correo se genera y envía *"de manera inmediata y asíncrona"*.
   * Sin embargo, en `CA04` instruye que ante un error de comunicación, *timeout* o indisponibilidad SMTP del servicio de correo, el sistema *"muestra en pantalla un mensaje informativo de advertencia: 'Recolección programada correctamente. Advertencia: No fue posible enviar la notificación por correo al proveedor. Se ha registrado el incidente para seguimiento operativo.'"*.
   * **Contradicción técnica insalvable:** Si el despacho es asíncrono (procesado en segundo plano por cola/worker), la respuesta HTTP de guardado en la interfaz concluye en milisegundos, mucho antes de que el worker intente la conexión SMTP o experimente un timeout (30–60 segundos). La UI no puede mostrar síncronamente una advertencia de fallo SMTP a menos que el servicio sea síncrono bloqueante (lo que degradaría el tiempo de respuesta del usuario). Se debe definir formalmente el patrón de desacoplamiento (Outbox pattern / Event Bus) y el mecanismo de notificación de estado en interfaz/bitácora.

3. **Inexistencia de Política de Reintentos Automáticos ante Fallos Transitorios**:
   * En la sección de *Fuera de Alcance*, el analista excluyó expresamente el *"Reintento manual de envío de correo"*.
   * A su vez, en las Reglas de Negocio y Criterios de Aceptación **no se especificó ninguna política de reintento automático** (Exponential Backoff, Dead-Letter Queue).
   * **Impacto:** Si ocurre una intermitencia de red de 2 segundos durante el envío, la solicitud se guarda, el correo falla una sola vez, se registra el fallo en bitácora y la notificación **queda muerta para siempre**. El transportista nunca recibe la orden de recolección y el vehículo queda varado indefinidamente sin retiro.

4. **Invasión y Fuga de Alcance en Tipo de Ingreso "Entrega Directa" (CA03)**:
   * El criterio `CA03` no solo busca excluir el envío de correo para "Entrega directa", sino que redefine la transición de estatus operativo (*"actualiza el estatus de la solicitud a 'Entrega a patio'"*) y especifica el toast (*"✓ Entrega programada correctamente"*), citando a `US006`.
   * Esto viola el principio de responsabilidad única de la historia (`INVEST - Independent`) y duplica lógica de negocio perteneciente a la historia de Entrega Directa (`US008_1` / `HU-PB-008_1`).

5. **Mutilación de la Plantilla PEP1 y Violación de Estándares de [SKILL.md](c:/Element/elementIA/.github/skills/user-story-analyst/SKILL.md)**:
   * **Roles Involucrados:** Se renombró la sección a *"Roles activos"*, se eliminó la tabla estructurada obligatoria y se omitió la columna de *Responsabilidad*, dejando una lista plana que además excluyó al rol fundamental: el **Sistema**.
   * **Descripción:** Se suprimió la narrativa de contexto funcional y dependencias, insertando únicamente la plantilla de historia pero sustituyendo el obligatorio `"Quiero"` por `"Necesito"`.
   * **Anexos No Autorizados:** Se creó una sección 10 no permitida por la plantilla PEP1 para alojar un falso requerimiento no funcional (`RNF01`), el cual no describe atributos de calidad ISO 25010 sino una nota de maquetación institucional.
   * **Aprobación Ficticia:** Se coloca a `Anton, Alfonso Etian` como aprobador, pero la fecha de aprobación está en blanco. Según [SKILL.md](c:/Element/elementIA/.github/skills/user-story-analyst/SKILL.md), debe declararse como *Pendiente*.

6. **Abandono Total de Diseños de Pantallas y Solución Técnica**:
   * **Diseño del Correo:** Siendo el correo electrónico el entregable tangible principal de esta historia, la tabla de diseños de pantalla tiene `"N/A"` en todos sus campos y conserva el texto genérico de aprobación intacto. No se adjunta wireframe, estructura de plantilla ni especificación visual del correo.
   * **Solución Técnica:** Se dejó únicamente el texto literal `[EnlaceAlDocumentoTécnico]`, omitiendo por completo las 6 subsecciones obligatorias de arquitectura, APIs, modelo de datos, seguridad, supuestos y riesgos.

7. **Duplicidad y Redundancia entre Reglas de Negocio y Criterios de Aceptación**:
   * `RN04` es una copia textual de la lista de campos de `CA02`.
   * `RN05` es una copia textual de los campos de bitácora de `CA05`.
   * `RN07` introduce el concepto de copia oculta o visible (CC) para el Agente de EOL, pero **no existe un solo criterio de aceptación en toda la historia que valide o pruebe este comportamiento**.

---

### 1.3 Cuadro de Mando de Calidad de Análisis

| Dimensión de Análisis | Calificación | Estado | Diagnóstico |
| :--- | :---: | :---: | :--- |
| **Adherencia a Plantilla Oficial PEP1** | 5.0 / 10 | 🔴 Crítico | Modificación de nombres de sección (Roles activos), eliminación de tablas obligatorias, creación de sección 10 (Anexos), placeholders vacíos en diseño y técnica. |
| **Criterios INVEST** | 5.5 / 10 | 🟠 Deficiente | Violación de Independencia por fuga de lógica de US006; No testeable con precisión debido a contradicción síncrona/asíncrona. |
| **Consistencia Lógica y Arquitectónica** | 3.5 / 10 | 🔴 Crítico | Contradicción frontal: asincronismo en CA01 vs. toast síncrono de timeout en CA04; ausencia de política de reintentos ante exclusión de reintento manual. |
| **Separación RN vs. Criterios de Aceptación** | 4.0 / 10 | 🔴 Crítico | Redundancia masiva en catálogos de datos (RN04/CA02, RN05/CA05); reglas huérfanas sin cobertura de pruebas (RN07). |
| **Claridad, Precisión y No Ambigüedad** | 4.5 / 10 | 🔴 Crítico | Omisión de Número Económico en cuerpo, datos de cliente incompletos (sin Razón Social), sin especificación de horarios de patios ni instrucciones en origen. |
| **Requerimientos No Funcionales (ISO 25010)** | 2.0 / 10 | 🔴 Crítico | Falso RNF en sección Anexos; omisión total de SLAs de entrega, cifrado TLS en tránsito, protección de datos personales (PII) e idempotencia. |
| **Cobertura de Casos de Borde y Excepción** | 3.0 / 10 | 🔴 Crítico | Omisión absoluta del escenario de cambio de transportista (falso flete), sin control de concurrencia y sin manejo de duplicidad por doble clic. |

---

## 2. Validación de Mejores Prácticas de Análisis y Cumplimiento de Plantilla

De acuerdo con el mandato de [SKILL.md](c:/Element/elementIA/.github/skills/user-story-analyst/SKILL.md), el uso de [PEP1-UserStoryTemplate.md](c:/Element/elementIA/.github/skills/user-story-analyst/assets/PEP1-UserStoryTemplate.md) es obligatorio y estricto. Se identificaron las siguientes desviaciones detalladas:

### 2.1 Desviaciones contra la Plantilla Oficial PEP1
1. **Control de Cambios:**
   * En la tabla de *Información General*, el campo `Aprobado por` consigna a `Anton, Alfonso Etian`, pero la `Fecha de aprobación` se encuentra vacía.
   * **Corrección requerida:** El campo debe consignar `Pendiente de aprobación` y la fecha como `Pendiente`.
2. **Historia de Usuario:**
   * El campo `Requisitos funcionales` consigna `"R05. Pickup scheduling"` en lugar de la nomenclatura estándar oficial del backlog consolidado: `CMP000-RF005`.
   * El campo `Nivel de impacto de negocio` consigna `"Muy alta"` (femenino singular) en lugar de `"Muy Alto"`.
   * Los campos `Estimación` y `Sprint #` se dejaron como `"Por definir"`.
3. **Descripción:**
   * La plantilla PEP1 exige una narrativa introductoria que explique el contexto operativo, dependencias y trazabilidad antes de la formulación ágil. El autor omitió toda la narrativa previa y saltó directamente a la terna ágil.
   * En la terna ágil, el autor redactó:
     > `Como Agente de EOL`  
     > `Necesito que el sistema envíe...`  
     > `Para notificar formalmente...`  
   * **Violación de sintaxis:** La plantilla PEP1 exige expresamente la estructura:
     > `**Como** [rol]`  
     > `**Quiero** [funcionalidad]`  
     > `**Para** [beneficio de negocio]`  
     El uso de `"Necesito"` degrada el estándar ágil.
4. **Roles Involucrados:**
   * Se cambió el título oficial de la sección a `"Roles activos"`.
   * Se eliminó la tabla estándar `| Rol | Responsabilidad |` y se reemplazó por dos viñetas sin descripción de funciones:
     * `Agente de EOL`
     * `Proveedor de Recolección`
   * Se omitió el rol del **Sistema**, indispensable en esta historia ya que es el componente que orquesta la persistencia, la llamada asíncrona a la API de correos y el registro en bitácora.
5. **Criterios de Aceptación:**
   * En `CA01`: Uso de primera persona no estándar en BDD: *"Entonces espero que de manera inmediata y asíncrona..."*. Debe redactarse en tercera persona: *"Entonces el sistema genera y envía..."*.
   * Inconsistencias de trazabilidad cruzada: Cita a `US007` para programación, a `US006` para entrega directa y a `US007_1` para reprogramación, lo que genera confusión dado que en el backlog definitivo la calendarización corresponde a la fila ID 07/08 y esta historia es la US008.
6. **Diseños de Pantallas (To Be):**
   * Se colocó `"N/A"` en todos los tipos de mockups.
   * No se incluye la maqueta visual ni el diseño HTML responsive del correo de recolección.
   * Se mantuvo intacto el texto de marcador de posición: *"Nombre y rol de los interesados que revisaron y aprobaron el diseño final."*.
7. **Documento de Solución Técnica:**
   * Se conservó únicamente el placeholder literal `[EnlaceAlDocumentoTécnico]`.
   * Se eliminaron las 6 subsecciones mandatorias de la plantilla PEP1: *Arquitectura, APIs e Integraciones, Modelo de Datos, Seguridad, Supuestos y Riesgos*.
8. **Inclusión de Sección No Autorizada ("Anexos"):**
   * El autor añadió una sección 10 no prevista en la plantilla oficial para colocar un único requerimiento `RNF01`, el cual además está mal categorizado como no funcional.

---

### 2.2 Evaluación de Criterios INVEST

| Criterio | Diagnóstico | Calificación | Justificación |
| :--- | :--- | :---: | :--- |
| **Independent (Independiente)** | **NO CUMPLE** | 🔴 Crítico | En `CA03`, la historia invade el comportamiento funcional de la solicitud con entrega directa al declarar que actualiza el estatus a "Entrega a patio" y emite el toast de US006. Debe limitarse exclusivamente a su responsabilidad: no disparar correos para entregas directas. |
| **Negotiable (Negociable)** | **PARCIAL** | 🟡 Regular | Fija rígidamente textos de error y advertencias en pantalla que no contemplan la arquitectura asíncrona del microservicio de notificaciones. |
| **Valuable (Valiosa)** | **CUMPLE** | 🟢 Adecuado | Proporciona alto valor de negocio al automatizar la coordinación logística con grúas y transportistas, reduciendo llamadas manuales y tiempos muertos. |
| **Estimable (Estimable)** | **NO CUMPLE** | 🔴 Crítico | La contradicción entre el despacho asíncrono y la captura síncrona de errores SMTP en la UI impide al equipo técnico estimar con certeza la arquitectura de integración y el esfuerzo de frontend/backend. |
| **Small (Pequeña)** | **CUMPLE** | 🟢 Adecuado | Su alcance se enfoca en la generación, envío y bitacorado de una notificación transaccional única. |
| **Testable (Testeable)** | **NO CUMPLE** | 🔴 Crítico | Criterios como CA04 no son testeables en un entorno asíncrono real; además, la regla de negocio RN07 (envío de copia CC) carece de criterio de aceptación verificable por QA. |

---

## 3. Identificación de Huecos Funcionales Críticos (Functional Gaps)

Se identificaron **10 huecos funcionales mayores** que ponen en riesgo la operación logística, la integridad de los datos y la viabilidad técnica del desarrollo:

```
+-----------------------------------------------------------------------------------------------------------------------------+
|                                         MATRIZ DE HUECOS FUNCIONALES (GAPS) - US008                                         |
+----+---------------------------------------------------+--------------------+-----------------------------------------------+
| ID | Hueco Funcional (Gap)                             | Nivel de Severidad | Impacto Operativo / Técnico                   |
+----+---------------------------------------------------+--------------------+-----------------------------------------------+
| G01| Contradicción Síncrona vs. Asíncrona (CA01 vs CA04)| 🔴 Bloqueante      | Inviabilidad técnica en arquitectura frontend |
| G02| Omisión de Cancelación por Cambio de Proveedor    | 🔴 Crítico         | Riesgo financiero severo por falso flete grúa |
| G03| Ausencia de Política de Reintentos Automáticos    | 🔴 Crítico         | Pérdida irrecuperable de notificaciones SMTP  |
| G04| Omisión de Número Económico en Cuerpo del Correo  | 🟠 Alto            | Proveedor no puede identificar la unidad flota|
| G05| Falta de Horarios de Patio e Instrucciones Acceso | 🟠 Alto            | Grúa varada fuera de horario de patio destino |
| G06| Fuga de Alcance en Entrega Directa (CA03)         | 🟡 Medio           | Contaminación de responsabilidades entre HUs  |
| G07| Detección Tardía de Proveedor sin Correo (CA06)   | 🟠 Alto            | Cita confirmada sin mecanismo alterno de aviso|
| G08| Inexistencia de Plantilla / Maqueta de Correo     | 🟠 Alto            | Desarrollador inventará el diseño y maquetado |
| G09| Carencia de Idempotencia y Control Doble Clic     | 🟠 Alto            | Despacho de correos duplicados al transportista|
| G10| Regla RN07 Huérfana sin Criterio BDD ni Remitente | 🟡 Medio           | Funcionalidad en el limbo sin pruebas de QA   |
+----+---------------------------------------------------+--------------------+-----------------------------------------------+
```

### Detalle de cada Hueco Funcional:

#### Gap G01: Contradicción Arquitectónica Asíncrona vs. Síncrona (CA01 vs. CA04)
* **Defecto:** `CA01` estipula envío asíncrono. `CA04` exige que si el servicio de correo responde con error de comunicación, timeout o SMTP caído, la pantalla muestre de inmediato un mensaje de advertencia.
* **Por qué falla:** En una arquitectura web desacoplada moderna, la acción del usuario en el botón "Programar recolección" guarda en base de datos la solicitud y coloca un mensaje en la cola/outbox. La API responde inmediatamente `200 OK` al frontend. El envío del correo ocurre segundos después en background. Si el SMTP tarda 30 segundos en dar timeout, la pantalla ya se cerró o avanzó. No hay forma de mostrar ese toast síncronamente salvo que se haga una llamada síncrona bloqueante, lo cual congelaría la interfaz del usuario.

#### Gap G02: Omisión de Notificación de Cancelación por Cambio de Transportista (Riesgo Falso Flete)
* **Defecto:** `CA07` y `RN06` contemplan la reprogramación pero asumen implícitamente que el proveedor sigue siendo el mismo. No contemplan el caso donde el Agente de EOL cambia al proveedor (ej. de "Transportes del Norte" a "Grúas Monterrey").
* **Por qué falla:** El nuevo proveedor recibe el correo de programación, pero el proveedor anterior **nunca es notificado de que el servicio le fue revocado**. El proveedor original enviará su unidad al punto de recolección en la fecha pactada originalmente, provocando reclamos y cobro de flete en falso a Element Fleet Management.

#### Gap G03: Ausencia de Política de Reintentos Automáticos ante Fallos Transitorios
* **Defecto:** Se descarta el reintento manual en *Fuera de Alcance*, pero no se define reintento automático alguno.
* **Por qué falla:** Los servidores SMTP y servicios de correo transaccional (ej. SendGrid, Exchange, AWS SES) experimentan microcortes de red. Un fallo transitorio marcará la solicitud con error y la notificación se perderá definitivamente. Se requiere un mecanismo de reintento automático (ej. 3 intentos a los 2, 5 y 15 minutos).

#### Gap G04: Omisión de Número Económico / Unidad en la Especificación del Cuerpo (CA02)
* **Defecto:** En `CA02`, la lista de datos del vehículo incluye VIN, Marca, Submarca/Modelo, Año, Placas y Kilometraje, pero **omite el Número Económico / Número de Unidad**.
* **Por qué falla:** En flotas corporativas mexicanas, los operadores en patio, clientes y talleres identifican los vehículos por el número económico visible en la carrocería o inventario (ej. "Unidad 4052"), y rara vez por el VIN completo en una primera inspección visual. Aunque se menciona en el Asunto, no aparece en la tabla mandatoria del cuerpo.

#### Gap G05: Ausencia de Horarios de Recepción de Patios Destino y Protocolo de Acceso en Origen
* **Defecto:** `CA02` solicita dirección y responsable del patio destino, pero omite la ventana de operación del patio. Asimismo, para el origen omite instrucciones especiales de acceso (ej. requerimiento de EPP, caseta de vigilancia, cita previa).
* **Por qué falla:** Si la recolección se realiza a las 16:30 hrs y el traslado toma 1 hora, la grúa arribará al patio destino a las 17:30 hrs. Si el patio cierra a las 17:00 hrs, la grúa quedará varada afuera con el vehículo cargado, generando costos adicionales de custodia y pernocta.

#### Gap G06: Invasión de Responsabilidades Operativas en Entrega Directa (CA03)
* **Defecto:** `CA03` dicta transiciones de estatus operativo (`"actualiza el estatus a 'Entrega a patio'"`) y textos de toast para solicitudes con Entrega Directa.
* **Por qué falla:** La historia de usuario US008 tiene como objetivo único notificar al proveedor de recolección. Modificar el estatus de la solicitud para entrega directa es responsabilidad exclusiva de la historia de programación de entrega directa (`US008_1` / `HU-PB-008_1`).

#### Gap G07: Detección Tardía de Proveedor sin Correo Electrónico (CA06)
* **Defecto:** Si el proveedor no tiene correo o es inválido, el sistema guarda la programación y luego avisa con un mensaje de advertencia que el correo no se envió.
* **Por qué falla:** La validación de correo del proveedor debe ser preventiva en la historia de calendarización (`US008_Calendarizar`), o bien en esta historia debe definirse con claridad qué acción correctiva puede tomar el agente (ej. notificar al equipo de Catálogos o requerir confirmación telefónica de contingencia).

#### Gap G08: Inexistencia de Maqueta / Plantilla Estructurada del Correo Electrónico
* **Defecto:** Se declaró `"N/A"` en la sección de Diseños de Pantalla.
* **Por qué falla:** Un correo transaccional B2B requiere una maqueta visual aprobada: logotipo oficial de Element Fleet Management, tipografía institucional, tabla de datos con estilo corporativo, banners de color diferenciados (Azul para Programación Nueva, Naranja/Ámbar para Reprogramación, Rojo para Cancelación) y leyenda legal de confidencialidad.

#### Gap G09: Carencia de Idempotencia y Manejo de Envíos Duplicados
* **Defecto:** No se contempla el control de idempotencia ante doble clic del usuario en el botón de confirmación o fallos de red en el cliente.
* **Por qué falla:** El proveedor puede recibir 2 o 3 correos idénticos para el mismo folio en cuestión de segundos, generando confusión e incertidumbre operativa sobre si son múltiples unidades o un duplicado.

#### Gap G10: Regla de Copia Oculta/Visible (CC) Huérfana y Falta de Remitente Oficial (RN07)
* **Defecto:** La regla `RN07` estipula el envío opcional de copia al Agente de EOL, pero ningún criterio de aceptación define el comportamiento ni se especifica la cuenta de correo remitente institucional (ej. `no-reply-remarketing@elementfleet.com`).

---

## 4. Análisis de Ambigüedades e Inconsistencias

1. **Inconsistencia en la Numeración de Historias Predecesoras y Sucesoras**:
   * En `CA01` se cita: *"como se describe en la historia de usuario US007"*.
   * En `CA03` se cita: *"como se describe en la historia de usuario US006"*.
   * En `CA07` se cita: *"como se describe en la historia de usuario US007_1"*.
   * **Diagnóstico:** Existe un desfase con la nomenclatura del Backlog Definitivo oficial ([Backlog definitivo Remarketing 03112026 (1).xlsx](c:/Element/elementIA/Insumos/Backlog%20definitivo%20Remarketing%2003112026%20(1).xlsx)), donde la historia ID 08 corresponde a la notificación y la ID 07/08 a la calendarización. Se debe homologar la trazabilidad cruzada.

2. **Incompletitud en los Datos del Cliente**:
   * En `CA02` se lista: *"Grupo económico del cliente. ID de Flota"*.
   * **Ambigüedad:** Se omite la **Razón Social** del cliente y el **Nombre Comercial**. El transportista no puede identificarse en la caseta de una empresa diciendo "Vengo por la unidad del ID de Flota 1024"; requiere la Razón Social exacta para que le permitan el ingreso.

3. **Manejo Indefinido del Campo "Daños Declarados / Observaciones"**:
   * ¿Qué ocurre si la solicitud no tiene daños registrados? Si el campo es nulo, ¿se omite la sección o se imprime textualmente *"Sin daños declarados al momento de la solicitud"*? Debe quedar explícito para evitar campos en blanco o valores `"null"` en la plantilla.

4. **Uso de Formatos de Fecha y Huso Horario**:
   * Se menciona fecha en formato `DD/MM/AAAA` y horario `8:00 a 10:00 am`, pero se omite especificar la zona horaria de referencia (Tiempo del Centro de México / CST - UTC-6) o si se expresa en la hora local del punto de recolección (clave para estados como Baja California, Sonora, Sinaloa o Quintana Roo).

---

## 5. Evaluación y Mejora de Reglas de Negocio (RN)

### 5.1 Diagnóstico de las Reglas Actuales del Documento

| ID Actual | Nombre Actual | Diagnóstico y Deficiencia | Acción Recomendada |
| :---: | :--- | :--- | :--- |
| **RN01** | Disparador exclusivo por confirmación de recolección | Redundante con CA01 y CA03; mezcla dos etapas operativas sin rigor técnico. | Reestructurar como directriz de dominio clara sobre eventos disparadores válidos. |
| **RN02** | Dirección de correo válida desde catálogo maestro | Correcta en intención, pero incompleta: no define qué ocurre si hay múltiples correos (separados por coma/punto y coma). | Ampliar para soportar buzones corporativos múltiples (máximo 3). |
| **RN03** | No bloqueo de la operación por fallo de notificación | Adecuada como directriz de resiliencia operativa. | Conservar y reforzar con política de desacoplamiento de transacciones. |
| **RN04** | Integridad de datos mínimos en la notificación | Redundancia total con CA02. Una regla de negocio no debe ser un volcado de atributos de presentación. | Reemplazar por regla de validación de integridad previa al encolamiento. |
| **RN05** | Trazabilidad y auditoría obligatoria en bitácora | Redundancia total con CA05. | Reestructurar como política de inalterabilidad y retención de eventos de auditoría. |
| **RN06** | Notificación diferenciada por reprogramación | Incompleta: no aborda el escenario crítico de cancelación por cambio de proveedor. | Sustituir y desglosar en regla de reprogramación y regla de cancelación preventiva. |
| **RN07** | Destinatarios en copia (CC) operativos | Regla huérfana: ambigua ("opcionalmente, y sujeto a configuración...") y sin criterio de aceptación. | Formalizar como regla de configuración de copia institucional y vincular a CA. |

---

### 5.2 Catálogo Propuesto de Reglas de Negocio Mejoradas

A continuación se presenta el set completo de Reglas de Negocio reestructuradas, eliminando duplicidades y cubriendo los vacíos de dominio:

| ID Regla | Nombre de la Regla | Descripción |
| :--- | :--- | :--- |
| **RN01** | **Disparador Transaccional de Notificación** | La generación y despacho del correo electrónico se detonará de manera automática y desacoplada única y exclusivamente ante dos eventos confirmados: <br>1. *Programación Exitosa Inicial:* Solicitud con tipo de ingreso "Recolección" en Etapa 2 ("Programación") que persiste por primera vez transportista, patio, fecha y ventana horaria.<br>2. *Reprogramación Confirmada:* Solicitud en Etapa 2 o Etapa 3 que modifica cualquiera de los cuatro parámetros logísticos antes del registro de llegada a patio.<br>Las solicitudes con tipo de ingreso "Entrega directa" están estrictamente excluidas de este proceso. |
| **RN02** | **Desacoplamiento y Resiliencia Transaccional (No Bloqueo)** | El proceso de notificación no condicionará ni revertirá la persistencia de la programación operativa del activo. La confirmación de la recolección en base de datos y su avance de estatus se considerarán exitosos de forma autónoma. Los fallos en el servicio de correo, caídas de red o demoras SMTP se aislarán mediante un mecanismo de cola/outbox asíncrono para su posterior resolución. |
| **RN03** | **Política de Reintentos Automáticos y Cola de Errores (Dead-Letter)** | Todo mensaje encolado que experimente fallo de conexión, timeout o indisponibilidad del servicio de correo contará con una política de reintento automático de hasta **tres (3) intentos adicionales** con retroceso exponencial (a los 2, 5 y 15 minutos). Si tras el tercer reintento el fallo persiste, el mensaje pasará al estado "Error Definitivo" en la bitácora para atención operativa. |
| **RN04** | **Prevención de Falso Flete por Reasignación de Transportista** | Si una reprogramación implica un cambio de proveedor logístico (de Proveedor Anterior A a Nuevo Proveedor B), el sistema ejecutará obligatoriamente dos acciones de notificación independientes:<br>1. Envío de **Notificación de Cancelación de Servicio** al Proveedor A, identificando claramente en el asunto y cuerpo que la asignación original ha sido revocada.<br>2. Envío de **Nueva Solicitud de Recolección** al Proveedor B con los nuevos datos logísticos. |
| **RN05** | **Identidad del Remitente y Buzones Institucionales** | Toda comunicación electrónica generada por el módulo se despachará desde la cuenta de servicio institucional oficial `notificaciones-remarketing@elementfleet.com` con el nombre para mostrar *"Element Fleet Management - Remarketing"*. Se prohíbe el uso de buzones personales de ejecutivos como remitente principal. |
| **RN06** | **Resolución y Formato de Cuentas Destinatarias (To / CC)** | La dirección destinataria principal (`To`) se obtendrá del registro vigente del proveedor en el Catálogo de Proveedores. Si el catálogo contiene múltiples cuentas válidas separadas por coma o punto y coma, se enviará a todas ellas. Si el parámetro global de sistema `NOTIF_REMARKETING_CC_AGENT` está activo (`TRUE`), el sistema incluirá automáticamente en copia (`CC`) la cuenta de correo institucional del Agente de EOL autenticado. |
| **RN07** | **Inmutabilidad de Auditoría en Bitácora** | Todo evento de despacho (encolado, envío exitoso, reintento, error transitorio y error definitivo) se registrará de forma inmediata e inmutable en la bitácora transaccional de la solicitud, asociando folio, marca temporal del servidor (ISO-8601), destinatarios, identificador de mensaje del proveedor SMTP y detalle del error si aplica. |
| **RN08** | **Idempotencia de Notificaciones** | Cada solicitud de recolección generará una clave de idempotencia compuesta por `{ID_Solicitud}_{ID_Proveedor}_{FechaProgramada}_{Timestamp}` para garantizar que reintentos de red o pulsaciones múltiples en la interfaz no despachen correos duplicados al transportista. |
| **RN09** | **Integridad de Datos Logísticos Mandatorios** | No se despachará ningún correo si la solicitud carece de los datos obligatorios de retiro (dirección completa, contacto en sitio, teléfono, patio de destino con horario de recepción y datos de la unidad: VIN y Número Económico). Si falta algún dato mandatorio, el sistema encolará el evento con estado de advertencia técnica y registrará la omisión en la bitácora. |
| **RN10** | **Protección de Datos y Confidencialidad Comercial** | El contenido del correo se limitará estrictamente a los datos operativos y logísticos de retiro. Queda prohibida la inclusión de valores comerciales, costos de flete, tarifas pactadas, penalizaciones o datos financieros del contrato del cliente. |

---

## 6. Evaluación y Mejora de Criterios de Aceptación (CA)

### 6.1 Diagnóstico de los Criterios Actuales

| CA Actual | Título Actual | Diagnóstico y Fallas BDD | Mejora Requerida |
| :---: | :--- | :--- | :--- |
| **CA01** | Envío automático de correo al confirmar la programación | Uso de 1ra persona ("espero que"); mezcla persistencia de UI con despacho en background. | Redactar en 3ra persona neutra; separar la confirmación en pantalla del encolamiento asíncrono. |
| **CA02** | Estructura y datos requeridos en el contenido del correo | Omite Número Económico en tabla de vehículo; datos de cliente incompletos (sin Razón Social); sin horarios de patio. | Completar matriz exhaustiva de datos mandatorios por bloque temático. |
| **CA03** | Exclusión de envío para solicitudes con tipo de ingreso "Entrega directa" | Violación de INVEST: actualiza estatus operativo de US006 dentro de US008. | Acotar estrictamente a la validación de no generación de correo para entrega directa. |
| **CA04** | Manejo de falla en el servicio de correo | Contradicción técnica: exige alertar en UI síncrona fallos de SMTP asíncronos. | Redefinir: la UI confirma el guardado; el estado de notificación se refleja en el panel de detalle/bitácora. |
| **CA05** | Registro de auditoría y trazabilidad del envío en bitácora | Buena base pero incompleta (falta ID de mensaje SMTP y clave de idempotencia). | Robustecer campos de auditoría técnica y trazabilidad de entrega. |
| **CA06** | Validación de proveedor sin dirección de correo registrada | La advertencia en pantalla post-guardado es ambigua sobre qué debe hacer el agente. | Definir advertencia clara en UI y registro de excepción operativa en bitácora. |
| **CA07** | Reenvío de correo ante reprogramación de la recolección | **Hueco crítico:** No contempla cancelación al proveedor saliente si hubo cambio de carrier. | Desdoblar en dos criterios o incluir la lógica de cancelación explícita al proveedor sustituido. |

---

### 6.2 Propuesta de Criterios de Aceptación BDD / Gherkin Estandarizados

A continuación se presentan los Criterios de Aceptación BDD (Dado que / Cuando / Entonces), redactados rigurosamente en tercera persona neutra, verificables y alineados a la arquitectura real del sistema:

---

#### ## CA01 – Encolamiento automático de notificación al confirmar la programación de recolección
**Dado que** el Agente de EOL se encuentra en el detalle de una solicitud activa con tipo de ingreso "Recolección" en la Etapa 2 ("Programación")  
**Y** ha seleccionado un proveedor de recolección válido, un patio destino, una fecha y una ventana de horario  
**Cuando** el Agente de EOL hace clic en el botón "Programar recolección"  
**Entonces** el sistema persiste en base de datos la fecha, ventana horaria, proveedor y patio de destino de la unidad  
**Y** muestra en pantalla la notificación toast: `"✓ Recolección programada correctamente"`  
**Y** encola de forma asíncrona un evento de notificación de tipo `"PROGRAMACION_NUEVA"` dirigido al proveedor seleccionado con clave de idempotencia única [RN01] [RN02] [RN08].

---

#### ## CA02 – Estructura y contenido mandatorio de la notificación por correo electrónico
**Dado que** el servicio de notificaciones procesa un evento de tipo `"PROGRAMACION_NUEVA"`  
**Cuando** genera el contenido a partir de la plantilla HTML oficial de Element Remarketing  
**Entonces** el correo generado contiene obligatoriamente la siguiente estructura y datos [RN05] [RN06] [RN09] [RN10]:
1. **Remitente:** `Element Fleet Management - Remarketing <notificaciones-remarketing@elementfleet.com>`
2. **Destinatario (To):** Correo(s) electrónico(s) activo(s) del proveedor en catálogo maestro.
3. **Copia (CC):** Correo institucional del Agente de EOL autenticado (si el parámetro `NOTIF_REMARKETING_CC_AGENT` está activo).
4. **Asunto (Subject):**  
   `[Remarketing Element] Solicitud de Recolección - Folio: {ID_Solicitud} - Eco: {Numero_Economico} - VIN: {VIN_Ultimos_8}`
5. **Cuerpo del Correo (Estructurado en Bloques):**
   * **Bloque 1: Cédula de la Solicitud y Cliente**
     * Folio de la Solicitud (ej. R000000150).
     * Razón Social del Cliente y Nombre Comercial.
     * ID de Flota y Grupo Económico.
   * **Bloque 2: Identificación del Vehículo a Recolectar**
     * Número Económico / Unidad.
     * VIN (17 caracteres completos).
     * Placas y Entidad Emisora / Tipo de Placa (Estatal / Federal).
     * Marca, Submarca/Modelo, Año y Color.
     * Kilometraje registrado en la solicitud.
     * Daños declarados / Observaciones físicas (si no existen, mostrar: *"Sin daños declarados"*).
   * **Bloque 3: Datos de la Cita de Retiro (Origen)**
     * Fecha programada de recolección (formato DD/MM/AAAA) y Huso Horario aplicable.
     * Ventana de horario programada (ej. 08:00 a 10:00 hrs).
     * Dirección completa de retiro: Calle, Número exterior/interior, Colonia, C.P., Municipio/Alcaldía y Estado.
     * Referencias de ubicación e instrucciones de acceso (ej. Caseta de vigilancia, portón lateral).
     * Contacto en sitio: Nombre del responsable de entrega, Teléfono móvil y Correo electrónico.
   * **Bloque 4: Datos del Patio de Recepción (Destino)**
     * Nombre oficial del Patio Element (ej. Patio Element Apodaca).
     * Dirección completa del patio destino.
     * Horario de atención y recepción de unidades en patio (ej. Lunes a Viernes de 08:30 a 17:30 hrs).
     * Contacto en patio: Nombre del responsable y Teléfono directo.
   * **Bloque 5: Requisitos Operativos y Documentales**
     * Recordatorio formal de entrega de llaves, tarjeta de circulación, comprobante de inventario y baja de placas si aplica.

---

#### ## CA03 – Exclusión estricta de notificaciones para solicitudes con "Entrega directa"
**Dado que** la solicitud en proceso tiene configurado el tipo de ingreso como "Entrega directa"  
**Cuando** el Agente de EOL confirma la programación del patio y fecha de llegada en la Etapa de Programación  
**Entonces** el sistema no genera, no encola ni despacha ningún correo electrónico a proveedores de transporte o grúas [RN01]  
**Y** continúa con el flujo operativo normal de entrega directa sin crear registros de notificación en bitácora.

---

#### ## CA04 – Resiliencia, política de reintentos y trazabilidad ante fallo del servicio de correo
**Dado que** el servicio en segundo plano procesa la orden de envío de correo hacia el proveedor  
**Cuando** el servidor SMTP o API de mensajería responde con error de conexión, tiempo de espera agotado (timeout) o código de error HTTP 5xx  
**Entonces** el sistema no revierte ni bloquea la programación previamente persistida en base de datos [RN02]  
**Y** reintenta automáticamente el envío hasta un máximo de tres (3) intentos programados a los 2, 5 y 15 minutos [RN03]  
**Y** registra cada intento en la bitácora de la solicitud con estatus `"Reintento programado"`, código de excepción técnica y marca de tiempo  
**Y** si tras el tercer reintento el fallo persiste, actualiza el estado de la notificación a `"Error de envío definitivo"` y expone una alerta visual en la sección de seguimiento de la solicitud: `"Pendiente de notificación por correo (Fallo de servicio SMTP)"`.

---

#### ## CA05 – Registro exhaustivo de auditoría y trazabilidad en bitácora
**Dado que** se procesa un evento de notificación (sea exitoso, reintento o fallido)  
**Cuando** concluye la transacción del componente de notificaciones  
**Entonces** el sistema inserta de forma inmutable un registro en la bitácora de auditoría de la solicitud con los siguientes atributos [RN07]:
1. ID / Folio de la Solicitud.
2. Tipo de evento: `"Notificación de recolección a proveedor"`.
3. Modalidad: `"Envío inicial"`, `"Reprogramación"`, `"Cancelación de servicio"` o `"Reintento automático"`.
4. Destinatario principal (`To`) y cuentas en copia (`CC`).
5. Fecha y hora exacta de ejecución (timestamp ISO-8601 del servidor).
6. Usuario responsable que detonó la acción en interfaz (o `"SISTEMA"` para reintentos).
7. Estatus resultante: `"Enviado exitosamente"`, `"Reintento en curso"` o `"Error de envío definitivo"`.
8. Message-ID retornado por el servicio de correo y código de respuesta HTTP/SMTP.
9. Detalle del error o traza de excepción (únicamente en caso de fallo).

---

#### ## CA06 – Validación preventiva ante proveedor sin correo electrónico en catálogo
**Dado que** el Agente de EOL confirma la programación seleccionando un proveedor  
**Y** el catálogo de proveedores no cuenta con dirección de correo registrada para dicho proveedor o su formato no cumple con RFC 5322  
**Cuando** el sistema evalúa la orden de notificación  
**Entonces** el sistema no realiza llamadas salientes al servidor de correos  
**Y** marca el registro de notificación en bitácora con estatus `"Excepción: Proveedor sin correo configurado en catálogo"` [RN09]  
**Y** muestra en pantalla un mensaje modal/toast de advertencia:  
`"Recolección guardada. Advertencia: El proveedor seleccionado no tiene correo electrónico registrado en el catálogo maestro. Notifique la orden de servicio manualmente."`

---

#### ## CA07 – Reprogramación con el mismo transportista
**Dado que** una solicitud de recolección cuenta con fecha y horario confirmados previamente y correo enviado  
**Y** el Agente de EOL actualiza la fecha, ventana horaria o patio destino manteniendo al mismo proveedor logístico  
**Cuando** el Agente de EOL confirma la actualización en la interfaz  
**Entonces** el sistema actualiza los datos de la cita en base de datos  
**Y** encola un nuevo correo electrónico al proveedor con el asunto:  
`[Remarketing Element] REPROGRAMACIÓN: Solicitud de Recolección - Folio: {ID_Solicitud} - Eco: {Numero_Economico} - VIN: {VIN_Ultimos_8}`  
**Y** en el cuerpo del correo resalta visualmente mediante un bloque destacado en color ámbar/naranja los campos modificados (ej. Fecha anterior vs. Nueva Fecha) [RN01].

---

#### ## CA08 – Mitigación de Falso Flete: Notificación de Cancelación y Nueva Asignación por cambio de transportista
**Dado que** una solicitud contaba con el **Proveedor A** asignado y notificación enviada previamente  
**Y** el Agente de EOL edita la programación reasignando la orden al **Proveedor B**  
**Cuando** el Agente de EOL confirma la nueva asignación en la interfaz  
**Entonces** el sistema genera y despacha **dos notificaciones independientes** [RN04]:
1. **Correo al Proveedor A (Cancelación Preventiva):**
   * **Asunto:** `[Remarketing Element] CANCELACIÓN DE ASIGNACIÓN: Solicitud de Recolección - Folio: {ID_Solicitud} - Eco: {Numero_Economico}`
   * **Cuerpo:** Notifica formalmente que el servicio asignado para la fecha y ubicación previas ha sido cancelado en el sistema y desasignado de su empresa, liberándolo del retiro del activo.
2. **Correo al Proveedor B (Nueva Asignación):**
   * **Asunto:** `[Remarketing Element] Solicitud de Recolección - Folio: {ID_Solicitud} - Eco: {Numero_Economico} - VIN: {VIN_Ultimos_8}`
   * **Cuerpo:** Cédula completa con los datos de recolección y entrega conforme a CA02.  
**Y** registra ambos eventos (cancelación al proveedor anterior y asignación al nuevo proveedor) en la bitácora de la solicitud.

---

## 7. Propuesta de Solución Integral y Reestructuración de la Historia (HU To-Be)

A continuación se presenta la versión íntegra, refinada y reestructurada de la Historia de Usuario bajo la plantilla obligatoria [PEP1-UserStoryTemplate.md](c:/Element/elementIA/.github/skills/user-story-analyst/assets/PEP1-UserStoryTemplate.md), subsanando todos los huecos funcionales y lista para implementación técnica:

```markdown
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
| Autor                | user-story-analyst (Revisión técnica y funcional) |
| Versión             | 2.0 (Refinada y completa) |
| Fecha de Versión    | 2026-11-19 |
| Aprobado por         | Pendiente de aprobación |
| Fecha de Aprobación | Pendiente |

## Historial de Cambios

| Versión | Motivo del Cambio | Realizado por | Fecha |
| -------- | ----------------- | ------------- | ----- |
| 1.0 | Creación inicial de la historia de usuario en formato Word | Guijarro, Gabriel | 2026-11-19 |
| 2.0 | Refinamiento integral derivado de Peer Review: adhesión estricta a plantilla PEP1, eliminación de contradicción asíncrona vs. síncrona en CA01/CA04, inclusión de CA08 para mitigar falso flete por cambio de transportista, desglose exhaustivo de datos de correo en CA02, política de reintentos (RN03/CA04), adición de especificación de arquitectura y eliminación de sección no estándar de Anexos. | user-story-analyst | 2026-11-19 |

---

# Historia de Usuario

| Campo                       | Valor |
| --------------------------- | ----- |
| Enlace Jira/Azure DevOps    | Pendiente |
| Resumen                     | Envío automático y desacoplado de notificación por correo electrónico al proveedor de transporte/grúa al confirmarse, reprogramarse o reasignarse la recolección de una unidad. |
| Título de la Historia      | US008_26057_MX_Returns Module_Enviar correo con la solicitud de recolección al proveedor |
| Requerimiento Funcional     | CMP000-RF005 (R05 - Pickup scheduling and email notifications) |
| Estimación                 | 8 Story Points (Talla: M) |
| Sprint                      | Por definir |
| Nivel de Impacto de Negocio | Muy Alto |

---

# Descripción

En el flujo operativo del Módulo de Devoluciones (Returns Module) de Remarketing Tool, una vez evaluada la solicitud de devolución con tipo de ingreso "Recolección" en la Etapa 2 ("Programación"), el Agente de EOL o Ejecutivo de Element asigna o confirma los parámetros logísticos: transportista/proveedor de grúa, patio destino, fecha de recolección y ventana horaria.

Al confirmar la programación en la interfaz de usuario, el sistema persiste la cita operativa y dispara de forma asíncrona y desacoplada el armado y despacho de un correo electrónico institucional al buzón registrado del proveedor. Este correo contiene la cédula completa de recolección: folio de solicitud, VIN, número económico/unidad, datos de razón social del cliente, patio destino con horario de recepción y responsable, fecha y ventana de atención, así como ubicación exacta y datos de contacto de entrega en origen.

Asimismo, la historia contempla la mitigación preventiva del "falso flete" mediante notificación de cancelación al proveedor previo en caso de reasignación de transportista, la gestión de reintentos automáticos ante caídas transitorias de SMTP y el registro inmutable de auditoría en la bitácora transaccional de la solicitud.

**Dependencias:**
- Predecesoras: US003/US004 (Registro de solicitud), US007 (Confirmación de transportista y patio), US008_Calendarizar (Calendarización de fecha y ventana horaria).
- Integración: Catálogo maestro de proveedores y patios de Element Fleet Management.
- Servicio Transversal: Servicio corporativo de notificaciones (`API.ELEMENT.Notificaciones` / servidor SMTP corporativo).

## Historia

**Como** Agente de EOL

**Quiero** que el sistema envíe automáticamente un correo electrónico con los datos de la solicitud de recolección al proveedor asignado cuando la programación de recolección sea confirmada, actualizada o reasignada

**Para** notificar formalmente y de manera oportuna al transportista para que coordine el retiro físico de la unidad hacia el patio correspondiente, evitando fletes en falso y asegurando la trazabilidad operativa y legal del servicio.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL / Ejecutivo Element | Confirma o actualiza la programación de la recolección en la pantalla de detalle de la solicitud y consulta el estado de la notificación en la bitácora de seguimiento. |
| Proveedor de Recolección (Transportista / Grúa) | Recibe la notificación electrónica formal con la cédula del servicio logístico para ejecutar la recolección o acatar la cancelación en caso de reasignación. |
| Sistema (Returns Module / Microservicio de Notificaciones) | Captura el evento de confirmación, valida datos mínimos, encola la notificación, resuelve direcciones del catálogo, aplica idempotencia y reintentos, invoca el servicio de correo y audita el resultado en bitácora. |

---

# Criterios de Aceptación

## CA01 – Encolamiento automático de notificación al confirmar la programación de recolección
**Dado que** el Agente de EOL se encuentra en el detalle de una solicitud activa con tipo de ingreso "Recolección" en la Etapa 2 ("Programación")  
**Y** ha seleccionado un proveedor de recolección válido, un patio destino, una fecha y una ventana de horario  
**Cuando** el Agente de EOL hace clic en el botón "Programar recolección"  
**Entonces** el sistema persiste en base de datos la fecha, ventana horaria, proveedor y patio de destino de la unidad  
**Y** muestra en pantalla la notificación toast: `"✓ Recolección programada correctamente"`  
**Y** encola de forma asíncrona un evento de notificación de tipo `"PROGRAMACION_NUEVA"` dirigido al proveedor seleccionado con clave de idempotencia única [RN01] [RN02] [RN08].

---

## CA02 – Estructura y contenido mandatorio de la notificación por correo electrónico
**Dado que** el servicio de notificaciones procesa un evento de tipo `"PROGRAMACION_NUEVA"`  
**Cuando** genera el contenido a partir de la plantilla HTML oficial de Element Remarketing  
**Entonces** el correo generado contiene obligatoriamente la siguiente estructura y datos [RN05] [RN06] [RN09] [RN10]:
1. **Remitente:** `Element Fleet Management - Remarketing <notificaciones-remarketing@elementfleet.com>`
2. **Destinatario (To):** Correo(s) electrónico(s) activo(s) del proveedor en catálogo maestro.
3. **Copia (CC):** Correo institucional del Agente de EOL autenticado (si `NOTIF_REMARKETING_CC_AGENT = TRUE`).
4. **Asunto (Subject):** `[Remarketing Element] Solicitud de Recolección - Folio: {ID_Solicitud} - Eco: {Numero_Economico} - VIN: {VIN_Ultimos_8}`
5. **Cuerpo del Correo (Estructurado en Bloques):**
   * **Bloque 1: Cédula de la Solicitud y Cliente**
     * Folio de la Solicitud (ej. R000000150).
     * Razón Social del Cliente y Nombre Comercial.
     * ID de Flota y Grupo Económico.
   * **Bloque 2: Identificación del Vehículo a Recolectar**
     * Número Económico / Unidad.
     * VIN (17 caracteres completos).
     * Placas y Entidad Emisora / Tipo de Placa (Estatal / Federal).
     * Marca, Submarca/Modelo, Año y Color.
     * Kilometraje registrado en la solicitud.
     * Daños declarados / Observaciones físicas (si no existen, mostrar: *"Sin daños declarados"*).
   * **Bloque 3: Datos de la Cita de Retiro (Origen)**
     * Fecha programada de recolección (DD/MM/AAAA) y Huso Horario aplicable.
     * Ventana de horario programada (ej. 08:00 a 10:00 hrs).
     * Dirección completa de retiro: Calle, Número exterior/interior, Colonia, C.P., Municipio/Alcaldía y Estado.
     * Referencias de ubicación e instrucciones de acceso en origen.
     * Contacto en sitio: Nombre del responsable de entrega, Teléfono móvil y Correo electrónico.
   * **Bloque 4: Datos del Patio de Recepción (Destino)**
     * Nombre oficial del Patio Element (ej. Patio Element Apodaca).
     * Dirección completa del patio destino.
     * Horario de atención y recepción de unidades en patio (ej. Lunes a Viernes de 08:30 a 17:30 hrs).
     * Contacto en patio: Nombre del responsable y Teléfono directo.
   * **Bloque 5: Requisitos Operativos y Documentales**
     * Recordatorio formal de entrega de llaves, tarjeta de circulación, comprobante de inventario y baja de placas si aplica.

---

## CA03 – Exclusión estricta de notificaciones para solicitudes con "Entrega directa"
**Dado que** la solicitud en proceso tiene configurado el tipo de ingreso como "Entrega directa"  
**Cuando** el Agente de EOL confirma la programación del patio y fecha de llegada en la Etapa de Programación  
**Entonces** el sistema no genera, no encola ni despacha ningún correo electrónico a proveedores de transporte o grúas [RN01]  
**Y** continúa con el flujo operativo normal de entrega directa sin crear registros de notificación en bitácora.

---

## CA04 – Resiliencia, política de reintentos y trazabilidad ante fallo del servicio de correo
**Dado que** el servicio en segundo plano procesa la orden de envío de correo hacia el proveedor  
**Cuando** el servidor SMTP o API de mensajería responde con error de conexión, tiempo de espera agotado (timeout) o código de error HTTP 5xx  
**Entonces** el sistema no revierte ni bloquea la programación previamente persistida en base de datos [RN02]  
**Y** reintenta automáticamente el envío hasta un máximo de tres (3) intentos programados a los 2, 5 y 15 minutos [RN03]  
**Y** registra cada intento en la bitácora de la solicitud con estatus `"Reintento programado"`, código de excepción técnica y marca de tiempo  
**Y** si tras el tercer reintento el fallo persiste, actualiza el estado de la notificación a `"Error de envío definitivo"` y expone una alerta visual en la sección de seguimiento de la solicitud: `"Pendiente de notificación por correo (Fallo de servicio SMTP)"`.

---

## CA05 – Registro exhaustivo de auditoría y trazabilidad en bitácora
**Dado que** se procesa un evento de notificación (sea exitoso, reintento o fallido)  
**Cuando** concluye la transacción del componente de notificaciones  
**Entonces** el sistema inserta de forma inmutable un registro en la bitácora de auditoría de la solicitud con los siguientes atributos [RN07]:
1. ID / Folio de la Solicitud.
2. Tipo de evento: `"Notificación de recolección a proveedor"`.
3. Modalidad: `"Envío inicial"`, `"Reprogramación"`, `"Cancelación de servicio"` o `"Reintento automático"`.
4. Destinatario principal (`To`) y cuentas en copia (`CC`).
5. Fecha y hora exacta de ejecución (timestamp ISO-8601 del servidor).
6. Usuario responsable que detonó la acción en interfaz (o `"SISTEMA"` para reintentos).
7. Estatus resultante: `"Enviado exitosamente"`, `"Reintento en curso"` o `"Error de envío definitivo"`.
8. Message-ID retornado por el servicio de correo y código de respuesta HTTP/SMTP.
9. Detalle del error o traza de excepción (únicamente en caso de fallo).

---

## CA06 – Validación preventiva ante proveedor sin correo electrónico en catálogo
**Dado que** el Agente de EOL confirma la programación seleccionando un proveedor  
**Y** el catálogo de proveedores no cuenta con dirección de correo registrada para dicho proveedor o su formato no cumple con RFC 5322  
**Cuando** el sistema evalúa la orden de notificación  
**Entonces** el sistema no realiza llamadas salientes al servidor de correos  
**Y** marca el registro de notificación en bitácora con estatus `"Excepción: Proveedor sin correo configurado en catálogo"` [RN09]  
**Y** muestra en pantalla un mensaje modal/toast de advertencia:  
`"Recolección guardada. Advertencia: El proveedor seleccionado no tiene correo electrónico registrado en el catálogo maestro. Notifique la orden de servicio manualmente."`

---

## CA07 – Reprogramación con el mismo transportista
**Dado que** una solicitud de recolección cuenta con fecha y horario confirmados previamente y correo enviado  
**Y** el Agente de EOL actualiza la fecha, ventana horaria o patio destino manteniendo al mismo proveedor logístico  
**Cuando** el Agente de EOL confirma la actualización en la interfaz  
**Entonces** el sistema actualiza los datos de la cita en base de datos  
**Y** encola un nuevo correo electrónico al proveedor con el asunto:  
`[Remarketing Element] REPROGRAMACIÓN: Solicitud de Recolección - Folio: {ID_Solicitud} - Eco: {Numero_Economico} - VIN: {VIN_Ultimos_8}`  
**Y** en el cuerpo del correo resalta visualmente mediante un bloque destacado en color ámbar/naranja los campos modificados (ej. Fecha anterior vs. Nueva Fecha) [RN01].

---

## CA08 – Mitigación de Falso Flete: Notificación de Cancelación y Nueva Asignación por cambio de transportista
**Dado que** una solicitud contaba con el **Proveedor A** asignado y notificación enviada previamente  
**Y** el Agente de EOL edita la programación reasignando la orden al **Proveedor B**  
**Cuando** el Agente de EOL confirma la nueva asignación en la interfaz  
**Entonces** el sistema genera y despacha **dos notificaciones independientes** [RN04]:
1. **Correo al Proveedor A (Cancelación Preventiva):**
   * **Asunto:** `[Remarketing Element] CANCELACIÓN DE ASIGNACIÓN: Solicitud de Recolección - Folio: {ID_Solicitud} - Eco: {Numero_Economico}`
   * **Cuerpo:** Notifica formalmente que el servicio asignado para la fecha y ubicación previas ha sido cancelado en el sistema y desasignado de su empresa, liberándolo del retiro del activo.
2. **Correo al Proveedor B (Nueva Asignación):**
   * **Asunto:** `[Remarketing Element] Solicitud de Recolección - Folio: {ID_Solicitud} - Eco: {Numero_Economico} - VIN: {VIN_Ultimos_8}`
   * **Cuerpo:** Cédula completa con los datos de recolección y entrega conforme a CA02.  
**Y** registra ambos eventos (cancelación al proveedor anterior y asignación al nuevo proveedor) en la bitácora de la solicitud.

---

# Fuera de Alcance

1. Creación, edición, activación o mantenimiento de las cuentas y correos de proveedores o patios en el catálogo maestro (corresponde a Supplier Portal / Catálogos Centrales).
2. Modificación de la lógica algorítmica de asignación de proveedores y patios por cercanía geográfica (cubierta en US007).
3. Confirmación de lectura, acuse de recibo o interacción web mediante enlace externo por parte del transportista.
4. Registro de arribo físico de la unidad al patio destino y confirmación de inventario (cubierta en HU-PB-011).
5. Envío de notificaciones transaccionales al cliente corporativo o conductor del activo (previsto en fase posterior de customer portal).
6. Administración y configuración de los servidores SMTP o llaves de API de infraestructura de mensajería de Element Fleet Management.
7. Módulo de reenvío manual interactivo desde bandeja de errores (reservado para fase 2 en panel administrativo).

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ----------- |
| RN01 | Disparador Transaccional de Notificación | La notificación por correo se genera automáticamente ante confirmación inicial de recolección o reprogramación formal en Etapas 2 y 3. Solicitudes con "Entrega directa" están excluidas. |
| RN02 | Desacoplamiento y Resiliencia Transaccional | El fallo del servicio de correo nunca condicionará ni revertirá la persistencia de la programación de la solicitud en base de datos. |
| RN03 | Política de Reintentos Automáticos y Cola de Errores | Hasta tres (3) reintentos automáticos con retroceso exponencial (2, 5 y 15 min) ante fallos transitorios antes de declarar error definitivo. |
| RN04 | Prevención de Falso Flete por Reasignación | Si se cambia de transportista, es obligatorio enviar correo de cancelación de servicio al proveedor previo y correo de nueva asignación al proveedor sustituto. |
| RN05 | Identidad del Remitente Institucional | Despacho exclusivo desde buzón de servicio oficial `notificaciones-remarketing@elementfleet.com`. |
| RN06 | Resolución y Formato de Destinatarios (To / CC) | Lectura de correo activo de catálogo maestro; soporte de múltiples buzones corporativos y copia automática (CC) al Agente de EOL responsable si el parámetro está habilitado. |
| RN07 | Inmutabilidad de Auditoría en Bitácora | Registro permanente de cada intento con timestamp ISO-8601, ID de solicitud, destinatarios, Message-ID y traza técnica. |
| RN08 | Idempotencia de Notificaciones | Generación de clave única `{ID_Solicitud}_{ID_Proveedor}_{FechaProgramada}_{Timestamp}` para evitar correos duplicados por doble clic. |
| RN09 | Integridad de Datos Logísticos Mandatorios | Validación previa de campos mínimos obligatorios de unidad, cliente, origen y destino antes del despacho. |
| RN10 | Protección de Datos y Confidencialidad Comercial | Prohibida la inclusión de tarifas de flete, costos comerciales o datos financieros del cliente en la cédula de traslado. |

---

# Diseños de Pantallas

## Pantalla Principal
No aplica interfaz gráfica directa; el disparador opera desde la pantalla de detalle de solicitud en Etapa 2 ("Programación").

## Vista de Detalle (Plantilla Visual del Correo Electrónico)
Estructura visual responsive en formato HTML/CSS inline basada en el Design System corporativo de Element Fleet Management:

**Referencia:**
* Enlace: `https://designsystem.elementfleet.com/templates/email-recoleccion-v1.html` [Pendiente enlace oficial]
* Imagen: Maqueta preliminar disponible en [Insumos/Programación_Recolección/Plantilla_Correo_Recolección.png]
* Archivo: `Plantilla_Correo_Recolección_v1.0.html`

```
+-----------------------------------------------------------------------------------+
| [ LOGO INSTITUCIONAL ELEMENT FLEET MANAGEMENT ]                                   |
| Notificaciones de Remarketing Tool - Módulo de Devoluciones                       |
+-----------------------------------------------------------------------------------+
| SOLICITUD DE ASIGNACIÓN Y RECOLECCIÓN DE ACTIVO                                  |
| Folio de Solicitud: R000000150                     Fecha: 19/11/2026              |
+-----------------------------------------------------------------------------------+
| 1. DATOS DEL CLIENTE Y FLOTA                                                      |
| • Razón Social: COMERCIALIZADORA INDUSTRIAL S.A. DE C.V.                          |
| • ID de Flota: FLT-88204                          • Grupo: GPO-NORTE             |
+-----------------------------------------------------------------------------------+
| 2. DATOS DEL VEHÍCULO                                                             |
| • Económico: 4052                                 • VIN: 3C4PDCAB1PT123456        |
| • Marca/Modelo: NISSAN NP300 CHASSIS              • Año: 2022   • Color: BLANCO   |
| • Placas: PY-4589-B (Estatal - NL)                • Odómetro: 68,450 km           |
| • Daños: Sin daños declarados al registro                                         |
+-----------------------------------------------------------------------------------+
| 3. CITA DE RECOLECCIÓN (ORIGEN)                                                   |
| • Fecha Programada: 25/11/2026                    • Ventana: 08:00 - 10:00 hrs    |
| • Dirección: Av. Parque Industrial Monterrey 402, Col. Parque Industrial,         |
|   C.P. 66600, Apodaca, Nuevo León. (Acceso por Caseta 2 para proveedores).        |
| • Contacto en Sitio: Ing. Roberto Garza           • Tel: 81-8123-4567             |
+-----------------------------------------------------------------------------------+
| 4. PATIO DE RECEPCIÓN (DESTINO)                                                   |
| • Patio: Patio Element Apodaca                    • Horario: 08:30 - 17:30 hrs    |
| • Dirección: Carretera Miguel Alemán Km 18.5, Apodaca, N.L.                       |
| • Responsable en Patio: Lic. Carlos Salinas       • Tel: 81-8999-0011             |
+-----------------------------------------------------------------------------------+
| AVISO: El transportista deberá exigir y firmar la hoja de inventario físico y     |
| verificar llaves y tarjeta de circulación original al momento del retiro.         |
+-----------------------------------------------------------------------------------+
```

## Ventanas Modales
Modal informativo de advertencia cuando el proveedor carece de correo electrónico configurado en el catálogo maestro.

## Exportaciones
No aplica.

## Estado Sin Información
No aplica.

## Mensajes de Error y Validaciones
Banner de advertencia en bitácora de seguimiento ante fallo definitivo del servicio SMTP.

## Aprobación de Diseño

| Campo                | Valor |
| -------------------- | ----- |
| Aprobado por         | Pendiente |
| Rol                  | UI/UX Lead / Product Owner |
| Fecha de Aprobación | Pendiente |

---

# Documento de Solución Técnica

## Enlace al Documento Técnico

* URL: Pendiente de vinculación en Confluence de Arquitectura
* Repositorio: `https://github.com/Raquelizue23/elementIA`
* Documento: `TSD-26057-ReturnsModule-Notifications-V1.0.md`

## Consideraciones Técnicas

### Arquitectura
- **Patrón Asíncrono / Transactional Outbox Pattern:** La confirmación de la recolección escribe en la misma transacción de base de datos la entidad `PickupScheduling` y una orden de evento en la tabla `NotificationOutbox`. Un worker desacoplado lee los eventos pendientes y ejecuta el despacho sin bloquear la respuesta HTTP al usuario.
- **Microservicio de Notificaciones:** Se utiliza el componente centralizado de mensajería corporativa de Element Fleet Management (`API.ELEMENT.Notificaciones`), comunicándose vía protocolo seguro HTTPS / TLS 1.3 con autenticación basada en OAuth2 / Bearer Token.

### APIs e Integraciones
- `GET /api/v1/suppliers/{id}/contacts`: Consulta de datos de contacto y correos activos del proveedor logístico en el Catálogo Maestro de Proveedores.
- `GET /api/v1/yards/{id}`: Consulta de horarios de operación y datos del responsable del patio destino.
- `POST /api/v1/notifications/email`: Envío transaccional del correo electrónico vía API REST institucional.

### Modelo de Datos
- **Entidad `NotificationEvent`:** `id` (UUID), `request_id` (FK Solicitud), `event_type` (`NEW_PICKUP`, `RESCHEDULE`, `CANCEL_PICKUP`), `recipient_to`, `recipient_cc`, `subject`, `payload_json`, `status` (`PENDING`, `SENT`, `RETRYING`, `FAILED`), `attempts_count`, `last_attempt_at`, `message_id_provider`, `error_message`, `created_at`, `created_by`.
- **Entidad `RequestAuditLog`:** Registro consolidado visible en la interfaz para seguimiento de usuarios de negocio.

### Seguridad
- Cifrado en tránsito mediante TLS 1.2 o superior en todas las comunicaciones SMTP/API.
- Enmascaramiento de datos personales en logs técnicos y cumplimiento con la Ley Federal de Protección de Datos Personales en Posesión de los Particulares (LFPDPPP).
- Prohibición estricta de viajar datos de tarjetas, costos de facturación o tarifas de flete en la carga del mensaje.

### Supuestos
1. El Catálogo Maestro de Proveedores dispone de una API activa y sincronizada con los correos de contacto de cada transportista.
2. La infraestructura corporativa de correo de Element cuenta con capacidad para procesar los picos de notificaciones generados por programaciones masivas o individuales sin generar colas superiores a 60 segundos.
3. La zona horaria por defecto para la interpretación de fechas y horas en México es Tiempo del Centro (`America/Mexico_City`), ajustada dinámicamente según la entidad federativa del punto de recolección.

### Riesgos
- **R-001 (Obsolescencia de correos en catálogo):** Que los transportistas cambien de personal de despacho logístico sin actualizar el catálogo de Element, provocando que los correos lleguen a buzones desatendidos. (Mitigación: Alerta periódica de actualización de catálogos y registro de entrega en bitácora).
- **R-002 (Rechazo por filtros Anti-Spam corporativos):** Que los correos institucionales sean clasificados como correo no deseado (Spam) por los dominios de los proveedores. (Mitigación: Configuración estricta de registros SPF, DKIM y DMARC en el dominio `elementfleet.com`).
```

---

## 8. Plan de Acción y Recomendaciones para el Analista

Para subsanar las observaciones y permitir la aprobación formal de la historia de usuario para su pase a desarrollo, se instruye al analista responsable ejecutar las siguientes acciones:

1. **Adoptar la Versión To-Be Refinada (Sección 7)**:
   * Sustituir el contenido del documento Word o generar la versión Markdown oficial en el repositorio adoptando íntegramente la estructura de 9 secciones de [PEP1-UserStoryTemplate.md](c:/Element/elementIA/.github/skills/user-story-analyst/assets/PEP1-UserStoryTemplate.md).
   * Eliminar la sección no estándar "10. Anexos".

2. **Cerrar el Hueco Crítico de Falso Flete (CA08)**:
   * Formalizar con el Product Owner y el equipo de operaciones la regla `RN04` y el criterio `CA08`, garantizando que la reasignación de transportista siempre gatille la cancelación al proveedor anterior.

3. **Homologar la Arquitectura Asíncrona con el Equipo de Desarrollo Backend**:
   * Validar con el Líder Técnico de Arquitectura el patrón *Transactional Outbox* para asegurar que el toast de confirmación sea inmediato y que la bitácora refleje fielmente los reintentos automáticos de correo sin bloquear la UI.

4. **Incorporar la Maqueta Visual del Correo**:
   * Coordinar con el equipo de Diseño / UX la plantilla HTML responsive institucional y adjuntar el mockup correspondiente en la sección 8 de la historia.

5. **Formalizar Firmas y Metadatos de Control**:
   * Marcar las aprobaciones vacías como `"Pendiente de aprobación"` hasta la sesión formal de pase a Sprint Planning con el PO.
