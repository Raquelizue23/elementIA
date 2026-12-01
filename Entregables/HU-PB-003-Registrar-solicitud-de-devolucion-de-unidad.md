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
9. Modelo de Entidad Relación
10. Documento de Solución Técnica
11. Script de Base de Datos (DDL)
12. Servicios Backend (API) para el frontend React

---

# Control de Cambios

## Información General

| Campo                | Valor |
| -------------------- | ----- |
| Proyecto             | 26057_MX_Returns Module |
| Autor                | user-story-analyst |
| Versión             | 1.3 |
| Fecha de Versión    | 2026-11-05 |
| Aprobado por         | Pendiente |
| Fecha de Aprobación | Pendiente |

## Historial de Cambios

| Versión | Motivo del Cambio | Realizado por | Fecha |
| -------- | ----------------- | ------------- | ----- |
| 1.0 | Generación inicial a partir del product backlog consolidado | user-story-analyst | 2026-10-22 |
| 1.1 | Alineación con backlog definitivo, respuestas de dudas, definiciones MVP y prototipo; pendientes visibles | user-story-analyst | 2026-11-04 |
| 1.2 | Detalle de pantalla Registro de unidad a partir del prototipo (Registro de Unidad.dc.html); criterios de aceptación de IMAGEN HU-PB-004 y Documentación happy path; modelo de entidad relación | business-analyst | 2026-11-05 |

---

# Historia de Usuario

| Campo                       | Valor |
| --------------------------- | ----- |
| Enlace Jira/Azure DevOps    | Pendiente |
| Resumen                     | Registrar solicitud de devolución de unidad |
| Título de la Historia      | US003_26057_MX_Returns Module_Registrar solicitud de devolución de unidad |
| Requerimiento Funcional     | CMP000-RF002 |
| Estimación                 | Pendiente; no definida en el backlog |
| Sprint                      | Pendiente; no definido |
| Nivel de Impacto de Negocio | Pendiente; no definido |

---

# Descripción

La carga individual es una capacidad del backlog definitivo. El flujo de alta individual ("crear registro") es un formulario multipaso que captura los datos de la unidad y del caso en siete secciones. Se distingue entre reglas confirmadas (origen: US003 docx, aprobadas) y reglas propuestas (origen: prototipo Registro de Unidad.dc.html, pendientes de validación final).

## Secciones del formulario

| # | Sección | Campos | Estado |
|---|---------|--------|--------|
| 1 | Datos de la unidad | VIN, Correo electrónico, Placa, Estado/Entidad de la placa, Tipo de placas (Carga / Particular / Federal) | CONFIRMADO (US003 AC001-AC013) |
| 2 | Documentación | Pago de revista físico-mecánica (Sí/No), Placas y tarjeta de circulación vigentes (Sí/No), adjunto tarjeta de circulación | CONFIRMADO solo para Carga (US003 AC012, AC013) |
| 3 | Motivo de devolución | Motivo (catálogo), Describe el motivo (si es "Otro motivo") | CONFIRMADO (US003 AC014, AC015) |
| 4 | Ubicación del vehículo | Código postal, Estado, Municipio/Alcaldía, Colonia, Calle, Número, Referencias (opcional) | CONFIRMADO (US003 AC016-AC020) |
| 5 | Odómetro y telemetría | Odómetro, Dispositivo de telemetría instalado (Sí/No), Dispositivo retirado (Sí/No) | CONFIRMADO (US003 AC021, AC022) |
| 6 | Tipo de ingreso | Entrega directa / Recolección; si Recolección: fecha, horario, contactos | CONFIRMADO (US003 AC023, AC024) |
| 7 | Tenencias y daños | Quién administra tenencias, Quién administra baja de placas, Tipo de daño, Describe el daño | CONFIRMADO (US003 AC025, AC026, AC027, AC028) |

## Reglas confirmadas (origen US003 docx)

- RN01: Si el tipo de placas es Carga y "Placas y tarjeta de circulación vigentes al momento de la entrega" = No, mostrar "Regularizar unidad" e impedir creación.
- RN02: Si la unidad tiene dispositivo de telemetría y no ha sido retirado, impedir continuar y mostrar "Retiro de dispositivo de telemetría".
- RN03: Campos obligatorios deben completarse antes de habilitar la creación de la solicitud.
- RN04: Al completar todas las secciones requeridas, habilitar "Crear solicitud" y registrar la información.
- RN05: Crear solicitud solo si el VIN existe en Element/FSP, la unidad es elegible, no hay devolución activa ni previa cerrada.
- RN06: VIN debe tener exactamente 17 caracteres; para no vehiculares (montacargas, doble piso, caja seca, caja refrigerada, dolly, transpaleta) con menos de 17, completar al inicio con "X" [PROPUESTA pendiente de validar].
- RN07: Longitud de placa válida: 6 a 8 caracteres alfanuméricos, excluyendo espacios y formato [US003 AC010]. Nota: prototipo propone 4 a 17 — contradicción pendiente de resolver.
- RN08: Placas Particular deben cumplir formatos estatales admitidos.
- RN09: Placas Federal deben cumplir patrón nacional de autotransporte federal.
- RN010: Tipo de servicio consistente con estructura de placa; de lo contrario impedir registro.
- RN011: Formatos de placas estatales configurables mediante catálogo.
- RN012: Para Carga, solicitar pago de revista físico-mecánica y vigencia de placas/tarjeta; para Particular y Federal no aplican.
- RN013: Tercer carácter del VIN debe ser "E" o "L"; de lo contrario, unidad no es de Element o no es sujeta a devolución.
- RN014: Correo electrónico debe tener estructura estándar (usuario@dominio.extensión); impedir avance hasta corregir.

## Reglas propuestas (origen prototipo, pendientes de validación)

- Completar VIN con "X" al inicio para equipos no vehiculares (ver RN06).
- Fecha de recolección: a partir de mañana, lunes a viernes.
- Máximo 3 contactos para recolección.
- Folio con prefijo "E" (entrega directa) o "R" (recolección) más correlativo.

## Ambigüedades y contrarídicciones detectadas (requieren decisión)

1. **Longitud de placa:** US003 AC010 define 6 a 8 caracteres; el prototipo define 4 a 17. Por resolver antes de construir.
2. **VIN con menos de 17 caracteres:** US003 RN06 exige exactamente 17; el prototipo propone rellenar con "X" al inicio. Pendiente de confirmar si aplica a todos los no vehiculares o solo a ciertos tipos.
3. **Descripción del daño:** US003 no especifica obligatoriedad de "Describe el daño" salvo para "Ninguno"; el prototipo la exige si el daño no es "Ninguno". Por confirmar.

## Dependencias

