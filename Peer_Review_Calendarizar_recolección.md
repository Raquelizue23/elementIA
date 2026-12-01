# Informe de Peer Review: Evaluación de Calidad de Análisis de Historia de Usuario

| Metadato | Detalle |
| :--- | :--- |
| **Proyecto** | 26057_MX_Returns Module (Remarketing Tool) |
| **Módulo** | Módulo de Devoluciones de Vehículos / Calendarización de Recolección |
| **Artefacto Evaluado** | [US008_1_26057_MX Returns_Module_Calendarizar recolección de unidad v1.doc.docx](c:/Element/elementIA/Entregables/US008_1_26057_MX%20Returns_Module_Calendarizar%20recolecci%C3%B3n%20de%20unidad%20v1.doc.docx) |
| **Autor del Artefacto** | Beatriz, Santos (Metadato general) / GGuijarroAvila (Historial de cambios) |
| **Versión del Artefacto** | 1.0 (Fecha: 04 de noviembre de 2026) |
| **Fecha de Evaluación** | 12 de noviembre de 2026 |
| **Rol Evaluador** | Revisor de Análisis / User Story Analyst (Copilot SDK en VS Code) |
| **Marco de Referencia** | [SKILL.md / user-story-analyst], Plantilla Oficial [PEP1-UserStoryTemplate.md], Criterios INVEST, Gherkin BDD, ISO/IEC 25010 |

---

## 1. Resumen Ejecutivo y Dictamen Global

### 1.1 Dictamen
**NO APROBADO / REQUIERE REESTRUCTURACIÓN, SUBSANACIÓN DE HUECOS FUNCIONALES Y REFINAMIENTO INTEGRAL ANTES DE PASE A DESARROLLO**

El documento analizado [US008_1_26057_MX Returns_Module_Calendarizar recolección de unidad v1.doc.docx](c:/Element/elementIA/Entregables/US008_1_26057_MX%20Returns_Module_Calendarizar%20recolecci%C3%B3n%20de%20unidad%20v1.doc.docx) formaliza la intención de calendarizar la recolección de vehículos y asignar proveedor logístico y patio de destino. No obstante, **presenta deficiencias críticas de calidad de análisis, vicios de arrastre (copy-paste evidente de módulos anteriores), contradicciones lógicas sustantivas en el cálculo de tiempos operativos, solapamiento masivo entre Reglas de Negocio y Criterios de Aceptación, ausencia de especificaciones no funcionales reales y omisión de decisiones de negocio esenciales** documentadas previamente en las minutas y transcripciones oficiales del proyecto.

### 1.2 Hallazgos Principales
1. **Error Crítico de Arrastre (Copy-Paste)**: El primer criterio de aceptación contiene en su identificador el código `AC01_US004_3_...`, arrastrado directamente de la historia de Carga Masiva de Solicitudes (`US004_3`), lo que denota una falta severa de revisión previa a la entrega.
2. **Fusión Indebida de Alcances (RF004 + RF005)**: El analista fusionó en una sola historia la confirmación de transportista/patio (`CMP000-RF004` / `US007`) con la calendarización de fecha y hora (`CMP000-RF005` / `US008`), sin definir matrices de asignación geográfica, proximidad ni validación de aforo.
3. **Contradicción Lógica Crítica en Lead Time (RN05 vs AC01)**: La regla `RN05` titula *"Lead Time de 72 horas hábiles"*, pero su descripción exige *"72 horas naturales a partir de la fecha de evaluación"*, mientras que el criterio `AC01` instruye al usuario *"Elige a partir del primer día hábil después de 72 horas"*. No se define qué es la "fecha de evaluación" ni cómo se computa el corte horario.
4. **Duplicidad Redundante (~85%) entre RN y CA**: Las Reglas de Negocio fueron clonadas de forma casi textual como Criterios de Aceptación (ej. RN03 con AC02, RN04 con AC03, RN08 con CA06, RN10 con CA07/CA08, RN11/12/14 con CA09), desvirtuando el propósito de ambos elementos.
5. **Inexistencia de Requerimientos No Funcionales Reales**: El analista creó una sección no autorizada de "Anexos" con dos ítems (`RNF01` y `RNF02`) que corresponden exclusivamente a diseño de interfaz y validaciones de formulario. Se omitió toda consideración de rendimiento, seguridad, concurrencia, disponibilidad y accesibilidad.
6. **Referencia Rota a Reglas Inexistentes**: En `RNF02` se cita textualmente la regla `[RN016]`, cuando el catálogo de reglas del documento solo llega hasta `RN14`.
7. **Riesgo Operativo de Falso Flete**: Se permiten "reprogramaciones ilimitadas" (`RN13` / `CA10`) sin requerir un motivo de cambio y sin ventana de corte (*cut-off time*), ignorando el riesgo financiero de cobro de flete en falso por parte de la grúa/transportista, alertado explícitamente por el negocio en las sesiones de descubrimiento.

### 1.3 Cuadro de Mando de Calidad de Análisis

| Dimensión de Análisis | Calificación | Estado | Diagnóstico |
| :--- | :---: | :---: | :--- |
| **Adherencia a Plantilla Oficial PEP1** | 4.5 / 10 | 🔴 Crítico | Encabezados residuales de US004_3, alternancia entre AC y CA, tabla de roles mutilada, placeholders vacíos y sección no estándar de Anexos. |
| **Criterios INVEST** | 5.0 / 10 | 🟠 Deficiente | Acoplamiento excesivo entre asignación logística y agenda; polución de criterios con estilos CSS; falta de independencia. |
| **Consistencia Lógica y Temporal** | 3.5 / 10 | 🔴 Crítico | Contradicción frontal en Lead Time (horas hábiles vs naturales), concepto indefinido de "fecha de evaluación" y husos horarios omitidos. |
| **Separación RN vs. Criterios de Aceptación** | 3.0 / 10 | 🔴 Crítico | Redundancia masiva: las reglas son copiadas como criterios de aceptación sin aportar valor BDD diferenciado. |
| **Claridad, Precisión y No Ambigüedad** | 4.0 / 10 | 🔴 Crítico | Ambigüedades en cálculo de meses, falta de matriz geográfica, cambio de persona gramatical (primera vs tercera persona). |
| **Requerimientos No Funcionales (ISO 25010)** | 1.0 / 10 | 🔴 Crítico | 0% de cumplimiento. Lo documentado como RNF son reglas de presentación visual; carece de RNF técnicos y de arquitectura. |
| **Cobertura de Casos de Borde y Excepción** | 4.0 / 10 | 🟠 Deficiente | Sin manejo de concurrencia (bloqueo optimista), sin manejo de fechas precargadas vencidas, desacoplamiento de correo no especificado. |

---

## 2. Validación de Mejores Prácticas de Análisis y Cumplimiento de Plantilla

De acuerdo con el mandato de [SKILL.md](c:/Element/elementIA/.github/skills/user-story-analyst/SKILL.md), el uso de [PEP1-UserStoryTemplate.md](c:/Element/elementIA/.github/skills/user-story-analyst/assets/PEP1-UserStoryTemplate.md) es obligatorio, exigiendo conservar exactamente sus secciones, campos, orden y formato. Se identificaron las siguientes desviaciones mayores:

