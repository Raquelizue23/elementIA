# Informe de Peer Review: US011 - Solicitar y relacionar OT de baja de placas

| Metadato | Detalle |
| :--- | :--- |
| **Proyecto** | 26057 MX Vehicles Returns Module (Remarketing Tool) |
| **Módulo** | Devoluciones / Etapa 5 - Baja de placas |
| **Artefacto Evaluado** | [US011_26057_MX_Returns Module_Solicitar y relacionar OT de baja de placas.docx](c:/Element/elementIA/Insumos/US011_26057_MX_Returns%20Module_Solicitar%20y%20relacionar%20OT%20de%20baja%20de%20placas.docx) |
| **Historia Refinada Revisada** | [US011_26057_MX_Returns Module_Solicitar y relacionar OT de baja de placas.md](c:/Element/elementIA/Entregables/US011_26057_MX_Returns%20Module_Solicitar%20y%20relacionar%20OT%20de%20baja%20de%20placas.md) |
| **Autor de la Fuente** | Pendiente de identificar |
| **Versión/Fuente** | Documento US011 sin control de cambios |
| **Fecha de Evaluación** | 20 de noviembre de 2026 |
| **Rol Evaluador** | Revisor de Análisis / User Story Analyst |
| **Marco de Referencia** | [SKILL.md - user-story-analyst](c:/Element/elementIA/.github/skills/user-story-analyst/SKILL.md), [PEP1-UserStoryTemplate.md](c:/Element/elementIA/.github/skills/user-story-analyst/assets/PEP1-UserStoryTemplate.md), Criterios INVEST y Gherkin BDD |

---

## 1. Resumen Ejecutivo y Dictamen

**NO APROBADO / REQUIERE DECISIÓN EXPLÍCITA DE NEGOCIO ANTES DE DESARROLLO**

La fuente US011 confirma únicamente dos elementos: el llenado será manual y, por el momento, no habrá conexión con Collateral. El identificador debe ser alfanumérico y solo se deben registrar la fecha de solicitud y la fecha de cierre.

La historia refinada amplió significativamente el alcance: incluye solicitud integrada a Collateral, validación del número, estados "En trámite" y "Cerrada", actualización de estatus y bloqueo/desbloqueo de la transición a "Venta o Subasta". Esas capacidades aparecen en el prototipo V13.1, pero no forman parte de una decisión aprobada por la fuente y pueden contradecir el alcance manual del MVP. Aunque el prototipo aporta información visual útil, no debe usarse para fijar contratos, formatos, estados o llamadas externas.

Se requieren antes de aprobar: definir el mecanismo MVP (manual, integración o ambos); confirmar cuándo se permite registrar/relacionar la OT; fijar formato y unicidad del identificador; definir origen y edición de las fechas; decidir si el cierre es manual o consultado; y establecer el bloqueo real de avance.

---

## 2. Hechos Confirmados, Ambigüedades y Propuestas

| Tipo | Elemento | Evidencia |
| :--- | :--- | :--- |
| **Confirmado** | El llenado se documentará manualmente. | Documento fuente US011 |
| **Confirmado** | No habría por ahora conexión con la aplicación Collateral. | Documento fuente US011 |
| **Confirmado** | Debe existir un campo alfanumérico para el número de OT. | Documento fuente US011 |
| **Confirmado** | Solo se permitiría registrar fecha de solicitud y fecha de cierre. | Documento fuente US011 |
| **Pendiente** | Qué usuario/rol puede capturar, modificar o cerrar la OT. | No definido en el documento fuente |
| **Pendiente** | Cuando se habilita la captura en el flujo. | No se indica si depende de llegada a patio, documentación completa o ambos |
| **Pendiente** | Si las fechas son obligatorias, editables o informadas por el sistema. | La fuente solo dice que se pueden registrar |
| **Pendiente** | Formato, longitud, prefijos, caracteres permitidos y unicidad del número. | Solo se declara "alfanumérico" |
| **Pendiente** | Si una OT puede ser capturada para otra solicitud o unidad. | No existe regla de unicidad en la fuente |
| **Pendiente** | Quién define el cierre y qué evento habilita el cambio a "Cerrada". | No definido sin integración |
| **Propuesta del prototipo** | Solicitud automática a Collateral, validación, estados "Sin OT", "En trámite" y "Cerrada", actualización y bloqueo de avance. | Flujo Ejecutivo V13.1 |
| **Propuesta de la historia refinada** | Los mecanismos manual e integrado podrían coexistir. | US011 refinada; debe validarse contra el texto de la fuente |

