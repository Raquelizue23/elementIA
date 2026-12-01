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
| Resumen                     | Modificar la solicitud de devolución de unidades |
| Título de la Historia      | US006_26057_MX_Returns Module_Modificar la solicitud de devolución de unidades |
| Requerimiento Funcional     | CMP000-RF002 |
| Estimación                 | Pendiente; no definida en el backlog |
| Sprint                      | Pendiente; no definido |
| Nivel de Impacto de Negocio | Pendiente; no definido |

---

# Descripción

El backlog contempla modificar una solicitud y validar los datos requeridos, tipos, estructura y catálogos. Las dudas y la sesión indican que la cancelación solo es posible antes del ingreso a patio; el plazo exacto y los efectos económicos no quedaron cerrados.

Dependencias: US003 para registro; US011 para confirmar llegada a patio; controles de perfil y reglas de configuración existentes.

Análisis: propuesta para revisión; no aprobada. Definir campos editables por estatus, permisos, estados/transiciones y efecto de cancelar. Las fuentes señalan cancelación en etapa inicial y antes de llegada a patio; la sesión propone 48/72 horas y cargos por servicio en falso, sin decisión única aprobada.

Trazabilidad: [backlog definitivo (Historias de usuario)](../Insumos/Backlog%20definitivo%20Remarketing%2003112026%20%281%29.xlsx); [definiciones de negocio MVP](../Insumos/MX%20Vehicles%20Returns%20Module%20%E2%80%93%20Validaci%C3%B3n%20de%20Definiciones%20de%20Negocio%20para%20MVP%20%281%29.docx); [respuestas a dudas](../Insumos/Remarketing%20Tool%20-%20Devoluciones%20-%20Dudas%20%281%29.docx); [prototipo](../Insumos/Flujo%20Ejecutivo_v5_2%201.html).

## Historia

**Como** Agente de EOL

**Quiero** modificar los datos de una solicitud registrada o cancelarla cuando las reglas lo permitan

**Para** mantener correcta la información y cerrar solicitudes que ya no continuarán.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL | Ejecuta o consulta la capacidad descrita en la historia, conforme a su perfil. |
| Sistema | Valida, persiste y presenta el resultado conforme a las reglas indicadas. |

---

# Criterios de Aceptación

## CA01

**Dado que** existe una solicitud que el Agente de EOL puede modificar

**Cuando** actualiza datos permitidos y confirma

**Entonces** el sistema valida campos requeridos, tipos, estructura y catálogos y guarda los cambios válidos.

---

## CA02

**Dado que** los cambios contienen datos inválidos

**Cuando** confirma la modificación

**Entonces** el sistema no persiste los cambios inválidos e informa las observaciones.

---

## CA03

**Dado que** la unidad todavía no ha ingresado a un patio

**Cuando** el usuario solicita y confirma cancelar la solicitud

**Entonces** el sistema registra la cancelación; estado final, campos obligatorios y efectos quedan sujetos a la regla aprobada.

---

## CA04

**Dado que** la unidad ya tiene confirmación de llegada a patio

**Cuando** el usuario intenta cancelarla

**Entonces** el sistema impide la cancelación y comunica que el límite confirmado es previo al ingreso a patio.

---

# Fuera de Alcance

- Cancelación después de llegada a patio; reglas de cobro, cálculo de penalizaciones, cambios a las reglas/catálogos y programación/reprogramación de pickup (US008).

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01 | Validación de cambios | Toda modificación se valida contra obligatoriedad, tipo, estructura y catálogos antes de guardarse. |
| RN02 | Límite de cancelación | La solicitud puede cancelarse antes de la llegada de la unidad al patio. Dudas y sesión; detalle de transición pendiente. |
| RN03 | Anticipación y cargos | Se discutieron 48 y 72 horas y un posible cargo por recolección en falso; son alternativas no resueltas y no deben aplicarse hasta aprobación. |
| RN04 | Bloqueo de edición | No se acordó un bloqueo general tras validar la solicitud; definir si existen campos que deben quedar bloqueados. |

---

# Diseños de Pantallas

## Pantalla Principal

Diseño o maqueta de la pantalla principal relacionada con la funcionalidad.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — Vista Detalle de Solicitud y ventana/modal de confirmación de cancelación mencionada en la sesión. No existe aprobación del diseño final ni del texto del aviso.

---

## Vista de Detalle

Diseño o maqueta que muestra el detalle de la información.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — Vista Detalle de Solicitud del prototipo; formulario y campos editables no definidos.

---

## Ventanas Modales

Representación de ventanas emergentes, confirmaciones o formularios secundarios.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — La sesión propone una ventana visible de confirmación/aviso para cancelación; tiempo y texto final no definidos.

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
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — La maqueta muestra validaciones en captura; mensajes para cambios/cancelación pendientes.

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

Lectura/actualización de solicitudes y validaciones de cliente/flota/catálogos existentes; autorización por perfil.

### Modelo de Datos

Solicitud, campos modificables, estado, motivo/fecha/usuario de cambio o cancelación; definición de auditoría aprovecha la bitácora existente. Se reutilizan las entidades y repositorios del dominio de Remarketing; esquema definitivo pendiente.

### Seguridad

Reutilizar autenticación, perfilamiento y controles existentes de acceso a datos/documentos (RNF-002); no se crean roles. La matriz concreta de permisos para la operación está pendiente.

### Supuestos

La cancelación debe preservar trazabilidad y no equivale al cierre comercial ni al traslado al histórico.

### Riesgos

La contradicción de etapa permitida y la falta de definición de 48/72 horas/cargos bloquean una política de cancelación y su comunicación al cliente.