### 2.1 Desviaciones contra la Plantilla Oficial PEP1
1. **Vicio de Arrastre en Identificador de Criterio**:
   * Criterio 1: Se redactó como `AC01_US004_3_26057_MX_Returns Module_Despliegue del panel de Programación de recolección`.
   * **Impacto**: Referencia errónea a la historia de Carga Masiva (`US004_3`). Representa un error de copia no supervisada.
2. **Inconsistencia en la Nomenclatura de Criterios (AC vs CA)**:
   * Los primeros cinco criterios usan el prefijo en inglés: `AC01`, `AC02`, `AC03`, `AC04`, `AC05`.
   * A partir del sexto criterio, el autor cambia abruptamente al español: `CA06`, `CA07`, `CA08`, `CA09`, `CA10`, `CA11`.
   * **Impacto**: Falta de estandarización en la nomenclatura y trazabilidad de pruebas automatizadas.
3. **Inconsistencia de Autoría y Aprobaciones**:
   * En la tabla de *Información General*, el campo `Autor` indica `Beatriz, Santos`. En el *Historial de Cambios*, la versión 1.0 señala `Realizado por: GGuijarroAvila`.
   * El campo `Aprobado por` consigna a `Anton, Alfonso Etian`, pero la `Fecha de aprobación` se encuentra **totalmente vacía**. De acuerdo con las reglas de [SKILL.md](c:/Element/elementIA/.github/skills/user-story-analyst/SKILL.md), no deben colocarse aprobadores sin fecha formal de validación; debe marcarse como *Pendiente*.
   * `Enlace de Jira`, `Estimación` y `Sprint #` se dejaron en blanco o como `Por definir`.
4. **Mutilación de la Estructura de Roles Involucrados**:
   * La plantilla PEP1 exige expresamente una tabla estructurada:
     ```markdown
     | Rol | Responsabilidad |
     ```
   * El documento evaluado eliminó la tabla y solo colocó una lista plana con el texto: `Agente de EOL`. Omitió la descripción de responsabilidades y excluyó el rol `Sistema`.
5. **Formato de Historia de Usuario No Estándar**:
   * La plantilla oficial estipula:
     > **Como** [rol]  
     > **Quiero** [funcionalidad]  
     > **Para** [beneficio de negocio]  
   * El analista redactó:
     > Como Agente de EOL  
     > Necesito calendarizar... de la recoleccióno [sic]  
     > Para coordinar oportunamente...  
   * Nótese además la errata ortográfica *"recoleccióno"*.
6. **Abandono de Secciones Técnicas y Diseños de Pantalla**:
   * **Diseños de Pantallas (To Be)**: La tabla de referencias de mockups está completamente vacía y conserva el texto placeholder: *"Nombre y rol de los interesados que revisaron y aprobaron el diseño final."*. Esto ocurre a pesar de que en la carpeta [Insumos/Programación_Recolección/](c:/Element/elementIA/Insumos/Programación_Recolección/) existen las capturas de diseño `Calendarizar_recolección de la unidad.png`, `Fecha_Recolección.png` y `Horario.png`.
   * **Documento de Solución Técnica**: Se dejó únicamente el texto literal `[EnlaceAlDocumentoTécnico]`. Se omitieron por completo las 6 subsecciones obligatorias: *Arquitectura, APIs e Integraciones, Modelo de Datos, Seguridad, Supuestos y Riesgos*.
7. **Inclusión de Sección No Autorizada ("Anexos")**:
   * La plantilla PEP1 concluye en la sección 9. El analista agregó una sección 10 ("Anexos") con requerimientos no funcionales espurios.

---

### 2.2 Evaluación de Criterios INVEST

| Criterio | Diagnóstico | Calificación | Justificación |
| :--- | :--- | :---: | :--- |
| **Independent (Independiente)** | **NO CUMPLE** | 🔴 Crítico | Mezcla la confirmación de Proveedor y Patio (`RF004`) con la Calendarización (`RF005`). En la arquitectura del backlog ([HU-PB-007](c:/Element/elementIA/Entregables/HU-PB-007-Confirmar-proveedor-de-recoleccion-y-patio.md)), la confirmación de transportista y patio obedece a reglas de proximidad y cliente que no deberían bloquear la especificación de agenda de forma acoplada. |
| **Negotiable (Negociable)** | **PARCIAL** | 🟡 Regular | El analista rigidizó aspectos cosméticos de UI en los criterios de aceptación, pero dejó sin resolver las reglas esenciales de corte temporal para reprogramaciones y cálculo de lead time. |
| **Valuable (Valiosa)** | **PARCIAL** | 🟡 Regular | La historia aporta valor al coordinar el retiro del activo, pero su valor se ve degradado al no verificar la capacidad de recepción del patio de destino ni la confirmación efectiva del transportista. |
| **Estimable (Estimable)** | **NO CUMPLE** | 🔴 Crítico | No es estimable con precisión técnica debido a la ambigüedad en el motor de cálculo de días hábiles, la falta de definición del servicio de correo desacoplado y la ausencia de especificación de zonas horarias. |
| **Small (Pequeña)** | **CUMPLE** | 🟢 Adecuado | El alcance de interacción de usuario en pantalla es acotado (un formulario de cuatro campos con validación y confirmación). |
| **Testable (Testeable)** | **NO CUMPLE** | 🔴 Crítico | Criterios como AC05 condicionan la prueba a valores CSS hexadecimales (`#C3C4C8`), y la contradicción de RN05 impide a QA determinar si un caso de prueba con 72 horas naturales o hábiles es válido o no. |

---

### 2.3 Calidad de BDD / Gherkin
* **Mezcla Inconsistente de Persona Gramatical**:
  * En `AC02` y `AC03`, el analista redacta en primera persona del singular:
    > *"Cuando Despliego el campo Proveedor... Y deberá permitirme seleccionar..."*
  * En los demás criterios redacta en tercera persona:
    > *"Cuando El Agente de EOL selecciona... Entonces El sistema muestra..."*
  * **Violación**: Los criterios BDD deben redactarse siempre en tercera persona neutra orientada al rol y al sistema.
* **Polución de Criterios con Especificaciones de Estilos CSS**:
  * `AC05` define: *"deshabilita y tacha con una línea transversal (line-through) en color gris (#C3C4C8)"*.
  * **Violación**: Los criterios de aceptación deben validar reglas y comportamientos funcionales del sistema, no propiedades de maquetación CSS o paletas de color, las cuales corresponden a la guía de estilos o Design System.
* **Defectos de Puntuación y Espaciado**:
  * En `CA07`: *"EntoncesEl botón "Programar recolección ->" permanece..."* (palabras unidas sin espacio).
  * En `CA06`: *"Entonces el sistema presenta..."* (falta salto de línea reglamentario tras la cláusula Entonces).

---

## 3. Identificación de Huecos Funcionales Críticos (Functional Gaps)

Se identificaron **10 huecos funcionales mayores** que imposibilitan una implementación técnica robusta y libre de errores operativos:

