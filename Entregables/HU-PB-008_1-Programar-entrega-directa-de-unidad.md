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
| Versión             | 1.0 |
| Fecha de Versión    | 2026-11-12 |
| Aprobado por         | Pendiente |
| Fecha de Aprobación | Pendiente |

## Historial de Cambios

| Versión | Motivo del Cambio | Realizado por | Fecha |
| -------- | ----------------- | ------------- | ----- |
| 1.0 | Creación inicial de la historia de usuario para Programación de Entrega Directa en patio a partir de maquetas de pantalla (Pantalla_EntregaDirecta.png, Fecha_EntregaDirecta.png, Patio_Destino.png, Horario.png) y lógica del prototipo interactivo (Flujo Ejecutivo_v10_2.html). | user-story-analyst | 2026-11-12 |

---

# Historia de Usuario

| Campo                       | Valor |
| --------------------------- | ----- |
| Enlace Jira/Azure DevOps    | Pendiente |
| Resumen                     | Programar entrega directa de unidad en patio |
| Título de la Historia      | US008_1_26057_MX_Returns Module_Programar entrega directa de unidad en patio |
| Requerimiento Funcional     | CMP000-RF005-ED |
| Estimación                 | Pendiente; no definida en el backlog |
| Sprint                      | Pendiente; no definido |
| Nivel de Impacto de Negocio | Alto |

---

# Descripción

Esta historia de usuario describe la funcionalidad correspondiente a la **Etapa 2 de 7 (Programación)** del flujo de seguimiento de devoluciones cuando la solicitud fue registrada bajo la modalidad de **Entrega directa** (el cliente o conductor traslada y entrega la unidad directamente en el patio de Element, sin requerir servicio de grúa o proveedor de recolección).

La pantalla permite al Agente de EOL (Ejecutivo de Element) confirmar y programar la recepción de la unidad mediante dos secciones secuenciales:
1. **Patio de destino:** Asignación del patio autorizado donde se recibirá físicamente el vehículo a partir del catálogo institucional de patios de Element. En esta modalidad no se muestra ni se solicita asignación de proveedor de transporte/grúa.
2. **Programación de entrega:** Selección o ajuste de la fecha y bloque de horario para la entrega.
   - El selector de fecha implementa un calendario dinámico que calcula y restringe las fechas permitidas cumpliendo la regla de negocio mandatoria de **antelación mínima de 72 horas hábiles** a partir de la fecha de registro o actual, bloqueando fines de semana (sábados y domingos) y días festivos oficiales en México.
   - El selector de horario permite seleccionar una de las ventanas predefinidas de atención del patio.
   - Si el cliente sugirió fecha y horario durante el alta de la solicitud, el sistema los precarga e indica visualmente si los valores se conservan o fueron modificados por el ejecutivo.

Al confirmar con el botón **"Programar entrega"**, el sistema valida la completitud de la información, persiste la programación, genera el registro correspondiente en la bitácora de auditoría (`collLog`), actualiza el estatus de la unidad a **"Entrega programada"** y avanza la solicitud a la **Etapa 3 de 7 (Entrega a patio)**.

**Dependencias:**
- Solicitud de devolución activa y aprobada en etapa previa (Etapa 1: Validación de datos / Solicitud creada) con tipo de ingreso (`delivery`) igual a "Entrega directa".
- Catálogo de patios de Element activo y disponible.
- Calendario oficial de días inhábiles y festivos de México configurado en el sistema.

**Trazabilidad:**
- [Prototipo interactivo Flujo Ejecutivo_v10_2.html](../Insumos/Flujo%20Ejecutivo_v10_2.html) (Módulos `rule.assign`, `minPickupD`, `pickupErr`, `PATIOS`, `TIMES`, `direct = r.f.delivery === 'Entrega directa'`).
- Maqueta general: [Pantalla_EntregaDirecta.png](../Insumos/Programación_Entrega%20Directa/Pantalla_EntregaDirecta.png).
- Selector de fecha y calendario: [Fecha_EntregaDirecta.png](../Insumos/Programación_Entrega%20Directa/Fecha_EntregaDirecta.png).
- Catálogo de patios: [Patio_Destino.png](../Insumos/Programación_Entrega%20Directa/Patio_Destino.png).
- Catálogo de horarios: [Horario.png](../Insumos/Programación_Entrega%20Directa/Horario.png).

