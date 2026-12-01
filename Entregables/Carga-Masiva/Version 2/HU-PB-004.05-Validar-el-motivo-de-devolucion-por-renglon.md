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
| Resumen                     | Validar el motivo de devolución de cada renglón |
| Título de la Historia      | US004.05_26057_MX_Returns Module_Validar el motivo de devolución de cada renglón |
| Requerimiento Funcional     | CMP000-RF002 |
| Estimación                 | Pendiente; no definida en el backlog |
| Sprint                      | Pendiente; no definido |
| Nivel de Impacto de Negocio | Pendiente; no definido |

---

# Descripción

Equivale a la sección 3 "Motivo" del formulario v8.

**Columnas involucradas (propuesta de layout):** Motivo de devolución; Descripción del motivo.

**Hechos confirmados:** el motivo es obligatorio y se elige de un catálogo; si es "Otro motivo" se debe describir (HU-PB-003 / US003 AC014-AC015). Catálogo mostrado en el prototipo v8: Desflote, Baja de personal, Término de arrendamiento, No cumple requisitos de operación, Otro motivo.

**Pendientes:**
- El catálogo del prototipo es una referencia de maqueta; confirmar que es el catálogo oficial y si es parametrizable.
- Longitud máxima de la descripción del motivo y tratamiento de la descripción cuando el motivo no es "Otro motivo" (se propone ignorarla).
- Comparación del valor del archivo contra el catálogo (texto exacto, sin acentos, mayúsculas/minúsculas).

**Dependencias:** HU-PB-003; catálogo de motivos de devolución.

**Estado de la propuesta:** HU propuesta para revisión del analista; no aprobada ni validada mientras existan los pendientes indicados. Subdivide el alcance de HU-PB-004 sin modificarlo.

Trazabilidad: [backlog definitivo (Historias de usuario)](../../Insumos/Backlog%20definitivo%20Remarketing%2003112026%20%281%29.xlsx); [definiciones de negocio MVP (sesión de validación)](../../Insumos/MX%20Vehicles%20Returns%20Module%20–%20Validación%20de%20Definiciones%20de%20Negocio%20para%20MVP%20%281%29.docx); [respuestas a dudas](../../Insumos/Remarketing%20Tool%20-%20Devoluciones%20-%20Dudas%20%281%29.docx); [prototipo Flujo Ejecutivo_v8 (pantallas Registro de unidad y Devoluciones/Carga masiva)](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html); [HU-PB-003](../HU-PB-003-Registrar-solicitud-de-devolucion-de-unidad.md); [HU-PB-004 (original, sin modificar)](../HU-PB-004-Registrar-masivamente-solicitudes-de-devolucion-de-unidades.md); [propuesta de layout](../../Area%20de%20Trabajo/Propuesta%20de%20Layout%20-%20Carga%20Masiva%20de%20Solicitudes.md).

## Historia

**Como** Agente de EOL

**Quiero** que el sistema valide el motivo de devolución y su descripción en cada renglón

**Para** registrar solo solicitudes con un motivo válido del catálogo y, cuando aplica, con su explicación.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL | Prepara y carga el archivo; corrige y vuelve a cargar cuando el sistema reporta errores; confirma la carga, conforme a su perfil. |
| Sistema | Valida el archivo y cada renglón con las mismas reglas del registro individual, reporta errores y registra las solicitudes solo si todo el archivo es válido. |

---

# Criterios de Aceptación

## CA01 — Motivo obligatorio

**Dado que** el renglón no tiene motivo de devolución

**Cuando** el sistema valida el renglón

**Entonces** el sistema reporta el error "Selecciona el motivo de devolución." (texto equivalente al formulario; final por validar) con línea y columna.

---

## CA02 — Motivo fuera de catálogo

**Dado que** el motivo del renglón no coincide con ningún valor del catálogo de motivos

**Cuando** el sistema valida el renglón

**Entonces** el sistema reporta el error en esa línea y columna e indica que el valor no pertenece al catálogo.

---

## CA03 — Otro motivo requiere descripción

**Dado que** el motivo del renglón es "Otro motivo" y la descripción está vacía

**Cuando** el sistema valida el renglón

**Entonces** el sistema reporta el error "Describe el motivo de la devolución." (texto equivalente; final por validar) en la columna Descripción del motivo.

---

## CA04 — Motivo con valor de catálogo y descripción no requerida

**Dado que** el motivo del renglón es un valor del catálogo distinto de "Otro motivo"

**Cuando** el sistema valida el renglón

**Entonces** el sistema acepta el motivo sin exigir descripción. [El tratamiento de una descripción capturada de más es PROPUESTA: ignorarla; pendiente de validar.]

---

# Fuera de Alcance

- Alta o mantenimiento del catálogo de motivos.
- Validaciones de otras secciones del renglón.
- Registro individual de una solicitud (HU-PB-003); integración con Xcelerate y registro por el cliente (fuera del primer alcance según la sesión de definiciones MVP).

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01 | Motivo obligatorio y de catálogo | El motivo es obligatorio y debe pertenecer al catálogo vigente. Confirmado. |
| RN02 | Otro motivo | Si el motivo es "Otro motivo" la descripción es obligatoria. Confirmado. |
| RN03 | Catálogo de referencia | Desflote, Baja de personal, Término de arrendamiento, No cumple requisitos de operación, Otro motivo. Valores del prototipo; confirmación pendiente. |
| RN04 | Comparación de valores | Reglas de normalización (acentos, mayúsculas, espacios) pendientes de definir. |

---

# Diseños de Pantallas

## Pantalla Principal

Diseño o maqueta de la pantalla principal relacionada con la funcionalidad.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v8 (1).html](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html) — pantalla Registro de unidad (crear solicitud), sección 3 "Motivo" como referencia de reglas.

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
* Archivo: [Flujo Ejecutivo_v8 (1).html](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html) — Registro de unidad (crear solicitud): escenario "Motivo · Otro motivo".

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
* Archivo: [Flujo Ejecutivo_v8 (1).html](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html) — Registro de unidad (crear solicitud): mensajes de motivo obligatorio y descripción; el reporte por renglón se describe en HU-PB-004.10.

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

Catálogo de motivos de devolución (parametrizable); contratos pendientes.

### Modelo de Datos

Archivo de carga, filas, errores por renglón/columna y solicitudes; esquema pendiente. Se reutilizan las entidades del registro individual (HU-PB-003).

### Seguridad

Reutilizar autenticación, perfilamiento y controles existentes (RNF-002); no se crean roles. La matriz de permisos para la carga masiva está pendiente.

### Supuestos

Cada renglón del archivo equivale a una solicitud individual de devolución (una unidad/VIN por solicitud).

### Riesgos

Si el catálogo cambia sin actualizar el layout o su hoja de catálogos, los archivos serán rechazados por valores no reconocidos.
