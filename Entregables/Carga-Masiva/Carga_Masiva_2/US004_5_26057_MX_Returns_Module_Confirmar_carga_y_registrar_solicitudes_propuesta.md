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
| Autor                | user-story-analyst (propuesta refinada con base en Peer Review US05) |
| Versión             | 2.0 (propuesta para revisión) |
| Fecha de Versión    | 2026-11-17 |
| Aprobado por         | Pendiente |
| Fecha de Aprobación | Pendiente |

## Historial de Cambios

| Versión | Motivo del Cambio | Realizado por | Fecha |
| -------- | ----------------- | ------------- | ----- |
| 1.0 | Creación inicial del documento en Confluence / Word | GGuijarroAvila / Beatriz Santos | 2026-11-04 |
| 2.0 | Refinamiento integral a partir de Peer Review US05: incorporación del paso de confirmación previa obligatoria (RN-004), eliminación de la carga parcial y descarga de errores por incompatibilidad con el rechazo integral (RN-005), especificación de transaccionalidad atómica (rollback All-or-Nothing), formalización de estructura y concurrencia de folios E/R (RN01), mapeo de persistencia de las 41 columnas del Excel y estandarización a la plantilla oficial PEP1 | user-story-analyst | 2026-11-17 |

---

# Historia de Usuario

| Campo                       | Valor |
| --------------------------- | ----- |
| Enlace Jira/Azure DevOps    | Pendiente |
| Resumen                     | Confirmar la carga masiva tras validación exitosa y registrar atómicamente las solicitudes de devolución en Remarketing Tool con asignación de folios E/R |
| Título de la Historia      | US004_5_26057_MX_Returns Module_Confirmar la carga y registrar las solicitudes |
| Requerimiento Funcional     | CMP000-RF002 |
| Estimación                 | Pendiente; no definida en el backlog |
| Sprint                      | Pendiente; no definido |
| Nivel de Impacto de Negocio | Muy alta |

---

# Descripción

Esta historia de usuario cubre la **fase final de confirmación voluntaria y persistencia atómica** en el proceso de carga masiva de solicitudes de devolución. Entra en ejecución únicamente cuando un archivo cargado ha superado satisfactoriamente el 100% de las validaciones de archivo/layout (US004_2), estructura sintáctica (US004_3) y reglas de negocio/elegibilidad contra FSP y Element (US004_4), reportando cero errores.

El sistema presenta al Agente de EOL una pantalla/modal de resumen de validación exitosa que informa el total de solicitudes/unidades listas para registrarse y solicita su confirmación explícita antes de ejecutar cualquier cambio en la base de datos, en estricto cumplimiento de la regla de negocio **RN-004** (*El usuario debe confirmar la carga masiva después de la validación previa y antes de proceder*).

Una vez que el usuario confirma la operación, el sistema ejecuta una **transacción de base de datos atómica (All-or-Nothing)** para registrar una solicitud de devolución por cada renglón del archivo (conforme a las 41 columnas del layout oficial), asignando a cada una su folio correlativo único con prefijo `E` (Entrega Directa) o `R` (Recolección), su estatus inicial `Programación`, y los metadatos de auditoría correspondientes. Si durante el registro se interrumpe la comunicación o se produce un fallo técnico, el sistema ejecuta rollback completo garantizando que no se guarden registros parciales. Al concluir exitosamente, se muestran las cifras de control finales y se actualiza de manera automática el listado principal de Devoluciones.

**Trazabilidad y alineación con reglas de negocio:**

