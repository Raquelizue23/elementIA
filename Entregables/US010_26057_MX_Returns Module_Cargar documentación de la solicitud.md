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
| Versión             | 1.0 (lista para desarrollo) |
| Fecha de Versión    | 2026-11-18 |
| Aprobado por         | Pendiente de aprobación |
| Fecha de Aprobación | Pendiente |

## Historial de Cambios

| Versión | Motivo del Cambio | Realizado por | Fecha |
| -------- | ----------------- | ------------- | ----- |
| 1.0 | Creación y especificación funcional exhaustiva de la historia de usuario para desarrollo, alineada con el documento de requerimiento e imágenes US010 (estados inicial, con archivo por validar y con archivo validado), el Backlog Definitivo Remarketing 03112026 (Fila ID 10 / US010), el Backlog Priorizado Remarketing (US-013 y US-014) y el prototipo interactivo Flujo Ejecutivo_v11_2. Se definen criterios de aceptación verificables en formato BDD/Gherkin, reglas de negocio desacopladas, ciclo de vida documental (Pendiente, Por validar, Validado, Opcional), validaciones de carga, auditoría en bitácora y deslinde respecto a otras etapas del flujo. | user-story-analyst | 2026-11-18 |

---

# Historia de Usuario

| Campo                       | Valor |
| --------------------------- | ----- |
| Enlace Jira/Azure DevOps    | Pendiente |
| Resumen                     | Carga, consulta, descarga, eliminación y validación/aprobación del expediente documental de la unidad en la Etapa 4 ("Documentación"), controlando la obligatoriedad de los documentos requeridos antes de habilitar el avance a la Etapa 5 ("Baja de placas"). |
| Título de la Historia      | US010_26057_MX_Returns Module_Cargar documentación de la solicitud |
| Requerimiento Funcional     | CMP000-RF006 (Gestión documental, expediente digital y validación de documentos requeridos) |
| Estimación                 | 13 Story Points (Consenso: G) |
| Sprint                      | Sprint 4 (Sugerido según Backlog Priorizado Remarketing - US-013 / US-014) |
| Nivel de Impacto de Negocio | Alto |

---

# Descripción

En el flujo operativo del Módulo de Devoluciones (Returns Module) de Remarketing Tool, una vez formalizada la llegada física de la unidad al patio receptor en la Etapa 3 ("Entrega a patio" - `US009`), la solicitud se sitúa en la **Etapa 4 de 7 ("Documentación")**.

El objetivo primordial de esta historia de usuario es proporcionar al Agente de EOL o Ejecutivo de Element una consola centralizada de revisión y gestión documental (CRUD documental) para conformar el expediente legal y operativo del vehículo antes de gestionar la baja vehicular de placas. El sistema presenta una lista tipificada de documentos requeridos:

1. **Documentos obligatorios (6 tipos documentales):**
   - `Tarjeta de circulación`: Tarjeta física o digital vigente del vehículo.
   - `Fotografía placa delantera`: Evidencia gráfica nítida de la placa frontal colocada en la unidad.
   - `Fotografía placa trasera`: Evidencia gráfica nítida de la placa posterior colocada en la unidad.
   - `Factura del vehículo`: Factura o copia certificada de origen del activo.
   - `Comprobantes de tenencias`: Historial de pagos y tenencias/derechos vehiculares al corriente.
   - `Evidencia de entrega`: Boleta, formato o reporte fotográfico de recepción en patio (puede heredarse de la Etapa 3 o cargarse/validarse directamente en esta etapa).

2. **Documento condicional / opcional (1 tipo documental):**
   - `Oficio de liberación`: Documento emitido por autoridad ministerial/judicial aplicable exclusivamente en casos de robo recuperado. Si no existe archivo cargado, el sistema lo considera cumplido y no bloquea el avance; si se carga un archivo, debe ser validado por el Agente de EOL.

**Ciclo de vida y estados por documento:**
Cada renglón documental transiciona por tres estados visuales claramente definidos:
- **Pendiente (Badge rojo `#FBEAEA` / `#C93B3B`):** El documento obligatorio no cuenta con ningún archivo adjunto. Muestra la restricción `"PDF, JPG o PNG · Máximo 10 MB"`, el botón `"Subir"` y el checkbox de validación deshabilitado.
- **Por validar (Badge azul `#E4EBF3` / `#00B4E1`):** Se ha subido al menos un archivo. Despliega la tarjeta del archivo con nombre, tamaño, usuario que subió y timestamp (`Subido por {Usuario} · {Fecha, Hora}`), junto con acciones para descargar (`↓`) y eliminar (`🗑`). Se habilita el checkbox para que el Agente de EOL lo valide.
- **Validado (Badge verde `#D8FFEE` / `#0E7A55`):** El Agente de EOL ha verificado el contenido y marcado el checkbox. La fila se resalta con fondo verde tenue (`#F6FFFA`), el subtítulo cambia a `"Validado por {Usuario} · {Fecha, Hora}"`, y el icono de eliminar (`🗑`) se oculta para proteger la integridad del archivo validado.

