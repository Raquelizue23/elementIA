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
| Resumen                     | Monitorear el cierre de la OT de la baja de placas |
| Título de la Historia      | US013_26057_MX_Returns Module_Monitorear el cierre de la OT de la baja de placas |
| Requerimiento Funcional     | CMP000-RF007 |
| Estimación                 | Pendiente; no definida en el backlog |
| Sprint                      | Pendiente; no definido |
| Nivel de Impacto de Negocio | Pendiente; no definido |

---

# Descripción

El backlog definitivo prevé registrar estados “En Proceso” y “Cerrada”, fecha/hora de cierre, evidencia y trazabilidad. Las dudas enumeran estados de Collateral (cotización, nueva solicitud, asignar gestor, en proceso, recepción de trámite, comprobación y enviado a AP) y confirman que el estatus de Collateral puede impactar la OT.

Dependencias: US012 con OT relacionada; Collateral/proveedor reporta estados y evidencias.

Análisis: propuesta para revisión; no aprobada. Definir integración o captura de actualizaciones, mapeo de estados de Collateral a “En Proceso/Cerrada”, quién registra cada cambio, evidencia requerida y si se ejecuta un batch. No hay frecuencia de polling confirmada.

Trazabilidad: [backlog definitivo (Historias de usuario)](../Insumos/Backlog%20definitivo%20Remarketing%2003112026%20%281%29.xlsx); [definiciones de negocio MVP](../Insumos/MX%20Vehicles%20Returns%20Module%20%E2%80%93%20Validaci%C3%B3n%20de%20Definiciones%20de%20Negocio%20para%20MVP%20%281%29.docx); [respuestas a dudas](../Insumos/Remarketing%20Tool%20-%20Devoluciones%20-%20Dudas%20%281%29.docx); [prototipo](../Insumos/Flujo%20Ejecutivo_v5_2%201.html).

## Historia

**Como** Agente de EOL

**Quiero** consultar y mantener la evolución del estatus de la OT de baja de placas

**Para** conocer cuándo concluye el trámite obligatorio antes de la venta o subasta.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL | Ejecuta o consulta la capacidad descrita en la historia, conforme a su perfil. |
| Sistema | Valida, persiste y presenta el resultado conforme a las reglas indicadas. |

---

# Criterios de Aceptación

## CA01

**Dado que** existe una OT relacionada a una unidad

**Cuando** el usuario o integración reporta un cambio de estatus

**Entonces** se registra el estatus y se conserva el anterior/nuevo con usuario y fecha/hora disponibles.

---

## CA02

**Dado que** la OT cambia a “Cerrada”

**Cuando** se confirma la actualización

**Entonces** se guarda fecha/hora de cierre y evidencia asociada, y la unidad queda identificada como lista para continuar según reglas aprobadas.

---

## CA03

**Dado que** Collateral reporta alguno de sus estados del trámite

**Cuando** se recibe o captura la actualización

**Entonces** el sistema la conserva; su equivalencia con los estados de la HU queda sujeta al mapeo aprobado.

---

## CA04

**Dado que** se registra cualquier transición de OT

**Cuando** el sistema persiste el cambio

**Entonces** la bitácora permite conocer estado anterior, nuevo estado, usuario y fecha/hora.

---

# Fuera de Alcance

- Crear/relacionar la OT (US012), ejecutar el trámite de placas dentro de Collateral, administrar pagos y cerrar comercialmente la solicitud (US015).

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01 | Estados de OT en la herramienta | El backlog define “En Proceso” y “Cerrada” para el seguimiento de OT. |
| RN02 | Estados de Collateral | La duda enumera cotización, nueva solicitud, asignar gestor, en proceso, recepción de trámite, comprobación y enviado a AP; su mapeo no está definido. |
| RN03 | Cierre de OT | Al cambiar la OT a “Cerrada”, se registra fecha/hora de cierre y puede consultarse/adjuntarse evidencia. |
| RN04 | Impacto del estado | El cambio de estatus de Collateral puede impactar el estatus de la OT; transición exacta pendiente. |

---

# Diseños de Pantallas

## Pantalla Principal

Diseño o maqueta de la pantalla principal relacionada con la funcionalidad.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — No se define pantalla específica de seguimiento de OT en el prototipo. Vista Detalle de Solicitud es solo referencia visual.

---

## Vista de Detalle

Diseño o maqueta que muestra el detalle de la información.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — Vista Detalle de Solicitud como referencia, sin detalle de transición OT.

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
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — No se define estado sin OT.

---

## Mensajes de Error y Validaciones

Diseño de mensajes de error, advertencias y validaciones del sistema.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — No se diseñan errores de integración/actualización de OT.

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

Collateral y/o actualización manual por el mecanismo que se defina; no se confirma polling/batch ni contrato de estado.

### Modelo de Datos

OT, estados, fechas de cambio/cierre, evidencia, usuarios y bitácora. Se reutilizan las entidades y repositorios del dominio de Remarketing; esquema definitivo pendiente.

### Seguridad

Reutilizar autenticación, perfilamiento y controles existentes de acceso a datos/documentos (RNF-002); no se crean roles. La matriz concreta de permisos para la operación está pendiente.

### Supuestos

La herramienta mantiene una representación de estados simplificada; no se supone equivalencia con estados Collateral hasta validación.

### Riesgos

Mapeo de estados e integración no definidos pueden marcar una OT como cerrada prematuramente o bloquear la venta.