```
+------------------------------------------------------------------------------------------------------------------+
|                                        HUECOS FUNCIONALES DETECTADOS EN US008_1                                  |
+-----------------------------------+----------------------------------------+-------------------------------------+
| 1. Fusión RF004 + RF005           | 2. Ausencia de Aforo/Cupo en Patio     | 3. Disponibilidad ciega de Transport |
| 4. Ambigüedad Lead Time 72h       | 5. Omisión de Husos Horarios (Timezone) | 6. Reprogramación sin Cut-Off / Cost|
| 7. Precarga de Fecha Expirada     | 8. Falta de Concurrencia (Locking)     | 9. Acoplamiento de Correo (US009)   |
| 10. Falta de Notificación Cliente |                                        |                                     |
+-----------------------------------+----------------------------------------+-------------------------------------+
```

### Hueco Funcional 1: Fusión Indebida de Requerimientos y Carencia de Filtro Geográfico
* **Evidencia en US008_1**: En metadatos indica `R04. Yard/provider assignmentR05. Pickup scheduling` y en `AC02`/`AC03` permite desplegar el catálogo general de proveedores y patios.
* **Impacto**: En el modelo de dominio y en el Product Backlog ([HU-PB-007](c:/Element/elementIA/Entregables/HU-PB-007-Confirmar-proveedor-de-recoleccion-y-patio.md)), la asignación de patio y proveedor responde a una matriz geográfica (región, estado, tipo de activo y cuenta cliente). Permitir que el agente elija cualquier patio de Element en México sin filtrar por la ubicación física de la unidad permite registrar absurdos operativos (ej. unidad ubicada en Tijuana asignada a un patio en Mérida, Yucatán).
* **Solución requerida**: Desacoplar la confirmación de asignación o, en su defecto, filtrar los catálogos de `Proveedor` y `Patio` en función de la entidad federativa / código postal de ubicación de la unidad registrado en la solicitud.

### Hueco Funcional 2: Carencia Total de Validación de Aforo y Capacidad en Patios de Destino
* **Evidencia en US008_1**: En la descripción de valor se afirma: *"garantizar la capacidad de recepción en el patio"*; sin embargo, en ninguna regla ni criterio se valida si el patio seleccionado cuenta con cupo disponible para la fecha seleccionada.
* **Impacto**: El patio puede saturarse físicamente si se programan múltiples entregas para el mismo día y bloque horario, provocando rechazo de unidades en puerta.
* **Solución requerida**: Establecer una regla de capacidad máxima de recepción diaria/por bloque por patio, o registrar explícitamente en el *Fuera de Alcance* que la gestión de aforos no se controla en este MVP.

### Hueco Funcional 3: Asunción Ciega de Disponibilidad del Transportista (Falta de Handshake)
* **Evidencia en US008_1**: El sistema guarda la fecha y hora seleccionadas por el agente de Element y asume inmediatamente que el transportista acudirá (`RN11` / `CA09`).
* **Impacto**: En la vida real, el proveedor logístico puede no tener grúas o plataformas disponibles en esa fecha y horario. Al avanzar la solicitud directamente a *"Entrega a patio"*, el sistema pierde visibilidad de si el proveedor aceptó o rechazó el servicio.
* **Solución requerida**: Clarificar si el estatus tras la programación debe ser *"Recolección Programada / Pendiente Confirmación Proveedor"* o si operativamente el proveedor está obligado por contrato (SLA) a atender cualquier solicitud con 72 horas de anticipación.

### Hueco Funcional 4: Ambigüedad Crítica y Contradicción en el Lead Time de 72 Horas
* **Evidencia en US008_1**:
  * Título de `RN05`: *"Anticipación mínima (Lead Time de 72 horas hábiles)"*.
  * Descripción de `RN05`: *"primer día hábil posterior a transcurridas 72 horas naturales a partir de la fecha de evaluación"*.
  * Texto en `AC01`: *"Elige a partir del primer día hábil después de 72 horas"*.
* **Impacto**: 72 horas hábiles equivalen a 9 días de trabajo (considerando jornadas de 8 horas) o 3 días hábiles completos (72 hrs / 24 hrs). Por el contrario, 72 horas naturales equivalen a 3 días calendario. Además, ¿qué es la *"fecha de evaluación"*? No existe tal fecha en el modelo de datos de la solicitud; solo existen la fecha de creación de la solicitud, la fecha de aprobación o la fecha actual del sistema (`current_timestamp`).
* **Ejemplo del fallo**: Si el usuario programa el viernes a las 18:00 hrs:
  * Con 72 horas naturales: vencen el lunes a las 18:00 hrs $\rightarrow$ Primer día hábil: ¿Martes?
  * Con 72 horas hábiles: vencen el miércoles a las 18:00 hrs $\rightarrow$ Primer día hábil: ¿Jueves?
  * Desarrollo no puede programar la lógica del DatePicker sin una fórmula matemática exacta.

### Hueco Funcional 5: Omisión de Husos Horarios (Timezones) en Bloques Horarios
* **Evidencia en US008_1**: `RN08` y `CA06` definen rígidamente: `8:00 a 10:00 am`, `10:00 a 12:00 pm`, `12:00 a 2:00 pm`, `2:00 a 4:00 pm`.
* **Impacto**: México cuenta con cuatro zonas horarias oficiales: Zona Centro (UTC-6), Zona Pacífico/Montaña (UTC-7), Zona Noroeste (UTC-8) y Zona Sureste (UTC-5). Si una unidad se recolecta en Tijuana o Mexicali (UTC-8), ¿el bloque de las 8:00 am es hora local de Tijuana o tiempo del centro de México (donde suele operar el corporativo de Element)?
* **Solución requerida**: Especificar que los bloques horarios corresponden a la **hora local de la ubicación física de la unidad**, y que el sistema debe almacenar el timestamp en formato UTC e indicar en pantalla la zona horaria de referencia.

### Hueco Funcional 6: Reprogramaciones Ilimitadas sin Ventana de Corte ni Control de "Falso Flete"
* **Evidencia en US008_1**: `RN13` y `CA10` dictan: *"el sistema permitirá realizar reprogramaciones sin límite en el número de cambios"*.
* **Impacto**: En la transcripción oficial ([MX Vehicles Returns Module – Validación de Definiciones de Negocio para MVP](c:/Element/elementIA/Insumos/MX%20Vehicles%20Returns%20Module%20%E2%80%93%20Validaci%C3%B3n%20de%20Definiciones%20de%20Negocio%20para%20MVP%20%281%29.docx)), la mesa de negocio debatió que la reprogramación requiere un tiempo de corte (*cut-off time*, por ejemplo 24 horas antes) para evitar que el transportista cobre penalización por flete en falso (*no-show*). Permitir reprogramar minutos antes de la cita genera pérdidas financieras para Element. Además, no se solicita obligatoriamente el **Motivo de Reprogramación**.

### Hueco Funcional 7: Tratamiento de Fecha y Horario del Cliente Previamente Vencidos
* **Evidencia en US008_1**: `AC04` y `RN09` indican que el sistema siempre precarga la fecha y horario propuestos por el cliente en el alta.
* **Impacto**: Si la solicitud tardó 5 días en ser revisada y atendida por el agente de EOL, la fecha propuesta por el cliente ya estará en el pasado o dentro de las 72 horas no permitidas. Si el sistema la precarga ciegamente:
  * ¿Aparece el formulario con un mensaje de error bloqueante inmediato?
  * ¿Se limpia el campo automáticamente?
  * ¿Se calcula la fecha mínima hábil válida por defecto?