- **Rechazo integral vs. Carga parcial (RN-005):** El Product Backlog consolidado estipula taxativamente en RN-005 que *un archivo que no esté 100% correcto se rechaza en su totalidad; no se define aceptación parcial*. En consecuencia, esta versión refinada elimina el escenario de *"Carga parcial"* y la funcionalidad de *"Descargar reporte de errores"* que aparecían en la versión 1.0 (los cuales derivaron de maquetas visuales del prototipo v11.2). Los archivos con errores son rechazados íntegramente en las etapas de validación previas (US004_2, US004_3, US004_4) y jamás llegan a esta historia de confirmación.
- **Estructura del archivo fuente (41 columnas):** El layout oficial de entrada corresponde a la hoja *Solicitudes de devolución* del archivo [Template Carga masiva solicitudes devolucion unidades.xlsx](../../../Insumos/Template%20Carga%20masiva%20solicitudes%20devolucion%20unidades.xlsx), que contiene 41 columnas agrupadas en Unidad (1–10), Placas (11–15), Motivo (16–17), Ubicación (18–25), Programación de recolección/entrega (26–28), Contactos (29–37), Tenencias (38) y Daños (39–41). La persistencia desglosa estos campos en las tablas operativas correspondientes de Remarketing Tool.
- **Estructura y concurrencia del Folio (RN01):** Cada solicitud genera un folio único con prefijo `E-` o `R-` seguido de un consecutivo numérico. La reserva de folios se efectúa en bloque dentro de la transacción atómica para prevenir condiciones de carrera o duplicidades ante concurrencia de otros usuarios.
- **Relación con el formulario individual (HU-PB-003):** Cada solicitud registrada masivamente nace con la misma estructura funcional, reglas operativas y estatus inicial (`Programación`) que una solicitud registrada de forma individual a través de la pantalla de captura manual.

## Historia

**Como** Agente de EOL

**Quiero** confirmar la carga de un archivo de devoluciones que ha sido validado al 100% sin errores y que el sistema registre en firme una solicitud de devolución por cada renglón

**Para** generar en una sola operación atómica las solicitudes correspondientes con sus folios únicos asignados, garantizando la integridad de la base de datos y su seguimiento inmediato en Remarketing Tool.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL | Revisa el resumen de validación exitosa, confirma voluntariamente el registro del lote o cancela la operación, y consulta las solicitudes creadas en el listado de Devoluciones. |
| Sistema (Remarketing Tool) | Presenta la pantalla de confirmación, orquesta la transacción atómica de persistencia, reserva y asigna los folios secuenciales E/R, ejecuta rollback total ante cualquier falla técnica, registra la auditoría del lote y actualiza la vista principal. |

---

# Criterios de Aceptación

## CA01 — Resumen de validación exitosa y solicitud de confirmación

**Dado que** el Agente de EOL cargó un archivo en el modal de Carga Masiva  
**Y que** el archivo superó satisfactoriamente todas las validaciones de archivo (US004_2), estructura de datos (US004_3) y reglas de negocio/FSP (US004_4) con 0 errores detectados  
**Cuando** el sistema concluye la fase de validación  
**Entonces** el sistema muestra en el modal la pantalla de confirmación previa indicando:
- Mensaje informativo de validación exitosa
- Nombre del archivo procesado
- Cifra de registros válidos listos para registrarse (ej. *"18 solicitudes listas para registrar"*)
- Cero errores detectados  
**Y** habilita de forma visible y disponible las acciones **"Confirmar registro"** y **"Cancelar"**  
**Y** no inserta ningún registro ni reserva folios en la base de datos operativa mientras el usuario no confirme la acción [RN02].

---

## CA02 — Cancelación voluntaria de la carga masiva antes de confirmar

**Dado que** el Agente de EOL se encuentra en la pantalla de confirmación previa con el resumen de registros válidos  
**Cuando** selecciona la acción **"Cancelar"** o cierra la ventana modal mediante el botón de cierre (X)  
**Entonces** el sistema interrumpe el proceso de carga masiva sin persistir ninguna solicitud ni unidad en la base de datos  
**Y** no reserva ni incrementa los consecutivos de folios  
**Y** cierra el modal devolviendo al Agente de EOL a la pantalla principal del listado de Devoluciones en el estado en que se encontraba.

---

## CA03 — Confirmación y persistencia atómica de solicitudes