**Control de avance y completitud:**
- La interfaz cuenta con un contador en tiempo real en la cabecera de la sección: `"X de 7 validados"`.
- Mientras exista al menos un documento obligatorio sin validar, se despliega una alerta inferior con icono de advertencia rojo: `"Faltan N documentos por cargar o validar para avanzar."`, y el botón principal `"Siguiente →"` permanece deshabilitado.
- Al validar el 100% de los documentos obligatorios, la alerta desaparece, el botón `"Siguiente →"` se activa en color cyan institucional (`#00B4E1`) y, al pulsarlo, la solicitud transiciona formalmente a la Etapa 5 ("Baja de placas"), actualizando el stepper y la bitácora de auditoría.

**Dependencias:**
- **Predecesoras requeridas:**
  - `US003` / `US004`: Registro de la solicitud de devolución de unidad.
  - `US007`: Confirmación de proveedor de recolección y patio de destino.
  - `US008` / `US008_1`: Programación de recolección o entrega directa.
  - `US009`: Registro y confirmación de llegada física a patio (Etapa 3 completada).
- **Sucesoras habilitadas por esta HU:**
  - `US011` / `US012`: Solicitar y relacionar la Orden de Trabajo (OT) de baja de placas en Collateral (Etapa 5), la cual requiere como precondición estricta que el expediente documental esté completo y validado en la Etapa 4.

**Trazabilidad:**
- [Backlog definitivo Remarketing 03112026 (1).xlsx](../Insumos/Backlog%20definitivo%20Remarketing%2003112026%20%281%29.xlsx) — Fila ID 10 / `US010_26057_MX_Returns Module_Cargar documentación de la solicitud` (CRUD documental, validación/aprobación, descarga, eliminación y bitácora).
- [Backlog_Priorizado_Remarketing.xlsx](../docs/Backlog_Priorizado_Remarketing.xlsx) — Filas US-013 (`Adjuntar documentos`) y US-014 (`Validar documentos obligatorios. Bloquear avance si falta evidencia`), Sprint 4, Prioridad Alta.
- [US010_26057_MX_Returns Module_Cargar documentación de la solicitud.docx](../Insumos/US010_26057_MX_Returns%20Module_Cargar%20documentaci%C3%B3n%20de%20la%20solicitud.docx) — Imágenes de referencia: [image1.png](../Insumos/us010_images/image1.png) (estado inicial vacío), [image2.png](../Insumos/us010_images/image2.png) (archivo subido por validar), e [image3.png](../Insumos/us010_images/image3.png) (documento validado).
- [Flujo Ejecutivo_v11_2 (1).html](../Insumos/Flujo%20Ejecutivo_v11_2%20%281%29.html) — Lógica de `REVIEW_DOCS`, `rvRows`, `docValid`, cálculo de `rvMissing`, alerta `rvHint`, deshabilitación de `canDelete` al validar y avance con `Siguiente`.
- [product-backlog-consolidado-remarketing.md](../docs/product-backlog-consolidado-remarketing.md) — Requerimiento funcional CMP000-RF006.

## Historia

**Como** Agente de EOL / Ejecutivo de Element

**Quiero** consultar la lista de documentos requeridos para la unidad, cargar archivos digitales en formatos permitidos, descargarlos para revisión, eliminarlos si son incorrectos y marcar su validación conforme cumplan con los requisitos legales y de negocio

**Para** integrar un expediente digital completo y verificado que garantice la viabilidad jurídica y operativa de la baja de placas en Collateral y habilite el avance hacia las siguientes etapas del proceso.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL / Ejecutivo Element | Revisa el expediente en la Etapa 4, carga los archivos correspondientes a cada rubro documental, descarga y examina su legibilidad y vigencia, elimina archivos erróneos (antes de validar) y aprueba cada documento marcando el checkbox de validación. |
| Cliente / Gestor Flota | Provee los documentos digitales originales (tarjetas, facturas, tenencias) durante o después de la solicitud de devolución. |
| Sistema (Returns Module / Remarketing Tool) | Presenta la lista de documentos obligatorios y opcionales, valida tipo MIME y peso máximo de archivo, almacena los adjuntos relacionándolos a la solicitud y VIN, gestiona los estados visuales (Pendiente, Por validar, Validado), computa el contador de completitud, bloquea el avance mientras falten validaciones obligatorias, y audita las operaciones en la bitácora. |

---

# Criterios de Aceptación

## CA01 – Habilitación y visualización inicial de la Etapa 4 ("Documentación")

