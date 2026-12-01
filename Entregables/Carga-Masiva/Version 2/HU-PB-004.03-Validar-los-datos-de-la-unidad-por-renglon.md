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
| Resumen                     | Validar los datos de la unidad de cada renglón (VIN, correo y placas) |
| Título de la Historia      | US004.03_26057_MX_Returns Module_Validar los datos de la unidad de cada renglón (VIN, correo y placas) |
| Requerimiento Funcional     | CMP000-RF002 |
| Estimación                 | Pendiente; no definida en el backlog |
| Sprint                      | Pendiente; no definido |
| Nivel de Impacto de Negocio | Pendiente; no definido |

---

# Descripción

Equivale a la sección 1 "Datos de la unidad" del formulario Registro de unidad v8, aplicada a cada renglón del archivo. Reutiliza las reglas de HU-PB-003 (CA01-CA07 y CA16).

**Columnas involucradas (propuesta de layout):** VIN, Correo electrónico, Placa, Entidad de la placa, Tipo de placas.

**Hechos confirmados:** VIN con exactamente 17 caracteres; tercer carácter "E" o "L"; el VIN debe existir en Element/FSP, ser elegible, sin devolución previa (activa o cerrada) ni proceso de venta EOL en curso; correo con formato usuario@dominio.extensión; placa de 6 a 8 caracteres alfanuméricos; entidad y tipo de placas (Carga, Particular, Federal) obligatorios; estructura de placa consistente con tipo y entidad, con formatos estatales configurables por catálogo (HU-PB-003 / US003). El prototipo v8 ya valida la placa de 6 a 8 caracteres (la HU-PB-003 mencionaba 4 a 17, valor del prototipo anterior).

**Propuestas (no aprobadas):** VIN de equipos no vehiculares con menos de 17 caracteres se completa con "X" al inicio (montacargas, doble piso, caja seca, caja refrigerada, dolly, transpaleta); mensajes del prototipo para unidad restringida ("No es posible continuar con esta unidad") y unidad que no cumple condiciones ("Esta unidad no cumple con las condiciones para el proceso de devolución").

**Pendientes:**
- Criterio exacto del estado "Breakdown no corresponde" del prototipo (qué se compara contra el VIN) y su equivalente por renglón.
- Caracteres válidos del VIN (el prototipo de carga actual excluía I, O y Q; no está confirmado).
- Normalización de mayúsculas/minúsculas y espacios en los valores del archivo.
- Rendimiento: consultas a Element por cada VIN en archivos de hasta 1000 renglones.

**Dependencias:** HU-PB-003; consultas existentes de VIN a Element/FSP; catálogo de entidades y reglas de placas.

**Estado de la propuesta:** HU propuesta para revisión del analista; no aprobada ni validada mientras existan los pendientes indicados. Subdivide el alcance de HU-PB-004 sin modificarlo.

Trazabilidad: [backlog definitivo (Historias de usuario)](../../Insumos/Backlog%20definitivo%20Remarketing%2003112026%20%281%29.xlsx); [definiciones de negocio MVP (sesión de validación)](../../Insumos/MX%20Vehicles%20Returns%20Module%20–%20Validación%20de%20Definiciones%20de%20Negocio%20para%20MVP%20%281%29.docx); [respuestas a dudas](../../Insumos/Remarketing%20Tool%20-%20Devoluciones%20-%20Dudas%20%281%29.docx); [prototipo Flujo Ejecutivo_v8 (pantallas Registro de unidad y Devoluciones/Carga masiva)](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html); [HU-PB-003](../HU-PB-003-Registrar-solicitud-de-devolucion-de-unidad.md); [HU-PB-004 (original, sin modificar)](../HU-PB-004-Registrar-masivamente-solicitudes-de-devolucion-de-unidades.md); [propuesta de layout](../../Area%20de%20Trabajo/Propuesta%20de%20Layout%20-%20Carga%20Masiva%20de%20Solicitudes.md).

## Historia

**Como** Agente de EOL

**Quiero** que el sistema valide en cada renglón el VIN, el correo y las placas con las mismas reglas del registro individual

**Para** asegurar que solo se registren solicitudes de unidades elegibles y con datos de identificación correctos.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL | Prepara y carga el archivo; corrige y vuelve a cargar cuando el sistema reporta errores; confirma la carga, conforme a su perfil. |
| Sistema | Valida el archivo y cada renglón con las mismas reglas del registro individual, reporta errores y registra las solicitudes solo si todo el archivo es válido. |

---

# Criterios de Aceptación

## CA01 — Campos obligatorios de la unidad

**Dado que** un renglón del archivo no tiene VIN, correo, placa, entidad de la placa o tipo de placas

**Cuando** el sistema valida el renglón

**Entonces** el sistema reporta un error por cada columna faltante, con línea y columna, y el archivo no se registra.

---

## CA02 — Longitud del VIN

**Dado que** el VIN del renglón no tiene exactamente 17 caracteres alfanuméricos

**Cuando** el sistema valida el VIN

**Entonces** el sistema reporta el error "El VIN debe contener exactamente 17 caracteres" en esa línea y columna. Si es un equipo no vehicular con menos de 17 caracteres se aplica CA03. [Texto equivalente al formulario; final por validar.]

---

## CA03 — VIN de equipos no vehiculares [PROPUESTA]

**Dado que** el VIN pertenece a un equipo no vehicular y tiene menos de 17 caracteres

**Cuando** el sistema valida el VIN

**Entonces** el sistema completa con "X" al inicio hasta alcanzar 17 caracteres y continúa con las demás validaciones. [PROPUESTA del prototipo, pendiente de validar; HU-PB-003 CA03.]

---

