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
| Resumen                     | Registrar masivamente solicitudes de devolución de unidades |
| Título de la Historia      | US004_26057_MX_Returns Module_Registrar masivamente solicitudes de devolución de unidades |
| Requerimiento Funcional     | CMP000-RF002 |
| Estimación                 | Pendiente; no definida en el backlog |
| Sprint                      | Pendiente; no definido |
| Nivel de Impacto de Negocio | Pendiente; no definido |

---

# Descripción

El backlog definitivo contempla layout, validación por registro, rechazo integral si hay errores y reporte de errores por renglón y columna. La regla de hasta 1000 solicitudes y carga con confirmación consta también en el backlog consolidado.

Dependencias: US003 define los datos/reglas de la solicitud individual; mecanismos existentes de carga masiva y consultas a Element/catálogos.

Análisis: propuesta para revisión; no aprobada. Layout, columnas, formato permitido, tamaño máximo, tratamiento del encabezado y detalle de validación contra catálogos. El prototipo muestra .xlsx/.xls/.csv y 10 MB, pero no los establece como regla aprobada.

Trazabilidad: [backlog definitivo (Historias de usuario)](../Insumos/Backlog%20definitivo%20Remarketing%2003112026%20%281%29.xlsx); [definiciones de negocio MVP](../Insumos/MX%20Vehicles%20Returns%20Module%20%E2%80%93%20Validaci%C3%B3n%20de%20Definiciones%20de%20Negocio%20para%20MVP%20%281%29.docx); [respuestas a dudas](../Insumos/Remarketing%20Tool%20-%20Devoluciones%20-%20Dudas%20%281%29.docx); [prototipo](../Insumos/Flujo%20Ejecutivo_v5_2%201.html).

## Historia

**Como** Agente de EOL

**Quiero** cargar un archivo con varias solicitudes de devolución

**Para** registrar en una operación las unidades elegibles y detectar todos los errores antes de aplicarlo.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL | Ejecuta o consulta la capacidad descrita en la historia, conforme a su perfil. |
| Sistema | Valida, persiste y presenta el resultado conforme a las reglas indicadas. |

---

# Criterios de Aceptación

## CA01

**Dado que** el Agente de EOL solicita el layout de carga

**Cuando** descarga la plantilla

**Entonces** el sistema entrega el layout que negocio haya aprobado.

---

## CA02

**Dado que** se selecciona un archivo con hasta 1000 solicitudes

**Cuando** el sistema valida el archivo y cada fila

**Entonces** se reportan todos los errores encontrados por fila y columna; no se registra ninguna solicitud si existe al menos un error.

---

## CA03

**Dado que** el archivo está vacío, supera 1000 solicitudes, contiene VIN duplicados o datos inválidos

**Cuando** se ejecuta la validación

**Entonces** se rechaza el archivo completo, sin registros parciales, y se informa el motivo correspondiente.

---

## CA04

**Dado que** todas las filas son válidas

**Cuando** el usuario confirma la carga

**Entonces** se registran todas las solicitudes del archivo; se muestra el resultado y no se excede el límite de 1000.

---

# Fuera de Alcance

- Captura individual de una solicitud (US003), mantenimiento de plantilla de reglas/catálogos y carga parcial de registros válidos.

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01 | Límite de carga | Un archivo puede incluir hasta 1000 solicitudes; si excede el límite se rechaza completo. |
| RN02 | Atomicidad de carga | No se registran parcialmente las filas: si hay uno o más errores, se rechaza la carga completa. |
| RN03 | Validación integral | Se validan estructura, campos obligatorios, tipos, placas/código postal, duplicados, existencia/eligibilidad del VIN, devolución previa, proceso de venta EOL y catálogos. |
| RN04 | Reporte de errores | Se reportan todos los errores indicando renglón y columna. |
| RN05 | Formato y peso | .xlsx/.xls/.csv y 10 MB aparecen en la maqueta; formatos/tamaño no están confirmados por el backlog y quedan pendientes. |
| RN06 | Layout de ejemplo | El código de maqueta valida CSV con columnas VIN, Cliente y Flota, VIN de 17 caracteres y una lista fija de flotas de muestra. No es el layout ni catálogo de negocio aprobado y no sustituye las validaciones del backlog definitivo. |

---

# Diseños de Pantallas

## Pantalla Principal

Diseño o maqueta de la pantalla principal relacionada con la funcionalidad.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — Pantalla Devoluciones, opción Carga masiva: descarga de plantilla, selección de archivo, reporte descargable de errores. Formatos/tamaño visibles son propuesta de maqueta.

---

## Vista de Detalle

Diseño o maqueta que muestra el detalle de la información.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — No se define una vista de detalle específica.

---

## Ventanas Modales

Representación de ventanas emergentes, confirmaciones o formularios secundarios.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — Carga masiva en la pantalla Devoluciones; confirmación y resultado de carga en la maqueta.

---

## Exportaciones

Ejemplo de salida esperada para archivos exportados (Excel, PDF, CSV, etc.).

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — Descarga de plantilla y reporte de errores por fila/columna.

---

## Estado Sin Información

Diseño que se mostrará cuando no existan datos disponibles.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — La validación de archivo vacío se rechaza; diseño del mensaje pendiente.

---

## Mensajes de Error y Validaciones

Diseño de mensajes de error, advertencias y validaciones del sistema.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — La maqueta muestra errores por línea y columna y descarga del reporte; textos finales sujetos a validación.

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

Mecanismo existente de carga masiva; búsquedas de VIN, cliente/flota y validación de catálogos/parámetros. Contratos pendientes.

### Modelo de Datos

Archivo de carga, filas de solicitud/unidad, errores por fila/columna y registros de solicitud. Esquema/layout aprobado pendiente. Se reutilizan las entidades y repositorios del dominio de Remarketing; esquema definitivo pendiente.

### Seguridad

Reutilizar autenticación, perfilamiento y controles existentes de acceso a datos/documentos (RNF-002); no se crean roles. La matriz concreta de permisos para la operación está pendiente.

### Supuestos

El máximo de 1000 se interpreta como solicitudes del archivo, sin incluir encabezado; confirmar si el cómputo debe considerar encabezados.

### Riesgos

Sin layout y reglas aprobados, los archivos no pueden validarse de manera reproducible; mezclar formatos de prototipo con requisitos podría crear incompatibilidades.