**Dado que** el Agente de EOL visualiza la pantalla de confirmación con el total de registros válidos  
**Cuando** selecciona la acción **"Confirmar registro"**  
**Entonces** el sistema inicia una única transacción atómica de base de datos  
**Y** registra una solicitud de devolución en Remarketing Tool por cada fila del archivo cargado, mapeando las 41 columnas del layout a las entidades correspondientes (`Solicitud`, `Unidad`, `Ubicacion_Recoleccion`, `Contacto_Solicitud`, `Inspeccion_Dano`) [RN04]  
**Y** asigna a cada solicitud registrada el estatus inicial `Programación` [RN04]  
**Y** guarda en los registros de auditoría del sistema: identificador del Agente EOL en sesión, fecha y hora del servidor, canal de creación `Carga Masiva` y nombre del archivo procesado [RN05].

---

## CA04 — Generación secuencial de Folios por tipo de ingreso

**Dado que** el sistema está ejecutando la transacción atómica de persistencia de las solicitudes del archivo  
**Cuando** registra cada una de las solicitudes  
**Entonces** genera y asocia a cada registro un folio unívoco de acuerdo con el valor de la columna *Tipo de ingreso* [RN01]:
- Con prefijo **`E-`** seguido del consecutivo numérico si el tipo de ingreso es `ENTREGA DIRECTA`
- Con prefijo **`R-`** seguido del consecutivo numérico si el tipo de ingreso es `RECOLECCIÓN`  
**Y** asigna los consecutivos numéricos de forma secuencial y garantizada en bloque, asegurando que no existan duplicidades ni colisiones ante concurrencia con otros registros individuales o masivos [RN01].

---

## CA05 — Resultado exitoso del registro y cifras de control

**Dado que** la transacción de base de datos concluyó satisfactoriamente para la totalidad de las solicitudes del lote  
**Cuando** el sistema presenta la pantalla final de resultado en el modal  
**Entonces** muestra el encabezado y estado de éxito: **"Archivo cargado correctamente"**  
**Y** presenta las cifras de control finales:
- Nombre del archivo cargado
- Total de solicitudes registradas (igual al número total de filas del archivo)
- Rango de folios generados asignados al lote (ej. *"Folios generados: R-0000101 al R-0000125"*)
- Fecha y hora de procesamiento  
**Y** proporciona las acciones **"Aceptar / Cerrar"** y **"Cargar otro archivo"**.

---

## CA06 — Actualización automática y visualización en el listado de Devoluciones

**Dado que** las solicitudes fueron registradas exitosamente en la base de datos  
**Cuando** el Agente de EOL selecciona la acción **"Aceptar / Cerrar"** o cierra el modal de carga masiva  
**Entonces** el sistema cierra el modal y refresca automáticamente la grilla del listado de Devoluciones sin requerir recarga manual del navegador  
**Y** muestra las nuevas solicitudes registradas en la parte superior del listado (ordenadas descendentemente por fecha y hora de registro)  
**Y** cada solicitud registrada muestra su folio (`E-...` o `R-...`), VIN, tipo, cliente/grupo económico, estatus inicial `Programación` y fecha, permitiendo su consulta de detalle y seguimiento idéntico a una solicitud creada individualmente.

---

## CA07 — Manejo de falla técnica durante el registro (Rollback Atómico)

**Dado que** el Agente de EOL confirmó el registro de las solicitudes  
**Cuando** se produce un error técnico imprevisto, interrupción de conectividad, bloqueo o fallo de base de datos durante la transacción de persistencia  
**Entonces** el sistema cancela inmediatamente la operación  
**Y** ejecuta un rollback integral de la transacción en la base de datos, garantizando que no se guarde ningún registro parcial ni inconsistente [RN03]  
**Y** no consume ni asigna los folios reservados  
**Y** muestra una alerta modal con el mensaje: *"Ocurrió un error al registrar las solicitudes en el sistema. Ningún registro fue guardado. Por favor, intente nuevamente."*  
**Y** permite al Agente de EOL reintentar la acción de confirmación o cancelar y cerrar el modal.

---

# Fuera de Alcance