**Dado que** la solicitud ha completado exitosamente la Etapa 3 ("Entrega a patio")
**Cuando** el Agente de EOL accede al detalle de la solicitud
**Entonces** el stepper del flujo muestra el paso 4 en estado activo ("En curso") con la etiqueta `ETAPA 4 DE 7 · EN CURSO` y título `Documentación`
**Y** despliega la descripción general del paso:
`"Revisa que los documentos adjuntos estén vigentes y completos antes de la baja de placas: tarjeta de circulación, factura de la unidad, verificación vehicular, comprobantes de tenencias, póliza de seguro e identificación de quien entrega."`
**Y** muestra la sección `DOCUMENTOS REQUERIDOS` conteniendo los 7 tipos documentales estipulados:
1. `Tarjeta de circulación` (Obligatorio)
2. `Fotografía placa delantera` (Obligatorio)
3. `Fotografía placa trasera` (Obligatorio)
4. `Factura del vehículo` (Obligatorio)
5. `Comprobantes de tenencias` (Obligatorio)
6. `Evidencia de entrega` (Obligatorio)
7. `Oficio de liberación` (Opcional - con leyenda `"Solo para robo recuperado"`)
**Y** en la esquina superior derecha de la sección despliega el contador de progreso inicial: `"0 de 7 validados"`
**Y** al pie de la lista muestra la alerta informativa con icono de advertencia rojo:
`"Faltan 6 documentos por cargar o validar para avanzar."`
**Y** el botón de acción `Siguiente →` se muestra deshabilitado (`disabled`, fondo `#EEEEEF`, texto `#A9AAAF`, cursor `not-allowed`).

---

## CA02 – Estado "Pendiente" de documento obligatorio sin archivo

**Dado que** un tipo documental obligatorio no cuenta con ningún archivo digital cargado en el sistema
**Cuando** el Agente de EOL visualiza dicho elemento en la lista
**Entonces** el sistema muestra:
- Checkbox de validación desmarcado y deshabilitado (`disabled`, cursor `not-allowed`, tooltip `"Sube un archivo para validar"`).
- Nombre del documento en texto negro semibold (ej. `Tarjeta de circulación`).
- Chip de estatus con fondo rosa claro `#FBEAEA` y texto rojo `#C93B3B`: `"Pendiente"`.
- Texto de especificación técnica: `"PDF, JPG o PNG · Máximo 10 MB"`.
- Botón de acción a la derecha con icono de carga y etiqueta `"Subir"`.

---

## CA03 – Carga exitosa de archivo para un tipo documental (Upload)

**Dado que** el Agente de EOL se encuentra en la lista de documentos requeridos
**Cuando** hace clic en el botón `"Subir"` correspondiente a un tipo documental específico (ej. `Tarjeta de circulación`)
**Entonces** el sistema abre el explorador de archivos local filtrando por las extensiones permitidas (`.pdf`, `.jpg`, `.jpeg`, `.png`)
**Y** al seleccionar un archivo válido que no exceda el tamaño máximo de 10 MB:
1. El sistema carga y almacena el archivo vinculándolo permanentemente a la solicitud, a la unidad (VIN) y a la categoría documental seleccionada.
2. Despliega una notificación flotante (toast) confirmando: `"Documento cargado correctamente"`.
3. Registra en la bitácora el evento de carga indicando usuario, fecha/hora y nombre del archivo.
4. Actualiza inmediatamente el renglón documental al estado `"Por validar"`.

---

## CA04 – Validación de formato y tamaño máximo de archivo

**Dado que** el Agente de EOL intenta cargar un archivo a través del botón `"Subir"`
**Cuando** el archivo seleccionado tiene un peso superior a 10 MB (10,485,760 bytes)
**Entonces** el sistema rechaza la carga, no almacena el archivo y muestra una notificación toast de error:
`"El archivo excede el tamaño máximo permitido de 10 MB"`.

**Dado que** el usuario intenta subir un archivo con extensión o tipo MIME no admitido (ej. `.docx`, `.xlsx`, `.exe`, `.zip`)
**Cuando** el sistema procesa el archivo
**Entonces** rechaza la carga y despliega un mensaje de error:
`"Formato no permitido. Únicamente se aceptan archivos PDF, JPG o PNG"`.

---

## CA05 – Estado "Por validar" y visualización de archivo cargado

