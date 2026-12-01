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
| Fecha de Versión    | 2026-11-06 |
| Aprobado por         | Pendiente |
| Fecha de Aprobación | Pendiente |

## Historial de Cambios

| Versión | Motivo del Cambio | Realizado por | Fecha |
| -------- | ----------------- | ------------- | ----- |
| 1.0 | Generación inicial (propuesta para revisión) como división de HU-PB-004, a partir de las secciones de Registro de unidad del prototipo v8; pendientes visibles | user-story-analyst | 2026-11-06 |

---

# Historia de Usuario

| Campo                       | Valor |
| --------------------------- | ----- |
| Enlace Jira/Azure DevOps    | Pendiente |
| Resumen                     | Validar la documentación de placas de carga de cada renglón |
| Título de la Historia      | US004.04_26057_MX_Returns Module_Validar la documentación de placas de carga de cada renglón |
| Requerimiento Funcional     | CMP000-RF002 |
| Estimación                 | Pendiente; no definida en el backlog |
| Sprint                      | Pendiente; no definido |
| Nivel de Impacto de Negocio | Pendiente; no definido |

---

# Descripción

Equivale a la sección 2 "Documentación" del formulario v8, que solo aplica cuando el tipo de placas es **Carga**.

**Columnas involucradas (propuesta de layout):** Pago de revista físico-mecánica (Sí/No); Placas y tarjeta de circulación vigentes (Sí/No).

**Hechos confirmados:** para Carga se solicita el pago de la revista físico-mecánica y la vigencia de placas y tarjeta de circulación; si no están vigentes se bloquea con "Regularizar unidad"; para Particular y Federal no aplica (HU-PB-003 / US003 AC012-AC013).

**Pendientes:**
- **Adjunto de la tarjeta de circulación:** en el formulario v8 se adjunta (PDF, JPG o PNG, hasta 10 MB; el prototipo solo valida formato y tamaño, no lo exige). Un archivo de hoja de cálculo no puede contener adjuntos. Se propone registrarla después con HU-PB-010 (Cargar documentación de la solicitud); decisión pendiente.
- Tratamiento de valores capturados en esas columnas cuando el tipo de placas es Particular o Federal (ignorar o reportar). Se propone ignorarlos.
- La sesión MVP menciona evidencias y documentos de tenencias que no aparecen en el formulario v8; confirmar si afectan esta historia.

**Dependencias:** HU-PB-003; HU-PB-004.03 (tipo de placas); HU-PB-010.

**Estado de la propuesta:** HU propuesta para revisión del analista; no aprobada ni validada mientras existan los pendientes indicados. Subdivide el alcance de HU-PB-004 sin modificarlo.

Trazabilidad: [backlog definitivo (Historias de usuario)](../../Insumos/Backlog%20definitivo%20Remarketing%2003112026%20%281%29.xlsx); [definiciones de negocio MVP (sesión de validación)](../../Insumos/MX%20Vehicles%20Returns%20Module%20–%20Validación%20de%20Definiciones%20de%20Negocio%20para%20MVP%20%281%29.docx); [respuestas a dudas](../../Insumos/Remarketing%20Tool%20-%20Devoluciones%20-%20Dudas%20%281%29.docx); [prototipo Flujo Ejecutivo_v8 (pantallas Registro de unidad y Devoluciones/Carga masiva)](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html); [HU-PB-003](../HU-PB-003-Registrar-solicitud-de-devolucion-de-unidad.md); [HU-PB-004 (original, sin modificar)](../HU-PB-004-Registrar-masivamente-solicitudes-de-devolucion-de-unidades.md); [propuesta de layout](../../Area%20de%20Trabajo/Propuesta%20de%20Layout%20-%20Carga%20Masiva%20de%20Solicitudes.md).

## Historia

**Como** Agente de EOL

**Quiero** que el sistema valide, para las unidades con placas de carga, el pago de la revista físico-mecánica y la vigencia de placas y tarjeta de circulación

**Para** impedir el registro de unidades que deben regularizarse antes de solicitar su devolución.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL | Prepara y carga el archivo; corrige y vuelve a cargar cuando el sistema reporta errores; confirma la carga, conforme a su perfil. |
| Sistema | Valida el archivo y cada renglón con las mismas reglas del registro individual, reporta errores y registra las solicitudes solo si todo el archivo es válido. |

---

# Criterios de Aceptación

## CA01 — Columnas obligatorias para placas de carga

**Dado que** el tipo de placas del renglón es Carga

**Cuando** el sistema valida el renglón

**Entonces** el sistema exige "Pago de revista físico-mecánica" y "Placas y tarjeta de circulación vigentes" con valor Sí o No, y reporta con línea y columna cada dato faltante o con otro valor. [Textos equivalentes al formulario: "Indica si cuenta con el pago de la revista." / "Indica si las placas y tarjeta están vigentes."]

---

## CA02 — Documentación no vigente