---

## 3. Huecos Funcionales

| ID | Hueco / Severidad | Evidencia y impacto | Acción requerida |
| :--- | :--- | :--- | :--- |
| **G01 - Bloqueante** | Contradicción entre MVP manual y prototipo integrado | La fuente indica que no habrá conexión y que el llenado será manual. V13.1 muestra "Solicitar", "Validar", "OT encontrada en Collateral" y "Actualizar estatus". Si se implementan ambos mecanismos sin decisión, se construirá alcance no aprobado y se duplicarán datos. | Aprobar uno de estos modos: solo manual, integrado o manual como contingencia explícita. Definir en cada caso las acciones visibles y los datos persistidos. |
| **G02 - Bloqueante** | Origen y definición del estado de cierre | Sin integración, no se sabe quién acredita el cierre ni quién puede registrarlo. V13.1 presenta "Cerrada", hitos "Creada" y "Cerrada", y permite continuar. | Aprobar el significado operativo de "cerrada" y el rol autorizado para registrar el cierre. |
| **G03 - Crítico** | Prerrequisitos funcionales no definidos | La historia refinada menciona llegada y documentación pendiente de confirmación. US010 confirma que la documentación válida habilita la Etapa 5 y US011 representa el bloqueo de avance. Falta una precondición única y verificable para la captura de OT. | Redactar el preámbulo verificable: condición de etapa, llegada/documentación y perfil autorizado. |
| **G04 - Crítico** | Formato del número de OT incompleto | "Alfanumérico" no define longitud, prefijo, mayúsculas, guiones, espacios ni valores válidos. V13.1 limita en código la captura a 20 caracteres y convierte a mayúsculas, pero esa limitación no está aprobada en el documento fuente. | Definir formato de negocio o dejar cualquier alfanumérico aprobado; fijar longitud máxima solo con autorización. |
| **G05 - Crítico** | Ausencia de unicidad y asociación | No se indica si una OT puede relacionarse con varias solicitudes o si debe reutilizarse por unidad. Esto puede permitir asociaciones incorrectas. | Definir la regla de unicidad por solicitud/unidad y cómo responder ante una OT ya relacionada. |
| **G06 - Alto** | Reglas incompletas de fechas | No se define si la fecha de solicitud y la fecha de cierre son obligatorias, quién las captura, qué zona horaria usan ni si pueden modificarse. | Agregar reglas de captura, obligatoriedad, validación temporal y auditoría. |
| **G07 - Alto** | Validación temporal ausente | No se indica si una fecha puede ser futura, si cierre puede ser anterior a solicitud ni si se permite fecha retroactiva. | Definir rangos: cierre >= solicitud, fechas no futuras salvo una excepción aprobada, y comportamiento de corrección. |
| **G08 - Alto** | El prototipo no especifica persistencia ni auditoría | V13.1 muestra estados e hitos, pero no demuestra qué usuario, fecha/hora o origen de datos quedan registrados. | Definir campos, actor, fecha/hora, origen manual/integrado y evento de auditoría. |
| **G09 - Alto** | Estados y transición de avance no sustentados por el DOCX | "Sin OT", "En trámite", "Cerrada" y el bloqueo de "Venta o Subasta" están visibles en el prototipo, no en la fuente. | Confirmar estos estados y codificar una única regla de desbloqueo. |
| **G10 - Alto** | Comportamiento ante modificación o relación incorrecta | No se describe edición, reemplazo, desvinculación ni reversión del número o fechas. | Aprobar qué operaciones admite el usuario y quién autoriza una corrección. |
| **G11 - Medio** | Mensajes y UX no aprobados | El prototipo usa mensajes de validación y estados simulados; la fuente no fija textos ni diseños. | Definir mensajes de éxito, inválido, duplicado, servicio no disponible y cierre registrable. |
| **G12 - Medio** | Integración contradictoria de datos y responsabilidades | La historia refinada conserva un escenario de solicitud API y otro manual. Sin contrato, no hay forma verificable de definir resultados o errores. | Separar claramente el MVP manual de cualquier integración futura o documentar el contrato aprobado. |