## Historia

**Como** Agente de EOL (Ejecutivo Element)

**Quiero** asignar el patio de destino y programar la fecha y bloque de horario para una unidad con modalidad de entrega directa

**Para** coordinar y autorizar la recepción física del vehículo en el patio de Element bajo los tiempos operativos establecidos y dar certidumbre a la entrega.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL (Ejecutivo Element) | Responsable operativo de revisar la solicitud, asignar el patio de recepción idóneo, verificar/ajustar la fecha y horario de entrega y confirmar la programación. |
| Sistema (Returns Module) | Valida las condiciones de ingreso, calcula dinámicamente los días hábiles y festivos en el calendario, evalúa las reglas de negocio (mínimo 72 horas hábiles), habilita/deshabilita acciones, persiste la programación, registra la bitácora de auditoría y actualiza el estatus de la solicitud. |
| Cliente / Conductor (Referencia) | Actor externo que propuso inicialmente fecha y horario y que realizará el traslado y entrega física del activo en el patio asignado. |

---

# Criterios de Aceptación

## CA01 - Visualización del encabezado y flujo de Etapa 2 de 7 para Entrega Directa

**Dado que** el Agente de EOL consulta el detalle de una solicitud de devolución activa cuyo tipo de ingreso es "Entrega directa"
**Y** la solicitud se encuentra en la etapa de programación (Etapa 2)
**Cuando** el sistema carga la pantalla de programación
**Entonces** el sistema muestra:
- El cintillo superior de avance: `ETAPA 2 DE 7 · EN CURSO`.
- El título de la etapa: `Programación`.
- La descripción contextual de ayuda: `Confirma la entrega: asigna el patio y ajusta día u horario si es necesario.`
- Las dos secciones del formulario:
  1. `1 Patio de destino`
  2. `2 Programación de entrega`
- El botón de acción inferior derecho con el texto `Programar entrega →`.

---

## CA02 - Carga y selección obligatoria del Patio de Destino (sin proveedor de transporte)

**Dado que** la solicitud corresponde a modalidad "Entrega directa"
**Cuando** el Agente de EOL visualiza la sección `1 Patio de destino`
**Entonces** el sistema presenta el campo `Patio de destino *` como lista desplegable obligatoria:
- Con el texto placeholder inicial `Selecciona una opción`.
- Con las opciones activas del catálogo oficial de patios:
  - `Patio Element Apodaca`
  - `Patio Element Tlalnepantla`
  - `Patio Element León`
  - `Patio Element Zapopan`
  - `Patio Element Culiacán`
**Y** no muestra ningún campo de asignación de proveedor de transporte/grúa (`carrier`), dado que el traslado lo realiza directamente el cliente o su conductor.

---

## CA03 - Carga y despliegue del componente de Calendario para Fecha de Entrega

**Dado que** el Agente de EOL se ubica en la sección `2 Programación de entrega`
**Cuando** hace clic sobre el campo o ícono de calendario de `Fecha de entrega *`
**Entonces** el sistema despliega el selector tipo popover/diálogo de calendario mostrando:
- Cabecera con mes y año actual/seleccionado (ej. `Noviembre 2026`) y controles de navegación mes anterior (`<`) y mes siguiente (`>`).
- Encabezado de días de la semana: `L M M J V S D` (Lunes a Domingo).
- Cuadrícula de días del mes con diferenciación visual clara entre fechas habilitadas (color oscuro, seleccionables) y fechas deshabilitadas/bloqueadas (color atenuado, tachadas o no interactivas).