**Dado que** se ha cargado exitosamente un archivo para un tipo documental (ej. `Tarjeta de circulación`) y aún no ha sido validado
**Cuando** se renderiza la lista de documentos
**Entonces** el renglón correspondiente presenta las siguientes características visuales y operativas:
1. El chip de estatus cambia a fondo azul claro `#E4EBF3` y texto azul `#00B4E1`: `"Por validar"`.
2. El subtítulo del documento cambia a: `"1 archivo · marca el check para validar"`.
3. El checkbox de validación se habilita (`enabled`, cursor `pointer`, tooltip `"Validar documento"`).
4. Debajo del título se despliega una tarjeta anidada que representa el archivo adjunto mostrando:
   - Icono de archivo genérico/documento.
   - Nombre del archivo (ej. `ANN-2026-8B5B5F.pdf`).
   - Metadatos: tamaño del archivo, autor de la carga y fecha/hora (ej. `3.9 MB · Subido por Daniela Fuentes · 16 nov 2026, 18:07`).
   - Botón de descarga con icono de flecha hacia abajo (`↓`).
   - Botón de eliminación con icono de papelera en color rojo (`🗑`).
5. El botón `"Subir"` a la derecha permanece accesible por si se requiere subir otro archivo complementario o de reemplazo.

---

## CA06 – Descarga de archivo adjunto

**Dado que** existe al menos un archivo cargado en cualquiera de los tipos documentales
**Cuando** el Agente de EOL hace clic en el icono de descarga (`↓`) situado en la fila del archivo
**Entonces** el sistema inicia la descarga inmediata del archivo original al dispositivo local del usuario con su nombre y formato intacto para que pueda inspeccionar su legibilidad y autenticidad.

---

## CA07 – Eliminación de archivo no validado (Delete)

**Dado que** un tipo documental tiene un archivo en estado `"Por validar"` (no ha sido aprobado/validado)
**Cuando** el Agente de EOL hace clic en el icono de papelera roja (`🗑`) del archivo
**Entonces** el sistema solicita confirmación o remueve inmediatamente el archivo del expediente digital de la solicitud
**Y** despliega una notificación flotante (toast): `"{Nombre del archivo} eliminado"`
**Y** registra el evento de eliminación en la bitácora de la solicitud con usuario y timestamp
**Y** si ya no quedan más archivos para ese tipo documental, el estado del renglón regresa a `"Pendiente"` (o `"Opcional"` si aplica), deshabilitando el checkbox de validación.

---

## CA08 – Validación / Aprobación de un documento

**Dado que** un tipo documental cuenta con al menos un archivo cargado y se encuentra en estado `"Por validar"`
**Cuando** el Agente de EOL hace clic sobre el checkbox habilitado del documento
**Entonces** el sistema actualiza el registro de validación persistiendo el usuario validador y la marca de tiempo oficial del sistema
**Y** actualiza la interfaz reflejando:
1. El checkbox queda marcado con fondo verde oscuro e icono de check blanco (`✓`).
2. El fondo de la fila del documento cambia a un verde tenue de confirmación (`#F6FFFA`).
3. El chip de estatus cambia a fondo verde menta `#D8FFEE` y texto verde oscuro `#0E7A55`: `"Validado"`.
4. El subtítulo del documento cambia a: `"Validado por {Usuario} · {Fecha, Hora}"` (ej. `Validado por Daniela Fuentes · 16 nov 2026, 18:08`).
5. En la tarjeta del archivo, el icono de eliminación (`🗑`) se oculta o deshabilita para evitar que un documento validado sea borrado inadvertidamente.
6. El icono de descarga (`↓`) permanece disponible para consulta.
7. El contador general de progreso se incrementa en 1 (ej. pasa de `"0 de 7 validados"` a `"1 de 7 validados"`).
8. La alerta informativa inferior recalcula y reduce el número de faltantes (ej. `"Faltan 5 documentos por cargar o validar para avanzar."`).

---

## CA09 – Desmarcado de validación (Reversión de aprobación)

**Dado que** un documento se encuentra en estado `"Validado"` (checkbox marcado)
**Cuando** el Agente de EOL hace clic nuevamente sobre el checkbox para desmarcarlo
**Entonces** el sistema remueve la marca de validación del documento
**Y** el estado del documento regresa a `"Por validar"` (fondo blanco, chip azul `"Por validar"`, subtítulo `"1 archivo · marca el check para validar"`)
**Y** vuelve a habilitarse el icono de papelera (`🗑`) para permitir la eliminación o sustitución del archivo si fuera necesario
**Y** el contador general de documentos validados se decrementa en 1
**Y** la alerta inferior de faltantes se incrementa en 1 y deshabilita el botón `"Siguiente →"`.

---

## CA10 – Comportamiento del documento condicional / opcional ("Oficio de liberación")

**Dado que** el tipo documental `Oficio de liberación` está catalogado como opcional para unidades sin reporte de robo recuperado
**Cuando** el Agente de EOL visualiza dicho documento en la lista:
1. **Caso sin archivo cargado:**
   - Muestra el chip gris `#EEEEEF` con texto `#6E6F78`: `"Opcional"`.
   - Subtítulo: `"Solo para robo recuperado"`.
   - Checkbox deshabilitado.
   - El sistema considera este rubro como satisfecho para la regla de avance y NO suma al conteo de documentos faltantes en la alerta inferior.
