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
| Versión             | 1.0 (propuesta para revisión) |
| Fecha de Versión    | 2026-11-09 |
| Aprobado por         | Pendiente |
| Fecha de Aprobación | Pendiente |

## Historial de Cambios

| Versión | Motivo del Cambio | Realizado por | Fecha |
| -------- | ----------------- | ------------- | ----- |
| 1.0 | Creación inicial de la historia de usuario basada en el prototipo interactivo [Flujo Ejecutivo_v9.html](../Insumos/Flujo%20Ejecutivo_v9.html), las maquetas visuales de la carpeta [Programación_Recolección](../Insumos/Programación_Recolección/) ([Calendarizar_recolección de la unidad.png](../Insumos/Programación_Recolección/Calendarizar_recolección%20de%20la%20unidad.png), [Fecha_Recolección.png](../Insumos/Programación_Recolección/Fecha_Recolección.png), [Horario.png](../Insumos/Programación_Recolección/Horario.png)) y el requerimiento CMP000-RF005 del backlog consolidado de Remarketing Tool. | user-story-analyst | 2026-11-09 |

---

# Historia de Usuario

| Campo                       | Valor |
| --------------------------- | ----- |
| Enlace Jira/Azure DevOps    | Pendiente |
| Resumen                     | Calendarizar y programar la recolección de la unidad asignando proveedor, patio de destino, fecha y horario. |
| Título de la Historia      | US008_26057_MX_Returns Module_Calendarizar recolección de unidad |
| Requerimiento Funcional     | CMP000-RF005 |
| Estimación                 | Pendiente; por definir con el equipo de desarrollo |
| Sprint                      | Pendiente; por definir |
| Nivel de Impacto de Negocio | Alta |

---

# Descripción

En el módulo de Devoluciones (Returns Module) de la herramienta Remarketing Tool, cuando una solicitud de devolución de tipo **Recolección** se encuentra en estado **En proceso** y activa en la **Etapa 2 de 7: Programación de recolección** (fase de RECOLECCIÓN), el Agente de EOL (Ejecutivo Element) ingresa a la pantalla de detalle de la solicitud para formalizar y calendarizar la recolección física del vehículo.

El sistema despliega un panel de trabajo estructurado en dos bloques numerados:
1. **Proveedor y patio**: Permite seleccionar y confirmar el proveedor logístico/transportista asignado para ejecutar el servicio (`Kavak`, `Element`, `Otro`) y el patio físico de destino perteneciente a la red de patios de Element (`Patio Element Apodaca`, `Patio Element Tlalnepantla`, `Patio Element León`, `Patio Element Zapopan`, `Patio Element Culiacán`).
2. **Programación de recolección**: Presenta la fecha y ventana horaria propuestas por el cliente en el registro inicial, permitiendo ajustarlas o confirmarlas mediante controles especializados:
   - Selector de fecha con componente DatePicker que restringe la selección exclusivamente a días hábiles (lunes a viernes), excluyendo fines de semana y días festivos oficiales conforme a la legislación laboral mexicana, y aplicando la regla de anticipación mínima de 72 horas hábiles (Lead Time operativo) y un horizonte máximo de calendarización de un mes calendario.
   - Selector desplegable de ventanas de atención en cuatro bloques fijos (`8:00 a 10:00 am`, `10:00 a 12:00 pm`, `12:00 a 2:00 pm`, `2:00 a 4:00 pm`).

Una vez completados satisfactoriamente los cuatro campos requeridos y sin errores de validación, se habilita el botón de acción principal **"Programar recolección"**. Al confirmarse, el sistema persiste la asignación, genera un asiento de auditoría en la bitácora (`collLog`) contrastando los valores propuestos vs. los finales, transiciona la solicitud a la Etapa 3 ("Entrega a patio"), actualiza el estatus operativo de la unidad a **"Recolección programada"** y detona de manera automática el evento de notificación por correo electrónico hacia el proveedor logístico (US009).