---

## CA04 - Restricción obligatoria de 72 horas hábiles y descarte de fines de semana y festivos en el calendario

**Dado que** el selector de calendario calcula los días disponibles para entrega
**Cuando** se renderizan los días del calendario
**Entonces** el sistema deshabilita y no permite seleccionar:
1. Cualquier fecha dentro del rango de las primeras 72 horas calendario desde la fecha de registro o evaluación.
2. Todos los días sábado y domingo (fines de semana no laborales).
3. Todos los días festivos oficiales en México:
   - 1 de enero (Año Nuevo).
   - Primer lunes de febrero (Día de la Constitución).
   - Tercer lunes de marzo (Natalicio de Benito Juárez).
   - 1 de mayo (Día del Trabajo).
   - 16 de septiembre (Día de la Independencia).
   - Tercer lunes de noviembre (Día de la Revolución, ej. 16 de noviembre de 2026).
   - 25 de diciembre (Navidad).
   - 1 de octubre de cada 6 años (Transmisión del Poder Ejecutivo Federal).
**Y** la primera fecha seleccionable habilitada corresponde exactamente al primer día hábil posterior a las 72 horas transcurridas.

---

## CA05 - Validación visual y mensaje de error ante fecha menor a 72 horas hábiles

**Dado que** el campo `Fecha de entrega *` contiene una fecha precargada o propuesta que no cumple con el periodo mínimo hábil
**O** el usuario selecciona una fecha anterior a la primera fecha hábil permitida
**Cuando** el sistema evalúa la fecha ingresada
**Entonces** el sistema:
- Aplica un borde rojo de alerta (`#C93B3B`) alrededor del contenedor del campo `Fecha de entrega *`.
- Muestra de forma inmediata debajo del campo el mensaje de validación en texto color rojo: `Elige a partir del primer día hábil después de 72 horas.`
- Mantiene deshabilitado el botón de confirmación `Programar entrega →`.

---

## CA06 - Validación de límite máximo de programación (ventana máxima de 1 mes)

**Dado que** el usuario navega a meses posteriores en el calendario
**Cuando** se intenta seleccionar una fecha que exceda en más de un mes calendario a la primera fecha hábil disponible
**Entonces** el sistema deshabilita dichas fechas en el calendario
**Y** en caso de presentarse una fecha fuera de rango, muestra el mensaje de error: `No puede ser mayor a un mes después de la primera fecha disponible.` impidiendo la confirmación.

---

## CA07 - Selección obligatoria del bloque de Horario de entrega

**Dado que** el Agente de EOL se encuentra en la sección `2 Programación de entrega`
**Cuando** interactúa con el campo `Horario *`
**Entonces** el sistema despliega una lista de selección con las siguientes opciones predefinidas:
- `Selecciona una opción` (placeholder)
- `8:00 a 10:00 am`
- `10:00 a 12:00 pm`
- `12:00 a 2:00 pm`
- `2:00 a 4:00 pm`
**Y** es obligatorio elegir una de las cuatro ventanas de atención para poder confirmar la programación.

---

## CA08 - Visualización de notas de trazabilidad de fecha/horario propuestos por el cliente

**Dado que** la solicitud fue creada con una fecha y horario propuestos por el cliente
**Cuando** el Agente de EOL visualiza los campos en la sección `2 Programación de entrega`
**Entonces**:
- Si la fecha y horario coinciden con los propuestos por el cliente, el sistema muestra la nota informativa en color gris neutro: `Propuesta por el cliente`.
- Si el Agente de EOL modifica la fecha o el horario, el sistema actualiza la nota informativa en color cian distintivo (`#00B4E1`):
  - Para fecha: `Modificada – el cliente propuso [Fecha propuesta formateada]`.
  - Para horario: `Modificado – el cliente propuso [Horario propuesto]`.

---

## CA09 - Estado dinámico del botón "Programar entrega"