---

## 4. Ambigüedades y Decisiones que Bloquean

### A01 - Interacción manual vs. integración

La fuente dice "no habría por ahora conexión" y "llenado manual". V13.1 presenta una solicitud a Collateral y una alternativa de captura/validación.

**Pregunta bloqueante:** ¿Cuál será el comportamiento aprobado para el MVP?

Opciones a decidir:

1. Solo captura manual del número y fechas.
2. Captura manual principal con consulta opcional de estado solo si existe integración.
3. Solicitud y validación integradas con Collateral, sin captura manual.
4. Integración y captura manual como alternativas expresamente aprobadas.

### A02 - Precondición para registrar la OT

El prototipo se encuentra en la Etapa 5, mientras otras historias ubican la llegada a patio antes de documentación y la documentación completa como habilitador de la Etapa 5.

**Pregunta bloqueante:** ¿La OT puede capturarse después de llegada a patio, después de validar la documentación o al entrar a la Etapa 5?

### A03 - Registro del cierre

La fuente permite registrar una fecha de cierre, pero no explica si es un dato manual o una confirmación de Collateral.

**Pregunta bloqueante:** ¿El usuario escribe la fecha de cierre o el sistema la obtiene de una fuente externa? ¿Se exige evidencia o solo fecha?

### A04 - Estado de la OT

El prototipo usa "Sin OT", "En trámite" y "Cerrada".

**Pregunta bloqueante:** ¿Son estados aprobados del MVP manual y, de serlo, quién puede cambiarlos? ¿Debe existir un estado intermedio adicional?

### A05 - Avance a venta

V13.1 mantiene bloqueado el avance a "Venta o Subasta" mientras no haya OT cerrada.

**Pregunta bloqueante:** ¿Esta regla aplica a todos los tipos de ingreso y todas las unidades, o existen excepciones aprobadas?

---

## 5. Comentario Específico del Prototipo V13.1

El prototipo representa:

- El estado inicial "Sin OT relacionada" y "Sin OT".
- Un campo para capturar el identificador y un botón "Validar".
- Simulación de respuesta "OT encontrada en Collateral".
- Estados "En trámite" y "Cerrada".
- Hitos visuales "Creada" y "Cerrada".
- Acciones "Actualizar estatus" y solicitud de baja.
- Bloqueo del avance a "Venta o Subasta" hasta cumplir la condición visual de OT cerrada.

El código interno del prototipo fija una simulación específica:

- Convierte el identificador a mayúsculas.
- Permite caracteres alfanuméricos y guiones.
- Limita el campo a 20 caracteres.
- Acepta ejemplares de cinco dígitos en algunas simulaciones.
- Genera números cuando solicita la baja.

Estas reglas son de demostración y no están respaldadas por el DOCX. No deben trasladarse al backlog como Confirmado.

El prototipo sí permite aclarar una propuesta de UX:

- Debe existir un estado vacío reconocible.
- Debe mostrarse el número relacionado una vez asociado.
- Debe mostrarse el estado actual.
- Debe existir una acción de consulta/actualización si se aprueba la integración.
- El bloqueo de avance debe explicarse al usuario.

---

## 6. Evaluación contra la Plantilla PEP1

| Sección | Estado | Observación |
| :--- | :--- | :--- |
| Control de Cambios | **Parcial** | La historia refinada tiene versión 2.0 y fecha; falta aprobador real y fecha de aprobación. |
| Historia de Usuario | **Parcial** | Resume, título y requerimiento están presentes; estimación, sprint e impacto quedan pendientes. |
| Descripción | **Parcial** | Explica contradicciones y dependencias, pero mezcla Confirmado, propuesta y prototipo. |
| Roles Involucrados | **Parcial** | Identifica usuario operativo, Collateral y módulo, pero el rol operativo exacto y los permisos no están aprobados. |
| Criterios de Aceptación | **NO APROBADO** | Varias reglas dependen de integración no aprobada y de formatos/estados no confirmados. |
| Fuera de Alcance | **Parcial** | Cubre la ejecución física y la gestión comercial, pero no excluye explícitamente integración ni automatismo. |
| Reglas de Negocio | **NO APROBADO** | Varias reglas tienen decisiones pendientes y deberían convertirse en preguntas hasta recibir aprobación. |
| Diseños de Pantallas | **Parcial** | Hay referencias al prototipo, pero no diseño aprobado ni estado de aprobación. |
| Documento de Solución Técnica | **Pendiente** | La integración, modelo de datos, seguridad y arquitectura permanecen indefinidos. |

