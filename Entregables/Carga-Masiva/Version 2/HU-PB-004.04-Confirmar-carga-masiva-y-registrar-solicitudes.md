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
| 1.0 | Generación inicial como HU-PB-004.11 dentro de la división de 11 historias | user-story-analyst | 2026-11-06 |
| 2.0 | Reestructuración como HU-PB-004.04 dentro del backlog vertical de 4 HU. Se resuelven huecos funcionales y contradicciones: resolución del paso de confirmación explícita previa al registro (conciliando el requerimiento de negocio del BRD y Backlog consolidado frente a la omisión del prototipo v8), transaccionalidad atómica estricta de base de datos (rollback completo si falla una sola inserción), asignación correlativa de folios oficiales por tipo de ingreso (prefijos E y R), revalidación de concurrencia para evitar condiciones de carrera sobre VINs, registro de bitácora y metadatos de auditoría de origen (`canal_registro = 'CARGA_MASIVA'`), y transición hacia el listado general con disparadores de flujo subsiguiente. | user-story-analyst | 2026-11-09 |

---

# Historia de Usuario

| Campo                       | Valor |
| --------------------------- | ----- |
| Enlace Jira/Azure DevOps    | Pendiente |
| Resumen                     | Confirmar la carga masiva y registrar las solicitudes de devolución válidas |
| Título de la Historia      | US004.04_26057_MX_Returns Module_Confirmar la carga masiva y registrar las solicitudes de devolución válidas |
| Requerimiento Funcional     | CMP000-RF002 |
| Estimación                 | Pendiente; no definida en el backlog |
| Sprint                      | Pendiente; no definido |
| Nivel de Impacto de Negocio | Crítico |

---

# Descripción

Cuando el motor de validaciones de [HU-PB-004.02](./HU-PB-004.02-Cargar-archivo-y-validar-consistencia-y-reglas-de-negocio.md) dictamina que el archivo contiene **cero errores** en la totalidad de sus renglones, el sistema habilita el paso culminante del proceso: la **confirmación deliberada del usuario y el registro masivo transaccional** de las solicitudes de devolución.

Cada renglón del archivo validado se materializa en una entidad de solicitud idéntica e indistinguible en completitud de datos a las creadas individualmente a través de [HU-PB-003](../HU-PB-003-Registrar-solicitud-de-devolucion-de-unidad.md), recibiendo su folio oficial único y quedando disponible para su seguimiento operativo en el listado general ([HU-PB-001](../HU-PB-001-Consultar-listado-de-solicitudes-devolucion-de-unidades.md)).

**Hechos confirmados (fuentes):**
- El usuario debe confirmar la carga después de la validación y antes de que las solicitudes se registren definitivamente (backlog consolidado RN-004; HU-PB-004 CA04).
- Se registran todas las solicitudes del archivo o ninguna (principio de integridad atómica; backlog definitivo).
- Límite de hasta 1,000 solicitudes por operación (backlog definitivo).
- Cada solicitud recibe un identificador único (folio) y pasa a formar parte del inventario activo de solicitudes para seguimiento operativo.

**Huecos funcionales y contradicciones resueltas en esta versión 2.0:**
1. **Resolución de la contradicción de confirmación:** El prototipo v8 intentaba registrar de inmediato al pulsar "Cargar archivo" sin un paso intermedio de revisión. Sin embargo, el documento de requerimientos de negocio (BRD) y el Backlog consolidado exigen explícitamente confirmación previa. En esta versión se diseña formalmente el estado de **"Archivo validado exitosamente - Resumen de solicitudes"** con botón explícito "Confirmar y registrar", evitando la creación accidental masiva de hasta 1,000 expedientes.
2. **Transaccionalidad Atómica en Base de Datos:** Si durante el proceso de persistencia ocurre una caída técnica o falla la inserción de la solicitud N (ej. en el registro 850 de 1,000), el sistema ejecuta un `ROLLBACK` total de la transacción, garantizando que no queden lotes huérfanos o parcialmente guardados.
3. **Generación Estandarizada de Folios:** Cada solicitud recibe su folio oficial según la regla de [HU-PB-003](../HU-PB-003-Registrar-solicitud-de-devolucion-de-unidad.md): prefijo `"E"` para Entrega directa en patio y `"R"` para Recolección en sitio, seguido del correlativo secuencial institucional.
4. **Protección contra Condiciones de Carrera (Race Conditions):** Entre el momento en que se validó el archivo y el instante en que el usuario oprime "Confirmar", se realiza una verificación de concurrencia rápida sobre los VINs para asegurar que ningún vehículo haya sido registrado simultáneamente por otro usuario en el formulario individual.
5. **Auditoría y Trazabilidad de Origen:** Cada solicitud creada queda registrada con `canal_origen = 'CARGA_MASIVA'`, guardando el ID del lote, nombre del archivo fuente, usuario autenticado y fecha/hora exacta.
6. **Disparadores de Flujos Posteriores:** Las solicitudes creadas quedan con estatus inicial `"Registrada"` (o equivalente del MVP), integrándose de inmediato a las fases operativas de Confirmación de proveedor/patio ([HU-PB-007](../HU-PB-007-Confirmar-proveedor-de-recoleccion-y-patio.md)) y Carga documental complementaria ([HU-PB-010](../HU-PB-010-Cargar-documentacion-de-la-solicitud.md)).