**Dado que** el Agente de EOL se encuentra en la pantalla de programación
**Cuando** falta seleccionar el `Patio de destino`, falta seleccionar `Fecha de entrega` u `Horario`, o la fecha presenta un error de validación (menor a 72 hrs hábiles, fin de semana o festivo)
**Entonces** el botón `Programar entrega →` permanece inactivo:
- Con fondo gris claro (`#EEEEEF`).
- Con texto y flecha en color gris atenuado (`#A9AAAF`).
- Con cursor deshabilitado (`not-allowed`) e incapacidad de enviar la petición.
**Cuando** se ha seleccionado un `Patio de destino` válido, una `Fecha de entrega` válida sin errores y un `Horario` de la lista
**Entonces** el botón `Programar entrega →` cambia dinámicamente a estado activo:
- Con fondo cian institucional (`#00B4E1`).
- Con texto y flecha en color blanco (`#FFFFFF`).
- Con cursor interactivo (`pointer`).

---

## CA10 - Persistencia, bitácora de auditoría y avance de etapa operativa

**Dado que** todos los campos requeridos son válidos y el botón `Programar entrega →` está activo
**Cuando** el Agente de EOL hace clic en `Programar entrega →`
**Entonces** el sistema ejecuta de manera atómica:
1. La persistencia de los datos de programación: Patio de destino asignado, Fecha de entrega y Bloque de horario.
2. El registro en la bitácora de auditoría (`collLog`) con:
   - `by`: Identificador/nombre del Agente de EOL autenticado.
   - `at`: Marca de tiempo en formato ISO.
   - `action`: `Programación de entrega` (o `Reprogramación` si ya contaba con programación previa).
   - `detail`: Detalle de patio seleccionado, fecha y horario, indicando si fueron los propuestos por el cliente o modificados.
3. La actualización del estado operativo de la solicitud:
   - El estatus de la unidad pasa a `Entrega programada`.
   - La etapa de la solicitud avanza de Etapa 2 (`Programación`) a Etapa 3 (`Entrega a patio`).
4. Muestra un mensaje flotante de confirmación exitosa (`toast/flash`) indicando que la entrega ha sido programada.
5. Redirige o actualiza la vista de detalle de la solicitud reflejando la nueva etapa activa.

---

# Fuera de Alcance