* **Solución requerida**: Definir la regla de precarga condicional: si la fecha propuesta es válida y cumple con el lead time de 72 horas hábiles, se precarga; si no cumple o ya expiró, el campo se inicializa vacío o con la primera fecha hábil disponible, desplegando un mensaje explicativo al usuario.

### Hueco Funcional 8: Carencia de Control de Concurrencia (Optimistic Locking)
* **Evidencia en US008_1**: `CA09` describe la persistencia directa de datos.
* **Impacto**: Si dos agentes de EOL abren la misma solicitud en la bandeja y asignan transportistas o fechas distintas simultáneamente, el último en hacer clic sobrescribirá los datos del primero (*lost update problem*), generando inconsistencias en las órdenes de recolección enviadas a dos transportistas distintos.
* **Solución requerida**: Especificar control de concurrencia optimista mediante el campo `version` o `last_modified_timestamp` de la solicitud.

### Hueco Funcional 9: Acoplamiento Síncrono y Falla en Disparo de Notificación (US009)
* **Evidencia en US008_1**: `CA09` y `RN14` dictan que al hacer clic en "Programar recolección", el sistema guarda la asignación y detona el envío del correo electrónico.
* **Impacto**: Si el servidor SMTP o servicio de mensajería experimenta latencia o caída, ¿falla toda la transacción haciendo rollback de la calendarización? ¿O se confirma la fecha en BD y el correo queda encolado para reintentos?
* **Solución requerida**: Establecer arquitectura de mensajería asíncrona (Transactional Outbox o Message Queue). La confirmación funcional no debe depender del éxito síncrono del envío del correo.

### Hueco Funcional 10: Ausencia de Notificación al Cliente Solicitante
* **Evidencia en US008_1**: La historia contempla únicamente el correo al transportista (`US009`).
* **Impacto**: Si el agente de EOL modifica la fecha u horario propuestos originalmente por el cliente (`RN09`), ¿cómo se entera el conductor o gestor del cliente para entregar las llaves y el vehículo a la grúa?
* **Solución requerida**: Clarificar si existe notificación al cliente en caso de ajuste de fecha, o formalizar en el *Fuera de Alcance* que la notificación al cliente se gestiona en otro módulo/historia.

---

## 4. Catálogo Exhaustivo de Ambigüedades e Inconsistencias

A continuación se detallan las ambigüedades encontradas en el texto de la historia, las cuales generan interpretaciones subjetivas en desarrollo y pruebas:

| # | Sección / ID | Cita Textual en HU | Problema / Ambigüedad Detectada | Impacto Técnico / QA | Pregunta / Decisión Requerida |
| :-: | :--- | :--- | :--- | :--- | :--- |
| **A01** | Criterios de Aceptación (`AC01`) | `AC01_US004_3_26057_MX_Returns Module_Despliegue del panel...` | Se utiliza el prefijo de otra historia de usuario (`US004_3`, Carga Masiva) en lugar de `US008_1`. | Trazabilidad rota en Jira/Xray y suites de pruebas automatizadas. | Corregir identificador a `CA01_US008_1_...`. |
| **A02** | Criterios de Aceptación (`AC01`-`CA11`) | Uso de `AC01` a `AC05` y cambio a `CA06` a `CA11`. | Nomenclatura bilingüe no estandarizada dentro del mismo artefacto. | Confusión en marcos de automatización de pruebas BDD. | Estandarizar todos los criterios bajo el prefijo `CAxx`. |
| **A03** | Regla de Negocio (`RN05`) | *"Lead Time de 72 horas hábiles"* vs *"72 horas naturales a partir de la fecha de evaluación"*. | Contradicción frontal: el título habla de horas hábiles y el texto de horas naturales. | QA no puede formular la matriz de pruebas de fechas límite. | Definir formalmente: ¿Son 3 días hábiles completos (72 hrs hábiles) o 3 días calendario (72 hrs naturales)? |
| **A04** | Regla de Negocio (`RN05`) | *"...a partir de la fecha de evaluación."* | El término "fecha de evaluación" es nuevo y no está definido en ninguna entidad de la solicitud. | Desarrollo no sabe qué campo de base de datos consultar para sumar las 72 horas. | Reemplazar por `fecha_registro_solicitud` o por el timestamp de ejecución (`now()`). |
| **A05** | Regla de Negocio (`RN06`) | *"...no podrá superar un mes calendario contado a partir de la primera fecha hábil disponible."* | "Un mes calendario" es ambiguo: ¿Son 30 días naturales fijos? ¿O el mismo número de día del mes siguiente? (ej. 31 de enero $\rightarrow$ ¿28 de febrero?). | Discrepancias de validación en meses con 28, 29, 31 días. | Especificar regla matemática: *"Fecha inicio + 30 días naturales"* o regla de fin de mes. |
| **A06** | Regla de Negocio (`RN04`) | *"...patios autorizados de ElementCada patio cuenta con dirección física y contacto responsable predefinido."* | Falta de puntuación/espaciado y no se especifica si la dirección y contacto se despliegan en pantalla o se usan solo internamente. | Ambigüedad en diseño de interfaz: ¿Se muestra tarjeta informativa del patio al seleccionarlo? | Confirmar si al seleccionar patio se despliega un card con dirección y teléfono del responsable. |
| **A07** | Regla de Negocio (`RN09`) | *"...el sistema mantiene visible la nota informativa de modificación..."* | No se describe el texto, formato, icono ni ubicación de dicha "nota informativa". | El desarrollador inventará el mensaje o el diseñador omitirá el componente. | Definir el componente visual y texto exacto: ej. *"Fecha ajustada respecto a la propuesta original del cliente (10/Nov/2026)"*. |
| **A08** | Anexos (`RNF02`) | *"...deberá habilitar únicamente desde la fecha inicio y hasta la fecha fin conforme a la [RN016]."* | Referencia inexistente: no hay ninguna regla `RN016` en el documento (solo llegan a `RN14`). | Imposibilidad de validar la fuente de la regla en auditorías técnicas. | Corregir la cita cruzada hacia las reglas `RN05` y `RN06`. |
| **A09** | Criterios de Aceptación (`AC02`, `AC03`) | *"Cuando Despliego el campo... Y deberá permitirme seleccionar..."* | Redacción en primera persona ("yo"), rompiendo el estándar BDD de tercera persona. | Mala práctica de estilo analítico que dificulta la lectura objetiva. | Cambiar a: *"Cuando el Agente de EOL despliega... Entonces el sistema permite..."*. |
| **A10** | Regla de Negocio (`RN13`) | *"reprogramaciones sin límite en el número de cambios"* | No se define si existe un histórico visible de cambios ni si se requiere justificación del cambio. | Sin auditoría funcional para supervisores de Remarketing. | Incorporar campo obligatorio *"Motivo de reprogramación"* y vista de historial de fechas. |

---

## 5. Matriz de Redundancia y Duplicidad: Reglas de Negocio vs. Criterios de Aceptación

