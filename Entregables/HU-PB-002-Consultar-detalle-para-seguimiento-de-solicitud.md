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
| Versión             | 1.1 |
| Fecha de Versión    | 2026-11-04 |
| Aprobado por         | Pendiente |
| Fecha de Aprobación | Pendiente |

## Historial de Cambios

| Versión | Motivo del Cambio | Realizado por | Fecha |
| -------- | ----------------- | ------------- | ----- |
| 1.0 | Generación inicial a partir del product backlog consolidado | user-story-analyst | 2026-10-22 |
| 1.1 | Alineación con backlog definitivo, respuestas de dudas, definiciones MVP y prototipo; pendientes visibles | user-story-analyst | 2026-11-04 |

---

# Historia de Usuario

| Campo                       | Valor |
| --------------------------- | ----- |
| Enlace Jira/Azure DevOps    | Pendiente |
| Resumen                     | Consultar detalle para seguimiento de solicitud |
| Título de la Historia      | US002_26057_MX_Returns Module_Consultar detalle para seguimiento de solicitud |
| Requerimiento Funcional     | CMP000-RF008 |
| Estimación                 | Pendiente; no definida en el backlog |
| Sprint                      | Pendiente; no definido |
| Nivel de Impacto de Negocio | Pendiente; no definido |

---

# Descripción

La maqueta contempla una vista de detalle con resumen, estado y secciones del proceso. El backlog definitivo indica que las secciones se habilitan según el estatus y permite exportar a PDF los datos del seguimiento.

Dependencias: US001 para localizar la solicitud; controles de perfil existentes.

Análisis: propuesta para revisión; no aprobada. Definir campos de detalle, estados y transiciones que habilitan cada sección, alcance del PDF (una solicitud o unidad) y contenido/formato final. La matriz por perfil sigue pendiente.

Trazabilidad: [backlog definitivo (Historias de usuario)](../Insumos/Backlog%20definitivo%20Remarketing%2003112026%20%281%29.xlsx); [definiciones de negocio MVP](../Insumos/MX%20Vehicles%20Returns%20Module%20%E2%80%93%20Validaci%C3%B3n%20de%20Definiciones%20de%20Negocio%20para%20MVP%20%281%29.docx); [respuestas a dudas](../Insumos/Remarketing%20Tool%20-%20Devoluciones%20-%20Dudas%20%281%29.docx); [prototipo](../Insumos/Flujo%20Ejecutivo_v5_2%201.html).

## Historia

**Como** Agente de EOL

**Quiero** consultar el detalle y seguimiento de una solicitud de devolución

**Para** revisar la información y los avances de las unidades según mi perfil.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL | Ejecuta o consulta la capacidad descrita en la historia, conforme a su perfil. |
| Sistema | Valida, persiste y presenta el resultado conforme a las reglas indicadas. |

---

# Criterios de Aceptación

## CA01

**Dado que** un Agente de EOL puede visualizar una solicitud

**Cuando** abre el detalle desde el listado

**Entonces** se presentan los datos de seguimiento de la solicitud y sus unidades permitidos por el perfil.

---

## CA02

**Dado que** la solicitud se encuentra en un estatus definido

**Cuando** consulta sus secciones de seguimiento

**Entonces** solo se habilitan las secciones que correspondan a ese estatus, conforme a la matriz de estados que se apruebe.

---

## CA03

**Dado que** el detalle de seguimiento contiene información

**Cuando** solicita exportarlo a PDF

**Entonces** se genera un PDF con los datos del seguimiento de la solicitud que el usuario puede consultar.

---

## CA04

**Dado que** el usuario no tiene acceso a la solicitud

**Cuando** intenta abrir su detalle o exportarlo

**Entonces** el sistema no revela ni exporta información que no está autorizada para ese perfil.

---

# Fuera de Alcance

- Búsqueda del listado (US001), edición de datos, aprobación de documentos y transiciones de estado no descritas en esta consulta.

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01 | Acceso por perfil | El detalle y cualquier archivo exportado respetan el alcance visible del perfil. CMP000-RF008; matriz concreta pendiente. |
| RN02 | Secciones según estatus | Las secciones del detalle se habilitan conforme al estatus del proceso. Catálogo y transiciones pendientes. |
| RN03 | PDF de seguimiento | La exportación contiene los datos de seguimiento de la solicitud consultada; formato visual pendiente de aprobación. |

---

# Diseños de Pantallas

## Pantalla Principal

Diseño o maqueta de la pantalla principal relacionada con la funcionalidad.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — Vista Detalle de Solicitud del prototipo; contiene resumen/seguimiento. No representa una aprobación final del diseño ni del inventario de campos.

---

## Vista de Detalle

Diseño o maqueta que muestra el detalle de la información.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — Vista Detalle de Solicitud del prototipo; campos y secciones según estatus requieren validación.

---

## Ventanas Modales

Representación de ventanas emergentes, confirmaciones o formularios secundarios.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — No se define modal específico.

---

## Exportaciones

Ejemplo de salida esperada para archivos exportados (Excel, PDF, CSV, etc.).

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — Exportación a PDF del seguimiento; diseño del documento no definido en la maqueta.

---

## Estado Sin Información

Diseño que se mostrará cuando no existan datos disponibles.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — No se define estado sin información para el detalle.

---

## Mensajes de Error y Validaciones

Diseño de mensajes de error, advertencias y validaciones del sistema.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — Mensajes definitivos de acceso/consulta no definidos en la maqueta.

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

Reutilizar los templates y la arquitectura existentes de Front-End y Back-End (RNF-001); detalle técnico pendiente.

### APIs e Integraciones

Lectura de solicitud, unidades, documentos, OT, estatus y bitácora según mecanismos existentes; autorización de lectura. Contratos pendientes.

### Modelo de Datos

Solicitud y entidades relacionadas (unidades, programación, patio, proveedor, documentos, OT y movimientos); campos y relaciones exactos pendientes. Se reutilizan las entidades y repositorios del dominio de Remarketing; esquema definitivo pendiente.

### Seguridad

Reutilizar autenticación, perfilamiento y controles existentes de acceso a datos/documentos (RNF-002); no se crean roles. La matriz concreta de permisos para la operación está pendiente.

### Supuestos

Se reutilizan los mecanismos existentes de autenticación y permisos; no se presume acceso a campos fuera del perfil.

### Riesgos

Estados/secciones, filtros de visibilidad y datos que se incluirán en el PDF aún requieren definición; riesgo de exponer datos no autorizados.