Los siguientes puntos quedan expresamente excluidos del alcance de esta historia de usuario:
1. **Asignación de proveedor de transporte o grúa:** En la modalidad de Entrega directa, el traslado es enteramente responsabilidad del cliente/conductor; no se asigna ni confirma proveedor logístico externo.
2. **Envío de orden de servicio o correo a transportista:** La notificación al proveedor de recolección (cubierta en US009) aplica exclusivamente a solicitudes de tipo Recolección.
3. **Registro de llegada física e inspección de unidad:** El inventario de recepción física, firma de resguardo, registro de odómetro final y evidencias fotográficas a la llegada corresponden a la Etapa 3 (US011 - Registrar confirmación de llegada a patio).
4. **Gestión de Trámites de Baja de Placas:** La solicitud de orden de trabajo (OT) en Collateral y su seguimiento se gestionan en las Etapas 4 y 5 (US012 y US013).
5. **Cancelación o rechazo de solicitud:** El flujo de cancelación de solicitud o solicitud de corrección al cliente se gestiona mediante sus respectivas acciones de excepción y modales independientes.

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| **RN01** | **Antelación mínima obligatoria de 72 horas hábiles (Regla Mandatoria Invariante)** | **Regla que siempre debe cumplirse:** Ninguna entrega directa en patio puede programarse con una antelación menor a 72 horas naturales seguidas de la búsqueda del primer día hábil disponible. La fecha mínima seleccionable debe calcularse sumando 72 horas a la fecha/hora actual y avanzando hasta encontrar el día hábil inmediato (lunes a viernes no festivo). Cualquier fecha previa es estrictamente rechazada por el sistema. |
| **RN02** | **Exclusión de Días Inhábiles y Calendario Festivo Oficial** | Los patios de recepción de Element operan únicamente en días hábiles de lunes a viernes. Los días sábado, domingo y días de descanso obligatorio oficial conforme a la Ley Federal del Trabajo en México (1 de enero, primer lunes de febrero, tercer lunes de marzo, 1 de mayo, 16 de septiembre, tercer lunes de noviembre, 25 de diciembre y 1 de octubre sexenal) deben estar inhabilitados para selección en el calendario. |
| **RN03** | **Límite Máximo de Programación (Ventana de 30 Días / 1 Mes)** | La fecha de entrega no puede ser programada para una fecha posterior a un mes calendario contado a partir de la primera fecha hábil disponible calculada por el sistema. |
| **RN04** | **Inaplicabilidad de Proveedor de Transporte en Entrega Directa** | Cuando el atributo `delivery` de la solicitud es "Entrega directa", el sistema no solicita, no valida ni almacena información de proveedor de recolección (`carrier`), desplegando exclusivamente el selector de patio de destino. |
| **RN05** | **Ventanas Horarias Estandarizadas de Recepción** | La recepción física en patio solo puede programarse en bloques predeterminados de 2 horas: 8:00 a 10:00 am, 10:00 a 12:00 pm, 12:00 a 2:00 pm y 2:00 a 4:00 pm. No se permiten horarios abiertos ni fuera de los bloques del catálogo. |
| **RN06** | **Obligatoriedad de Información para Avanzar Etapa** | La confirmación de la entrega requiere que los tres campos (`Patio de destino`, `Fecha de entrega`, `Horario`) cuenten con un valor válido y que la fecha no posea advertencias o errores activos. |
| **RN07** | **Trazabilidad y Bitácora Inmutable de Auditoría** | Toda confirmación o reprogramación de entrega debe registrar en la bitácora histórica de la solicitud el usuario responsable, fecha/hora exacta del movimiento, valores asignados y las diferencias respecto a la propuesta original del cliente. |
| **RN08** | **Estatus de Unidad y Transición de Etapa** | Al completar satisfactoriamente la programación, el estatus operativo de la unidad debe cambiar automáticamente a "Entrega programada" y la solicitud debe avanzar de la Etapa 2 ("Programación") a la Etapa 3 ("Entrega a patio"). |

---

# Diseños de Pantallas

## Pantalla Principal

Diseño general de la pantalla de la Etapa 2 de 7 para solicitudes con modalidad de entrega directa, mostrando las secciones de Patio de destino y Programación de entrega con el botón de confirmación.

**Referencia:**
* Enlace: [Pantalla_EntregaDirecta.png](../Insumos/Programación_Entrega%20Directa/Pantalla_EntregaDirecta.png)
* Imagen: `Pantalla_EntregaDirecta.png`
* Archivo: `c:\Element\elementIA\Insumos\Programación_Entrega Directa\Pantalla_EntregaDirecta.png`

---

## Vista de Detalle

Diseño de los controles desplegables para la selección del patio de destino y las ventanas de horario de entrega.

**Referencia:**
* Enlace: [Patio_Destino.png](../Insumos/Programación_Entrega%20Directa/Patio_Destino.png) y [Horario.png](../Insumos/Programación_Entrega%20Directa/Horario.png)
* Imagen: `Patio_Destino.png`, `Horario.png`
* Archivo: `c:\Element\elementIA\Insumos\Programación_Entrega Directa\Patio_Destino.png`, `c:\Element\elementIA\Insumos\Programación_Entrega Directa\Horario.png`

---

## Ventanas Modales

Diseño del popover interactivo del calendario con cálculo dinámico de días disponibles, visualización de días no laborables y festivos bloqueados (ej. lunes 16 de noviembre festivo tachado).