- Reglas de configuración de solicitudes y consultas existentes para VIN, cliente y flota.
- La carga masiva corresponde a US004 (fuera de alcance de esta HU).
- Origen/alcance de la integración con Xcelerate pendiente de definir.
- Fuera de este MVP: integración con Audatex, REPUVE, proveedores, Xcelerate y automatizaciones adicionales (US003 Out of Scope).

Trazabilidad: [backlog definitivo (Historias de usuario)](../Insumos/Backlog%20definitivo%20Remarketing%2003112026%20%281%29.xlsx); [definiciones de negocio MVP](../Insumos/MX%20Vehicles%20Returns%20Module%20%E2%80%93%20Validaci%C3%B3n%20de%20Definiciones%20de%20Negocio%20para%20MVP%20%281%29.docx); [respuestas a dudas](../Insumos/Remarketing%20Tool%20-%20Devoluciones%20-%20Dudas%20%281%29.docx); [prototipo](../Insumos/Flujo%20Ejecutivo_v5_2%201.html); [US003 docx](../Insumos/US003_26057_MX_Returns%20Module_Registrar%20solicitud%20de%20devoluci%C3%B3n%20de%20unidad.docx).

## Historia

**Como** Agente de EOL

**Quiero** registrar una solicitud de devolución individual con los datos de la unidad y del caso

**Para** incorporar al proceso una unidad elegible y continuar su seguimiento.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL | Ejecuta o consulta la capacidad descrita en la historia, conforme a su perfil. |
| Sistema | Valida, persiste y presenta el resultado conforme a las reglas indicadas. |

---

# Criterios de Aceptación

## CA01 — Registro exitoso de solicitud con VIN válido

**Dado que** el Agente de EOL captura una solicitud con campos requeridos

**Cuando** confirma el registro

**Entonces** el sistema valida los datos, identifica la unidad por VIN en los registros de Element y registra la solicitud si la unidad existe.

---

## CA02 — Rechazo de unidad no elegible (VIN sin registro, devolución previa o venta EOL en curso)

**Dado que** el VIN no existe, tiene una devolución previa o la unidad tiene un proceso de venta EOL en curso

**Cuando** intenta registrar la solicitud

**Entonces** el registro se rechaza y el sistema informa la validación que impide continuar ("No es posible continuar con esta unidad").

---

## CA03 — VIN de equipos no vehiculares con menos de 17 caracteres [PROPUESTA]

**Dado que** se registra una unidad que no es vehículo y su VIN tiene menos de 17 caracteres

**Cuando** el sistema valida el VIN

**Entonces** se aplica la regla para equipos no vehiculares (montacargas, doble piso, caja seca, caja refrigerada, dolly, transpaleta); se completan los caracteres faltantes al inicio con la letra "X" hasta alcanzar 17. [PROPUESTA del prototipo, pendiente de validar; US003 RN06 exige exactamente 17 caracteres sin excepción explícita.]

---

## CA04 — Validación de placas, telemetría y tipo de ingreso

**Dado que** se capturan placas, telemetría y tipo de ingreso

**Cuando** el sistema valida y registra los datos

**Entonces** la estructura de placas se valida según su tipo; se registra si es entrega directa o recolección y el estado de retiro/desactivación de telemetría, conforme a las reglas aprobadas.

---

## CA05 — Longitud exacta del VIN (17 caracteres) [CONFIRMADO]

**Dado que** el Agente de EOL captura el VIN

**Cuando** el VIN no tiene exactamente 17 caracteres alfanuméricos

**Entonces** el sistema rechaza el VIN y muestra el error "El VIN debe contener exactamente 17 caracteres". Si se trata de equipo no vehicular con menos de 17 caracteres, aplicar CA03 [PROPUESTA pendiente de validar].

---

## CA06 — Formato válido de correo electrónico

**Dado que** el Agente de EOL captura el correo electrónico

**Cuando** el correo no cumple con el formato válido (ej. nombre@empresa.com)

**Entonces** el sistema muestra el error "Revisa el formato del correo (ej. nombre@empresa.com)" y no permite continuar.

---

## CA07 — Placa, entidad y tipo de placas obligatorios [CONFIRMADO con conflicto pendiente]

**Dado que** el Agente de EOL captura placa, estado/entidad y tipo de placas

**Cuando** la placa no cumple la longitud requerida, no se selecciona la entidad o no se selecciona el tipo de placas

**Entonces** el sistema muestra los errores correspondientes ("Selecciona la entidad de la placa", "Selecciona el tipo de placas") y no permite continuar.

**Nota de conflicto:** US003 AC010 define longitud de placa de 6 a 8 caracteres alfanuméricos (excluyendo espacios y formato). El prototipo propone 4 a 17 caracteres. Esta contradicción debe resolverse antes de construir; por defecto aplicar 6 a 8 caracteres [CONFIRMADO US003].

---

## CA08 — Documentación no vigente para placas de carga

**Dado que** el tipo de placas es Carga

**Cuando** se muestra la sección Documentación y se indica que no se cuenta con el pago de la revista físico-mecánica o que las placas y tarjeta de circulación no están vigentes

**Entonces** el sistema bloquea la solicitud con el mensaje "Regularizar unidad" e informa "No puede continuar con su solicitud".

---

## CA09 — Ubicación del vehículo y código postal válido

**Dado que** el Agente de EOL captura la ubicación del vehículo

**Cuando** el código postal no tiene 5 dígitos, no se encuentra en el catálogo o faltan estado, municipio, colonia, calle o número

**Entonces** el sistema muestra los errores correspondientes y no permite continuar (estado, municipio y colonia se auto-completan a partir del código postal válido).

---

## CA10 — Odómetro y retiro de dispositivo de telemetría

**Dado que** el Agente de EOL captura odómetro y telemetría

**Cuando** no se captura el odómetro, no se indica si hay dispositivo de telemetría instalado, o el dispositivo está instalado y no fue retirado

**Entonces** el sistema muestra los errores correspondientes y, si el dispositivo no fue retirado, bloquea la solicitud con "Retiro de dispositivo de telemetría".

---

## CA11 — Tipo de ingreso recolección con contactos

**Dado que** el Agente de EOL selecciona el tipo de ingreso

**Cuando** selecciona "Recolección"

**Entonces** el sistema requiere fecha de recolección (a partir de mañana, lunes a viernes), horario de preferencia y al menos un contacto con nombre y teléfono de 10 dígitos (máximo 3 contactos; email opcional).

---

## CA12 — Tenencias y daños de la unidad [CONFIRMADO con pendiente]

**Dado que** el Agente de EOL captura tenencias y daños

**Cuando** no se indica quién administra las tenencias, quién administra la baja de placas o el tipo de daño

**Entonces** el sistema muestra los errores correspondientes y no permite continuar.

**Nota pendiente:** US003 AC025 cubre el caso "Ninguno" (muestra mensaje de oficio de liberación). El prototipo exige "Describe el daño" cuando el daño no es "Ninguno". US003 no especifica esta obligatoriedad explícitamente; por confirmar antes de construir.