- Validación de formato, tamaño, encabezados y límite de 1000 filas del archivo Excel (cubierto en US004_2).
- Validación de tipos de datos, obligatoriedad de campos y duplicidad interna de VINs en el archivo (cubierto en US004_3).
- Validación de elegibilidad de unidades, existencia en FSP/Element, regla del breakdown y rangos de fechas (cubierto en US004_4).
- Generación y descarga de reporte de errores CSV para archivos con datos inválidos (cubierto en US004_3 y US004_4 ante rechazo integral).
- Carga parcial o registro fraccionado de archivos que contengan filas con errores (expresamente excluida por la regla de negocio confirmada RN-005).
- Confirmación de proveedor de recolección y asignación de patio (cubierto en HU-PB-007).
- Calendarización de recolección o programación de entrega directa (cubierto en HU-PB-008 y HU-PB-008_1).
- Envío automático de notificaciones por correo al proveedor o al cliente al momento de registrar (cubierto en etapas posteriores del flujo).
- Integración bidireccional en línea con Xcelerate para sincronización de estatus de unidades.

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01 | Estructura y asignación del Folio de solicitud | Toda solicitud de devolución creada genera un identificador único irrepetible denominado Folio. Su estructura se compone de un prefijo de un carácter seguido de un guion y un consecutivo numérico secuencial con relleno de ceros a la izquierda de 7 dígitos: `E-XXXXXXX` para solicitudes de tipo *Entrega Directa* y `R-XXXXXXX` para solicitudes de tipo *Recolección*. La numeración es independiente por cada prefijo. En el procesamiento de carga masiva, la reserva de números se realiza en bloque atómico dentro de la transacción para evitar condiciones de carrera, bloqueos o huecos por concurrencia. |
| RN02 | Confirmación previa obligatoria del usuario (RN-004) | Ninguna solicitud ni unidad se persistirá en la base de datos de forma automática tras concluir la validación. El sistema debe presentar obligatoriamente un resumen con el total de registros válidos y requerir la confirmación voluntaria y explícita del Agente EOL mediante la acción *"Confirmar registro"*. Si el usuario no confirma, no se genera ningún registro. |
| RN03 | Transaccionalidad Atómica y Cero Aceptación Parcial (RN-005) | La persistencia de solicitudes mediante carga masiva opera estrictamente bajo el principio de atomicidad transaccional (All-or-Nothing). Solo se procesan archivos con cero errores de validación. Si durante el registro en base de datos se suscita cualquier error técnico o de conectividad, se ejecuta un rollback total: no se admite el guardado parcial de registros ni la persistencia de un subconjunto del archivo. |
| RN04 | Estado Inicial y Mapeo de Solicitudes Registradas | Todas las solicitudes registradas a través de carga masiva se insertan en la base de datos con el estatus operativo inicial `Programación`. Los datos contenidos en las 41 columnas del layout oficial se distribuyen e insertan íntegramente en las tablas operativas correspondientes (`Solicitud`, `Unidad`, `Ubicacion_Recoleccion`, `Contacto_Solicitud`, `Inspeccion_Dano`). |
| RN05 | Trazabilidad y Auditoría de Carga Masiva | Por cada solicitud y unidad persistida en el lote, el sistema debe registrar en la bitácora inalterable de auditoría: identificador del usuario que ejecutó la carga (Agente EOL autenticado), fecha y hora exacta del servidor (timestamp UTC/local configurado), canal u origen (`Carga Masiva`) y nombre original del archivo procesado. |

---

# Diseños de Pantallas

## Pantalla Principal

Módulo de Devoluciones (Listado general de solicitudes con filtros y tabla de resultados). Al pulsar el botón superior "Carga masiva" se abre la ventana modal de carga. Al finalizar el registro exitoso en US004_5 y cerrar el modal, esta grilla se actualiza automáticamente mostrando las nuevas solicitudes al inicio.

**Referencia:**

* Enlace: N/A
* Imagen: [Historia_04.png](../../../Area%20de%20Trabajo/Historia_04.png)
* Archivo: [Flujo Ejecutivo_v11_2 (1).html](../../../Insumos/Flujo%20Ejecutivo_v11_2%20%281%29.html)

---

## Vista de Detalle