### 5.1 Principio Metodológico de Separación
* **Regla de Negocio (RN)**: Define una política, cálculo, restricción o directriz del dominio que es **invariante de la interfaz** (ej. plazos legales, fórmulas matemáticas, transiciones válidas de estados de negocio).
* **Criterio de Aceptación (CA)**: Define el **comportamiento observable del sistema** en un escenario específico ante una acción del usuario (enfoque BDD: *Dado que / Cuando / Entonces*), verificando que la interfaz o API responda adecuadamente y aplique las RNs.
* **Diagnóstico en US008_1**: El analista no utilizó los Criterios de Aceptación para modelar comportamientos, sino que **copió y pegó la regla de negocio dentro de la cláusula "Entonces"**, provocando una redundancia del **85%**.

### 5.2 Matriz Comparativa de Duplicidades

| ID Regla | Texto en Regla de Negocio (RN) | ID Criterio | Texto en Criterio de Aceptación (CA) | Grado de Duplicidad | Dictamen y Corrección Necesaria |
| :--- | :--- | :--- | :--- | :---: | :--- |
| **RN01** | La funcionalidad aplica exclusivamente a solicitudes en estado "Programación", tipo "Recolección", activas en Etapa 2 de 7. | **AC01** | *Dado que* Existe una solicitud... en tipo "Recolección" en estatus "Programación" [RN01]... *Entonces* muestra stepper etapa 2... | **80% (Alta)** | La regla define la precondición; el CA debe limitarse a validar la carga del panel o la denegación si no se cumple el estado. |
| **RN03** | El campo "Proveedor" únicamente admitirá valores provenientes del catálogo maestro de proveedores de transporte/logística. | **AC02** | *Cuando* Despliego "Proveedor *" *Entonces* presenta las opciones activas del catálogo [RN03] Y deberá permitirme seleccionar únicamente una opción. | **90% (Crítica)** | Clonación textual. El CA debe verificar la interacción del combo y el manejo de carga del catálogo; la RN define la entidad de procedencia. |
| **RN04** | El campo "Patio de destino" únicamente admitirá valores correspondientes a los patios autorizados de Element. | **AC03** | *Cuando* Despliego "Patio de destino *" *Entonces* presenta las opciones de patios autorizados [RN04] Y deberá permitirme seleccionar únicamente una opción. | **90% (Crítica)** | Duplicación directa de RN03 aplicada a patios. No aporta valor conductual. |
| **RN07** | Solo lunes a viernes. Inhabilitados sábados, domingos y festivos del Art. 74 LFT (1 ene, 1er lun feb, 3er lun mar, 1 may, 16 sep, 1 oct, 3er lun nov, 25 dic). | **AC05** | *Entonces* deshabilita y tacha... sábados y domingos [RN07] Y deshabilita y tacha... festivos oficiales conforme a la legislación mexicana [RN07]. | **85% (Alta)** | El CA repite la lista de exclusiones de la regla e invade diseño visual (CSS). El CA debe referenciar la regla sin transcribirla. |
| **RN08** | Cuatro bloques cerrados de dos horas: 8:00 a 10:00 am, 10:00 a 12:00 pm, 12:00 a 2:00 pm, 2:00 a 4:00 pm. | **CA06** | *Entonces* presenta exclusivamente los cuatro bloques horarios estandarizados: 8:00 a 10:00 am, 10:00 a 12:00 pm, 12:00 a 2:00 pm, 2:00 a 4:00 pm. | **100% (Literal)** | Copia textual palabra por palabra. El CA debería validar que el selector cargue los bloques definidos en RN08 y persista el seleccionado. |
| **RN02 / RN10** | **RN02**: Obligatorio seleccionar 4 campos. No registros parciales.<br>**RN10**: Botón deshabilitado si falta campo o hay error de fecha. Condición booleana: `Prov AND Patio AND Fecha AND Horario AND !Error`. | **CA07 / CA08** | **CA07**: Si falta alguno de los 4 campos o hay error, botón deshabilitado [RN10].<br>**CA08**: Si los 4 campos tienen valor y no hay error, botón se habilita [RN10]. | **95% (Crítica)** | La condición lógica de RN10 es idéntica a CA07 y CA08. RN02 y RN10 son además redundantes entre sí. |
| **RN11 / RN12 / RN14** | **RN11**: Avanza a Etapa 3 ("Entrega a patio").<br>**RN12**: Bitácora inalterable collLog.<br>**RN14**: Disparador de correo a proveedor (US009). | **CA09** | *Entonces* guarda persistencia, genera entrada en collLog [RN12], avanza etapa 2 a completada y etapa 3 en curso [RN11], cambia estatus y detona envío de correo [RN14]. | **85% (Alta)** | CA09 aglutina y transcribe en bloque las tres reglas sin aislar escenarios de prueba específicos ni prever fallas parciales. |
| **RN13** | Mientras no haya ingresado al patio, permitirá reprogramaciones sin límite con auditoría. | **CA10** | *Dado que* solicitud cuenta con recolección previa... *Entonces* actualiza sin límite de reprogramaciones [RN13] y genera log. | **90% (Crítica)** | Repetición conceptual idéntica. CA10 no agrega valor sobre RN13. |

---

## 6. Requerimientos No Funcionales (RNF) Omitidos por el Analista

El analista intentó subsanar los requerimientos no funcionales mediante una sección no oficial de "Anexos", incluyendo únicamente dos enunciados:
* *RNF01: Numeración de las secciones de información (comportamiento dinámico de títulos).* $\rightarrow$ **Falso RNF** (es una regla funcional de maquetación de pantalla).
* *RNF02: Calendario restringido para fecha de recolección.* $\rightarrow$ **Falso RNF** (es una regla de negocio y validación de formulario).

Bajo el estándar internacional **ISO/IEC 25010** (Ingeniería de Software — Calidad del Producto de Software), el analista omitió por completo los requerimientos no funcionales de la solución. A continuación se incorpora el catálogo de RNF reales requeridos para esta funcionalidad:

```
+------------------------------------------------------------------------------------------------------------------+
|                                    CATÁLOGO DE RNF REQUERIDOS (ISO/IEC 25010)                                    |
+-----------------------------------+----------------------------------------+-------------------------------------+
| RNF-01: Rendimiento Catálogos     | RNF-02: Tiempo de Transacción / Guardado| RNF-03: Seguridad y Autorización    |
| RNF-04: Sanitización de Entrada   | RNF-05: Auditoría Inmutable (collLog)  | RNF-06: Concurrencia Optimista      |
| RNF-07: Desacoplamiento Eventos   | RNF-08: Alta Disponibilidad Operativa  | RNF-09: Accesibilidad WCAG 2.1 AA   |
| RNF-10: Compatibilidad Navegadores|                                        |                                     |
+-----------------------------------+----------------------------------------+-------------------------------------+
```

### 6.1 Rendimiento y Eficiencia de Desempeño (Performance Efficiency)
* **RNF-01 (Tiempo de respuesta en carga de catálogos)**: La consulta y renderizado de los catálogos maestros de `Proveedor` y `Patio de destino` no deberá exceder de **1.5 segundos** en el cliente bajo condiciones normales de red corporativa (ancho de banda $\ge$ 10 Mbps y latencia $\le$ 80 ms). Se recomienda implementar caché local en cliente (duración TTL de 15 minutos) para evitar llamadas redundantes a la base de datos de catálogos maestros.
* **RNF-02 (Tiempo de persistencia de la programación)**: La transacción completa de guardado (persistencia en base de datos, generación del registro de auditoría `collLog` y encolado del evento de correo) deberá responder al usuario en un tiempo inferior a **2.0 segundos** (percentil 95), retornando inmediatamente el control a la interfaz gráfica.

