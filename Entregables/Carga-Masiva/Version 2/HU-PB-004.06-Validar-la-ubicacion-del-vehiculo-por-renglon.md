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
| Resumen                     | Validar la ubicación del vehículo de cada renglón |
| Título de la Historia      | US004.06_26057_MX_Returns Module_Validar la ubicación del vehículo de cada renglón |
| Requerimiento Funcional     | CMP000-RF002 |
| Estimación                 | Pendiente; no definida en el backlog |
| Sprint                      | Pendiente; no definido |
| Nivel de Impacto de Negocio | Pendiente; no definido |

---

# Descripción

Equivale a la sección 4 "Ubicación" del formulario v8. En el formulario el código postal autocompleta estado, municipio y colonia; **en el archivo no hay autocompletado**, por lo que el sistema debe validar que los valores capturados sean coherentes con el código postal.

**Columnas involucradas (propuesta de layout):** Código postal; Estado; Municipio / Alcaldía; Colonia; Calle; Número exterior; Referencias (entre calles).

**Hechos confirmados:** la dirección completa es obligatoria; en el layout la dirección se divide en columnas como en el formulario (sesión MVP, 1:20:00-1:20:21); el código postal debe existir y completar estado, municipio y colonia (HU-PB-003 / US003 AC016-AC020). Referencias es opcional.

**Pendientes:**
- Fuente y vigencia del catálogo de códigos postales, estados, municipios y colonias (el prototipo usa 11 códigos postales de muestra; no es un catálogo real).
- Si Estado y Municipio son columnas del archivo (se propone sí, validadas contra el catálogo del código postal) o se derivan automáticamente y se omiten del layout.
- Normalización de nombres (acentos, mayúsculas) al comparar colonia, municipio y estado.
- Longitudes máximas de calle, número y referencias.

**Dependencias:** HU-PB-003; catálogos de código postal.

**Estado de la propuesta:** HU propuesta para revisión del analista; no aprobada ni validada mientras existan los pendientes indicados. Subdivide el alcance de HU-PB-004 sin modificarlo.

Trazabilidad: [backlog definitivo (Historias de usuario)](../../Insumos/Backlog%20definitivo%20Remarketing%2003112026%20%281%29.xlsx); [definiciones de negocio MVP (sesión de validación)](../../Insumos/MX%20Vehicles%20Returns%20Module%20–%20Validación%20de%20Definiciones%20de%20Negocio%20para%20MVP%20%281%29.docx); [respuestas a dudas](../../Insumos/Remarketing%20Tool%20-%20Devoluciones%20-%20Dudas%20%281%29.docx); [prototipo Flujo Ejecutivo_v8 (pantallas Registro de unidad y Devoluciones/Carga masiva)](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html); [HU-PB-003](../HU-PB-003-Registrar-solicitud-de-devolucion-de-unidad.md); [HU-PB-004 (original, sin modificar)](../HU-PB-004-Registrar-masivamente-solicitudes-de-devolucion-de-unidades.md); [propuesta de layout](../../Area%20de%20Trabajo/Propuesta%20de%20Layout%20-%20Carga%20Masiva%20de%20Solicitudes.md).

## Historia

**Como** Agente de EOL

**Quiero** que el sistema valide en cada renglón el código postal y la dirección donde se encuentra la unidad

**Para** asegurar que cada solicitud cuente con una dirección completa y coherente para coordinar la recolección o entrega.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL | Prepara y carga el archivo; corrige y vuelve a cargar cuando el sistema reporta errores; confirma la carga, conforme a su perfil. |
| Sistema | Valida el archivo y cada renglón con las mismas reglas del registro individual, reporta errores y registra las solicitudes solo si todo el archivo es válido. |

---

# Criterios de Aceptación

## CA01 — Campos obligatorios de ubicación

**Dado que** el renglón no tiene código postal, estado, municipio, colonia, calle o número exterior

**Cuando** el sistema valida el renglón