---

## 7. Evaluación INVEST

| Criterio | Resultado | Observación |
| :--- | :--- | :--- |
| **Independent** | **No cumple** | Depende de llegada/documentación y está bloqueada por decisiones de Collateral y venta. |
| **Negotiable** | **No cumple todavía** | Mezcla decisiones de integración y datos como supuestos ya incluidos. |
| **Valuable** | **Cumple** | Permite trazabilidad de la baja y evita continuar sin OT cerrada. |
| **Estimable** | **No cumple** | API vs. manual, modelo de datos y estados impiden estimar con precisión. |
| **Small** | **Parcial** | Si se mantiene manual, es pequeño; en forma híbrida incluye integración, consulta y cierre, y debe dividirse. |
| **Testable** | **No cumple** | El formato, unicidad, prerrequisitos, origen de fechas y estado cerrado no son observables ni verificables hoy. |

---

## 8. Recomendación de Refinamiento

1. Mantener como alcance mínimo confirmado del MVP: captura manual de OT alfanumérica y registro de fecha de solicitud y fecha de cierre.
2. Quitar temporalmente de los criterios aprobados toda solicitud/validación automática contra Collateral hasta obtener un contrato confirmado.
3. Si negocio aprueba integración, separar en una historia o capability técnica independiente:
   - Solicitud de OT en Collateral.
   - Validación de OT existente.
   - Consulta/actualización de estado.
   - Manejo de errores y reintentos.
4. Agregar criterios Gherkin únicamente para comportamientos confirmados:
   - Mostrar estado vacío.
   - Capturar número alfanumérico válido.
   - Rechazar número vacío o no alfanumérico según la regla aprobada.
   - Registrar fecha de solicitud.
   - Registrar fecha de cierre.
   - Impedir avance si no está cerrada, solo si negocio aprueba la regla.
5. Definir el rol autorizado, prerrequisitos, unicidad, correcciones, auditoría y mensajes.
6. Usar V13.1 como referencia visual, no como contrato funcional ni técnico.

---

## 9. Preguntas para Negocio/Técnica

1. ¿El MVP no tendrá integración con Collateral y solo permitirá captura manual?
2. ¿Quién puede solicitar, capturar, validar, modificar y cerrar una OT?
3. ¿La unidad debe tener llegada confirmada y documentación validada antes de habilitar la etapa?
4. ¿Debe existir validación de formato o solo aceptar texto alfanumérico?
5. ¿Qué longitud máxima se acepta y se permiten prefijos, guiones o espacios?
6. ¿Una OT puede relacionarse con más de una unidad o solicitud?
7. ¿La fecha de solicitud y la fecha de cierre son obligatorias, editables y de captura manual?
8. ¿Las fechas se registran con hora y zona horaria, o solo con fecha?
9. ¿Qué significa "cerrada" y quién puede registrarla sin integración?
10. ¿Debe bloquearse "Venta o Subasta" mientras la OT no esté cerrada?
11. ¿Se permite corregir o desvincular una OT ya relacionada?
12. ¿Qué ocurre si el número es inválido, duplicado o si Collateral no está disponible?

---

## 10. Dictamen Final

El documento US011 contiene el núcleo mínimo confirmado, pero no alcanza una especificación completa. La historia refinada mejora la trazabilidad al describir estados y UX del prototipo, pero no puede aprobarse mientras mantenga simultáneamente integración y operación manual sin una decisión explícita.

**Estado:** NO APROBADO.

**Condición para aprobación:** Resolver como mínimo G01-G05, acordar G06-G10 y actualizar criterios, reglas, diseñadores y diseño técnico con decisiones confirmadas.