**Dependencias:** [HU-PB-004.02](./HU-PB-004.02-Cargar-archivo-y-validar-consistencia-y-reglas-de-negocio.md) (lote previamente validado con 0 errores); [HU-PB-003](../HU-PB-003-Registrar-solicitud-de-devolucion-de-unidad.md) (modelo de datos y reglas de la solicitud); [HU-PB-001](../HU-PB-001-Consultar-listado-de-solicitudes-devolucion-de-unidades.md) (listado donde se consultan las solicitudes creadas).

Trazabilidad: [backlog definitivo (Historias de usuario)](../../Insumos/Backlog%20definitivo%20Remarketing%2003112026%20%281%29.xlsx); [definiciones de negocio MVP](../../Insumos/MX%20Vehicles%20Returns%20Module%20–%20Validación%20de%20Definiciones%20de%20Negocio%20para%20MVP%20%281%29.docx); [respuestas a dudas](../../Insumos/Remarketing%20Tool%20-%20Devoluciones%20-%20Dudas%20%281%29.docx); [prototipo Flujo Ejecutivo_v8](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html); [HU-PB-003](../HU-PB-003-Registrar-solicitud-de-devolucion-de-unidad.md).

## Historia

**Como** Agente de EOL

**Quiero** revisar el resumen del archivo validado y confirmar explícitamente el registro del lote

**Para** crear de forma masiva y segura todas las solicitudes de devolución sin capturarlas una a una, teniendo la certeza de que fueron generadas con sus folios correspondientes y trazabilidad completa.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL | Revisa el resumen de solicitudes listas para crear, autoriza la confirmación del lote y consulta los folios generados. |
| Sistema | Ejecuta la revalidación de concurrencia, ejecuta la transacción atómica de persistencia, asigna folios oficiales, registra bitácoras de auditoría y presenta el comprobante de éxito. |

---

# Criterios de Aceptación

## CA01 — Despliegue de la pantalla de confirmación de lote válido

**Dado que** el archivo cargado fue validado al 100% sin inconsistencias por [HU-PB-004.02](./HU-PB-004.02-Cargar-archivo-y-validar-consistencia-y-reglas-de-negocio.md)

**Cuando** concluye la validación exitosa

**Entonces** el sistema muestra la ventana de resumen de confirmación que incluye:
1. Icono de éxito y mensaje: `"Archivo validado correctamente"`.
2. Nombre del archivo procesado y fecha/hora de validación.
3. Contador total de solicitudes: `"Se validaron {N} solicitudes listas para registrar."`.
4. Desglose informativo del lote:
   - `{E}` solicitudes con tipo de ingreso **Entrega directa en patio**.
   - `{R}` solicitudes con tipo de ingreso **Recolección en sitio**.
5. Mensaje de advertencia: `"Al confirmar, se generarán {N} solicitudes de devolución oficiales en el sistema."`.
6. Botón secundario `"Cancelar / Descartar"`.
7. Botón primario de acción `"Confirmar y registrar solicitudes"`.

---

## CA02 — Ejecución del registro transaccional atómico

**Dado que** la ventana de confirmación está visible

**Cuando** el Agente de EOL hace clic en "Confirmar y registrar solicitudes"

**Entonces** el sistema ejecuta una transacción atómica en backend que:
1. Verifica que ninguno de los VINs haya cambiado de estatus o sido registrado en los últimos minutos (revalidación ligera de concurrencia).
2. Inserta un registro en la tabla de solicitudes por cada renglón del archivo, asignando los mismos campos que el registro individual de [HU-PB-003](../HU-PB-003-Registrar-solicitud-de-devolucion-de-unidad.md).
3. Asigna a cada solicitud su folio institucional consecutivo respetando el prefijo de tipo de ingreso (`E-XXXXXX` o `R-XXXXXX`).
4. Asigna el estatus inicial correspondiente (`"Solicitud registrada"` o `"Pendiente de recolección/ingreso"`).
5. Asocia la metadata de auditoría: `canal_origen = 'CARGA_MASIVA'`, ID de usuario autenticado, nombre de archivo origen y batch ID.
6. Realiza el `COMMIT` definitivo de la transacción.