2. **Caso con archivo cargado (Unidad con robo recuperado):**
   - El chip cambia a `"Por validar"`, se habilita el checkbox y se muestran los botones de descarga y eliminación.
   - En este escenario, al existir un archivo físico cargado, el sistema exige que sea validado por el Agente de EOL para considerarse completo y habilitar el avance.

---

## CA11 – Habilitación condicional del botón de avance ("Siguiente →")

**Dado que** el Agente de EOL está gestionando la documentación en la Etapa 4
**Cuando** falta al menos 1 documento obligatorio por cargar o validar (o existe un archivo opcional cargado pendiente de validación)
**Entonces** el botón `Siguiente →` permanece estrictamente deshabilitado (`disabled`, fondo `#EEEEEF`, texto `#A9AAAF`, cursor `not-allowed`)
**Y** se mantiene visible la alerta inferior con icono rojo: `"Faltan N documentos por cargar o validar para avanzar."`.

**Dado que** los 6 documentos obligatorios han sido marcados como `"Validado"`
**Y** no existe ningún documento opcional cargado pendiente de validación (`rvMissing === 0`)
**Cuando** el sistema evalúa la completitud del expediente
**Entonces** la alerta informativa inferior `"Faltan N documentos..."` desaparece de la pantalla
**Y** el botón `Siguiente →` se activa inmediatamente con fondo color cyan institucional `#00B4E1`, texto blanco `#FFFFFF` y cursor `pointer`.

---

## CA12 – Transición exitosa a la Etapa 5 ("Baja de placas")

**Dado que** el botón `Siguiente →` se encuentra habilitado conforme al CA11
**Cuando** el Agente de EOL hace clic en el botón `Siguiente →`
**Entonces** el sistema:
1. Registra en la bitácora de la solicitud el evento de cierre de revisión documental con usuario responsable y timestamp.
2. Actualiza la etapa actual de la solicitud a Etapa 5 (`current: 5`).
3. En el stepper de 7 pasos:
   - Marca el paso 4 ("Documentación") como completado (✓, círculo con fondo `#E4EBF3`, check azul y fecha).
   - Activa el paso 5 ("Baja de placas") en estado "En curso" (círculo azul `#00B4E1` con número 5 en blanco).
4. Transiciona la tarjeta principal para mostrar la interfaz operativa de la Etapa 5 ("Baja de placas" - solicitud/asociación de OT en Collateral).

---

# Fuera de Alcance

Para garantizar la delimitación funcional y evitar duplicidad con otras historias de usuario del backlog, quedan explícitamente fuera del alcance de esta historia:

1. **Confirmación de llegada física a patio (Etapa 3):** El registro de recepción física en patio y captura de fecha/hora de llegada corresponden a `US009_26057_MX_Returns Module_Registrar confirmación de llegada a patio`.
2. **Solicitud, generación o asociación de la OT de baja de placas (Etapa 5):** Toda interacción, generación automática o consulta de estatus de OT hacia Collateral corresponde a `US011` y `US012`.
3. **Carga y gestión de comprobantes de baja de placas:** El documento `Comprobante Baja de Placas` se genera/sincroniza automáticamente desde Collateral en la Etapa 5 al concluir la baja vehicular; no se gestiona manualmente en la Etapa 4.
4. **Comprobantes de venta o subasta (Etapa 6):** La carga de comprobantes de pago de venta o de subasta corresponde a `US014_26057_MX_Returns Module_Registrar confirmación del paso de las unidades a venta o subasta`.
5. **Cancelación global de la solicitud:** La acción de cabecera `"Cancelar solicitud"` corresponde al flujo transversal de cancelación (`US002` / `US006`).
6. **Descarga de PDF global del expediente:** La acción de cabecera `"Descargar PDF"` corresponde a la capacidad general de exportación documental del expediente (`US002` / `US020`).
7. **Integración con peritajes Audatex:** No forma parte del MVP actual; su incorporación está prevista para fases posteriores.

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01 | Asociación obligatoria a Solicitud y VIN | Todo documento cargado debe quedar indisolublemente asociado al identificador único de la solicitud de devolución (`requestId`) y al número de serie de la unidad (`vin`). |
| RN02 | Completitud obligatoria para avance a Baja de Placas | Es condición mandatoria que los 6 tipos documentales obligatorios (`Tarjeta de circulación`, `Fotografía placa delantera`, `Fotografía placa trasera`, `Factura del vehículo`, `Comprobantes de tenencias` y `Evidencia de entrega`) cuenten con archivo y estatus de "Validado" para poder avanzar a la Etapa 5 ("Baja de placas"). El sistema no permitirá el avance con documentos obligatorios pendientes o sin validar. |
| RN03 | Regla para Oficio de Liberación (Opcional condicional) | El `Oficio de liberación` es opcional; si no se sube archivo, se considera cumplido. Sin embargo, si se carga un archivo para este rubro (unidad con reporte de robo recuperado), el sistema exige obligatoriamente su validación para habilitar el avance a la siguiente etapa. |
| RN04 | Restricciones de formato y peso máximo | El sistema únicamente acepta archivos en formato digital `PDF`, `JPG` o `PNG`. El peso individual de cada archivo no puede exceder 10 MB (10,485,760 bytes). |
| RN05 | Protección de archivos validados contra borrado | Un archivo perteneciente a un documento que ya fue marcado como "Validado" no puede ser eliminado directamente; el icono de eliminación se oculta. Para eliminar o reemplazar el archivo, el usuario debe desmarcar explícitamente la validación previa. |
| RN06 | Perfil facultado para validar documentos | Únicamente los usuarios con perfil `Agente de EOL`, `Ejecutivo Element` o `Administrador` tienen facultades operativas para marcar el checkbox de validación/aprobación documental. Otros roles sólo tendrán permisos de consulta. |
| RN07 | Auditoría integral en bitácora (CRUD documental) | El sistema debe registrar en la bitácora inmutable de la solicitud toda acción efectuada sobre los documentos: (a) Carga de archivo (alta), (b) Eliminación de archivo (baja), (c) Validación/aprobación (check), y (d) Desmarcado de validación (reversión), incluyendo identificador de usuario y timestamp. |
| RN08 | Habilitación de la Etapa 5 (Baja de Placas) | El cumplimiento total de la Etapa 4 es la única precondición funcional que desbloquea la generación y monitoreo de la Orden de Trabajo de baja de placas en Collateral (Etapa 5). |

