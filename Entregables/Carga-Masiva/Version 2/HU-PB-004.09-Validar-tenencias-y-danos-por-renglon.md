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
| Resumen                     | Validar las tenencias y los daños de cada renglón |
| Título de la Historia      | US004.09_26057_MX_Returns Module_Validar las tenencias y los daños de cada renglón |
| Requerimiento Funcional     | CMP000-RF002 |
| Estimación                 | Pendiente; no definida en el backlog |
| Sprint                      | Pendiente; no definido |
| Nivel de Impacto de Negocio | Pendiente; no definido |

---

# Descripción

Equivale a la sección 7 "Tenencias y daños" del formulario v8.

**Columnas involucradas (propuesta de layout):** Administra tenencias; Administra baja de placas; ¿Tiene daños?; Tipos de daño; Descripción del daño.

**Hechos confirmados:** se debe indicar quién administra las tenencias (Element o Arrendatario), quién administra la baja de placas y el estado de daños (HU-PB-003 / US003 AC025-AC027).

**Cambio detectado entre fuentes:** el formulario v8 modela daños como "¿Tiene daños?" (Sí / No, ninguno) más selección múltiple de tipos (Daños estéticos, Daños mecánicos, Unidad inoperativa) y descripción obligatoria cuando hay daños. HU-PB-003 los describe con una lista que incluye "Ninguno" y no precisa la obligatoriedad de la descripción. Esta HU sigue el prototipo v8 y debe confirmarse.

**Propuestas / pendientes:**
- Representación en el archivo de una selección múltiple (se propone valores separados por punto y coma, por ejemplo "Daños estéticos;Daños mecánicos").
- Si "No, ninguno" debe generar el aviso informativo del formulario (oficio de liberación) o solo se registra el dato.
- Longitud máxima de la descripción del daño.

**Dependencias:** HU-PB-003.

**Estado de la propuesta:** HU propuesta para revisión del analista; no aprobada ni validada mientras existan los pendientes indicados. Subdivide el alcance de HU-PB-004 sin modificarlo.

Trazabilidad: [backlog definitivo (Historias de usuario)](../../Insumos/Backlog%20definitivo%20Remarketing%2003112026%20%281%29.xlsx); [definiciones de negocio MVP (sesión de validación)](../../Insumos/MX%20Vehicles%20Returns%20Module%20–%20Validación%20de%20Definiciones%20de%20Negocio%20para%20MVP%20%281%29.docx); [respuestas a dudas](../../Insumos/Remarketing%20Tool%20-%20Devoluciones%20-%20Dudas%20%281%29.docx); [prototipo Flujo Ejecutivo_v8 (pantallas Registro de unidad y Devoluciones/Carga masiva)](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html); [HU-PB-003](../HU-PB-003-Registrar-solicitud-de-devolucion-de-unidad.md); [HU-PB-004 (original, sin modificar)](../HU-PB-004-Registrar-masivamente-solicitudes-de-devolucion-de-unidades.md); [propuesta de layout](../../Area%20de%20Trabajo/Propuesta%20de%20Layout%20-%20Carga%20Masiva%20de%20Solicitudes.md).

## Historia

**Como** Agente de EOL

**Quiero** que el sistema valide quién administra las tenencias y la baja de placas y el estado de daños de cada renglón

**Para** registrar solicitudes con la responsabilidad de trámites y el estado físico de la unidad claramente declarados.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL | Prepara y carga el archivo; corrige y vuelve a cargar cuando el sistema reporta errores; confirma la carga, conforme a su perfil. |
| Sistema | Valida el archivo y cada renglón con las mismas reglas del registro individual, reporta errores y registra las solicitudes solo si todo el archivo es válido. |

---

# Criterios de Aceptación

## CA01 — Administración de tenencias y baja de placas

**Dado que** el renglón no indica quién administra las tenencias o la baja de placas, o el valor no es Element ni Arrendatario

**Cuando** el sistema valida el renglón

**Entonces** el sistema reporta el error ("Indica quién administra las tenencias." o "Indica quién administra la baja de placas."; textos equivalentes al formulario) con línea y columna.

---

## CA02 — Indicador de daños obligatorio

**Dado que** el renglón no indica si la unidad tiene daños o el valor no es "Sí" ni "No, ninguno"

**Cuando** el sistema valida el renglón

**Entonces** el sistema reporta el error "Selecciona una opción de daños." (texto equivalente) con línea y columna.

---

## CA03 — Tipos de daño cuando hay daños

**Dado que** el renglón indica que la unidad tiene daños y no incluye al menos un tipo de daño válido (Daños estéticos, Daños mecánicos, Unidad inoperativa)

**Cuando** el sistema valida el renglón

**Entonces** el sistema reporta el error "Selecciona al menos un tipo de daño." (texto equivalente) en la columna Tipos de daño. [Representación de múltiples valores: PROPUESTA, pendiente.]

---

## CA04 — Descripción del daño cuando hay daños

**Dado que** el renglón indica que la unidad tiene daños y la descripción está vacía

**Cuando** el sistema valida el renglón

**Entonces** el sistema reporta el error "Describe el daño para continuar." (texto equivalente) en la columna Descripción del daño. [Obligatoriedad según prototipo v8; pendiente de confirmar.]

---

## CA05 — Unidad sin daños

**Dado que** el renglón indica "No, ninguno"

**Cuando** el sistema valida el renglón

**Entonces** el sistema no exige tipos de daño ni descripción.

---

# Fuera de Alcance

- Valuación de daños, Audatex y checklist de condiciones de retorno (segunda fase).
- Administración o pago de tenencias y trámites de baja de placas (HU-PB-012, HU-PB-013).
- Registro individual de una solicitud (HU-PB-003); integración con Xcelerate y registro por el cliente (fuera del primer alcance según la sesión de definiciones MVP).

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01 | Tenencias y baja de placas | Ambos datos son obligatorios con valores Element o Arrendatario. Confirmado. |
| RN02 | Daños obligatorios | Debe indicarse si hay daños. Confirmado. |
| RN03 | Tipos y descripción | Con daños: al menos un tipo y descripción obligatoria. Según prototipo v8; pendiente de confirmar. |
| RN04 | Múltiples tipos de daño | Valores separados por punto y coma en el archivo. PROPUESTA pendiente. |

---

# Diseños de Pantallas

## Pantalla Principal

Diseño o maqueta de la pantalla principal relacionada con la funcionalidad.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v8 (1).html](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html) — pantalla Registro de unidad (crear solicitud), sección 7 "Tenencias y daños" como referencia de reglas.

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
* Archivo: [Flujo Ejecutivo_v8 (1).html](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html) — Registro de unidad (crear solicitud): escenario "Recolección · contactos y daños".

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
* Archivo: [Flujo Ejecutivo_v8 (1).html](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html) — Registro de unidad (crear solicitud): mensajes de tenencias, baja de placas y daños; el reporte por renglón se describe en HU-PB-004.10.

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

Si el modelo de daños (Ninguno vs. Sí/No + tipos) no se alinea entre individual y masivo, las solicitudes masivas tendrán datos distintos a las individuales.