**Entonces** el sistema reporta un error por cada columna faltante con línea y columna (por ejemplo "Captura el código postal.", "Captura la calle.", "Captura el número exterior."; textos equivalentes al formulario, finales por validar).

---

## CA02 — Código postal con formato inválido

**Dado que** el código postal del renglón no tiene 5 dígitos

**Cuando** el sistema valida el renglón

**Entonces** el sistema reporta el error "El código postal debe tener 5 dígitos." (texto equivalente) en esa línea y columna.

---

## CA03 — Código postal inexistente

**Dado que** el código postal del renglón no existe en el catálogo

**Cuando** el sistema valida el renglón

**Entonces** el sistema reporta el error "No encontramos este código postal. Verifica que sea correcto." (texto equivalente) y no evalúa la coherencia de estado, municipio ni colonia de ese renglón.

---

## CA04 — Estado y municipio coherentes con el código postal

**Dado que** el código postal existe en el catálogo y el estado o el municipio del renglón no corresponde a ese código postal

**Cuando** el sistema valida el renglón

**Entonces** el sistema reporta el error en la columna que no corresponde, indicando línea y columna.

---

## CA05 — Colonia perteneciente al código postal

**Dado que** el código postal existe y la colonia del renglón no pertenece a ese código postal

**Cuando** el sistema valida el renglón

**Entonces** el sistema reporta el error en la columna Colonia, con línea y columna.

---

## CA06 — Referencias opcionales

**Dado que** el renglón no incluye referencias (entre calles)

**Cuando** el sistema valida el renglón

**Entonces** el sistema no genera error por esa columna.

---

# Fuera de Alcance

- Georreferenciación o validación de que la calle y el número existan físicamente.
- Autocompletado de dirección en el archivo.
- Mantenimiento de los catálogos de códigos postales.
- Registro individual de una solicitud (HU-PB-003); integración con Xcelerate y registro por el cliente (fuera del primer alcance según la sesión de definiciones MVP).

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01 | Dirección completa obligatoria | Código postal, estado, municipio, colonia, calle y número son obligatorios; referencias es opcional. Confirmado. |
| RN02 | Código postal de 5 dígitos en catálogo | Debe tener 5 dígitos y existir en el catálogo vigente. Confirmado. |
| RN03 | Coherencia con el código postal | Estado, municipio y colonia deben corresponder al código postal capturado. Se deriva de las reglas de autocompletado del formulario; pendiente de validar para el archivo. |
| RN04 | Normalización de textos | Reglas de comparación de nombres geográficos pendientes de definir. |
| RN05 | Catálogo geográfico | Fuente y actualización del catálogo pendientes; el prototipo usa datos de muestra. |

---

# Diseños de Pantallas

## Pantalla Principal

Diseño o maqueta de la pantalla principal relacionada con la funcionalidad.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v8 (1).html](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html) — pantalla Registro de unidad (crear solicitud), sección 4 "Ubicación" como referencia de campos y mensajes.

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
* Archivo: [Flujo Ejecutivo_v8 (1).html](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html) — Registro de unidad (crear solicitud): escenario "Código postal no encontrado".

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
* Archivo: [Flujo Ejecutivo_v8 (1).html](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html) — Registro de unidad (crear solicitud): mensajes de código postal y dirección; el reporte por renglón se describe en HU-PB-004.10.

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

Catálogos de estados, municipios, colonias y códigos postales; contratos pendientes.

### Modelo de Datos

Archivo de carga, filas, errores por renglón/columna y solicitudes; esquema pendiente. Se reutilizan las entidades del registro individual (HU-PB-003).

### Seguridad

Reutilizar autenticación, perfilamiento y controles existentes (RNF-002); no se crean roles. La matriz de permisos para la carga masiva está pendiente.

### Supuestos

Cada renglón del archivo equivale a una solicitud individual de devolución (una unidad/VIN por solicitud).

### Riesgos

Un catálogo geográfico incompleto o con nombres distintos a los usados por el cliente generará rechazos masivos por colonia/municipio.