Pantalla de consulta de detalle de solicitud individual ([HU-PB-002](../../HU-PB-002-Consultar-detalle-para-seguimiento-de-solicitud.md)). Las solicitudes creadas mediante US004_5 deben ser accesibles desde el listado y mostrar sus secciones de Unidad, Ubicación, Contactos, Programación y Daños pobladas con la información del archivo cargado.

**Referencia:**

* Enlace: N/A
* Imagen: N/A
* Archivo: [Flujo Ejecutivo_v11_2 (1).html](../../../Insumos/Flujo%20Ejecutivo_v11_2%20%281%29.html) (página `Detalle de Solicitud.dc.html`)

---

## Ventanas Modales

Modal interactivo de Carga Masiva en sus dos fases de US004_5:
1. **Fase de Confirmación previa:** Muestra la tarjeta informativa verde con el nombre del archivo, número de registros validados correctamente (100%), cero errores, y los botones primario *"Confirmar registro"* y secundario *"Cancelar"*.
2. **Fase de Resultado Exitoso:** Muestra el encabezado *"Archivo cargado correctamente"*, las tarjetas de cifras de control (Registros leídos, Cargados correctamente = Total, Con errores = 0), rango de folios asignados y las acciones *"Aceptar / Cerrar"* y *"Cargar otro archivo"*.

**Referencia:**

* Enlace: N/A
* Imagen: [Historia_04.png](../../../Area%20de%20Trabajo/Historia_04.png)
* Archivo: [Flujo Ejecutivo_v11_2 (1).html](../../../Insumos/Flujo%20Ejecutivo_v11_2%20%281%29.html) (sección `#upload-title`)

---

## Exportaciones

N/A para esta historia. La descarga de reporte de errores en CSV aplica a las etapas de validación rechazada (US004_2, US004_3 y US004_4). En US004_5 el lote es 100% válido y no genera archivo de errores.

**Referencia:**

* Enlace: N/A
* Imagen: N/A
* Archivo: N/A

---

## Estado Sin Información

N/A. Esta historia solo se invoca cuando existen datos válidos validados en el archivo de entrada.

**Referencia:**

* Enlace: N/A
* Imagen: N/A
* Archivo: N/A

---

## Mensajes de Error y Validaciones

Diseño de la ventana modal emergente de error técnico ante fallo de base de datos o interrupción durante la transacción:
- Icono de alerta / advertencia crítica.
- Título: *"Falla en el registro de solicitudes"*.
- Mensaje: *"Ocurrió un error al registrar las solicitudes en el sistema. Ningún registro fue guardado. Por favor, intente nuevamente."*
- Acciones: Botón *"Reintentar registro"* y botón *"Cerrar"*.

**Referencia:**

* Enlace: N/A
* Imagen: N/A
* Archivo: [Flujo Ejecutivo_v11_2 (1).html](../../../Insumos/Flujo%20Ejecutivo_v11_2%20%281%29.html) (modal de error de servicio)

---

## Aprobación de Diseño

| Campo                | Valor |
| -------------------- | ----- |
| Aprobado por         | Pendiente de confirmación |
| Rol                  | Product Designer / UX Lead |
| Fecha de Aprobación | Pendiente |

---

# Documento de Solución Técnica

## Enlace al Documento Técnico

* URL: Pendiente
* Repositorio: `Raquelizue23/elementIA`
* Documento: [Modelo de Dominio - Remarketing Tool.md](../../../Area%20de%20Trabajo/Modelo%20de%20Dominio%20-%20Remarketing%20Tool.md)

---

## Consideraciones Técnicas

### Arquitectura

- **Patrón transaccional:** La persistencia masiva debe implementarse mediante un servicio de aplicación transaccional (`@Transactional` con nivel de aislamiento `READ_COMMITTED` o superior).
- **Procesamiento por lotes (Batch Insert):** Para soportar hasta 1000 registros sin degradación de rendimiento ni agotamiento de memoria, la inserción en base de datos debe ejecutarse utilizando sentencias por lotes (`batch size` configurable, ej. 50–100 registros por bloque de inserción) dentro de la misma transacción física.
- **Frontend / Estado del Modal:** El estado del componente React/UI debe mantener en memoria el resultado de la validación exitosa de US004_4 mientras el usuario decide confirmar, evitando revalidar el archivo contra FSP si el usuario confirma.