---

# Diseños de Pantallas

## Pantalla Principal

Vista de la solicitud de devolución en la Etapa 4 de 7 ("Documentación"), mostrando el stepper con las etapas 1, 2 y 3 concluidas con checkmark y la etapa 4 activa ("En curso").

**Referencia:**

* Enlace: [Flujo Ejecutivo_v11_2 (1).html](../Insumos/Flujo%20Ejecutivo_v11_2%20%281%29.html)
* Imagen: [image1.png](../Insumos/us010_images/image1.png), [image2.png](../Insumos/us010_images/image2.png) e [image3.png](../Insumos/us010_images/image3.png)
* Archivo: [US010_26057_MX_Returns Module_Cargar documentación de la solicitud.docx](../Insumos/US010_26057_MX_Returns%20Module_Cargar%20documentaci%C3%B3n%20de%20la%20solicitud.docx)

---

## Vista de Detalle

### Estado 1: Lista Inicial de Documentos Requeridos ([image1.png](../Insumos/us010_images/image1.png))
- Stepper: Paso 4 `Documentación` ("En curso").
- Tarjeta de trabajo: `ETAPA 4 DE 7 · EN CURSO` | Título: `Documentación`.
- Subtítulo descriptivo de revisión documental.
- Cabecera de sección: `DOCUMENTOS REQUERIDOS` (izquierda) | Contador: `0 de 7 validados` (derecha).
- 7 renglones documentales:
  - 6 obligatorios con badge rojo `Pendiente`, subtítulo `PDF, JPG o PNG · Máximo 10 MB`, checkbox deshabilitado y botón `Subir`.
  - 1 opcional (`Oficio de liberación`) con badge gris `Opcional`, subtítulo `Solo para robo recuperado`, checkbox deshabilitado y botón `Subir`.
- Alerta inferior roja: `(i) Faltan 6 documentos por cargar o validar para avanzar.`
- Botón al pie: `Siguiente →` deshabilitado (gris `#EEEEEF`).

### Estado 2: Documento con Archivo Cargado "Por validar" ([image2.png](../Insumos/us010_images/image2.png))
- Fila `Tarjeta de circulación`:
  - Badge cambia a azul: `Por validar`.
  - Subtítulo: `1 archivo · marca el check para validar`.
  - Checkbox: Habilitado (desmarcado).
  - Tarjeta anidada de archivo: Icono de documento, nombre `ANN-2026-8B5B5F.pdf`, metadatos `3.9 MB · Subido por Daniela Fuentes · 16 nov 2026, 18:07`, botón `↓` (Descargar) y botón `🗑` (Eliminar).
  - Botón `Subir` disponible a la derecha.
- Contador: `0 de 7 validados`.
- Alerta inferior: `Faltan 6 documentos por cargar o validar para avanzar.`
- Botón `Siguiente →`: Deshabilitado.

### Estado 3: Documento Aprobado "Validado" ([image3.png](../Insumos/us010_images/image3.png))
- Fila `Tarjeta de circulación`:
  - Checkbox: Marcado (verde con check blanco `✓`).
  - Fondo de fila: Verde tenue `#F6FFFA`.
  - Badge cambia a verde: `Validado`.
  - Subtítulo: `Validado por Daniela Fuentes · 16 nov 2026, 18:08`.
  - Tarjeta anidada de archivo: Muestra botón `↓` (Descargar); botón `🗑` (Eliminar) oculto.