---

## CA13 — Generación de folio al confirmar el registro

**Dado que** todos los campos requeridos están válidos y no hay bloqueos

**Cuando** el Agente de EOL confirma el registro

**Entonces** el sistema genera un folio (prefijo "E" para entrega directa, "R" para recolección, ej. R000151) y muestra la pantalla de confirmación "Registro enviado".

---

## CA14 — Bloqueos activos impiden el envío del formulario

**Dado que** existe algún bloqueo activo (VIN no elegible, documentos no vigentes, telemetría no retirada)

**Cuando** el Agente de EOL intenta enviar el formulario

**Entonces** el botón "Crear solicitud" permanece deshabilitado y el sistema indica los campos pendientes o el motivo del bloqueo.

---

## CA15 — Acceso a la opción Crear registro y pantalla inicial

**Dado que** el Agente de EOL tiene el rol autorizado e ingresa al sistema de Devoluciones

**Cuando** selecciona la opción "Crear registro" y visualiza la Pantalla de Devoluciones

**Entonces** el sistema muestra la pantalla de captura de un nuevo registro, posicionada en la sección 1 "Datos de la unidad", con los elementos: Correo electrónico, VIN, Placa, Estado/Entidad de la placa (obligatorios y habilitados); sección Motivo de devolución con Motivo (obligatorio y habilitado); sección Tipo de placas con Carga, Particular y Federal (obligatorios y habilitados); sección Ubicación del vehículo con Código postal, Estado, Municipio/Alcaldía, Colonia, Calle, Número (obligatorios y habilitados) y Referencias (entre calles) (no obligatorio, habilitado); sección Odómetro y telemetría con Odómetro, ¿Cuenta con dispositivo de telemetría instalado?, ¿El dispositivo ya fue retirado? (obligatorios y habilitados); sección Tipo de ingreso con Entrega directa y Recolección (obligatorios y habilitados); sección Tenencias y daños con Element, Arrendatario, Daños estéticos, Daños mecánicos, Unidad inoperativa, Ninguno y Describe el daño (obligatorios y habilitados).

---

## CA16 — Validación del tercer carácter del VIN

**Dado que** el Agente de EOL captura el VIN de una unidad en la sección "Datos de la unidad"

**Cuando** el sistema valida la estructura del VIN capturado

**Entonces** verifica que el VIN contenga la letra "E" o "L" en la tercera posición y permite continuar únicamente cuando se cumpla; si el tercer carácter es diferente, muestra el mensaje "La unidad no es propiedad de Element o no es sujeta a devolución".

---

## CA17 — Botón Cancelar conserva la información capturada

**Dado que** el Agente de EOL ha capturado datos en la sección "Datos de la unidad" (Correo electrónico, VIN, Placa, Estado/Entidad de la placa) y selecciona el botón "Cancelar"

**Cuando** selecciona la opción "Cerrar" o el icono X de la venta emergente

**Entonces** el sistema cierra la venta emergente y mantiene la pantalla con la información previamente capturada en la sección "Datos de la unidad".


---

# Fuera de Alcance

- Carga masiva (US004); programación y asignación del proveedor/patio; solicitud de OT; integración Audatex. El alcance exacto de recepción desde Xcelerate debe resolverse antes de fijar la integración.

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ----------- |
| RN01 | Elegibilidad de unidad | El VIN debe existir en los registros de Element; no debe existir una devolución previa ni un proceso de venta EOL en curso para la unidad. Backlog definitivo. |
| RN02 | VIN de equipos no vehiculares | El backlog contempla VIN de menos de 17 caracteres para unidades que no son vehículos; el método de completar caracteres con X al inicio aparece en el prototipo y requiere confirmación. |
| RN03 | Validación de placas | Se valida la estructura del valor de placas según el tipo de placas (4 a 17 caracteres); catálogo y reglas exactas pendientes. |
| RN04 | Telemetría e ingreso | Se registra la condición de telemetría y su retiro y se distingue entrega directa de recolección. El prototipo impide continuar si no se retiró el dispositivo; confirmar excepciones. |
| RN05 | Campos de captura | VIN, placas, tipo de ingreso, domicilio, motivo y contacto se detallan en las fuentes; obligatoriedad final y catálogos deben validarse. |
| RN06 | Validaciones de maqueta | El prototipo propone correo obligatorio con formato válido, placas de 4 a 17 caracteres, domicilio completado por código postal, y fecha de recolección en día hábil a partir del día siguiente. También limita VIN a 17 caracteres, lo que requiere resolver la excepción para equipos no vehiculares. Son propuestas visuales/técnicas, no reglas aprobadas. |
| RN07 | Documentación para placas de carga | Cuando el tipo de placas es Carga, se requiere indicar el pago de la revista físico-mecánica y que las placas y tarjeta de circulación estén vigentes; de lo contrario se bloquea la solicitud y se exige adjuntar la tarjeta de circulación (PDF, JPG, PNG hasta 10 MB). |
| RN08 | Retiro de telemetría | Si la unidad cuenta con dispositivo de telemetría instalado, éste debe haber sido retirado o desactivado antes de continuar con el registro. |
| RN09 | Recolección y contactos | Para el tipo de ingreso "Recolección", se requiere fecha hábil (lunes a viernes) a partir del día siguiente, horario de preferencia y al menos un contacto con nombre y teléfono de 10 dígitos (máximo 3 contactos). |
| RN10 | Generación de folio | Al registrar exitosamente, el sistema genera un folio con prefijo "E" para entrega directa o "R" para recolección y muestra pantalla de confirmación. |
| RN07 | Longitud de placas | La longitud válida de una placa es de 6 a 8 caracteres alfanuméricos, excluyendo espacios, guiones y caracteres de formato. |
| RN08 | Formato de placas particulares | Las placas de servicio Particular deben cumplir alguno de los formatos estatales admitidos por el sistema. |
| RN09 | Formato de placas federales | Las placas de servicio Federal deben cumplir el patrón nacional de autotransporte federal. |
| RN010 | Consistencia tipo de servicio y placa | El tipo de servicio seleccionado debe ser consistente con la estructura de placa capturada; de lo contrario, el sistema impide el registro. |
| RN011 | Parametrización de formatos de placas | Las reglas de validación de formatos estatales de placas deben ser configurables mediante catálogo para futuras incorporaciones o modificaciones por reemplazamiento. |
| RN012 | Validación documental para placas de carga | Si el tipo de placas es Carga, el sistema solicita como obligatorio el pago de la revista físico-mecánica y la vigencia de placas y tarjeta de circulación al momento de la entrega. Para Particular y Federal no aplican. |
| RN013 | Validación del tercer carácter del VIN | El sistema valida que el tercer carácter del VIN sea "E" o "L"; de lo contrario, la unidad no es propiedad de Element o no es sujeta a devolución. |
| RN014 | Formato válido de correo electrónico | El sistema valida que el correo cumpla con estructura estándar (usuario@dominio.extensión) e impide el avance hasta corregirlo. |