---

## CA03 — Manejo de fallas durante el registro (Rollback atómico)

**Dado que** se está procesando la persistencia de las solicitudes

**Cuando** ocurre una desconexión de base de datos, fallo de red o error inesperado en cualquiera de las inserciones

**Entonces** el sistema:
1. Ejecuta inmediatamente un `ROLLBACK` integral de toda la operación, cancelando cualquier registro previo de ese lote.
2. No deja ninguna solicitud creada a medias.
3. Informa al usuario: `"Ocurrió un error inesperado al registrar el lote. No se guardó ninguna solicitud. Intente confirmar nuevamente o contacte a soporte técnico si el problema persiste."`.
4. Registra el evento crítico en la bitácora de errores del servidor con el batch ID.

---

## CA04 — Mensaje de éxito y consulta de folios generados

**Dado que** la transacción de base de datos se completó satisfactoriamente

**Cuando** el sistema confirma el éxito de la operación

**Entonces** despliega la ventana modal de confirmación final que contiene:
1. Encabezado de éxito: `"¡Carga masiva exitosa!"`.
2. Detalle: `"Se registraron correctamente {N} solicitudes de devolución a partir del archivo {nombre_archivo}."`.
3. Rango o resumen de folios generados (ej. `"Folios asignados: R-001021 al R-001270"`).
4. Botón de acción `"Descargar comprobante de folios"` (descarga un archivo `.csv` o `.xlsx` con las columnas: `Línea_Archivo`, `VIN`, `Placas`, `Tipo_Ingreso`, `Folio_Asignado`, `Estatus_Inicial`).
5. Botón primario `"Ir al listado de solicitudes"` (redirige al listado de [HU-PB-001](../HU-PB-001-Consultar-listado-de-solicitudes-devolucion-de-unidades.md) con el filtro preseleccionado para visualizar las solicitudes recién creadas).
6. Botón secundario `"Cerrar"`.

---

## CA05 — Visibilidad en el listado de solicitudes y seguimiento operativo

**Dado que** las solicitudes fueron registradas masivamente

**Cuando** el Agente de EOL o cualquier usuario autorizado ingresa a la pantalla de Devoluciones ([HU-PB-001](../HU-PB-001-Consultar-listado-de-solicitudes-devolucion-de-unidades.md)) o a la vista de detalle ([HU-PB-002](../HU-PB-002-Consultar-detalle-para-seguimiento-de-solicitud.md))

**Entonces** las solicitudes del lote aparecen en el listado general ordenadas por fecha/folio, permitiendo consultar su detalle completo, ver que su origen indica `"Carga masiva"`, y habilitando los flujos posteriores del ciclo de vida (confirmación de patio/proveedor en [HU-PB-007](../HU-PB-007-Confirmar-proveedor-de-recoleccion-y-patio.md), calendarización en [HU-PB-008](../HU-PB-008-Calendarizar-recoleccion-de-unidad.md) y carga documental en [HU-PB-010](../HU-PB-010-Cargar-documentacion-de-la-solicitud.md)).

---

# Fuera de Alcance

- Asignación de proveedor logístico o patio de resguardo (se gestiona operativamente en [HU-PB-007](../HU-PB-007-Confirmar-proveedor-de-recoleccion-y-patio.md)).
- Calendarización de citas de recolección con chofer/grúa (cubierto en [HU-PB-008](../HU-PB-008-Calendarizar-recoleccion-de-unidad.md)).
- Generación de órdenes de trabajo de baja de placas (cubierto en [HU-PB-012](../HU-PB-012-Solicitar-y-relacionar-OT-de-baja-de-placas.md)).
- Notificaciones masivas de correo electrónico a proveedores logísticos (cubierto en [HU-PB-009](../HU-PB-009-Enviar-correo-con-la-solicitud-de-recoleccion-al-proveedor.md)).

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01 | Confirmación Previa Obligatoria | No se permite el registro automático inmediato de solicitudes sin confirmación explícita del usuario tras la validación, garantizando supervisión humana deliberada sobre cargas masivas. |
| RN02 | Transaccionalidad Atómica Estricta | La creación de solicitudes masivas opera bajo el principio ACID: se guardan el 100% de los registros validados o se hace rollback total si se presenta alguna excepción en base de datos. |
| RN03 | Estructura Oficial de Folio | Cada solicitud generada debe recibir un folio único compuesto por el prefijo de modalidad (`E` para Entrega Directa, `R` para Recolección) seguido de un número correlativo secuencial no reutilizable. |
| RN04 | Trazabilidad del Canal de Registro | Las solicitudes registradas a través de este proceso deben almacenar de forma permanente el valor `CARGA_MASIVA` en su atributo de canal de origen, junto con el ID del lote y nombre del archivo procesado para fines de auditoría. |
| RN05 | Consistencia de Estatus Inicial | Toda solicitud originada por carga masiva adquiere el mismo estatus inicial que una solicitud individual creada por [HU-PB-003](../HU-PB-003-Registrar-solicitud-de-devolucion-de-unidad.md), garantizando que su ciclo de vida en Remarketing sea transparente y uniforme. |
| RN06 | Bloqueo por Concurrencia de VIN | Si entre la validación y la confirmación un VIN fue registrado por otro operador o marcado como no elegible, la confirmación se suspende y se notifica al usuario para evitar duplicidades activas ([HU-PB-005](../HU-PB-005-Validar-solicitudes-activas-de-devolucion-de-unidades.md)). |