### 6.2 Seguridad y Control de Acceso (Security)
* **RNF-03 (Autorización basada en roles - RBAC)**: La capacidad de acceder al panel de programación, modificar campos y disparar la confirmación/reprogramación estará estrictamente restringida a usuarios autenticados con los roles de `Agente de EOL` y `Administrador de Remarketing`. Cualquier petición HTTP directa a la API sin token JWT válido o con rol no facultado (ej. Solo Lectura / Auditor) deberá ser rechazada con código HTTP `403 Forbidden`.
* **RNF-04 (Sanitización y Validación Defensiva en Backend)**: El backend no debe confiar en las validaciones de interfaz del DatePicker. Deberá validar de forma independiente en la API que los IDs de proveedor y patio existan y estén activos en la base de datos, y que la fecha de recolección cumpla estrictamente con el cálculo de días hábiles y rango de 30 días, rechazando manipulaciones maliciosas de payloads con código HTTP `422 Unprocessable Entity`.

### 6.3 Confiabilidad, Integridad y Auditoría (Reliability & Auditability)
* **RNF-05 (Integridad Transaccional e Inmutabilidad de Bitácora)**: La inserción en la tabla de bitácora `collLog` debe realizarse dentro de la misma transacción de persistencia de la solicitud. Si la inserción en la bitácora falla, la transacción de programación completa debe hacer rollback. Los registros de `collLog` deben ser de solo inserción (*append-only*), sin permisos de actualización (`UPDATE`) ni borrado (`DELETE`) a nivel de base de datos para ningún usuario del aplicativo.
* **RNF-06 (Control de Concurrencia - Optimistic Locking)**: Para prevenir colisiones entre agentes de EOL que atiendan la misma solicitud simultáneamente, la entidad `SolicitudDevolucion` debe incluir un atributo de control de versión (`version` numérico o `updated_at` en microsegundos). Si al intentar guardar, la versión en base de datos no coincide con la versión cargada en el formulario del cliente, el backend responderá con código HTTP `409 Conflict`, evitando la sobreescritura ciega y solicitando al usuario recargar la información más reciente.
* **RNF-07 (Tolerancia a Fallos y Desacoplamiento de Correo - Outbox Pattern)**: El servicio de notificación por correo (`US009`) no debe ejecutarse de forma síncrona dentro del hilo de confirmación de la calendarización. Se debe implementar el patrón de mensajería asíncrona (*Transactional Outbox Pattern* o cola de mensajería Azure Service Bus / RabbitMQ). La caída o indisponibilidad del servidor SMTP no debe abortar la confirmación operativa de la recolección.

### 6.4 Disponibilidad (Availability)
* **RNF-08 (Disponibilidad Operativa)**: El servicio del módulo de calendarización deberá mantener una disponibilidad mínima de **99.5%** en días hábiles durante la ventana operativa de negocio de Element (07:00 a 19:00 horas, huso horario CST / UTC-6).

### 6.5 Usabilidad y Accesibilidad (Usability & Accessibility)
* **RNF-09 (Accesibilidad Web WCAG 2.1 Nivel AA)**:
  * El componente DatePicker de selección de fecha y los selectores desplegables deben ser totalmente navegables mediante el teclado (teclas `Tab`, `Flechas direccionales`, `Enter` y `Espacio` para confirmar).
  * Los días deshabilitados (fines de semana y festivos) deben incluir atributos semánticos `aria-disabled="true"` para que los lectores de pantalla informen claramente al usuario con discapacidad visual sobre la imposibilidad de seleccionar dicha fecha.
  * El contraste de color del texto sobre fondos y estados deshabilitados debe cumplir con la relación mínima de contraste de 4.5:1 exigida por WCAG Nivel AA.

### 6.6 Compatibilidad (Compatibility)
* **RNF-10 (Compatibilidad Multi-Navegador y Resolución)**: La interfaz de calendarización debe operar de manera homogénea y sin distorsión en las últimas dos versiones mayores de los navegadores comerciales: Google Chrome, Microsoft Edge y Mozilla Firefox. La interfaz debe estar optimizada para una resolución de pantalla de escritorio mínima de **1366 × 768 píxeles** sin requerir scroll horizontal.

---

## 7. Propuesta de Mejora y Redacción Optimizada

A fin de brindar un insumo de valor directamente aplicable para el equipo de análisis y desarrollo, a continuación se presentan las **Reglas de Negocio reestructuradas** (eliminando redundancias y ambigüedades) y los **Criterios de Aceptación optimizados en formato BDD Gherkin profesional**.

### 7.1 Reglas de Negocio Optimizadas (Reestructuradas)