---

# Diseños de Pantallas

## Pantalla Principal

Diseño o maqueta de la pantalla principal relacionada con la funcionalidad.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — Pantalla Registro de unidad: VIN, datos identificados, correo, placas, documentación, motivo, ubicación, odómetro/telemetría, ingreso y contacto. Campos sugeridos sujetos a aprobación.

---

## Vista de Detalle

Diseño o maqueta que muestra el detalle de la información.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — No se define una vista de detalle para el alta; el resultado muestra folio en la maqueta.

---

## Ventanas Modales

Representación de ventanas emergentes, confirmaciones o formularios secundarios.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — La maqueta muestra confirmación de registro y cancelación; textos finales pendientes.

---

## Exportaciones

Ejemplo de salida esperada para archivos exportados (Excel, PDF, CSV, etc.).

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — No se define exportación para el alta individual.

---

## Estado Sin Información

Diseño que se mostrará cuando no existan datos disponibles.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — No se define estado sin información para el alta.

---

## Mensajes de Error y Validaciones

Diseño de mensajes de error, advertencias y validaciones del sistema.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — La maqueta muestra validación de VIN/campos; reglas de excepción y mensajes finales pendientes.

---

## Aprobación de Diseño

| Campo                | Valor |
| -------------------- | ----- |
| Aprobado por         |       |
| Rol                  |       |
| Fecha de Aprobación |       |

---

# Módulos de Construcción para el Equipo de Desarrollo

La funcionalidad se divide en módulos independientes para que el equipo de desarrollo pueda construirlos y probarlos por separado.

## Módulo 1 — Datos de la unidad (sección 1)

**Objetivo:** Capturar y validar VIN, correo, placa, entidad y tipo de placas; recuperar datos identificados de la unidad.

**Entradas:** VIN, correo electrónico, placa, estado/entidad, tipo de placas.

**Salidas:** Datos identificados de la unidad (grupo económico, flota, año, marca, modelo, versión), estado de validación del VIN (ok / mismatch / blocked).

**Reglas aplicables:** RN05, RN06 (propuesta), RN07 (conflicto pendiente), RN08, RN09, RN010, RN013, RN014.

**Criterios de aceptación:** CA01, CA02, CA03, CA05, CA06, CA07, CA15, CA16.

**Servicios backend relacionados:** `validarVIN`, `obtenerDatosUnidad`, `validarCorreo`, `validarPlaca`, `obtenerEstados`, `obtenerTiposPlaca`.

---

## Módulo 2 — Documentación (sección 2, solo Carga)

**Objetivo:** Validar vigencia de documentos para placas de tipo Carga y adjuntar tarjeta de circulación.

**Entradas:** Pago de revista físico-mecánica (Sí/No), placas y tarjeta vigentes (Sí/No), archivo adjunto.

**Salidas:** Bloqueo o desbloqueo de la solicitud.

**Reglas aplicables:** RN01, RN012.

**Criterios de aceptación:** CA08.

**Servicios backend relacionados:** `validarDocumentacionCarga`, `subirDocumento`, `obtenerTiposDocumento`.

---

## Módulo 3 — Motivo de devolución (sección 3)

**Objetivo:** Seleccionar motivo del catálogo y, si es "Otro motivo", capturar descripción.

**Entradas:** Motivo (catálogo), descripción del motivo (condicional).

**Salidas:** Motivo seleccionado y descripción (si aplica).

**Reglas aplicables:** RN03.

**Criterios de aceptación:** CA12 (parcial), CA15 (parcial).

**Servicios backend relacionados:** `obtenerCatalogoMotivos`, `validarMotivo`.

---

## Módulo 4 — Ubicación del vehículo (sección 4)

**Objetivo:** Capturar dirección mediante código postal con autocompletado de estado, municipio y colonia.

**Entradas:** Código postal, estado, municipio, colonia, calle, número, referencias (opcional).

**Salidas:** Dirección completa validada.

**Reglas aplicables:** RN03.

**Criterios de aceptación:** CA09.

**Servicios backend relacionados:** `validarCodigoPostal`, `obtenerColoniasPorCP`, `obtenerEstados`, `obtenerMunicipiosPorEstado`.

---

## Módulo 5 — Odómetro y telemetría (sección 5)

**Objetivo:** Capturar kilometraje y estado del dispositivo de telemetría.

**Entradas:** Odómetro (km), dispositivo instalado (Sí/No), dispositivo retirado (Sí/No).

**Salidas:** Estado de telemetría; bloqueo si dispositivo instalado y no retirado.

**Reglas aplicables:** RN02, RN03.

**Criterios de aceptación:** CA10.

**Servicios backend relacionados:** `validarTelemetria`.

---

## Módulo 6 — Tipo de ingreso (sección 6)

**Objetivo:** Definir entrega directa o recolección; para recolección, capturar fecha, horario y contactos.

**Entradas:** Tipo de ingreso, fecha de recolección, horario de preferencia, contactos (nombre, teléfono, email opcional; hasta 3).

**Salidas:** Tipo de ingreso y detalles de recolección.

**Reglas aplicables:** RN03.

**Criterios de aceptación:** CA11.

**Servicios backend relacionados:** `validarTipoIngreso`, `validarFechaRecoleccion`, `guardarContactos`.

---

## Módulo 7 — Tenencias y daños (sección 7)

**Objetivo:** Capturar administración de tenencias, baja de placas y estado de daños.

**Entradas:** Quién administra tenencias, quién administra baja de placas, tipo de daño, descripción del daño (condicional).

**Salidas:** Estado de tenencias y daños.

**Reglas aplicables:** RN03.

**Criterios de aceptación:** CA12, CA17.

**Servicios backend relacionados:** `validarTenanciasDanios`.

---

## Módulo 8 — Registro y folio (sección final)

**Objetivo:** Validar todos los campos, generar folio y persistir la solicitud.

**Entradas:** Todos los datos de los módulos 1-7.

**Salidas:** Folio (prefijo "E" o "R" + correlativo), pantalla de confirmación "Registro enviado".

**Reglas aplicables:** RN03, RN04, RN05, RN10 (folio).

**Criterios de aceptación:** CA01, CA02, CA13, CA14, CA27 (US003).

**Servicios backend relacionados:** `crearSolicitudDevolucion`, `generarFolio`, `obtenerPendientes`, `cancelarRegistro`.

---

## Modelo de Entidad Relación

Diagrama ER para persistir la información del alta individual de unidad ("crear registro") del flujo de devoluciones.