Asimismo, si una unidad con recolección programada requiere cambios de fecha, horario, proveedor o patio antes de su recepción física, el sistema permite reprogramaciones ilimitadas registrando la trazabilidad completa de cada modificación.

### Dependencias
- **Predecesoras**:
  - `US001 / US002`: Consulta del listado y acceso al detalle de la solicitud de devolución.
  - `US003_5`: Configuración inicial del tipo de ingreso ("Recolección") con captura de fecha y horario propuestos por el cliente.
  - `US007`: Catálogos maestros activos de proveedores y patios de recepción.
- **Sucesoras**:
  - `US009`: Envío automático de correo electrónico al proveedor con la orden de recolección al confirmar la calendarización.
  - `US011`: Registro de llegada de la unidad al patio de destino (Etapa 3).

### Trazabilidad
- Prototipo interactivo de alta fidelidad: [Flujo Ejecutivo_v9.html](../Insumos/Flujo%20Ejecutivo_v9.html) (Sección Etapa 2 de 7 `Programación de recolección`, solicitud R000148).
- Evidencias visuales de diseño:
  - [Calendarizar_recolección de la unidad.png](../Insumos/Programación_Recolección/Calendarizar_recolección%20de%20la%20unidad.png): Estructura del panel, stepper de 7 etapas y bloques 1 y 2.
  - [Fecha_Recolección.png](../Insumos/Programación_Recolección/Fecha_Recolección.png): DatePicker modal, días tachados/inhábiles y mensaje de validación de 72 horas.
  - [Horario.png](../Insumos/Programación_Recolección/Horario.png): Catálogo de ventanas horarias desplegadas.
- Documento de requerimientos base: [ELEMENT-REMARKETING-AlcanceFuncionalDetallado-V01.00@20261013-1800HRS (1).docx](../docs/ELEMENT-REMARKETING-AlcanceFuncionalDetallado-V01.00@20261013-1800HRS%20(1).docx) (CMP000-RF005).

## Historia

**Como** Agente de EOL (Ejecutivo Element)

**Quiero** calendarizar y confirmar la recolección de una unidad asignando el proveedor logístico, el patio de destino, la fecha hábil y el horario de servicio

**Para** coordinar oportunamente la logística de retiro del activo con el transportista, garantizar la capacidad de recepción en el patio y actualizar el seguimiento operativo de la solicitud.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL (Ejecutivo Element) | Asigna y valida el proveedor, el patio de destino, la fecha y la ventana horaria de recolección, y ejecuta la confirmación o reprogramación en el sistema. |
| Sistema (Remarketing Tool) | Aplica las reglas de validación de días hábiles, festivos y ventanas temporales (72 horas y 1 mes); persiste los datos; registra la bitácora inalterable de auditoría; actualiza la etapa en el stepper; cambia el estatus operativo a "Recolección programada"; y detona la notificación hacia el proveedor (US009). |

---

# Criterios de Aceptación

## CA01 – Despliegue del panel de Programación de recolección en Etapa 2

**Dado que** existe una solicitud de devolución registrada con tipo de entrega "Recolección" en estatus "En proceso" [RN01]

**Cuando** el Agente de EOL accede al detalle de la solicitud y esta se encuentra activa en la Etapa 2 de 7 ("Programación de recolección")

**Entonces** el sistema muestra en el stepper de etapas el paso 2 destacado como "En curso" bajo la fase "RECOLECCIÓN"

**Y** despliega el panel de trabajo con el cintillo "ETAPA 2 DE 7 · EN CURSO", título "Programación de recolección" y texto descriptivo: *"Confirma la recolección: asigna proveedor y patio, y ajusta fecha u horario si es necesario."*

**Y** presenta el formulario estructurado en dos bloques numerados:
1. `① Proveedor y patio` con los campos: "Proveedor *" y "Patio de destino *".
2. `② Programación de recolección` con los campos: "Fecha de recolección *" y "Horario *".