**Referencia:**
* Enlace: [Fecha_EntregaDirecta.png](../Insumos/Programación_Entrega%20Directa/Fecha_EntregaDirecta.png)
* Imagen: `Fecha_EntregaDirecta.png`
* Archivo: `c:\Element\elementIA\Insumos\Programación_Entrega Directa\Fecha_EntregaDirecta.png`

---

## Exportaciones

No aplica para esta funcionalidad de programación interactiva.

**Referencia:**
* Enlace: N/A
* Imagen: N/A
* Archivo: N/A

---

## Estado Sin Información

Estado inicial al ingresar por primera vez a la etapa de programación antes de seleccionar valores:
- Campo `Patio de destino`: Valor por defecto `Selecciona una opción`.
- Campos `Fecha de entrega` y `Horario`: Vacíos o mostrando propuesta inicial del cliente.
- Botón `Programar entrega →`: Deshabilitado (`#EEEEEF`, texto `#A9AAAF`, cursor `not-allowed`).

**Referencia:**
* Enlace: [Pantalla_EntregaDirecta.png](../Insumos/Programación_Entrega%20Directa/Pantalla_EntregaDirecta.png)
* Imagen: `Pantalla_EntregaDirecta.png`
* Archivo: `c:\Element\elementIA\Insumos\Programación_Entrega Directa\Pantalla_EntregaDirecta.png`

---

## Mensajes de Error y Validaciones

Representación visual de la validación cuando se selecciona o ingresa una fecha anterior al mínimo de 72 horas hábiles:
- Input con contorno/borde en color rojo (`#C93B3B`).
- Mensaje inferior: `Elige a partir del primer día hábil después de 72 horas.` en texto color rojo (`#C93B3B`).
- Bloqueo de acción de confirmación.

**Referencia:**
* Enlace: [Fecha_EntregaDirecta.png](../Insumos/Programación_Entrega%20Directa/Fecha_EntregaDirecta.png)
* Imagen: `Fecha_EntregaDirecta.png`
* Archivo: `c:\Element\elementIA\Insumos\Programación_Entrega Directa\Fecha_EntregaDirecta.png`

---

## Aprobación de Diseño

| Campo                | Valor |
| -------------------- | ----- |
| Aprobado por         | Pendiente de validación por Product Owner / UX Lead |
| Rol                  | Product Owner / Diseñador UX |
| Fecha de Aprobación | Pendiente |

---

# Documento de Solución Técnica

## Enlace al Documento Técnico

* URL: Pendiente
* Repositorio: Raquelizue23/elementIA
* Documento: [Flujo Ejecutivo_v10_2.html](../Insumos/Flujo%20Ejecutivo_v10_2.html)

---

## Consideraciones Técnicas

### Arquitectura
- **Frontend:** Componente React en arquitectura modular SPA/Next.js integrado con la vista de detalle de solicitud (`Detalle de solicitud | Element`). Tipografía institucional `Outfit`, diseño responsivo en grid (`grid-template-columns: repeat(auto-fit, minmax(min(100%, 220px), 1fr))`).
- **Componente de Calendario:** Selector de fecha accesible (`role="dialog"`, `aria-label="Seleccionar fecha"`, control de foco y navegación por teclado) con función de cálculo en cliente y validación simétrica en backend.
- **Backend:** Servicio REST API en microservicio de devoluciones (`Returns Module`), encargado de orquestar las transiciones de estado de la solicitud y persistir las asignaciones en base de datos transaccional.

### APIs e Integraciones
1. `GET /api/v1/catalogos/patios`: Retorna la lista activa de patios autorizados (nombre, dirección, responsable de contacto).
2. `GET /api/v1/catalogos/dias-inhabiles?anio={anio}`: Retorna el catálogo oficial de días festivos e inhábiles en México para el año en curso y subsecuente.
3. `POST /api/v1/solicitudes/{idSolicitud}/programacion-entrega`:
   - Payload:
     ```json
     {
       "tipoEntrega": "Entrega directa",
       "patioDestino": "Patio Element Tlalnepantla",
       "fechaEntrega": "2026-11-17",
       "horarioEntrega": "10:00 a 12:00 pm",
       "esModificado": true
     }
     ```
   - Respuesta exitosa: HTTP 200 OK con objeto de solicitud actualizado en Etapa 3.

