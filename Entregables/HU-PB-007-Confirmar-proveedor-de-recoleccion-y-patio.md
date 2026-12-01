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
| Resumen                     | Confirmar proveedor de recolección y patio |
| Título de la Historia      | US007_26057_MX_Returns Module_Confirmar proveedor de recolección y patio |
| Requerimiento Funcional     | CMP000-RF004 |
| Estimación                 | Pendiente; no definida en el backlog |
| Sprint                      | Pendiente; no definido |
| Nivel de Impacto de Negocio | Pendiente; no definido |

---

# Descripción

El backlog definitivo pide confirmar proveedor/patio usando el catálogo, permitir conservar el proveedor correcto o cambiarlo y asignar/cambiar patio. La sesión trata la asignación automática por reglas como una aspiración y la confirmación manual por el ejecutivo como alternativa.

Dependencias: Solicitud y unidad registradas; catálogos actuales de proveedor/patio; reglas de asignación existentes. US008 depende de tener ambos confirmados.

Análisis: propuesta para revisión; no aprobada. Reglas por cliente/región/tipo de unidad, responsable de confirmación, criterio de proximidad y cuándo se puede cambiar una asignación. La respuesta de dudas indica asignar después de recibir la solicitud porque depende del cliente y la región, pero no entrega la matriz.

Trazabilidad: [backlog definitivo (Historias de usuario)](../Insumos/Backlog%20definitivo%20Remarketing%2003112026%20%281%29.xlsx); [definiciones de negocio MVP](../Insumos/MX%20Vehicles%20Returns%20Module%20%E2%80%93%20Validaci%C3%B3n%20de%20Definiciones%20de%20Negocio%20para%20MVP%20%281%29.docx); [respuestas a dudas](../Insumos/Remarketing%20Tool%20-%20Devoluciones%20-%20Dudas%20%281%29.docx); [prototipo](../Insumos/Flujo%20Ejecutivo_v5_2%201.html).

## Historia

**Como** Agente de EOL

**Quiero** confirmar o cambiar el proveedor de recolección y el patio de una unidad

**Para** mantener el destino y responsable operativo correctos para el proceso.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL | Ejecuta o consulta la capacidad descrita en la historia, conforme a su perfil. |
| Sistema | Valida, persiste y presenta el resultado conforme a las reglas indicadas. |

---

# Criterios de Aceptación

## CA01

**Dado que** existe una unidad con proveedor y patio asignados

**Cuando** el Agente de EOL confirma que son correctos

**Entonces** se conserva la asignación y queda disponible para programar la recolección.

---

## CA02

**Dado que** la asignación existente no corresponde

**Cuando** el Agente de EOL elige proveedor/patio del catálogo y confirma

**Entonces** se actualizan ambos valores con opciones existentes y se presenta el resultado.

---

## CA03

**Dado que** una recolección está por programarse

**Cuando** el sistema verifica la unidad

**Entonces** solo permite continuar cuando proveedor y patio están confirmados.

---

## CA04

**Dado que** no existe una regla confiable de asignación

**Cuando** se requiere asignar proveedor/patio

**Entonces** la asignación manual utiliza los catálogos disponibles; no se aplica una regla de proximidad no aprobada.

---

# Fuera de Alcance

- Administración de catálogos/reglas; nueva lógica automática de patio más cercano, selección directa por cliente, excepciones/región no definidas y calendarización de pickup.

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01 | Catálogo existente | Proveedor y patio se seleccionan desde catálogos existentes; no se crea un catálogo nuevo en esta HU. |
| RN02 | Confirmación/cambio | El Agente de EOL puede confirmar que el proveedor es correcto o cambiarlo y asignar/cambiar el patio desde catálogo. |
| RN03 | Prerrequisito de programación | La recolección solo se programa con proveedor y patio previamente confirmados. |
| RN04 | Reglas de asignación | La asignación puede basarse en reglas o ser manual cuando no hay regla confiable; criterios concretos por cliente/región pendientes. |

---

# Diseños de Pantallas

## Pantalla Principal

Diseño o maqueta de la pantalla principal relacionada con la funcionalidad.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — Vista Detalle de Solicitud del prototipo como referencia; no se muestra en la maqueta una pantalla aprobada de confirmación de proveedor/patio.

---

## Vista de Detalle

Diseño o maqueta que muestra el detalle de la información.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — Vista Detalle de Solicitud como referencia; interacción para seleccionar proveedor/patio pendiente.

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
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — No se define exportación específica.

---

## Estado Sin Información

Diseño que se mostrará cuando no existan datos disponibles.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — No se define estado sin información.

---

## Mensajes de Error y Validaciones

Diseño de mensajes de error, advertencias y validaciones del sistema.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — No se define validación visual específica para asignación.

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

Catálogos existentes de proveedores y patios; reglas de asignación existentes. Contratos y datos de asignación no detallados.

### Modelo de Datos

Unidad, proveedor, patio, regla aplicada y datos de confirmación/cambio; estructura exacta pendiente. Se reutilizan las entidades y repositorios del dominio de Remarketing; esquema definitivo pendiente.

### Seguridad

Reutilizar autenticación, perfilamiento y controles existentes de acceso a datos/documentos (RNF-002); no se crean roles. La matriz concreta de permisos para la operación está pendiente.

### Supuestos

Se reutilizan catálogos y mecanismos de reglas existentes sin cambios a su administración.

### Riesgos

Asignaciones sin matriz cliente/región y cambios sin límites claros pueden derivar en una recolección dirigida a proveedor/patio incorrecto.