```markdown
| ID Regla | Nombre de la Regla | Descripción |
| :--- | :--- | :--- |
| **RN01** | **Elegibilidad de la Solicitud para Programación** | La funcionalidad de calendarizar recolección aplica exclusivamente a solicitudes en estado "Programación", cuyo tipo de entrega sea "Recolección" y que se encuentren activas en la Etapa 2 de 7 del flujo de devoluciones. |
| **RN02** | **Integridad y Obligatoriedad de Datos** | La confirmación de calendarización exige la presencia obligatoria y simultánea de cuatro atributos: 1) Proveedor logístico válido, 2) Patio de destino válido, 3) Fecha de recolección válida en rango permitido, y 4) Bloque de horario seleccionado. No se permiten guardados parciales. |
| **RN03** | **Catálogo y Cobertura de Proveedores Logísticos** | El selector "Proveedor" mostrará exclusivamente los proveedores de transporte con estatus "Activo" en el catálogo maestro institucional de Element, filtrados opcionalmente por cobertura geográfica en la entidad federativa donde se ubica la unidad. |
| **RN04** | **Catálogo y Compatibilidad de Patios de Destino** | El selector "Patio de destino" admitirá únicamente patios autorizados de Element con estatus "Activo", que correspondan a la zona logística de la unidad y cuenten con capacidad técnica para el tipo de activo (liviano, pesado o utilitario). |
| **RN05** | **Lead Time Mínimo de Recolección (72 Horas Hábiles)** | La fecha mínima seleccionable de recolección se calculará sumando 72 horas hábiles (equivalentes a 3 días hábiles completos de 24 horas, es decir, 3 jornadas laborales de lunes a viernes excluyendo festivos oficiales) a partir de la fecha y hora de evaluación de la solicitud. Si la solicitud se evalúa después de las 17:00 hrs de un día hábil, el cálculo iniciará a las 08:00 hrs del día hábil inmediato siguiente. |
| **RN06** | **Horizonte Máximo de Calendarización** | La fecha máxima seleccionable para recolección no podrá exceder de treinta (30) días naturales contados a partir de la primera fecha hábil disponible calculada conforme a la RN05. |
| **RN07** | **Calendario Laboral y Exclusión de Días Inhábiles** | El componente de calendario inhabilitará automáticamente: 1) Todos los sábados y domingos del año, y 2) Todos los días festivos oficiales no laborables estipulados en el artículo 74 de la Ley Federal del Trabajo en México (consumidos dinámicamente desde el catálogo de festivos del sistema), así como días de cierre programado por inventario reportados por el patio. |
| **RN08** | **Ventanas Horarias y Referencia de Zona Horaria** | La recolección se ofrecerá en cuatro ventanas de servicio cerradas de dos horas: 1) 08:00 a 10:00 hrs, 2) 10:00 a 12:00 hrs, 3) 12:00 a 14:00 hrs, y 4) 14:00 a 16:00 hrs. Dichas ventanas corresponden al **huso horario local de la ubicación física de la unidad**. El sistema deberá almacenar el registro en UTC y desplegar en pantalla el huso horario correspondiente (ej. "Hora local Tijuana (UTC-8)"). |
| **RN09** | **Tratamiento y Validación de Propuesta Original del Cliente** | El sistema intentará precargar por defecto la fecha y horario propuestos por el cliente durante el registro de la solicitud. Si dicha fecha propuesta resulta anterior a la fecha mínima permitida por RN05 o coincide con un día inhábil, el sistema no la precargará, inicializará el campo vacío y mostrará una alerta informativa indicando que la fecha propuesta expiró o no cumple el lead time mínimo operativo. Si el agente modifica una fecha válida del cliente, se mantendrá un distintivo visual de "Fecha modificada respecto a propuesta de cliente". |
| **RN10** | **Habilitación Transaccional del Botón de Confirmación** | El botón de acción principal ("Programar recolección") permanecerá en estado deshabilitado (`disabled`) hasta que la validación en cliente confirme la expresión lógica: `(Proveedor != null) AND (Patio != null) AND (Fecha >= FechaMinima && Fecha <= FechaMaxima) AND (Fecha != DiaInhabil) AND (Horario != null)`. |
| **RN11** | **Transición de Estatus y Avance en Stepper** | Al confirmar la calendarización, el sistema concluirá atómicamente la Etapa 2 ("Programación"), avanzará el stepper visual a la Etapa 3 ("Entrega a patio") en estado "En curso", y actualizará el estatus operativo maestro de la unidad a "Entrega a patio". |
| **RN12** | **Trazabilidad y Bitácora Inmutable (collLog)** | Toda acción de programación o reprogramación insertará de forma atómica e inmutable un registro en la bitácora `collLog` que contenga: ID de la Solicitud, ID del Usuario ejecutor, Timestamp UTC, Tipo de Acción ("PROGRAMACION_INICIAL" o "REPROGRAMACION"), Valores Anteriores (JSON) y Valores Nuevos (JSON). |
| **RN13** | **Política de Reprogramación y Ventana de Corte (Cut-off Time)** | Se permitirán reprogramaciones mientras la unidad no haya registrado su ingreso físico en patio (Etapa 3 no completada). Para evitar costos de falso flete con el transportista, la reprogramación deberá realizarse con un mínimo de veinticuatro (24) horas naturales de anticipación a la cita vigente; de lo contrario, el sistema exigirá confirmación explícita del supervisor alertando sobre posibles penalizaciones. En toda reprogramación será estrictamente obligatorio seleccionar un valor del catálogo maestro "Motivo de Reprogramación". |
| **RN14** | **Disparo Asíncrono de Orden de Recolección (US009)** | La confirmación de programación o reprogramación publicará un evento de dominio en la cola de integración (`PickupScheduledEvent`) conteniendo los datos de la cita, VIN, placas, patio, transportista y dirección de recolección, para que el servicio de mensajería (historia US009) genere y envíe la orden de servicio al transportista de forma desacoplada. |
```

---

### 7.2 Criterios de Aceptación Optimizados (Formato BDD Gherkin)

```gherkin
CA01_US008_1_26057_MX_Returns Module_Despliegue del panel de Programación de recolección
Dado que existe una solicitud de devolución registrada con tipo de entrega "Recolección" en estatus "Programación" [RN01]
Cuando el Agente de EOL selecciona la solicitud desde el listado general
Entonces el sistema muestra en el stepper de etapas el paso 2 destacado como "En curso" bajo la fase "Programación"
Y despliega el panel de trabajo con el encabezado "ETAPA 2 DE 7 · EN CURSO", título "Programación de recolección" y texto descriptivo de la acción
Y presenta el formulario dividido en los bloques "Proveedor y patio" y "Programación de recolección" con los cuatro campos obligatorios requeridos [RN02]
Y mantiene el botón "Programar recolección ->" en estado deshabilitado [RN10].

CA02_US008_1_26057_MX_Returns Module_Carga y selección de Proveedor logístico
Dado que el Agente de EOL se encuentra en el bloque "Proveedor y patio"
Cuando el usuario despliega el control "Proveedor *"
Entonces el sistema consulta y presenta la lista de proveedores logísticos activos disponibles para la zona de la unidad [RN03]
Y permite seleccionar únicamente un proveedor de la lista.

CA03_US008_1_26057_MX_Returns Module_Carga y selección de Patio de destino
Dado que el Agente de EOL se encuentra en el bloque "Proveedor y patio"
Cuando el usuario despliega el control "Patio de destino *"
Entonces el sistema consulta y presenta la lista de patios autorizados activos de Element compatibles con la unidad [RN04]
Y permite seleccionar únicamente un patio de destino de la lista.

CA04_US008_1_26057_MX_Returns Module_Tratamiento de propuesta original de Fecha y Horario del cliente
Dado que la solicitud cuenta con una fecha y horario propuestos originalmente por el cliente en el alta
Cuando el sistema carga el panel de "Programación de recolección"
Entonces el sistema evalúa si la fecha propuesta cumple con el lead time mínimo hábil y no coincide con un día inhábil [RN05, RN07, RN09]
Y si es válida, precarga el campo "Fecha de recolección *" y el campo "Horario *" con los valores del cliente
Y si la fecha del cliente ya expiró o es menor al lead time permitido, deja el campo de fecha vacío y muestra una etiqueta informativa indicando que la propuesta original del cliente no cumple el plazo mínimo de atención [RN09].

CA05_US008_1_26057_MX_Returns Module_Comportamiento y restricciones del componente de Fecha (DatePicker)
Dado que el Agente de EOL interactúa con el campo "Fecha de recolección *"
Cuando se despliega el componente de calendario (DatePicker)
Entonces el sistema deshabilita visualmente e impide la selección de:
  | Restricción | Referencia |
  | Todas las fechas anteriores a la fecha mínima permitida (72 hrs hábiles) | RN05 |
  | Todas las fechas posteriores al límite máximo de 30 días naturales | RN06 |
  | Todos los sábados y domingos | RN07 |
  | Todos los días festivos oficiales y cierres de patio configurados | RN07 |
Y permite seleccionar únicamente días hábiles comprendidos dentro de la ventana operativa autorizada.

CA06_US008_1_26057_MX_Returns Module_Selección de ventana horaria de recolección
Dado que el Agente de EOL se encuentra en el bloque "Programación de recolección"
Cuando despliega el control "Horario *"
Entonces el sistema presenta exactamente los cuatro bloques horarios estandarizados:
  | Bloque Horario |
  | 8:00 a 10:00 am |
  | 10:00 a 12:00 pm |
  | 12:00 a 2:00 pm |
  | 2:00 a 4:00 pm |
Y muestra una leyenda indicando el huso horario local aplicable al domicilio de la unidad [RN08]
Y permite seleccionar únicamente una opción a la vez.

CA07_US008_1_26057_MX_Returns Module_Habilitación reactiva del botón de confirmación
Dado que el Agente de EOL se encuentra en el formulario de Programación
Cuando los campos Proveedor, Patio de destino, Fecha de recolección y Horario cuentan simultáneamente con valores válidos y no existen errores de validación [RN02]
Entonces el sistema habilita automáticamente el botón de acción principal "Programar recolección ->" [RN10].

CA08_US008_1_26057_MX_Returns Module_Persistencia exitosa de la programación y avance de flujo
Dado que el botón "Programar recolección ->" se encuentra habilitado
Cuando el Agente de EOL hace clic sobre "Programar recolección ->"
Entonces el sistema guarda la asignación de Proveedor, Patio, Fecha y Horario en la solicitud
Y genera un registro de auditoría inmutable en collLog con los detalles del movimiento y usuario [RN12]
Y avanza visualmente la Etapa 2 a estado completado (icono de check) y coloca la Etapa 3 ("Entrega a patio") en estado "En curso" [RN11]
Y actualiza el estatus operativo maestro de la unidad a "Entrega a patio" [RN11]
Y actualiza el campo "Última actualización" con la fecha y hora de la transacción
Y publica el evento asíncrono para el envío de la orden de recolección al transportista vía US009 [RN14]
Y despliega un mensaje de notificación flotante (toast de éxito): "Recolección programada exitosamente".

CA09_US008_1_26057_MX_Returns Module_Reprogramación de recolección con captura obligatoria de motivo
Dado que la solicitud ya cuenta con una recolección programada y no ha registrado llegada física a patio (Etapa 3 no completada) [RN13]
Cuando el Agente de EOL modifica la fecha, horario, proveedor o patio y hace clic en "Guardar reprogramación"
Entonces el sistema despliega un modal exigiendo la selección obligatoria del "Motivo de reprogramación" (catálogo de causas) [RN13]
Y al confirmar el motivo, el sistema persiste los nuevos valores, registra en collLog los valores anteriores y nuevos junto con el motivo capturado [RN12]
Y detona el evento de actualización de orden de recolección hacia el transportista [RN14]
Y emite notificación de éxito confirmando la reprogramación.

CA10_US008_1_26057_MX_Returns Module_Control de concurrencia optimista (Conflicto de edición)
Dado que dos agentes abrieron simultáneamente la misma solicitud para programarla
Cuando el segundo agente intenta guardar su programación habiendo confirmado previamente el primer agente
Entonces el sistema detecta la colisión de versión (código HTTP 409) [RNF-06]
Y no sobrescribe los datos guardados por el primer agente
Y despliega un mensaje de alerta: "La solicitud fue actualizada previamente por otro usuario. Por favor recargue la pantalla para consultar los datos vigentes".

CA11_US008_1_26057_MX_Returns Module_Tolerancia a fallas en carga de catálogos
Dado que el Agente de EOL ingresa a la pantalla de Programación
Cuando el microservicio de catálogos maestros experimenta indisponibilidad o timeout
Entonces el sistema muestra un estado de error controlado en el formulario con el mensaje: "No fue posible cargar los catálogos requeridos. Por favor intente más tarde o contacte a soporte técnico"
Y mantiene bloqueado el botón de confirmación para evitar persistencias incompletas.
```