---

## CA02 – Selección de Proveedor de recolección y Patio de destino

**Dado que** el Agente de EOL se encuentra en el bloque `① Proveedor y patio`

**Cuando** interactúa con el campo desplegable "Proveedor *"

**Entonces** el sistema presenta las opciones activas del catálogo: `Element`, `Kavak` y `Otro` [RN03]

**Y cuando** interactúa con el campo desplegable "Patio de destino *"

**Entonces** el sistema presenta las opciones de patios autorizados: `Patio Element Apodaca`, `Patio Element Tlalnepantla`, `Patio Element León`, `Patio Element Zapopan` y `Patio Element Culiacán` [RN04]

**Y** al seleccionar un patio, el sistema asocia internamente la dirección y los datos de contacto correspondientes a dicho patio para el expediente de la solicitud.

---

## CA03 – Precarga de Fecha y Horario propuestos por el cliente

**Dado que** la solicitud cuenta con fecha y horario capturados previamente en la solicitud de alta por el cliente

**Cuando** el sistema carga el bloque `② Programación de recolección`

**Entonces** precarga el campo "Fecha de recolección *" con la fecha propuesta formateada en lenguaje natural (ej. *"jue, 12 de noviembre de 2026"*) y muestra la nota *"Propuesta por el cliente"* [RN09]

**Y** precarga el campo "Horario *" con el bloque horario seleccionado originalmente por el cliente y muestra la nota *"Propuesto por el cliente"*

**Y** si el Agente de EOL modifica alguno de estos valores respecto a la propuesta inicial del cliente, el sistema actualiza la nota indicando: *"Modificada · el cliente propuso [fecha original]"* o *"Modificado · el cliente propuso [horario original]"* respectivamente.

---

## CA04 – Visualización y restricciones en el calendario de Fecha de recolección (DatePicker)

**Dado que** el Agente de EOL hace clic sobre el campo "Fecha de recolección *" o su icono de calendario

**Cuando** se despliega el componente modal de calendario (DatePicker)

**Entonces** el sistema presenta el encabezado con el mes y año (ej. *"Noviembre 2026"*), controles de navegación entre meses (`<` y `>`) y las columnas de días de la semana `L`, `M`, `M`, `J`, `V`, `S`, `D`