```mermaid
erDiagram
    SOLICITUD_DE_DEVOLUCION ||--|| UNIDAD_VEHICULO : "identificada por"
    SOLICITUD_DE_DEVOLUCION ||--|| PLACA : "tiene"
    SOLICITUD_DE_DEVOLUCION ||--|| DOCUMENTO : "adjunta"
    SOLICITUD_DE_DEVOLUCION ||--|| UBICACION : "registra"
    SOLICITUD_DE_DEVOLUCION ||--|| TELEMETRIA : "declara"
    SOLICITUD_DE_DEVOLUCION ||--|| INGRESO : "define"
    SOLICITUD_DE_DEVOLUCION ||--o| CONTACTO : "incluye"
    SOLICITUD_DE_DEVOLUCION ||--|| TENENCIA_DANIO : "declara"

    SOLICITUD_DE_DEVOLUCION {
        string folio PK
        string vin FK
        string email
        string placa
        string plateType
        string estadoPlaca
        string motivo
        string motivoDescripcion
        dateTime fechaCreacion
        string estatus
        string tipoIngreso
        string folioPrefijo
    }

    UNIDAD_VEHICULO {
        string vin PK
        string grupoEconomico
        string flota
        integer anio
        string marca
        string modelo
        string version
    }

    PLACA {
        string placa PK
        string estado FK
        string plateType
    }

    DOCUMENTO {
        string id PK
        string solicitudFolio FK
        string tipo
        string nombreArchivo
        string rutaArchivo
        integer tamanioBytes
    }

    UBICACION {
        string solicitudFolio PK FK
        string codigoPostal
        string estado
        string municipio
        string colonia
        string calle
        string numero
        string referencias
    }

    TELEMETRIA {
        string solicitudFolio PK FK
        integer odometroKm
        boolean dispositivoInstalado
        boolean dispositivoRetirado
    }

    INGRESO {
        string solicitudFolio PK FK
        string tipoIngreso
        date fechaRecoleccion
        string horarioPreferencia
    }

    CONTACTO {
        string id PK
        string solicitudFolio FK
        string nombre
        string telefono
        string email
        integer orden
    }

    TENENCIA_DANIO {
        string solicitudFolio PK FK
        string administraTenencias
        string administraBajaPlacas
        string tipoDanio
        string descripcionDanio
    }
```

### Entidades y atributos

| Entidad | Descripción |
| ------- | ----------- |
| SOLICITUD_DE_DEVOLUCION | Registro principal de la solicitud de devolución generado por el Agente de EOL. Alberga el folio, VIN, correo, placa, motivo y tipo de ingreso. |
| UNIDAD_VEHICULO | Datos identificados de la unidad obtenidos al validar el VIN (grupo económico, flota, año, marca, modelo, versión). Solo lectura. |
| PLACA | Placa, entidad/estado y tipo de placas (Carga, Particular, Federal). |
| DOCUMENTO | Archivos adjuntos (tarjeta de circulación, otros) con tipo, nombre, ruta y tamaño (máx. 10 MB, PDF/JPG/PNG). |
| UBICACION | Dirección donde se encuentra la unidad, desglosada a partir del código postal (estado, municipio, colonia, calle, número, referencias). |
| TELEMETRIA | Kilometraje (odómetro), indicador de dispositivo instalado y de dispositivo retirado. |
| INGRESO | Tipo de ingreso (entrega directa o recolección). Para recolección: fecha y horario de preferencia. |
| CONTACTO | Personas de contacto para la recolección (nombre, teléfono obligatorio, email opcional; hasta 3). |
| TENENCIA_DANIO | Quién administra las tenencias y la baja de placas (Element/Arrendatario), tipo de daño y descripción del daño. |

### Reglas de persistencia derivadas del prototipo

- El folio se compone de un prefijo ("E" entrega directa, "R" recolección) más un correlativo.
- La sección Documentación y la validación de vigencia de placas/tarjeta aplican solo cuando el tipo de placas es Carga.
- La sección de contacto y la fecha de recolección aplican solo cuando el tipo de ingreso es Recolección.
- El retiro del dispositivo de telemetría es obligatorio cuando el dispositivo está instalado.
- Un código postal válido completa automáticamente estado, municipio y colonia.

### Tabla de criterios de aceptación — HU-PB-003 vs US003

#### 1. Correspondencia HU-PB-003 ↔ US003

| ID HU-PB-003 | Criterio (HU-PB-003) | ID US003 | Criterio (US003) | Estado |
| ------------ | -------------------- | -------- | ---------------- | ------ |
| CA01 | Registro exitoso de solicitud con VIN válido | AC002 | VIN existe y puede ser registrado; recuperar información de la unidad [RN05] | Coincide |
| CA02 | Rechazo de unidad no elegible | AC003 | VIN ya registrado cerrado → impedir creación y mensaje | Coincide |
| CA02 | Rechazo de unidad no elegible | AC004 | VIN inexistente en FSP → impedir creación y mensaje | Coincide |
| CA02 | Rechazo de unidad no elegible | AC007 | VIN ya registrado activo → impedir creación y mensaje | Coincide |
| CA03 | VIN de equipos no vehiculares con menos de 17 caracteres | AC005 | Longitud del VIN; completar con "X" al inicio para no vehiculares [RN06] | Coincide |
| CA04 | Validación de placas, telemetría y tipo de ingreso | AC010 | Longitud de placa 6-8 caracteres alfanuméricos | Coincide |
| CA04 | Validación de placas, telemetría y tipo de ingreso | AC011 | Estructura de placas según tipo de placa y estado/entidad | Coincide |
| CA05 | Longitud exacta del VIN (17 caracteres) | AC005 | VIN debe contener exactamente 17 caracteres | Coincide |
| CA06 | Formato válido de correo electrónico | AC008 | Estructura de correo válida (usuario@dominio.extensión) [RN14] | Coincide |
| CA06 | Formato válido de correo electrónico | AC009 | Estructura de correo incorrecto con mensaje y resaltado [RN14] | Coincide |
| CA07 | Placa, entidad y tipo de placas obligatorios | AC010 | Placa, Estado/Entidad y Tipo de placas obligatorios | Coincide |
| CA07 | Placa, entidad y tipo de placas obligatorios | AC011 | Estructura de placa conforme a tipo de servicio y estado seleccionados | Coincide |
| CA08 | Documentación no vigente para placas de carga | AC012 | Tipo de placas Carga muestra sección Documentación [RN01] | Coincide |
| CA08 | Documentación no vigente para placas de carga | AC013 | "Regularizar unidad" si vigentes = No [RN01] | Coincide |
| CA09 | Ubicación del vehículo y código postal válido | AC016 | Autocompletado de estado y municipio por código postal | Coincide |
| CA09 | Ubicación del vehículo y código postal válido | AC017 | Seleccionar colonia del listado filtrado por código postal | Coincide |
| CA09 | Ubicación del vehículo y código postal válido | AC018 | Código postal inexistente → mensaje de error y no completar automáticamente | Coincide |
| CA09 | Ubicación del vehículo y código postal válido | AC019 | Estado y Municipio de solo lectura tras autocompletado | Coincide |
| CA10 | Odómetro y retiro de dispositivo de telemetría | AC021 | Dispositivo retirado = Sí → continuar con captura | Coincide |
| CA10 | Odómetro y retiro de dispositivo de telemetría | AC022 | Dispositivo retirado = No → bloquear con "Retiro de dispositivo de telemetría" [RN02] | Coincide |
| CA11 | Tipo de ingreso recolección con contactos | AC023 | Recolección: fecha, horario, nombre, teléfono, email, agregar otro contacto | Coincide |
| CA11 | Tipo de ingreso recolección con contactos | AC024 | Agregar otro contacto (segunda persona de contacto) | Coincide |
| CA12 | Tenencias y daños de la unidad | AC025 | Daño "Ninguno" muestra mensaje de oficio de liberación y tarjeta de circulación | Coincide |
| CA13 | Generación de folio al confirmar el registro | AC027 | Botón "Todo listo para enviar" y mensaje "Registro enviado" [RN04] | Coincide |
| CA14 | Bloqueos activos impiden el envío del formulario | AC026 | Enlace "Ver pendientes" muestra campos obligatorios en rojo [RN03] | Coincide |
| CA15 | Acceso a la opción Crear registro y pantalla inicial | AC001 | Mostrar pantalla de captura en sección 1 "Datos de la unidad" | Coincide |
| CA16 | Validación del tercer carácter del VIN | AC006 | Tercer carácter VIN debe ser "E" o "L" [RN13] | Coincide |
| CA17 | Botón Cancelar conserva la información capturada | AC028 | Cerrar venta emergente y mantener pantalla con información capturada | Coincide |

