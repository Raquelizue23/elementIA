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
| Resumen                     | Validar el odómetro y la telemetría de cada renglón |
| Título de la Historia      | US004.07_26057_MX_Returns Module_Validar el odómetro y la telemetría de cada renglón |
| Requerimiento Funcional     | CMP000-RF002 |
| Estimación                 | Pendiente; no definida en el backlog |
| Sprint                      | Pendiente; no definido |
| Nivel de Impacto de Negocio | Pendiente; no definido |

---

# Descripción

Equivale a la sección 5 "Telemetría" del formulario v8.

**Columnas involucradas (propuesta de layout):** Odómetro (km); Dispositivo de telemetría instalado (Sí/No); Dispositivo de telemetría retirado (Sí/No).

**Hechos confirmados:** odómetro y telemetría obligatorios; si hay dispositivo instalado, debe indicarse si fue retirado; si no fue retirado se bloquea con "Retiro de dispositivo de telemetría" (HU-PB-003 / US003 AC021-AC022).

**Pendientes:**
- Formato numérico del odómetro en el archivo: el formulario muestra separador de miles ("45,230"); definir si el archivo admite separadores, decimales o solo enteros, y si existe un rango válido.
- Si hay excepciones al bloqueo por dispositivo no retirado (HU-PB-003 pide confirmar excepciones).

**Dependencias:** HU-PB-003.

**Estado de la propuesta:** HU propuesta para revisión del analista; no aprobada ni validada mientras existan los pendientes indicados. Subdivide el alcance de HU-PB-004 sin modificarlo.

Trazabilidad: [backlog definitivo (Historias de usuario)](../../Insumos/Backlog%20definitivo%20Remarketing%2003112026%20%281%29.xlsx); [definiciones de negocio MVP (sesión de validación)](../../Insumos/MX%20Vehicles%20Returns%20Module%20–%20Validación%20de%20Definiciones%20de%20Negocio%20para%20MVP%20%281%29.docx); [respuestas a dudas](../../Insumos/Remarketing%20Tool%20-%20Devoluciones%20-%20Dudas%20%281%29.docx); [prototipo Flujo Ejecutivo_v8 (pantallas Registro de unidad y Devoluciones/Carga masiva)](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html); [HU-PB-003](../HU-PB-003-Registrar-solicitud-de-devolucion-de-unidad.md); [HU-PB-004 (original, sin modificar)](../HU-PB-004-Registrar-masivamente-solicitudes-de-devolucion-de-unidades.md); [propuesta de layout](../../Area%20de%20Trabajo/Propuesta%20de%20Layout%20-%20Carga%20Masiva%20de%20Solicitudes.md).

## Historia

**Como** Agente de EOL

**Quiero** que el sistema valide el kilometraje y el estado del dispositivo de telemetría en cada renglón

**Para** impedir el registro de unidades con dispositivo de telemetría sin retirar y asegurar el dato de kilometraje.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL | Prepara y carga el archivo; corrige y vuelve a cargar cuando el sistema reporta errores; confirma la carga, conforme a su perfil. |
| Sistema | Valida el archivo y cada renglón con las mismas reglas del registro individual, reporta errores y registra las solicitudes solo si todo el archivo es válido. |

---

# Criterios de Aceptación

## CA01 — Odómetro obligatorio y numérico

**Dado que** el renglón no tiene odómetro o su valor no es numérico

**Cuando** el sistema valida el renglón

**Entonces** el sistema reporta el error "Captura el kilometraje actual." (texto equivalente; final por validar) o de tipo de dato, con línea y columna.

---

## CA02 — Indicador de telemetría obligatorio

**Dado que** el renglón no indica si la unidad tiene dispositivo de telemetría instalado, o el valor no es Sí/No

**Cuando** el sistema valida el renglón

**Entonces** el sistema reporta el error "Indica si tiene dispositivo de telemetría." (texto equivalente) con línea y columna.

---

## CA03 — Retiro obligatorio cuando hay dispositivo

**Dado que** el renglón indica dispositivo instalado = Sí y no indica si fue retirado

**Cuando** el sistema valida el renglón

**Entonces** el sistema reporta el error "Indica si el dispositivo ya fue retirado." (texto equivalente) en la columna correspondiente.

---

## CA04 — Dispositivo instalado y no retirado

**Dado que** el renglón indica dispositivo instalado = Sí y retirado = No

**Cuando** el sistema valida el renglón

**Entonces** el sistema reporta el error "Retiro de dispositivo de telemetría" en esa línea y columna, y el archivo no se registra.

---

## CA05 — Sin dispositivo instalado

**Dado que** el renglón indica dispositivo instalado = No

**Cuando** el sistema valida el renglón

**Entonces** el sistema no exige ni evalúa la columna de dispositivo retirado.

---

# Fuera de Alcance

- Retiro o desactivación del dispositivo de telemetría.
- Integraciones con proveedores de telemetría.
- Registro individual de una solicitud (HU-PB-003); integración con Xcelerate y registro por el cliente (fuera del primer alcance según la sesión de definiciones MVP).

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01 | Odómetro obligatorio | El kilometraje es obligatorio. Confirmado; formato numérico y rango pendientes. |
| RN02 | Telemetría obligatoria | Debe indicarse si hay dispositivo de telemetría instalado. Confirmado. |
| RN03 | Retiro obligatorio | Si hay dispositivo instalado, debe indicarse si fue retirado o desactivado. Confirmado. |
| RN04 | Bloqueo por dispositivo no retirado | Instalado y no retirado impide el registro. Confirmado; excepciones por confirmar. |
| RN05 | Formato del odómetro | Entero positivo sin separadores es la interpretación propuesta; pendiente de validar. |

---

# Diseños de Pantallas

## Pantalla Principal

Diseño o maqueta de la pantalla principal relacionada con la funcionalidad.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v8 (1).html](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html) — pantalla Registro de unidad (crear solicitud), sección 5 "Telemetría" como referencia de reglas.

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
* Archivo: [Flujo Ejecutivo_v8 (1).html](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html) — Registro de unidad (crear solicitud): escenario "Telemetría sin retirar".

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
* Archivo: [Flujo Ejecutivo_v8 (1).html](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html) — Registro de unidad (crear solicitud): bloqueo por telemetría sin retirar; el reporte por renglón se describe en HU-PB-004.10.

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

Sin integraciones; reglas locales.

### Modelo de Datos

Archivo de carga, filas, errores por renglón/columna y solicitudes; esquema pendiente. Se reutilizan las entidades del registro individual (HU-PB-003).

### Seguridad

Reutilizar autenticación, perfilamiento y controles existentes (RNF-002); no se crean roles. La matriz de permisos para la carga masiva está pendiente.

### Supuestos

Cada renglón del archivo equivale a una solicitud individual de devolución (una unidad/VIN por solicitud).

### Riesgos

Si el cliente captura el odómetro con separadores o unidades distintas, se rechazará el archivo si no se define la normalización.