## CA04 — Tercer carácter del VIN

**Dado que** el VIN del renglón no tiene "E" ni "L" en la tercera posición

**Cuando** el sistema valida el VIN

**Entonces** el sistema reporta el error "La unidad no es propiedad de Element o no es sujeta a devolución" en esa línea y columna.

---

## CA05 — Unidad no elegible

**Dado que** el VIN no existe en los registros de Element, ya tiene una devolución previa (activa o cerrada) o tiene un proceso de venta EOL en curso

**Cuando** el sistema valida el VIN

**Entonces** el sistema reporta el error en esa línea y columna con el motivo (por ejemplo "No es posible continuar con esta unidad") y el archivo no se registra.

---

## CA06 — Unidad que no cumple condiciones del proceso [PENDIENTE]

**Dado que** el sistema determina que la unidad no cumple las condiciones del proceso de devolución (estado "Breakdown no corresponde" del prototipo)

**Cuando** el sistema valida el VIN

**Entonces** el sistema reporta el error "Esta unidad no cumple con las condiciones para el proceso de devolución" en esa línea y columna. [Criterio de la condición pendiente de definir.]

---

## CA07 — Formato del correo

**Dado que** el correo del renglón no cumple usuario@dominio.extensión

**Cuando** el sistema valida el correo

**Entonces** el sistema reporta el error "Revisa el formato del correo (ej. nombre@empresa.com)." en esa línea y columna.

---

## CA08 — Placa, entidad y tipo de placas

**Dado que** la placa del renglón no tiene de 6 a 8 caracteres alfanuméricos, la entidad no existe en el catálogo de estados o el tipo de placas no es Carga, Particular o Federal

**Cuando** el sistema valida el renglón

**Entonces** el sistema reporta un error por cada columna incorrecta, con línea y columna.

---

## CA09 — Estructura de placa consistente

**Dado que** la placa no cumple el formato admitido para el tipo de placas y la entidad indicados

**Cuando** el sistema valida la estructura de la placa

**Entonces** el sistema reporta el error en esa línea y columna y el archivo no se registra.

---

## CA10 — Datos de la unidad prellenados

**Dado que** todas las validaciones de la unidad son correctas

**Cuando** el sistema valida el renglón

**Entonces** el sistema identifica la unidad por el VIN y obtiene sus datos (grupo económico, flota, año, marca, modelo y versión) sin que el archivo los incluya.

---

# Fuera de Alcance

- Captura de documentación, motivo, ubicación, telemetría, ingreso y daños (HU-PB-004.04 a HU-PB-004.09).
- Duplicidad de VIN dentro del archivo (HU-PB-004.02).
- Alta de unidades o modificación de datos maestros de Element.
- Integraciones con Audatex, REPUVE y Xcelerate.

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01 | Elegibilidad de unidad | El VIN debe existir en Element/FSP, sin devolución previa (activa o cerrada) ni venta EOL en curso. Confirmado. |
| RN02 | Longitud del VIN | 17 caracteres alfanuméricos. Confirmado (HU-PB-003/US003). |
| RN03 | Tercer carácter del VIN | Debe ser "E" o "L". Confirmado (HU-PB-003/US003). |
| RN04 | VIN de no vehiculares | Menos de 17 caracteres se completa con "X" al inicio. PROPUESTA del prototipo, pendiente. |
| RN05 | Formato del correo | usuario@dominio.extensión. Confirmado. |
| RN06 | Longitud de placa | 6 a 8 caracteres alfanuméricos, excluyendo espacios y caracteres de formato. Confirmado (US003 AC010); el prototipo v8 ya lo refleja. |
| RN07 | Estructura de placa | Coherente con tipo de placas y entidad; formatos estatales configurables por catálogo. Confirmado (US003). |
| RN08 | Errores acumulables | Un renglón puede generar varios errores; se reportan todos. Confirmado en backlog definitivo. |

---

# Diseños de Pantallas

## Pantalla Principal

Diseño o maqueta de la pantalla principal relacionada con la funcionalidad.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v8 (1).html](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html) — pantalla Registro de unidad (crear solicitud), sección 1 "Unidad" (VIN, correo, placa, entidad, tipo de placas) como referencia visual de las reglas y mensajes que el archivo debe respetar.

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
* Archivo: [Flujo Ejecutivo_v8 (1).html](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html) — Registro de unidad (crear solicitud): escenarios "VIN válido", "VIN válido · menos de 17 (montacargas)", "VIN · Breakdown no corresponde", "VIN · No es posible continuar" y "Campos con errores" (referencia de reglas, no de pantalla de carga).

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
* Archivo: [Flujo Ejecutivo_v8 (1).html](../../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html) — Registro de unidad (crear solicitud): mensajes de validación de VIN, correo, placa, entidad y tipo de placas; el reporte por renglón/columna se describe en HU-PB-004.10.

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

Consulta de VIN a Element/FSP (existencia, elegibilidad, devolución previa, venta EOL); catálogo de entidades y reglas de formato de placas. Contratos pendientes; evaluar consulta por lote en lugar de 1000 llamadas individuales.

### Modelo de Datos

Reutiliza UNIDAD_VEHICULO y las reglas de HU-PB-003; resultado de validación por renglón.

### Seguridad

Reutilizar autenticación, perfilamiento y controles existentes (RNF-002); no se crean roles. La matriz de permisos para la carga masiva está pendiente.

### Supuestos

Cada renglón del archivo equivale a una solicitud individual de devolución (una unidad/VIN por solicitud).

### Riesgos

1000 consultas de VIN por archivo pueden afectar el desempeño; la ambigüedad de "Breakdown no corresponde" puede producir rechazos incorrectos.