#### 2. Criterios solo en HU-PB-003 (sin equivalente en US003)

| ID HU-PB-003 | Criterio (HU-PB-003) | Motivo |
| ------------ | -------------------- | ------ |
| — | — | Ninguno. Todos los criterios de HU-PB-003 (CA01-CA17) tienen al menos un equivalente en US003. |

#### 3. Criterios solo en US003 (sin equivalente en HU-PB-003)

| ID US003 | Criterio (US003) | Motivo |
| -------- | ---------------- | ------ |
| AC014 | Seleccionar Motivo de devolución (catálogo) | No tiene criterio dedicado en HU-PB-003; se asume cubierto implícitamente por CA12 (motivo de devolución) |
| AC015 | Otro motivo (Describe el motivo) | No tiene criterio dedicado en HU-PB-003; se asume cubierto implícitamente por CA12 (motivo de devolución) |
| AC020 | Captura manual de Calle, Número y Referencias | No tiene criterio dedicado en HU-PB-003; se asume cubierto implícitamente por CA09 (ubicación del vehículo) |

---

# Documento de Solución Técnica

## Enlace al Documento Técnico

* URL:
* Repositorio:
* Documento:

---

## Consideraciones Técnicas

### Arquitectura

Reutilizar los templates y la arquitectura existentes de Front-End y Back-End (RNF-001); detalle técnico pendiente.

### APIs e Integraciones

Búsqueda de VIN, clientes y flotas según CMP000-RF002; catálogos y parámetros existentes. La API/contrato con Xcelerate no queda definido de forma consistente entre las fuentes.

### Modelo de Datos

Solicitud, unidad/VIN, cliente, flota, placas, dirección, contacto, documentos, kilometraje, telemetría y tipo de ingreso; esquema y obligatoriedad pendientes. Se reutilizan las entidades y repositorios del dominio de Remarketing; esquema definitivo pendiente.

### Seguridad

Reutilizar autenticación, perfilamiento y controles existentes de acceso a datos/documentos (RNF-002); no se crean roles. La matriz concreta de permisos para la operación está pendiente.

### Supuestos

Las validaciones consultan fuentes maestras existentes de Element y se reutilizan las reglas de configuración vigentes; las reglas no definidas no se codifican como aprobadas.

### Riesgos

El estatus elegible del VIN, los campos obligatorios, las excepciones de telemetría/documentos y el origen Xcelerate pueden bloquear el alta o producir duplicados si no se acuerdan.

---

# Script de Base de Datos (DDL)

Script SQL para crear las tablas que almacenan el registro de solicitud de devolución de unidad, conforme al modelo de entidad relación definido en la sección 9.