### APIs e Integraciones

- En esta historia de persistencia local en Remarketing Tool no se realizan llamadas síncronas bloqueantes a servicios externos de correo ni DMS.
- Si arquitectura define sincronización con Collateral (OT de bajas) o DMS, estas integraciones deben ser desacopladas o ejecutarse en etapas posteriores del ciclo de vida (HU-PB-007 / HU-PB-012) para no comprometer la atomicidad del alta de solicitudes.

### Modelo de Datos

Mapeo de las 41 columnas del layout Excel [Template Carga masiva solicitudes devolucion unidades.xlsx](../../../Insumos/Template%20Carga%20masiva%20solicitudes%20devolucion%20unidades.xlsx) hacia las entidades del modelo relacional:
1. **`Solicitud_Devolucion`:** `id`, `folio` (`E-XXXXXXX` / `R-XXXXXXX`), `estatus` (`Programación`), `tipo_ingreso` (Col 26), `motivo_devolucion` (Col 16), `motivo_otro_descripcion` (Col 17), `administra_tenencias` (Col 38), `fecha_creacion`, `usuario_creacion_id`, `origen` (`Carga Masiva`), `archivo_origen`.
2. **`Unidad`:** `vin` (Col 4), `grupo_economico` (Col 1), `flota` (Col 2), `numero_unidad` (Col 3), `marca` (Col 5), `modelo` (Col 6), `version` (Col 7), `ano` (Col 8), `numero_motor` (Col 9), `correo_electronico` (Col 10), `odometro` (Col 25), `placas` (Col 11), `tipo_placas` (Col 12), `entidad_placas` (Col 13), `revista_mecanica` (Col 14), `tarjeta_vigente` (Col 15).
3. **`Ubicacion_Recoleccion`:** `solicitud_id`, `codigo_postal` (Col 18), `entidad_federativa` (Col 19), `municipio_alcaldia` (Col 20), `colonia` (Col 21), `calle` (Col 22), `numero` (Col 23), `referencias` (Col 24), `fecha_recoleccion` (Col 27, null si es Entrega Directa), `horario_recoleccion` (Col 28, null si es Entrega Directa).
4. **`Contacto_Solicitud`:** Registros para Contacto Principal (Cols 29–31), Contacto 2 (Cols 32–34, si existe) y Contacto 3 (Cols 35–37, si existe).
5. **`Inspeccion_Dano`:** `solicitud_id`, `tiene_danos` (Col 39), `tipo_dano` (Col 40), `descripcion_dano` (Col 41).

### Seguridad

- **Control de Acceso:** La operación de confirmación y registro masivo está restringida exclusivamente a usuarios autenticados con el rol `Agente de EOL` (o perfil equivalente autorizado).
- **Inalterabilidad de Auditoría:** Los registros creados por carga masiva deben firmar el ID del usuario autenticado en la sesión activa y no permitir la alteración retroactiva del origen o la fecha de registro.

### Supuestos

- **S01:** El archivo que llega a esta historia fue validado al 100% y no contiene errores sintácticos, de negocio ni VINs duplicados (validado por US004_2, US004_3 y US004_4).
- **S02:** El motor de base de datos de Remarketing Tool soporta transacciones ACID y secuencias numéricas atómicas concurrentes.
- **S03:** El límite máximo de 1000 registros estipulado en RN-003 fue asegurado en US004_2.

### Riesgos

- **R01 (Concurrencia en Folios):** Si la secuencia de folios no se bloquea o incrementa de forma atómica en base de datos, múltiples cargas masivas simultáneas podrían generar duplicidad de folios. *Mitigación:* Implementar `SEQUENCE` nativa o bloqueo transaccional por bloque.
- **R02 (Tiempo de espera / Timeout HTTP):** La inserción de hasta 1000 registros con múltiples entidades relacionadas podría exceder el timeout del gateway/proxy web si no se usa batch insert eficiente. *Mitigación:* Optimizar el mapeo ORM con inserción masiva por lotes (Batch Insert).