- Fila `Fotografía placa delantera`:
  - Archivo subido `ANN-2026-8B5B5F.pdf` en estado `Por validar` con botones `↓` y `🗑`.
- Contador: Actualizado a `1 de 7 validados`.
- Alerta inferior: Actualizada a `(i) Faltan 5 documentos por cargar o validar para avanzar.`
- Botón `Siguiente →`: Deshabilitado (se habilitará al llegar a 0 faltantes).

**Referencia:**

* Enlace: [Flujo Ejecutivo_v11_2 (1).html](../Insumos/Flujo%20Ejecutivo_v11_2%20%281%29.html)
* Imagen: [image1.png](../Insumos/us010_images/image1.png), [image2.png](../Insumos/us010_images/image2.png) e [image3.png](../Insumos/us010_images/image3.png)
* Archivo: [US010_26057_MX_Returns Module_Cargar documentación de la solicitud.docx](../Insumos/US010_26057_MX_Returns%20Module_Cargar%20documentaci%C3%B3n%20de%20la%20solicitud.docx)

---

## Ventanas Modales

No aplica ventanas modales para el flujo estándar. La selección de archivos se realiza a través del diálogo nativo del sistema operativo (file picker), y la confirmación de validación es en línea mediante checkbox reactivo.

**Referencia:**

* Enlace: No aplica
* Imagen: No aplica
* Archivo: No aplica

---

## Exportaciones

No aplica exportación directa en esta pantalla. Los documentos cargados se descargan de manera unitaria mediante la acción de descarga (`↓`) provista en cada renglón de archivo adjunto.

**Referencia:**

* Enlace: No aplica
* Imagen: No aplica
* Archivo: No aplica

---

## Estado Sin Información

Aplica cuando una solicitud ingresa a la Etapa 4 sin ningún archivo adjunto previo:
- Todos los documentos obligatorios se muestran en estado `"Pendiente"`.
- El contador refleja `"0 de 7 validados"`.
- La alerta inferior indica `"Faltan 6 documentos por cargar o validar para avanzar."`.
- La interfaz permanece totalmente operativa esperando la carga de archivos por parte del usuario.

**Referencia:**

* Enlace: [Flujo Ejecutivo_v11_2 (1).html](../Insumos/Flujo%20Ejecutivo_v11_2%20%281%29.html)
* Imagen: [image1.png](../Insumos/us010_images/image1.png)
* Archivo: No aplica

---

## Mensajes de Error y Validaciones

1. **Exceso de peso de archivo:**
   - **Disparador:** Carga de archivo > 10 MB.
   - **Mensaje Toast flotante (error):** `"El archivo excede el tamaño máximo permitido de 10 MB"`.
2. **Formato no permitido:**
   - **Disparador:** Carga de archivo con extensión diferente a PDF, JPG o PNG.
   - **Mensaje Toast flotante (error):** `"Formato no permitido. Únicamente se aceptan archivos PDF, JPG o PNG"`.
3. **Alerta de documentos faltantes:**
   - **Disparador:** Al menos un documento obligatorio no validado (`rvMissing > 0`).
   - **Mensaje inline en pie de lista:** `"(i) Faltan N documentos por cargar o validar para avanzar."` (en texto color `#C93B3B` con icono de alerta).
4. **Notificación de carga exitosa:**
   - **Disparador:** Almacenamiento correcto del archivo.
   - **Mensaje Toast flotante (éxito):** `"Documento cargado correctamente"`.
5. **Notificación de eliminación de archivo:**
   - **Disparador:** Eliminación confirmada de archivo adjunto.
   - **Mensaje Toast flotante (info):** `"{Nombre del archivo} eliminado"`.

**Referencia:**

* Enlace: [Flujo Ejecutivo_v11_2 (1).html](../Insumos/Flujo%20Ejecutivo_v11_2%20%281%29.html)
* Imagen: No aplica
* Archivo: No aplica

---

## Aprobación de Diseño

| Campo                | Valor |
| -------------------- | ----- |
| Aprobado por         | Product Owner / Business Analyst Element |
| Rol                  | Aprobador Funcional de Remarketing Tool |
| Fecha de Aprobación | Pendiente de aprobación formal |

---

# Documento de Solución Técnica

## Enlace al Documento Técnico

* URL: Pendiente de definición de arquitectura
* Repositorio: `Raquelizue23/elementIA`
* Documento: Arquitectura y Modelo de Dominio de Remarketing Tool (`Area de Trabajo/Modelo de Dominio - Remarketing Tool.md`)

---

## Consideraciones Técnicas