---

## 8. Plan de Acción Inmediato y Recomendaciones para el Analista

Para subsanar las observaciones y lograr la aprobación formal de la historia de usuario, se recomienda al analista responsable (`GGuijarroAvila` / `Beatriz, Santos`) ejecutar las siguientes acciones:

```
+------------------------------------------------------------------------------------------------------------------+
|                                             RUTA CRÍTICA DE REMEDIACIÓN                                          |
+------------------------------------------------------------------------------------------------------------------+
|  [Paso 1: Corrección Estructural]  -->  Eliminar 'US004_3' de AC01, homologar prefijos CA y completar plantilla |
|  [Paso 2: Subsanación de Gaps]     -->  Fórmula matemática 72h, descarte de RN016 y filtro geográfico           |
|  [Paso 3: Desacoplamiento RN/CA]   -->  Reemplazar texto clonado por la propuesta optimizada de la Sección 7    |
|  [Paso 4: Adopción de RNF ISO]     -->  Eliminar Anexos e integrar la matriz de RNF técnicos en Solución Técnica|
|  [Paso 5: Vínculo de Mockups]      -->  Adjuntar las imágenes de Insumos/Programación_Recolección/ en Sección 8 |
|  [Paso 6: Validación con Negocio]  -->  Formalizar cut-off de reprogramación (24h) y riesgo de falso flete      |
+------------------------------------------------------------------------------------------------------------------+
```

1. **Saneamiento Inmediato de Copy-Paste y Metadatos**:
   * Reemplazar inmediatamente el código `AC01_US004_3_...` por la nomenclatura correcta `CA01_US008_1_...`.
   * Unificar todos los criterios bajo la convención `CA01` a `CA11` (eliminando la alternancia con `AC`).
   * Regularizar la autoría y dejar el campo de aprobación como `Pendiente` hasta la sesión formal con el Product Owner / Solution Lead.
2. **Corrección de la Regla de Lead Time (RN05) y Referencias Rotas**:
   * Redactar formalmente la regla matemática de las 72 horas hábiles: especificar que son 3 días laborables completos y eliminar la confusa mención a la "fecha de evaluación".
   * Corregir la cita en `RNF02` que hace referencia a una inexistente `[RN016]`.
3. **Desacoplamiento Efectivo entre Reglas de Negocio y Criterios BDD**:
   * Adoptar la separación de responsabilidades propuesta en la **Sección 7**, asegurando que los criterios describan escenarios verificables y no copien literalmente el texto de las reglas.
   * Eliminar referencias a atributos visuales de maquetación CSS (`#C3C4C8`, `line-through`) de los criterios de aceptación.
4. **Incorporación de la Matriz de RNF bajo ISO/IEC 25010**:
   * Eliminar la sección no oficial de "Anexos".
   * Reubicar las especificaciones técnicas en la **Sección 9 (Documento de Solución Técnica)** contemplando Rendimiento, Concurrencia Optimista, Auditoría Inmutable, Seguridad RBAC y Resiliencia en el envío de correos.
5. **Integración de Diseños de Pantalla Reales**:
   * Vincular en la **Sección 8 (Diseños de Pantallas)** los artefactos visuales ya existentes en el repositorio:
     * `Insumos/Programación_Recolección/Calendarizar_recolección de la unidad.png`
     * `Insumos/Programación_Recolección/Fecha_Recolección.png`
     * `Insumos/Programación_Recolección/Horario.png`
6. **Definición de Negocio de Reprogramación y Falso Flete**:
   * Validar con Andrea Villavicencio / Manuel Nava (mesa de negocio) la regla de corte (*cut-off time*) de 24 horas y la obligatoriedad del catálogo de motivos de reprogramación para proteger a Element de sobrecostos logísticos.

---
*Informe generado y verificado bajo el estándar oficial de análisis de historias de usuario del proyecto Remarketing Tool (Copilot SDK en VS Code).*
