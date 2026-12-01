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
| Resumen                     | Trasladar solicitudes a tablas históricas |
| Título de la Historia      | US016_26057_MX_Returns Module_Trasladar solicitudes a tablas históricas |
| Requerimiento Funcional     | CMP000-RF010 (definición del traslado requiere confirmar el RF) |
| Estimación                 | Pendiente; no definida en el backlog |
| Sprint                      | Pendiente; no definido |
| Nivel de Impacto de Negocio | Pendiente; no definido |

---

# Descripción

El backlog definitivo especifica un proceso batch que identifica solicitudes elegibles, conserva solicitud y entidades relacionadas, valida la copia, evita duplicados y deja la información consultable en histórico. El backlog consolidado anterior describía inactivación por reglas; se toma el traslado de tablas del definitivo y queda por confirmar la relación entre ambos comportamientos.

Dependencias: Solicitud/unidades y entidades relacionadas; mecanismo batch y almacenamiento histórico; reglas de elegibilidad pendientes.

Análisis: propuesta para revisión; no aprobada. Definir condición y antigüedad de traslado, calendario batch, retención, ubicación/forma de consulta, política de borrado/desactivación y alcance de errores/reanudación. El backlog anterior habla de inactivar solicitudes y el definitivo de trasladar/eliminar de tabla operativa; aclarar si son la misma acción.

Trazabilidad: [backlog definitivo (Historias de usuario)](../Insumos/Backlog%20definitivo%20Remarketing%2003112026%20%281%29.xlsx); [definiciones de negocio MVP](../Insumos/MX%20Vehicles%20Returns%20Module%20%E2%80%93%20Validaci%C3%B3n%20de%20Definiciones%20de%20Negocio%20para%20MVP%20%281%29.docx); [respuestas a dudas](../Insumos/Remarketing%20Tool%20-%20Devoluciones%20-%20Dudas%20%281%29.docx); [prototipo](../Insumos/Flujo%20Ejecutivo_v5_2%201.html).

## Historia

**Como** Agente de EOL

**Quiero** que el sistema traslade a histórico las solicitudes que cumplan las reglas acordadas

**Para** mantener íntegra la trazabilidad y separar los casos históricos de la operación vigente.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL | Ejecuta o consulta la capacidad descrita en la historia, conforme a su perfil. |
| Sistema | Valida, persiste y presenta el resultado conforme a las reglas indicadas. |

---

# Criterios de Aceptación

## CA01

**Dado que** hay solicitudes que cumplen reglas de traslado aprobadas

**Cuando** se ejecuta el proceso batch

**Entonces** se copia a histórico solicitud, unidades, recolecciones, patios, documentos, OT, estados y bitácora, conservando sus relaciones.

---

## CA02

**Dado que** se copia una solicitud a histórico

**Cuando** el sistema valida la copia

**Entonces** solo al confirmar integridad se elimina o desactiva de las tablas operativas según política aprobada.

---

## CA03

**Dado que** una solicitud ya fue trasladada

**Cuando** el batch vuelve a procesar el conjunto

**Entonces** no se generan registros históricos duplicados.

---

## CA04

**Dado que** el traslado termina correctamente

**Cuando** el proceso finaliza

**Entonces** la solicitud deja de aparecer en consultas operativas y permanece disponible para consulta histórica; se registra fecha/hora, cantidades y resultado.

---

## CA05

**Dado que** ocurre un error durante el traslado

**Cuando** el batch procesa el registro

**Entonces** se registra el detalle del incidente y se evita dejar la información parcialmente migrada.

---

# Fuera de Alcance

- Definir condiciones de antigüedad/retención, administración de históricos, reportes batch y cambios al modelo de autorización; estas decisiones no están cerradas.

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01 | Conservación de relaciones | Se trasladan solicitud y registros relacionados: unidades, recolecciones, patios, documentos, OT, estados y bitácora. |
| RN02 | Validación antes de retiro operativo | La copia se valida antes de eliminar/desactivar información de operación. |
| RN03 | Sin duplicados/traslado parcial | No se duplican registros históricos y los errores no dejan información parcialmente migrada. |
| RN04 | Consulta histórica | Tras el traslado, el caso sale de la consulta operativa y permanece disponible en histórico. |
| RN05 | Criterios de traslado | La elegibilidad y temporalidad están pendientes; el backlog previo describe inactivación, mientras el definitivo indica traslado a histórico. |

---

# Diseños de Pantallas

## Pantalla Principal

Diseño o maqueta de la pantalla principal relacionada con la funcionalidad.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — No se define una pantalla histórica en el prototipo. El backlog de esta HU indica disponibilidad para consulta histórica; su interfaz queda pendiente.

---

## Vista de Detalle

Diseño o maqueta que muestra el detalle de la información.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — No se define vista histórica en la maqueta.

---

## Ventanas Modales

Representación de ventanas emergentes, confirmaciones o formularios secundarios.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — No se define modal.

---

## Exportaciones

Ejemplo de salida esperada para archivos exportados (Excel, PDF, CSV, etc.).

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — No se define exportación.

---

## Estado Sin Información

Diseño que se mostrará cuando no existan datos disponibles.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — No se define estado sin información histórica.

---

## Mensajes de Error y Validaciones

Diseño de mensajes de error, advertencias y validaciones del sistema.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — El proceso debe registrar incidentes de traslado; mensaje visual no definido.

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

Proceso batch; servicio/repositorio histórico y bitácora existente. Frecuencia, reanudación y contratos pendientes.

### Modelo de Datos

Solicitud y entidades relacionadas (unidad, recolección, patio, documentos, OT, estado y bitácora), con relaciones preservadas. Se reutilizan las entidades y repositorios del dominio de Remarketing; esquema definitivo pendiente.

### Seguridad

Reutilizar autenticación, perfilamiento y controles existentes de acceso a datos/documentos (RNF-002); no se crean roles. La matriz concreta de permisos para la operación está pendiente.

### Supuestos

Se mantiene trazabilidad completa y los documentos/evidencias siguen consultables desde el histórico.

### Riesgos

Elegibilidad, retención y diferencia entre inactivar y trasladar no están resueltas; una migración sin validación puede perder datos o duplicarlos.