### Arquitectura
- Componente Front-End en React que gestiona el estado local del checklist documental (`rvRows`), mapeando la lista de definiciones `REVIEW_DOCS` contra los archivos reales adjuntos en la solicitud (`solicitud.f.files`) y el diccionario de validaciones (`solicitud.docValid`).
- Referencia oculta de input tipo file (`uploadRef`) disparada programáticamente al hacer clic en `"Subir"`, asignando dinámicamente la categoría documental destino (`this.uploadType = t`).
- Evaluación reactiva de completitud (`rvMissing = rvRows.filter(x => !x.ok).length`) para habilitar/deshabilitar el botón de acción principal (`allOk`).

### APIs e Integraciones
- **Endpoint de Carga de Archivo (Upload):**
  - `POST /api/v1/returns/requests/{id}/documents`
  - **Headers:** `Content-Type: multipart/form-data`
  - **Payload form-data:** `file: Binary`, `documentType: String` (ej. `"Tarjeta de circulación"`), `vin: String`.
  - **Respuesta exitosa:** `201 Created` con objeto de archivo generado (id, url, name, size, type, uploadedBy, uploadedAt).
- **Endpoint de Eliminación de Archivo (Delete):**
  - `DELETE /api/v1/returns/requests/{id}/documents/{fileId}`
  - **Respuesta:** `200 OK` o `204 No Content`.
- **Endpoint de Validación / Aprobación Documental:**
  - `POST /api/v1/returns/requests/{id}/documents/validate`
  - **Payload:** `{ "documentType": "Tarjeta de circulación", "isValid": true }`
  - **Respuesta:** `200 OK` con registro de validación `{ "by": "Daniela Fuentes", "at": "2026-11-16T18:08:00Z" }`.
- **Endpoint de Avance de Etapa:**
  - `POST /api/v1/returns/requests/{id}/advance`
  - **Payload:** `{ "fromStep": 4, "toStep": 5 }`
  - **Respuesta:** `200 OK` con solicitud actualizada en Etapa 5.
- **Servicio de Almacenamiento (DMS / Azure Blob Storage):**
  - Almacenamiento seguro de archivos en contenedores privados segregados por solicitud/VIN, generando URLs firmadas (SAS tokens) temporales para visualización y descarga.

### Modelo de Datos
- Entidades involucradas:
  - `ReturnRequest`: Contiene la colección `files` y el mapa de validaciones `docValid`:
    ```typescript
    interface ReturnRequest {
      id: string;
      vin: string;
      currentStep: number; // 4 en esta etapa
      f: {
        files: DocumentFile[];
      };
      docValid: {
        [documentType: string]: {
          by: string;
          at: string; // ISO-8601
        };
      };
    }
    ```
  - `DocumentFile`:
    ```typescript
    interface DocumentFile {
      id: string;
      name: string;
      type: string; // Tarjeta de circulación, Fotografía placa delantera, etc.
      mimeType: string;
      size: number;
      url: string;
      by: string; // Usuario que subió
      at: string; // Timestamp ISO-8601
    }
    ```
  - `RequestLog`: Registros de auditoría para eventos `"Carga de documento"`, `"Eliminación de documento"`, `"Aprobación de documento"` y `"Conclusión de revisión documental"`.

### Seguridad
- Autenticación corporativa mediante Azure Active Directory / JWT.
- Control de acceso basado en roles (RBAC): Únicamente usuarios con rol `Agente de EOL`, `Ejecutivo Element` o `Administrador` pueden cargar, eliminar o validar documentos. Roles con permiso de sólo lectura pueden consultar y descargar los archivos, pero tienen los botones de carga y checkboxes bloqueados.
- Escaneo antivirus/antimalware asíncrono en el servicio de recepción de archivos previo a su almacenamiento definitivo en Azure Blob Storage.

### Supuestos
- Los archivos cargados son legibles y corresponden al vehículo especificado en el folio; el Agente de EOL asume la responsabilidad operativa de verificar su autenticidad antes de marcar el checkbox de validación.
- Si el vehículo ingresó con fotografías de placas o evidencias de entrega en etapas anteriores (como en la Etapa 3 de llegada a patio), dichos archivos son reconocidos automáticamente por el sistema bajo el tipo `Evidencia de entrega` o `Placas` y presentados listos para su validación en esta etapa.

### Riesgos
- **Archivos ilegibles o incompletos validados erróneamente:** Riesgo de que un agente valide un documento sin revisar su contenido, provocando el rechazo posterior del trámite de baja de placas en Collateral. Se mitiga manteniendo visible el nombre de usuario y fecha/hora exacta de validación en el expediente y bitácora para fines de auditoría interna.
- **Sobrecarga de almacenamiento:** Carga de múltiples fotografías de alta resolución. Se mitiga con el límite estricto de 10 MB por archivo y compresión opcional en cliente/servidor.