```sql
-- ============================================
-- Tabla: SOLICITUD_DE_DEVOLUCION
-- Registro principal de la solicitud de devolución
-- ============================================
CREATE TABLE SOLICITUD_DE_DEVOLUCION (
    folio VARCHAR(20) NOT NULL,
    folioPrefijo CHAR(1) NOT NULL CHECK (folioPrefijo IN ('E', 'R')),
    vin VARCHAR(17) NOT NULL,
    email VARCHAR(255) NOT NULL,
    placa VARCHAR(20) NOT NULL,
    plateType VARCHAR(20) NOT NULL CHECK (plateType IN ('Carga', 'Particular', 'Federal')),
    estadoPlaca VARCHAR(100) NOT NULL,
    motivo VARCHAR(100) NOT NULL,
    motivoDescripcion VARCHAR(200) NULL,
    fechaCreacion DATETIME NOT NULL DEFAULT GETDATE(),
    estatus VARCHAR(50) NOT NULL DEFAULT 'Pendiente',
    tipoIngreso VARCHAR(20) NOT NULL CHECK (tipoIngreso IN ('Entrega directa', 'Recoleccion')),
    CONSTRAINT PK_SOLICITUD_DE_DEVOLUCION PRIMARY KEY (folio),
    CONSTRAINT FK_SOLICITUD_VIN FOREIGN KEY (vin) REFERENCES UNIDAD_VEHICULO(vin)
);

-- ============================================
-- Tabla: UNIDAD_VEHICULO
-- Datos identificados de la unidad (solo lectura, obtenidos al validar VIN)
-- ============================================
CREATE TABLE UNIDAD_VEHICULO (
    vin VARCHAR(17) NOT NULL,
    grupoEconomico VARCHAR(200) NOT NULL,
    flota VARCHAR(100) NOT NULL,
    anio INT NOT NULL,
    marca VARCHAR(100) NOT NULL,
    modelo VARCHAR(100) NOT NULL,
    version VARCHAR(100) NOT NULL,
    CONSTRAINT PK_UNIDAD_VEHICULO PRIMARY KEY (vin)
);

-- ============================================
-- Tabla: PLACA
-- Placa, entidad/estado y tipo de placas
-- ============================================
CREATE TABLE PLACA (
    placa VARCHAR(20) NOT NULL,
    estado VARCHAR(100) NOT NULL,
    plateType VARCHAR(20) NOT NULL CHECK (plateType IN ('Carga', 'Particular', 'Federal')),
    CONSTRAINT PK_PLACA PRIMARY KEY (placa),
    CONSTRAINT FK_PLACA_ESTADO FOREIGN KEY (estado) REFERENCES CATALOGO_ESTADOS(nombre)
);

-- ============================================
-- Tabla: DOCUMENTO
-- Archivos adjuntos (tarjeta de circulación, otros)
-- ============================================
CREATE TABLE DOCUMENTO (
    id UNIQUEIDENTIFIER NOT NULL DEFAULT NEWID(),
    solicitudFolio VARCHAR(20) NOT NULL,
    tipo VARCHAR(50) NOT NULL,
    nombreArchivo VARCHAR(255) NOT NULL,
    rutaArchivo VARCHAR(500) NOT NULL,
    tamanioBytes INT NOT NULL,
    fechaSubida DATETIME NOT NULL DEFAULT GETDATE(),
    CONSTRAINT PK_DOCUMENTO PRIMARY KEY (id),
    CONSTRAINT FK_DOCUMENTO_SOLICITUD FOREIGN KEY (solicitudFolio) REFERENCES SOLICITUD_DE_DEVOLUCION(folio)
);

-- ============================================
-- Tabla: UBICACION
-- Dirección de la unidad (desglosada a partir del código postal)
-- ============================================
CREATE TABLE UBICACION (
    solicitudFolio VARCHAR(20) NOT NULL,
    codigoPostal VARCHAR(10) NOT NULL,
    estado VARCHAR(100) NOT NULL,
    municipio VARCHAR(100) NOT NULL,
    colonia VARCHAR(100) NOT NULL,
    calle VARCHAR(200) NOT NULL,
    numero VARCHAR(50) NOT NULL,
    referencias VARCHAR(200) NULL,
    CONSTRAINT PK_UBICACION PRIMARY KEY (solicitudFolio),
    CONSTRAINT FK_UBICACION_SOLICITUD FOREIGN KEY (solicitudFolio) REFERENCES SOLICITUD_DE_DEVOLUCION(folio)
);

-- ============================================
-- Tabla: TELEMETRIA
-- Kilometraje y estado del dispositivo de telemetría
-- ============================================
CREATE TABLE TELEMETRIA (
    solicitudFolio VARCHAR(20) NOT NULL,
    odometroKm INT NOT NULL,
    dispositivoInstalado BIT NOT NULL,
    dispositivoRetirado BIT NULL,
    CONSTRAINT PK_TELEMETRIA PRIMARY KEY (solicitudFolio),
    CONSTRAINT FK_TELEMETRIA_SOLICITUD FOREIGN KEY (solicitudFolio) REFERENCES SOLICITUD_DE_DEVOLUCION(folio),
    CONSTRAINT CHK_TELEMETRIA_RETIRADO CHECK (dispositivoInstalado = 0 OR dispositivoRetirado IS NOT NULL)
);

-- ============================================
-- Tabla: INGRESO
-- Tipo de ingreso y detalles de recolección
-- ============================================
CREATE TABLE INGRESO (
    solicitudFolio VARCHAR(20) NOT NULL,
    tipoIngreso VARCHAR(20) NOT NULL CHECK (tipoIngreso IN ('Entrega directa', 'Recoleccion')),
    fechaRecoleccion DATE NULL,
    horarioPreferencia VARCHAR(20) NULL,
    CONSTRAINT PK_INGRESO PRIMARY KEY (solicitudFolio),
    CONSTRAINT FK_INGRESO_SOLICITUD FOREIGN KEY (solicitudFolio) REFERENCES SOLICITUD_DE_DEVOLUCION(folio),
    CONSTRAINT CHK_INGRESO_RECOLECCION CHECK (tipoIngreso = 'Entrega directa' OR (fechaRecoleccion IS NOT NULL AND horarioPreferencia IS NOT NULL))
);

-- ============================================
-- Tabla: CONTACTO
-- Personas de contacto para la recolección (máximo 3)
-- ============================================
CREATE TABLE CONTACTO (
    id UNIQUEIDENTIFIER NOT NULL DEFAULT NEWID(),
    solicitudFolio VARCHAR(20) NOT NULL,
    nombre VARCHAR(200) NOT NULL,
    telefono VARCHAR(20) NOT NULL,
    email VARCHAR(255) NULL,
    orden INT NOT NULL DEFAULT 1,
    CONSTRAINT PK_CONTACTO PRIMARY KEY (id),
    CONSTRAINT FK_CONTACTO_SOLICITUD FOREIGN KEY (solicitudFolio) REFERENCES SOLICITUD_DE_DEVOLUCION(folio),
    CONSTRAINT CHK_CONTACTO_MAX_3 CHECK (orden BETWEEN 1 AND 3)
);

-- ============================================
-- Tabla: TENENCIA_DANIO
-- Administración de tenencias, baja de placas y estado de daños
-- ============================================
CREATE TABLE TENENCIA_DANIO (
    solicitudFolio VARCHAR(20) NOT NULL,
    administraTenencias VARCHAR(50) NOT NULL CHECK (administraTenencias IN ('Element', 'Arrendatario')),
    administraBajaPlacas VARCHAR(50) NOT NULL CHECK (administraBajaPlacas IN ('Element', 'Arrendatario')),
    tipoDanio VARCHAR(50) NOT NULL CHECK (tipoDanio IN ('Daños estéticos', 'Daños mecánicos', 'Unidad inoperativa', 'Ninguno')),
    descripcionDanio VARCHAR(500) NULL,
    CONSTRAINT PK_TENENCIA_DANIO PRIMARY KEY (solicitudFolio),
    CONSTRAINT FK_TENENCIA_DANIO_SOLICITUD FOREIGN KEY (solicitudFolio) REFERENCES SOLICITUD_DE_DEVOLUCION(folio),
    CONSTRAINT CHK_TENENCIA_DESCRIPCION CHECK (tipoDanio = 'Ninguno' OR descripcionDanio IS NOT NULL)
);

-- ============================================
-- Tabla: CATALOGO_ESTADOS
-- Catálogo de estados/entidades de la placa
-- ============================================
CREATE TABLE CATALOGO_ESTADOS (
    nombre VARCHAR(100) NOT NULL,
    CONSTRAINT PK_CATALOGO_ESTADOS PRIMARY KEY (nombre)
);

-- ============================================
-- Tabla: CATALOGO_CODIGOS_POSTALES
-- Catálogo de códigos postales para autocompletado
-- ============================================
CREATE TABLE CATALOGO_CODIGOS_POSTALES (
    codigoPostal VARCHAR(10) NOT NULL,
    estado VARCHAR(100) NOT NULL,
    municipio VARCHAR(100) NOT NULL,
    CONSTRAINT PK_CATALOGO_CODIGOS_POSTALES PRIMARY KEY (codigoPostal),
    CONSTRAINT FK_CP_ESTADO FOREIGN KEY (estado) REFERENCES CATALOGO_ESTADOS(nombre)
);

-- ============================================
-- Tabla: CATALOGO_COLONIAS
-- Colonias por código postal
-- ============================================
CREATE TABLE CATALOGO_COLONIAS (
    codigoPostal VARCHAR(10) NOT NULL,
    colonia VARCHAR(100) NOT NULL,
    CONSTRAINT PK_CATALOGO_COLONIAS PRIMARY KEY (codigoPostal, colonia),
    CONSTRAINT FK_COLONIA_CP FOREIGN KEY (codigoPostal) REFERENCES CATALOGO_CODIGOS_POSTALES(codigoPostal)
);

-- ============================================
-- Índices para optimizar consultas frecuentes
-- ============================================
CREATE INDEX IX_SOLICITUD_VIN ON SOLICITUD_DE_DEVOLUCION(vin);
CREATE INDEX IX_SOLICITUD_FECHA ON SOLICITUD_DE_DEVOLUCION(fechaCreacion);
CREATE INDEX IX_DOCUMENTO_FOLIO ON DOCUMENTO(solicitudFolio);
CREATE INDEX IX_CONTACTO_FOLIO ON CONTACTO(solicitudFolio);
```