### Modelo de Datos
- **Tabla / Entidad `SolicitudDevolucion`:**
  - `id_solicitud` (PK, UUID / BigInt)
  - `etapa_actual` (Integer: 2 -> Programación; 3 -> Entrega a patio)
  - `estatus_unidad` (Varchar: 'Entrega programada')
  - `tipo_ingreso` (Varchar: 'Entrega directa')
- **Tabla / Entidad `ProgramacionEntrega`:**
  - `id_programacion` (PK)
  - `id_solicitud` (FK)
  - `patio_destino` (Varchar, FK a Catálogo de Patios)
  - `fecha_entrega` (Date)
  - `horario_entrega` (Varchar: '10:00 a 12:00 pm')
  - `fecha_propuesta_cliente` (Date)
  - `horario_propuesto_cliente` (Varchar)
  - `usuario_programacion` (Varchar)
  - `fecha_registro_programacion` (Timestamp)
- **Tabla / Entidad `BitacoraSolicitud` (`collLog`):**
  - `id_bitacora` (PK)
  - `id_solicitud` (FK)
  - `usuario` (Varchar)
  - `fecha_movimiento` (Timestamp)
  - `accion` (Varchar: 'Programación de entrega')
  - `detalle` (Text: 'Patio: Patio Element Tlalnepantla | Fecha: 17/11/2026, 10:00 a 12:00 pm')

### Seguridad
- Autenticación mediante token JWT institucional.
- Autorización RBAC: Validación estricta de permisos de perfil; únicamente usuarios con rol `Agente de EOL` o `Ejecutivo Element` tienen autorización para programar o modificar la entrega.
- Auditoría: Registro obligatorio e inmutable del usuario autenticado en la bitácora de eventos.

### Requerimientos No Funcionales (RNF)
1. **Rendimiento:** El despliegue del popover de calendario y la evaluación de reglas de negocio en cliente deben ejecutarse en un tiempo menor a 100 ms sin bloqueo de interfaz. La llamada al endpoint de confirmación de entrega debe responder en menos de 1.5 segundos en condiciones normales de red.
2. **Accesibilidad (WCAG 2.1 AA):** El selector de calendario debe implementar atributos ARIA (`aria-haspopup="dialog"`, `aria-expanded`, `aria-label`), permitir navegación mediante teclado (teclas de flechas, Tab, Enter y Escape para cerrar) y mantener una relación de contraste mínima de 4.5:1 para elementos de texto y estados de error.
3. **Integridad y Consistencia:** La actualización del estatus, la asignación de patio y el registro en la bitácora deben realizarse dentro de una misma transacción atómica en base de datos.
4. **Resiliencia y Disponibilidad:** La validación de fechas inhábiles debe contar con fallback local en el frontend ante intermitencias momentáneas de conexión con el servicio de catálogos.

### Supuestos
- Se asume que el tipo de ingreso ("Entrega directa") fue correctamente definido y validado en la Etapa 1.
- Se asume que el patio seleccionado cuenta con capacidad física y personal disponible para recibir la unidad en el bloque de horario seleccionado.
- Se asume que la zona horaria de referencia para el cálculo de las 72 horas hábiles es la hora estándar del centro de México (CST/CDT).

### Riesgos
- **Riesgo:** Desactualización en el calendario de días festivos oficiales extraordinarios declarados por decreto oficial.
  - *Mitigación:* Centralizar el calendario festivo en un servicio administrable por configuración sin requerir despliegues de código.
- **Riesgo:** Incumplimiento del cliente en acudir a la cita de entrega directa en la fecha y horario acordados.
  - *Mitigación:* Contar con capacidad de reprogramación flexible que permita actualizar la cita y registrar la trazabilidad correspondiente.