---

# Diseños de Pantallas

## Pantalla Principal

No aplica directamente; la confirmación ocurre sobre la modal superpuesta a la pantalla principal de Devoluciones.

---

## Vista de Detalle

Modal con estado "Archivo validado": Checkmark verde grande, tarjeta con resumen de N solicitudes, desglose E/R, y botón primario destacado en verde/azul "Confirmar y registrar solicitudes".

**Referencia:**
* Enlace: Prototipo Flujo Ejecutivo v8 - Modal Carga masiva (estado de éxito)
* Archivo: `Insumos/Flujo Ejecutivo_v8 (1).html`

---

## Ventanas Modales

1. Modal de Confirmación preliminar con desglose de solicitudes.
2. Modal de Éxito final: "¡Carga masiva exitosa! Se generaron N solicitudes", resumen de folios y botones "Ir al listado" y "Descargar comprobante".

---

## Exportaciones

Archivo generado `Comprobante_Registro_Carga_Masiva_{LoteID}.xlsx` conteniendo la relación de renglones originales con sus folios oficiales asignados y fecha de creación.

---

## Estado Sin Información

No aplica, solo se accede con lotes validados con N > 0 registros.

---

## Mensajes de Error y Validaciones

- "Archivo validado correctamente. Se validaron {N} solicitudes listas para registrar."
- "Ocurrió un error inesperado al registrar el lote. No se guardó ninguna solicitud. Intente nuevamente."
- "Uno o más vehículos del lote cambiaron su estatus de elegibilidad durante la sesión. Por favor revalide el archivo."

---

## Aprobación de Diseño

| Campo                | Valor |
| -------------------- | ----- |
| Aprobado por         | Pendiente |
| Rol                  | Product Owner / Arquitecto de Solución |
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
- Orquestación en backend mediante patrón **Saga / Unit of Work**: Gestiona la transacción distribuida de persistencia masiva garantizando atomicidad y consistencia en el motor de base de datos relacional (PostgreSQL / SQL Server).
- Inserción masiva optimizada (Bulk Insert) para registrar hasta 1,000 entidades con sus relaciones en menos de 2 segundos.

### APIs e Integraciones
- `POST /api/v1/remarketing/devoluciones/carga-masiva/{batch_id}/confirmar`: Endpoint de confirmación que toma el lote validado en staging/caché, ejecuta la transacción de inserción en las tablas oficiales y retorna el resumen de folios generados.
- `GET /api/v1/remarketing/devoluciones/carga-masiva/{batch_id}/comprobante`: Descarga el archivo de comprobante de folios creados.

### Modelo de Datos
- Entidades afectadas:
  - `solicitud_devolucion`: Inserción de N registros con `folio`, `vin`, `placas`, `tipo_ingreso`, `estatus_solicitud_id`, `canal_registro = 'CARGA_MASIVA'`, `created_by`, `created_at`.
  - `solicitud_ubicacion`: Domicilio asociado a cada solicitud.
  - `solicitud_contacto`: Datos del contacto para solicitudes con recolección.
  - `solicitud_dano`: Registro de daños si la unidad tiene daños declarados.
  - `bitacora_carga_masiva`: Registro de auditoría del lote completo (`batch_id`, `nombre_archivo`, `total_registros`, `usuario_id`, `fecha_carga`).

### Seguridad
- Transacción protegida por idempotencia (Idempotency Key basada en `batch_id`) para prevenir registros duplicados si el usuario hace doble clic en el botón de confirmación.
- Auditoría estricta de usuario en cada registro generado.

### Supuestos
- El generador de folios cuenta con bloqueo atómico o secuencia en base de datos para evitar colisiones de folios entre solicitudes individuales y masivas concurrentes.

### Riesgos
- Bloqueo de tablas (table locking) si la inserción masiva no se realiza en lotes adecuados. Mitigado usando transacciones cortas y bulk inserts optimizados.