**Y** deshabilita y tacha con una línea transversal (`line-through`) en color gris (#C3C4C8) todos los días correspondientes a sábados y domingos [RN07]

**Y** deshabilita y tacha con una línea transversal (`line-through`) todos los días festivos oficiales conforme a la legislación mexicana [RN07]

**Y** al posicionar el cursor sobre un día festivo, muestra el texto identificador de la festividad oficial correspondiente.

---

## CA05 – Validación de anticipación mínima (Lead Time de 72 horas hábiles)

**Dado que** el usuario interactúa con la fecha de recolección en el DatePicker o el campo contiene un valor

**Cuando** la fecha seleccionada es menor a la fecha mínima permitida (definida como el primer día hábil posterior a 72 horas naturales a partir de la fecha de evaluación) [RN05]

**Entonces** el sistema marca el contorno del campo "Fecha de recolección *" con borde rojo (#C93B3B)

**Y** muestra debajo del campo en texto rojo el mensaje de error: *"Elige a partir del primer día hábil después de 72 horas."*

**Y** mantiene deshabilitado el botón "Programar recolección".

---

## CA06 – Validación de horizonte máximo de calendarización (1 mes calendario)

**Dado que** el usuario intenta navegar o seleccionar una fecha en el calendario

**Cuando** la fecha seleccionada es superior a un mes calendario contado a partir de la primera fecha hábil disponible (`maxPickup`) [RN06]

**Entonces** el sistema marca el campo con borde rojo (#C93B3B)

**Y** muestra el mensaje de error: *"No puede ser mayor a un mes después de la primera fecha disponible."*

**Y** deshabilita el botón de navegación hacia meses posteriores al límite permitido y mantiene deshabilitado el botón "Programar recolección".

---

## CA07 – Selección de Horario en bloques predefinidos

**Dado que** el Agente de EOL se encuentra en el bloque `② Programación de recolección`

**Cuando** despliega el control de selección "Horario *"

**Entonces** el sistema presenta exclusivamente los cuatro bloques horarios estandarizados [RN08]:
1. `8:00 a 10:00 am`
2. `10:00 a 12:00 pm`
3. `12:00 a 2:00 pm`
4. `2:00 a 4:00 pm`

**Y** al elegir un bloque, el control muestra el valor seleccionado y se resalta con el indicador visual activo (#00B4E1).

---

## CA08 – Habilitación condicional del botón "Programar recolección"

**Dado que** el Agente de EOL se encuentra editando la Etapa 2 de la solicitud

**Cuando** alguno de los cuatro campos requeridos ("Proveedor *", "Patio de destino *", "Fecha de recolección *" u "Horario *") no tenga un valor asignado, o la "Fecha de recolección *" presente un error de validación (menor a 72 horas hábiles, mayor a 1 mes, fin de semana o festivo) [RN02, RN10]

**Entonces** el botón "Programar recolección ->" permanece en estado deshabilitado (`disabled`), con fondo gris (#EEEEEF), texto atenuado (#A9AAAF) y cursor de no permitido (`not-allowed`)

**Y cuando** los cuatro campos obligatorios cuentan con valores válidos y no existe ningún mensaje de error de fecha

**Entonces** el botón "Programar recolección ->" se habilita automáticamente con fondo azul (#00B4E1), texto en blanco (#FFFFFF) y cursor tipo puntero (`pointer`).

---

## CA09 – Confirmación exitosa de la programación de recolección y transición de estatus

**Dado que** el botón "Programar recolección ->" se encuentra habilitado

**Cuando** el Agente de EOL hace clic sobre el botón "Programar recolección ->"

**Entonces** el sistema guarda y persiste la asignación de Proveedor, Patio de destino, Fecha de recolección y Horario en el registro de la solicitud

**Y** genera una entrada en la bitácora inalterable de auditoría (`collLog`) con la acción *"Programación de recolección"*, detallando si los valores coincidieron con la propuesta del cliente o si existieron diferencias (ej. *"Fecha: [original] → [nueva] · Horario: [original] → [nuevo]"*), el nombre del usuario ejecutor y la fecha/hora en formato ISO [RN12]

**Y** avanza la solicitud en el stepper visual, marcando la Etapa 2 como completada (con icono de verificación check) y situando la Etapa 3 ("Entrega a patio") en estado "En curso" [RN11]

**Y** actualiza el estatus operativo de la unidad a **"Recolección programada"** [RN11]

**Y** actualiza el encabezado de la solicitud con la fecha y hora actual en el campo "Última actualización"

**Y** detona el evento de envío automático de correo electrónico con la orden de recolección dirigida al proveedor logístico asignado (US009) [RN14].

---

## CA10 – Reprogramación de recolección

**Dado que** una solicitud ya cuenta previamente con una recolección programada y no ha registrado aún su llegada física al patio (Etapa 3 no completada)

**Cuando** el Agente de EOL modifica la fecha, el horario, el proveedor o el patio de destino y confirma los cambios

**Entonces** el sistema actualiza la programación sin imponer un límite máximo a la cantidad de reprogramaciones permitidas [RN13]

**Y** registra un nuevo evento en la bitácora de auditoría indicando la reprogramación, los valores anteriores, los valores nuevos, el usuario y el timestamp correspondiente.

---

## CA11 – Comportamiento ante indisponibilidad de catálogos o error técnico

**Dado que** el sistema intenta cargar las opciones de proveedores o patios de destino

**Cuando** ocurre una falla en el servicio de catálogos o no existen registros activos

**Entonces** el sistema muestra los selectores deshabilitados con el texto *"Sin opciones disponibles"*

**Y** mantiene deshabilitado el botón "Programar recolección ->" e informa al usuario mediante una alerta no intrusiva para evitar registros incompletos.

---

# Fuera de Alcance

- Solicitudes configuradas con tipo de ingreso **"Entrega directa"** (donde el cliente traslada la unidad directamente al patio de recepción; este flujo no requiere asignación de transportista ni programación de recolección y se gestiona en su respectiva historia de entrega).
- Generación del formato, plantilla y envío efectivo del correo electrónico de notificación al proveedor logístico (funcionalidad especificada y gestionada en la historia [US009](../Entregables/HU-PB-009-Enviar-correo-con-la-solicitud-de-recoleccion-al-proveedor.md)).
- Registro de confirmación de llegada, inspección de odómetro y recepción de evidencias fotográficas de la unidad en el patio de destino (funcionalidad gestionada en la historia [US011](../Entregables/HU-PB-011-Registrar-confirmacion-de-llegada-a-patio.md)).
- Creación, modificación o baja administrativa de proveedores logísticos o patios de Element en los catálogos maestros del sistema.
- Cancelación o desflote de la solicitud de devolución (gestionado en la historia [US006](../Entregables/HU-PB-006-Modificar-la-solicitud-de-devolucion-de-unidades.md)).

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01 | Ámbito de aplicabilidad | La funcionalidad de calendarizar recolección aplica exclusivamente a solicitudes de devolución en estado "En proceso", cuyo tipo de entrega sea "Recolección" y que se encuentren activas en la Etapa 2 de 7 ("Programación de recolección"). |
| RN02 | Obligatoriedad de datos | Para poder confirmar la programación de una recolección, es obligatorio que el usuario seleccione un Proveedor, un Patio de destino, una Fecha de recolección válida y un Horario. No se permiten registros parciales. |
| RN03 | Catálogo de Proveedores de recolección | El campo "Proveedor" únicamente admitirá valores provenientes del catálogo maestro de proveedores de transporte/logística de recolección (`Element`, `Kavak`, `Otro`). |
| RN04 | Catálogo de Patios de destino | El campo "Patio de destino" únicamente admitirá valores correspondientes a los patios autorizados de Element (`Patio Element Apodaca`, `Patio Element Tlalnepantla`, `Patio Element León`, `Patio Element Zapopan`, `Patio Element Culiacán`). Cada patio cuenta con dirección física y contacto responsable predefinido. |
| RN05 | Anticipación mínima (Lead Time de 72 horas hábiles) | La fecha de recolección no puede ser anterior al primer día hábil posterior a transcurridas 72 horas naturales a partir de la fecha de evaluación (`minPickup`). Si el usuario captura o selecciona una fecha menor a este umbral, el sistema marcará el campo con error y mostrará el mensaje: *"Elige a partir del primer día hábil después de 72 horas."* |
| RN06 | Horizonte máximo de calendarización | La fecha de recolección no podrá superar un mes calendario contado a partir de la primera fecha hábil disponible (`maxPickup`). Fechas posteriores se considerarán fuera de ventana y mostrarán el error: *"No puede ser mayor a un mes después de la primera fecha disponible."* |
| RN07 | Exclusión de días inhábiles y festivos oficiales | Las fechas de recolección solo podrán programarse de lunes a viernes. Quedan expresamente inhabilitados los sábados y domingos, así como los días festivos obligatorios estipulados por el artículo 74 de la Ley Federal del Trabajo en México: 1 de enero (Año Nuevo), primer lunes de febrero (Día de la Constitución), tercer lunes de marzo (Natalicio de Benito Juárez), 1 de mayo (Día del Trabajo), 16 de septiembre (Día de la Independencia), 1 de octubre cada 6 años (Transmisión del Poder Ejecutivo Federal), tercer lunes de noviembre (Día de la Revolución) y 25 de diciembre (Navidad). |
| RN08 | Bloques horarios estandarizados | Las ventanas de horario para recolección de unidades se ofrecen en cuatro bloques cerrados de dos horas: `8:00 a 10:00 am`, `10:00 a 12:00 pm`, `12:00 a 2:00 pm` y `2:00 a 4:00 pm`. |
| RN09 | Precarga y trazabilidad de propuestas del cliente | El sistema precarga por defecto la fecha y el horario propuestos por el cliente durante el alta de la solicitud. Si el Agente de EOL modifica alguno de estos valores para ajustarse a la capacidad operativa del proveedor o patio, el sistema mantiene visible la nota informativa de modificación y registra ambos valores en bitácora. |
| RN10 | Habilitación condicional del botón de acción | El botón "Programar recolección" se mantendrá deshabilitado mientras falte alguno de los cuatro campos obligatorios o cuando el campo de fecha contenga un mensaje de error activo. Se habilitará únicamente cuando se cumpla la condición lógica: `Proveedor != nulo AND Patio != nulo AND Fecha != nulo AND Horario != nulo AND ErrorFecha == falso`. |
| RN11 | Transición de etapa y estatus operativo | Al confirmar la recolección, la Etapa 2 de 7 concluye y el flujo avanza a la Etapa 3 ("Entrega a patio"). El estatus operativo global de la unidad en el módulo de tracking cambia a **"Recolección programada"**. |
| RN12 | Auditoría y bitácora inalterable | Toda confirmación o reprogramación de recolección genera un registro en la bitácora inalterable (`collLog`) que almacena: ID del usuario, fecha y hora ISO del movimiento, tipo de acción ("Programación de recolección") y el detalle comparativo entre los valores propuestos y los confirmados. |
| RN13 | Reprogramaciones ilimitadas | Mientras la unidad no haya sido recibida físicamente en el patio (Etapa 3 no completada), el sistema permitirá realizar reprogramaciones sin límite en el número de cambios, garantizando el registro de auditoría de cada modificación. |
| RN14 | Detonación de notificación a proveedor | La confirmación exitosa de la programación de recolección actúa como disparador inmediato para el servicio de envío de correo electrónico hacia el proveedor seleccionado con los datos del servicio (orden de recolección, VIN, placas, patio y fecha/hora), conforme a las especificaciones de la historia US009. |

---

# Diseños de Pantallas

## Pantalla Principal

Diseño general de la vista de detalle de la solicitud en la Etapa 2 de 7 ("Programación de recolección"). Muestra la cabecera de la solicitud (breadcrumb `Devoluciones > R000148`, metadatos de creación, actualización y días hábiles transcurridos, ID de solicitud con badge `En proceso`, VIN, cliente y botones de acción), el stepper de 7 etapas con la fase RECOLECCIÓN en curso y el panel de programación.

**Referencia:**

* Enlace: Prototipo funcional interactivo
* Imagen: [Calendarizar_recolección de la unidad.png](../Insumos/Programación_Recolección/Calendarizar_recolección%20de%20la%20unidad.png)
* Archivo: [Flujo Ejecutivo_v9.html](../Insumos/Flujo%20Ejecutivo_v9.html)

---

## Vista de Detalle

Diseño del panel de trabajo central correspondiente a la **ETAPA 2 DE 7 · EN CURSO** con sus dos bloques interactivos:
1. `① Proveedor y patio`: selectores desplegables para "Proveedor *" (con valor `Kavak`) y "Patio de destino *" (`Selecciona una opción`).
2. `② Programación de recolección`: input interactivo para "Fecha de recolección *" (con valor `jue, 12 de noviembre de 2026`) y selector de "Horario *" (`10:00 a 12:00 pm`), junto con el botón de acción alineado a la derecha `[Programar recolección ->]`.

**Referencia:**

* Enlace: Prototipo funcional interactivo
* Imagen: [Calendarizar_recolección de la unidad.png](../Insumos/Programación_Recolección/Calendarizar_recolección%20de%20la%20unidad.png)
* Archivo: [Flujo Ejecutivo_v9.html](../Insumos/Flujo%20Ejecutivo_v9.html)

---

## Ventanas Modales

1. **Selector de fecha (DatePicker modal)**: Ventana emergente desplegada sobre el campo "Fecha de recolección *", que muestra el calendario mensual con navegación `<` y `>`, días de L a D, días inhábiles y festivos tachados, y mensaje de error en caso de seleccionar fechas fuera de ventana.
   - **Referencia imagen:** [Fecha_Recolección.png](../Insumos/Programación_Recolección/Fecha_Recolección.png)
2. **Menú desplegable de Horario**: Lista emergente de opciones del campo "Horario *" con los cuatro rangos de dos horas predefinidos.
   - **Referencia imagen:** [Horario.png](../Insumos/Programación_Recolección/Horario.png)

---

## Exportaciones

No aplica una exportación específica para este panel. La pantalla general de detalle de la solicitud cuenta con el botón de cabecera `[Descargar PDF]` que exporta el expediente completo con el avance del flujo, documentado en su correspondiente historia de usuario.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v9.html](../Insumos/Flujo%20Ejecutivo_v9.html)

---

## Estado Sin Información

Cuando los catálogos maestros de proveedores o patios no devuelvan registros activos o se presente una falla de conectividad con el servicio correspondiente, los campos desplegables mostrarán el texto `"Sin opciones disponibles"`, se mantendrán inactivos y el botón `[Programar recolección ->]` permanecerá bloqueado.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: No definido

---

## Mensajes de Error y Validaciones

Diseño e implementación de validaciones visuales en línea para el formulario:
1. **Validación de anticipación menor a 72 horas hábiles**: Campo "Fecha de recolección *" marcado con borde rojo (#C93B3B) y mensaje de texto inferior en rojo:
   `Elige a partir del primer día hábil después de 72 horas.`
2. **Validación de horizonte mayor a 1 mes calendario**: Mensaje de error inferior en rojo:
   `No puede ser mayor a un mes después de la primera fecha disponible.`
3. **Validación de campos obligatorios faltantes**: Botón `[Programar recolección ->]` deshabilitado con estilo atenuado (#EEEEEF / #A9AAAF).

**Referencia:**

* Enlace: Prototipo funcional interactivo
* Imagen: [Fecha_Recolección.png](../Insumos/Programación_Recolección/Fecha_Recolección.png)
* Archivo: [Flujo Ejecutivo_v9.html](../Insumos/Flujo%20Ejecutivo_v9.html)

---

## Aprobación de Diseño

| Campo                | Valor |
| -------------------- | ----- |
| Aprobado por         | Pendiente de revisión por Diseñador UX/UI y Product Owner |
| Rol                  | UX/UI Designer / Product Owner Remarketing Tool |
| Fecha de Aprobación | Pendiente |

---

# Documento de Solución Técnica

## Enlace al Documento Técnico

* URL: Pendiente de asignación en repositorio de arquitectura
* Repositorio: `Raquelizue23/elementIA`
* Documento: [IMI-TSD — Plantilla por Feature _ Technical Solution Design](../docs/Templates/IMI-TSD%20%E2%80%94%20Plantilla%20por%20Feature%20_%20Technical%20Solution%20Design-211026-180942.pdf)

---

## Consideraciones Técnicas

### Arquitectura

- **Front-End**: Se reutilizan los componentes de interfaz de usuario, diseño visual (Outfit/Sans-Serif), componentes de formulario (Select, DatePicker accesible) y la arquitectura de flujo SPA existente conforme a la directriz `RNF-001`. El estado local del formulario de asignación se gestiona mediante un borrador temporal (`assignDraft`) para validar en caliente la habilitación del botón de envío (`schedOk`).
- **Back-End**: Arquitectura basada en microservicios y APIs RESTful. La operación de programación se implementa mediante un endpoint transaccional que valida consistencia de negocio, persiste la asignación, escribe en la tabla histórica de bitácora y publica el evento en el bus de mensajería para notificación asíncrona.

### APIs e Integraciones

- `GET /api/v1/catalogs/pickup-carriers`: Consulta de transportistas activos (`CARRIERS`).
- `GET /api/v1/catalogs/element-patios`: Consulta de patios autorizados con direcciones físicas y teléfonos de contacto (`PATIOS`).
- `PUT /api/v1/returns/requests/{requestId}/pickup-schedule`: Endpoint de confirmación y calendarización que recibe `carrierId`, `patioId`, `collectDate` y `timeSlot`.
- `Servicio de Calendario Hábil`: Módulo utilitario que calcula la ventana mínima de 72 horas hábiles (`minPickup`), horizonte máximo (`maxPickup`) y la matriz de días festivos oficiales en México para bloquear fechas inválidas.
- `Publicación de Evento (US009)`: Evento `ReturnPickupScheduledEvent` consumido por el servicio de notificaciones para despachar el correo al transportista con los datos de recolección.

### Modelo de Datos

- **Entidad `PickupSchedule` / Asignación**:
  - `id`: Identificador único (UUID).
  - `request_id`: Llave foránea a la solicitud de devolución (`R000148`).
  - `carrier`: Proveedor de recolección (`Element`, `Kavak`, `Otro`).
  - `patio`: Nombre y referencia del patio de destino.
  - `collect_date`: Fecha programada (ISO `YYYY-MM-DD`).
  - `time_slot`: Ventana de horario (`TIMES`).
  - `is_rescheduled`: Booleano que indica si es una reprogramación.
  - `created_by`, `created_at`, `updated_by`, `updated_at`: Metadatos de auditoría.
- **Entidad `RequestAuditLog` / Bitácora (`collLog`)**:
  - `id`: Identificador de auditoría.
  - `request_id`: Llave foránea a la solicitud.
  - `user_id`: Identificador del usuario que ejecutó la acción.
  - `action`: Acción realizada (*"Programación de recolección"*).
  - `detail`: Detalle descriptivo de los cambios realizados y valores propuestos vs. confirmados.
  - `timestamp`: Marca de tiempo en formato ISO.

### Seguridad

- Reutilización de los mecanismos existentes de autenticación OAuth2 / JWT y control de acceso basado en roles (`RNF-002`).
- Restricción del permiso de confirmación y reprogramación de recolección exclusivamente a usuarios con rol `Agente de EOL` / `Ejecutivo Element`.
- Validación y sanitización estricta de parámetros en servidor para garantizar que las fechas y horarios cumplan con las reglas de negocio independientemente de las validaciones de Front-End.

### Supuestos

- Los proveedores de transporte cuentan con capacidad operativa para recibir órdenes de recolección en los bloques de dos horas definidos.
- Las cuentas de correo electrónico de los proveedores en catálogo están vigentes y debidamente verificadas para garantizar la entrega de la notificación en US009.
- El huso horario de referencia para el cálculo de las 72 horas hábiles corresponde a la zona horaria del centro de México (America/Mexico_City).

### Riesgos

- **Discrepancia en calendarios festivos locales**: Días inhábiles específicos del municipio del patio que no formen parte de la Ley Federal del Trabajo nacional podrían generar citas en días donde el patio esté cerrado; se recomienda parametrizar festivos por patio en una fase posterior.
- **Sobrecupo en patios de destino**: Si un patio alcanza su capacidad máxima en un bloque horario, actualmente no existe una regla de bloqueo por aforo máximo; requiere definición futura con el equipo de operaciones de patios.