---

# Servicios Backend (API) para el frontend React

Listado de servicios backend que debe desarrollar el equipo para que el frontend React los consuma. Cada servicio expone un endpoint REST y devuelve respuestas JSON estandarizadas.

| # | Servicio | Endpoint | Método | Descripción | Módulo relacionado |
|---|----------|----------|--------|-------------|--------------------|
| 1 | `validarVIN` | `/api/vin/validar` | POST | Valida que el VIN exista en Element/FSP, sea elegible y no tenga devolución activa ni cerrada. Devuelve estado: ok / mismatch / blocked. | Módulo 1 |
| 2 | `obtenerDatosUnidad` | `/api/unidad/{vin}` | GET | Recupera datos identificados de la unidad (grupo económico, flota, año, marca, modelo, versión). Solo lectura. | Módulo 1 |
| 3 | `validarCorreo` | `/api/correo/validar` | POST | Valida que el correo tenga estructura estándar (usuario@dominio.extensión). | Módulo 1 |
| 4 | `validarPlaca` | `/api/placa/validar` | POST | Valida longitud (6-8 caracteres), estructura y consistencia con tipo de placa y estado. | Módulo 1 |
| 5 | `obtenerEstados` | `/api/catalogo/estados` | GET | Obtiene el catálogo de estados/entidades de la placa. | Módulo 1, 4 |
| 6 | `obtenerTiposPlaca` | `/api/catalogo/tipos-placa` | GET | Obtiene los tipos de placas: Carga, Particular, Federal. | Módulo 1 |
| 7 | `validarDocumentacionCarga` | `/api/documentacion/validar` | POST | Para placas Carga, valida pago de revista físico-mecánica y vigencia de placas/tarjeta. Devuelve bloqueo si aplica. | Módulo 2 |
| 8 | `subirDocumento` | `/api/documento/subir` | POST | Sube archivo adjunto (PDF, JPG, PNG, máx. 10 MB). Devuelve id y ruta del archivo. | Módulo 2 |
| 9 | `obtenerTiposDocumento` | `/api/catalogo/tipos-documento` | GET | Obtiene tipos de documentos admitidos. | Módulo 2 |
| 10 | `obtenerCatalogoMotivos` | `/api/catalogo/motivos` | GET | Obtiene catálogo de motivos de devolución (Desflote, Baja de personal, Término de arrendamiento, No cumple requisitos de operación, Otro motivo). | Módulo 3 |
| 11 | `validarMotivo` | `/api/motivo/validar` | POST | Valida que el motivo seleccionado sea válido y, si es "Otro motivo", que exista descripción. | Módulo 3 |
| 12 | `validarCodigoPostal` | `/api/cp/validar` | POST | Valida que el código postal exista en el catálogo y devuelve estado y municipio asociados. | Módulo 4 |
| 13 | `obtenerColoniasPorCP` | `/api/cp/{codigoPostal}/colonias` | GET | Obtiene listado de colonias filtradas por código postal. | Módulo 4 |
| 14 | `obtenerMunicipiosPorEstado` | `/api/estado/{estado}/municipios` | GET | Obtiene municipios/alcaldías de un estado. | Módulo 4 |
| 15 | `validarTelemetria` | `/api/telemetria/validar` | POST | Valida odómetro, dispositivo instalado y retirado. Bloquea si dispositivo instalado y no retirado. | Módulo 5 |
| 16 | `validarTipoIngreso` | `/api/ingreso/validar` | POST | Valida tipo de ingreso (Entrega directa / Recolección). | Módulo 6 |
| 17 | `validarFechaRecoleccion` | `/api/ingreso/fecha-recoleccion/validar` | POST | Valida que la fecha sea hábil (lunes a viernes) y a partir de mañana. | Módulo 6 |
| 18 | `guardarContactos` | `/api/contacto/guardar` | POST | Guarda hasta 3 contactos (nombre, teléfono obligatorio, email opcional). | Módulo 6 |
| 19 | `validarTenanciasDanios` | `/api/tenencias-danios/validar` | POST | Valida administración de tenencias, baja de placas, tipo de daño y descripción si aplica. | Módulo 7 |
| 20 | `crearSolicitudDevolucion` | `/api/solicitud/crear` | POST | Valida todos los campos, genera folio (prefijo "E" o "R" + correlativo) y persiste la solicitud. | Módulo 8 |
| 21 | `generarFolio` | `/api/folio/generar` | POST | Genera el siguiente folio disponible con el prefijo indicado. | Módulo 8 |
| 22 | `obtenerPendientes` | `/api/solicitud/{folio}/pendientes` | GET | Obtiene los campos obligatorios pendientes para mostrar al usuario. | Módulo 8 |
| 23 | `cancelarRegistro` | `/api/solicitud/{folio}/cancelar` | POST | Cancela el registro en curso y conserva la información capturada hasta ese punto. | Módulo 8 |

**Respuesta estandarizada (ejemplo):**
```json
{
  "exito": true,
  "codigo": 200,
  "mensaje": "Operación exitosa",
  "datos": { ... },
  "errores": []
}
```

**Error de validación (ejemplo):**
```json
{
  "exito": false,
  "codigo": 400,
  "mensaje": "Errores de validación",
  "datos": null,
  "errores": [
    { "campo": "vin", "mensaje": "El VIN debe contener exactamente 17 caracteres" }
  ]
}
```