**Dado que** el tipo de placas es Carga y el renglón indica que las placas y tarjeta de circulación no están vigentes

**Cuando** el sistema valida el renglón

**Entonces** el sistema reporta el error "Regularizar unidad" (no puede continuar con su solicitud) en esa línea y columna, y el archivo no se registra.

---

## CA03 — Revista sin pago [PENDIENTE]

**Dado que** el tipo de placas es Carga y el renglón indica que no se cuenta con el pago de la revista físico-mecánica

**Cuando** el sistema valida el renglón

**Entonces** el sistema aplica la regla definida por negocio. [El formulario v8 bloquea solo con vigencia = No; HU-PB-003 CA08 bloquea también por revista no pagada. Decisión pendiente.]

---

## CA04 — Placas Particular o Federal

**Dado que** el tipo de placas del renglón es Particular o Federal

**Cuando** el sistema valida el renglón

**Entonces** el sistema no exige ni evalúa las columnas de documentación. [PROPUESTA: ignorar valores capturados; pendiente de validar.]

---

## CA05 — Tarjeta de circulación posterior al registro [PROPUESTA]

**Dado que** las solicitudes se registraron mediante carga masiva

**Cuando** el Agente de EOL consulta una solicitud de placas de carga

**Entonces** puede adjuntar la tarjeta de circulación y otros documentos con la función de carga documental (HU-PB-010). [Decisión pendiente.]

---

# Fuera de Alcance

- Carga de archivos adjuntos dentro del archivo masivo.
- Gestión documental de la solicitud (HU-PB-010).
- Validación de datos de la unidad (HU-PB-004.03).

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01 | Documentación solo para Carga | La sección aplica únicamente a placas de tipo Carga. Confirmado. |
| RN02 | Bloqueo por vigencia | Placas y tarjeta no vigentes impiden el registro ("Regularizar unidad"). Confirmado. |
| RN03 | Bloqueo por revista | El bloqueo por falta de pago de la revista no coincide entre HU-PB-003 y el prototipo. Pendiente. |
| RN04 | Adjuntos fuera del archivo | La tarjeta de circulación (PDF, JPG, PNG, 10 MB) no viaja en el archivo masivo. PROPUESTA pendiente. |
| RN05 | Valores en columnas no aplicables | Se ignoran cuando el tipo de placas no es Carga. PROPUESTA pendiente. |

---

# Diseños de Pantallas

## Pantalla Principal

Diseño o maqueta de la pantalla principal relacionada con la funcionalidad.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v8 (1).html](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html) — pantalla Registro de unidad (crear solicitud), sección 2 "Documentación" (solo Carga) como referencia de reglas.

---

## Vista de Detalle

Diseño o maqueta que muestra el detalle de la información.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: No se define una vista de detalle específica para esta historia.

---

## Ventanas Modales

Representación de ventanas emergentes, confirmaciones o formularios secundarios.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v8 (1).html](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html) — Registro de unidad (crear solicitud): escenarios "Placas de carga · documentación" y "Carga · documentos no vigentes".

---

## Exportaciones

Ejemplo de salida esperada para archivos exportados (Excel, PDF, CSV, etc.).

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: No se define.

---

## Estado Sin Información

Diseño que se mostrará cuando no existan datos disponibles.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: No se define.

---

## Mensajes de Error y Validaciones

Diseño de mensajes de error, advertencias y validaciones del sistema.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v8 (1).html](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html) — Registro de unidad (crear solicitud): bloqueo "Regularizar unidad"; el reporte por renglón se describe en HU-PB-004.10.

---

## Aprobación de Diseño

| Campo                | Valor |
| -------------------- | ----- |
| Aprobado por         |       |
| Rol                  |       |
| Fecha de Aprobación |       |

---

# Documento de Solución Técnica

## Enlace al Documento Técnico

* URL:
* Repositorio:
* Documento:

---

## Consideraciones Técnicas

### Arquitectura

Reutilizar los templates y la arquitectura existentes de Front-End y Back-End y el mecanismo existente de carga masiva (RNF-001, RNF-003); detalle técnico pendiente. Las validaciones de cada renglón deben reutilizar las mismas reglas del registro individual (HU-PB-003) para evitar divergencias.

### APIs e Integraciones

Sin integraciones; reglas locales. Si se adjunta posteriormente, reutilizar gestión documental existente (HU-PB-010).

### Modelo de Datos

Archivo de carga, filas, errores por renglón/columna y solicitudes; esquema pendiente. Se reutilizan las entidades del registro individual (HU-PB-003).

### Seguridad

Reutilizar autenticación, perfilamiento y controles existentes (RNF-002); no se crean roles. La matriz de permisos para la carga masiva está pendiente.

### Supuestos

Cada renglón del archivo equivale a una solicitud individual de devolución (una unidad/VIN por solicitud).

### Riesgos

Dejar la tarjeta fuera del archivo puede dejar solicitudes de carga sin documento hasta su captura posterior.
