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
9. Módulos de Construcción para el Equipo de Desarrollo
10. Script de Base de Datos (DDL)
11. Servicios Backend (API) para el frontend React
12. Tabla Comparativa HU-PB-001 vs US001
13. Documento de Solución Técnica

---

# Control de Cambios

## Información General

| Campo                | Valor |
| -------------------- | ----- |
| Proyecto             | 26057_MX_Returns Module |
| Autor                | user-story-analyst |
| Versión             | 1.3 |
| Fecha de Versión    | 2026-11-05 |
| Aprobado por         | Pendiente |
| Fecha de Aprobación | Pendiente |

## Historial de Cambios

| Versión | Motivo del Cambio | Realizado por | Fecha |
| -------- | ----------------- | ------------- | ----- |
| 1.0 | Generación inicial a partir del product backlog consolidado | user-story-analyst | 2026-10-22 |
| 1.1 | Alineación con backlog definitivo, respuestas de dudas, definiciones MVP y prototipo; pendientes visibles | user-story-analyst | 2026-11-04 |
| 1.2 | Detalle de criterios de aceptación con títulos; reglas de negocio clasificadas como confirmadas/propuestas; ambigüedades identificadas; módulos de construcción para desarrollo; script DDL y servicios backend | business-analyst | 2026-11-05 |
| 1.3 | Alineación con US001.docx: criterios de aceptación completos (CA01-CA09), columnas del listado (9 columnas), reglas de negocio (RN01-RN06), requisitos no funcionales (RNF01-RNF06), resolución de conflictos de visibilidad y estatus cancelada, tabla comparativa HU-PB-001 vs US001 | business-analyst | 2026-11-05 |

---

# Historia de Usuario

| Campo                       | Valor |
| --------------------------- | ----- |
| Enlace Jira/Azure DevOps    | Pendiente |
| Resumen                     | Consultar listado de solicitudes devolución de unidades |
| Título de la Historia      | US001_26057_MX_Returns Module_Consultar listado de solicitudes devolución de unidades |
| Requerimiento Funcional     | CMP000-RF001 |
| Estimación                 | Pendiente; no definida en el backlog |
| Sprint                      | Pendiente; no definido |
| Nivel de Impacto de Negocio | Pendiente; no definido |

---

# Descripción

La pantalla concentradora ("Devoluciones") permite al Agente de EOL consultar el listado de solicitudes de devolución registradas, aplicar filtros, ordenar, paginar y descargar resultados a Excel. Se distingue entre reglas confirmadas (origen: US001.docx, aprobadas) y reglas propuestas (origen: prototipo Flujo Ejecutivo_v5_2 1.html, pendientes de validación final).

## Alcance funcional

La historia cubre exclusivamente la **consulta** del listado de solicitudes. Quedan fuera de alcance: captura o modificación de solicitudes, consulta del detalle completo de una unidad (US002), exportación a PDF (US002), carga masiva (US004), definición de perfiles nuevos o matriz de autorización. Las funcionalidades de "Carga masiva" y "Crear registro" se documentan en sus respectivas historias de usuario.

## Columnas del listado (confirmadas en US001.docx AC01)

El listado muestra las siguientes 9 columnas para cada solicitud:

| # | Columna | Descripción |
|---|---------|-------------|
| 1 | ID SOLICITUD | Folio de la solicitud de devolución |
| 2 | TIPO | Tipo de ingreso (Entrega directa / Recolección) |
| 3 | CREACIÓN | Fecha y hora de creación de la solicitud |
| 4 | VIN | Número de identificación del vehículo |
| 5 | GRUPO ECONÓMICO | Grupo económico al que pertenece la unidad |
| 6 | FLOTA | Flota de la unidad |
| 7 | PROVEEDOR | Proveedor asociado a la solicitud |
| 8 | ESTADO | Estatus actual de la solicitud |
| 9 | ÚLT. ACTUALIZACIÓN | Fecha y hora de la última actualización |

## Reglas confirmadas (origen US001.docx, aprobadas)

- **RN01:** Permisos de visualización de información — los usuarios podrán visualizar en el listado tanto las solicitudes registradas por el mismo como las registradas por otros usuarios.
- **RN02:** Estatus de solicitudes que pueden ser consultadas — el listado solamente mostrará aquellas solicitudes con estatus diferente a "cancelada".
- **RN03:** Condiciones para la descarga a Excel — la descarga Excel del listado de devoluciones solamente se podrá llevar a cabo cuando se haya aplicado algún filtrado de información a través de la sección de filtros.

## Reglas propuestas (origen prototipo, pendientes de aprobación funcional)

- **RN04:** Filtros de la maqueta — tipo de ingreso, grupo económico, flota, proveedor, estado y rango de fechas aparecen en el prototipo. Son referencia de diseño y requieren aprobación funcional.
- **RN05:** Paginación — la maqueta muestra opciones 10/25/50/100 por página, pero no consta aprobada como regla de negocio.

## Requisitos No Funcionales (confirmados en US001.docx)

| ID | Nombre | Descripción |
|----|--------|-------------|
| RNF01 | Orden original del listado | El orden original del listado es por la columna CREACIÓN en forma descendente (considerando la fecha y hora de la creación de la solicitud para el ordenamiento). |
| RNF02 | Posibles ordenamientos | El listado se puede ordenar de forma ascendente o descendente por cualquiera de las columnas. Cuando se ordena por TIPO, GRUPO ECONÓMICO, FLOTA, PROVEEDOR o ESTADO, el ordenamiento se combina siempre con la columna CREACIÓN. |
| RNF03 | Paginación | Es posible cambiar la cantidad de registros por pantalla (10, 25, 50 y 100) desde la sección "Filas por página". Es posible navegar de páginas una en una, o ir a la página inicial o final con una sola acción. |
| RNF04 | Limpieza de filtros | Al seleccionar "Limpiar", se eliminan los valores de filtrado y el listado vuelve a su estado inicial (todas las solicitudes ordenadas por CREACIÓN descendente). |
| RNF05 | Nombre de archivo de descarga | El archivo de Excel se llama "Devoluciones_aaaammdd_hhmi.xlsx", donde aaaa=mes, mm=mes, dd=día, hh=hora, mi=minuto de la descarga. |
| RNF06 | Valores seleccionables en filtros | Las listas de filtrado contendrán únicamente información asociada a solicitudes registradas en el sistema. |

## Ambigüedades y contrarídicciones detectadas (requieren decisión antes de construir)

1. **Significado del rango de fechas:** no está definido si filtra por fecha de creación, fecha de solicitud o fecha de actualización de la solicitud.
2. **Alcance de datos por perfil:** aunque RN01 indica que se ven solicitudes propias y de otros, no se define qué campos de cada solicitud son visibles según el perfil del Agente de EOL (matriz de autorización pendiente).
3. **Cifras/estatus del resumen:** no se lista cuáles son los estados aprobados para el proceso de devolución ni cómo se agrupan las cifras (RN02 excluye solo "cancelada").

## Dependencias

- Solicitudes registradas (previamente creadas por US003).
- Catálogos existentes (estados, tipos, proveedores, flotas, grupos económicos).
- Controles de visibilidad por perfil (matriz de autorización pendiente).
- La consulta del detalle y su PDF se cubren en US002.

Trazabilidad: [backlog definitivo (Historias de usuario)](../Insumos/Backlog%20definitivo%20Remarketing%2003112026%20%281%29.xlsx); [definiciones de negocio MVP](../Insumos/MX%20Vehicles%20Returns%20Module%20%E2%80%93%20Validaci%C3%B3n%20de%20Definiciones%20de%20Negocio%20para%20MVP%20%281%29.docx); [respuestas a dudas](../Insumos/Remarketing%20Tool%20-%20Devoluciones%20-%20Dudas%20%281%29.docx); [prototipo](../Insumos/Flujo%20Ejecutivo_v5_2%201.html); [US001 docx](../Insumos/US001_26057_MX_Returns%20Module_Consultar%20listado%20de%20solicitudes%20devoluci%C3%B3n%20de%20unidades.docx).

## Historia

**Como** Agente de EOL

**Quiero** consultar las solicitudes registradas usando filtros y revisar sus cifras por estatus

**Para** localizar y dar seguimiento a los casos que mi perfil me permite visualizar.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL | Ejecuta o consulta la capacidad descrita en la historia, conforme a su perfil. |
| Sistema | Valida, persiste y presenta el resultado conforme a las reglas indicadas. |

---

# Criterios de Aceptación

## CA01 — Consulta de listado de solicitudes con filtros por perfil

**Dado que** un usuario con perfil de Agente de EOL y solicitudes registradas

**Cuando** aplica los filtros configurados y consulta el listado

**Entonces** se muestran únicamente solicitudes visibles para su perfil y que cumplen los filtros.

---

## CA02 — Ordenamiento y paginación del listado

**Dado que** existen resultados en el listado

**Cuando** ordena por una columna y modifica el tamaño de página disponible

**Entonces** se actualizan el orden y el número de filas mostradas; los valores definitivos se confirman con negocio.

---

## CA03 — Descarga del listado a Excel

**Dado que** la consulta devuelve solicitudes

**Cuando** solicita descargar el listado de la consulta

**Entonces** se genera un archivo Excel con los registros de la consulta en pantalla; si no hay registros, no se genera archivo.

---

## CA04 — Cifras por estatus en el resumen del listado

**Dado que** hay solicitudes con distintos estatus

**Cuando** se despliega el resumen del listado

**Entonces** se presentan cifras por estatus conforme a los estados aprobados para el proceso (excluyendo estatus "cancelada" conforme a RN02).

---

## CA05 — Listado vacío cuando no hay solicitudes registradas

**Dado que** aún no han sido registradas solicitudes de devolución de unidades

**Cuando** el Agente de EOL ingresa al módulo de Devoluciones

**Entonces** se muestra la pantalla del listado de Devoluciones sin el listado de solicitudes, presentando un mensaje informando que no hay registros para mostrar, y se muestran las cantidades de solicitudes por cada estatus con valores en cero.

---

## CA06 — Aplicación de filtros con resultados existentes

**Dado que** ya han sido registradas solicitudes de devolución de unidades y el Agente de EOL está consultando el listado

**Cuando** selecciona una combinación de filtros para los que existe información previamente registrada y selecciona la opción "Filtrar"

**Entonces** se muestra la pantalla del listado de Devoluciones con la lista de solicitudes que cumplen con los filtros seleccionados, se siguen mostrando las cantidades totales por estatus, y se presentan las opciones "Descargar", "Carga masiva", "Crear registro" y "Limpiar" habilitadas.

---

## CA07 — Aplicación de filtros sin resultados existentes

**Dado que** ya han sido registradas solicitudes de devolución de unidades y el Agente de EOL está consultando el listado

**Cuando** selecciona una combinación de filtros para los que no existe información previamente registrada y selecciona la opción "Filtrar"

**Entonces** se muestra la pantalla del listado de Devoluciones vacía con un mensaje informando que no hay registros para mostrar, se siguen mostrando las cantidades totales por estatus, y se presentan las opciones "Descargar" deshabilitada, "Carga masiva", "Crear registro" y "Limpiar" habilitadas.

---

## CA08 — Descarga a Excel de solicitudes filtradas

**Dado que** el Agente de EOL está consultando el listado habiendo seleccionado una combinación de filtros para los que sí se encontró información y la opción "Descargar" está activada

**Cuando** selecciona la opción "Descargar"

**Entonces** se descarga un archivo de Excel conteniendo la misma información que se observa en pantalla, conteniendo una pestaña adicional con la información de los filtros aplicados, y el archivo tiene el nombre "Devoluciones_aaaammdd_hhmi.xlsx" (donde aaaa=año, mm=mes, dd=día, hh=hora, mi=minuto de la descarga).

---

## CA09 — Descarga a Excel condicionada a filtro aplicado

**Dado que** el Agente de EOL está consultando el listado de solicitudes

**Cuando** no se ha aplicado ningún filtrado de información a través de la sección de filtros

**Entonces** la opción "Descargar" permanece deshabilitada y no se puede descargar el archivo Excel.

---

# Fuera de Alcance

- Captura o modificación de solicitudes; consulta de la información completa de una unidad; exportación PDF (US002); definición de perfiles nuevos o de la matriz de autorización.

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción | Origen |
| -------- | ------------------ | ----------- | ------ |
| RN01 | Permisos de visualización de información | Los usuarios podrán visualizar en el listado tanto las solicitudes registradas por el mismo como las registradas por otros usuarios. | US001.docx (confirmada) |
| RN02 | Estatus de solicitudes que pueden ser consultadas | El listado solamente mostrará aquellas solicitudes con estatus diferente a "cancelada". | US001.docx (confirmada) |
| RN03 | Condiciones para la descarga a Excel | La descarga Excel del listado de devoluciones solamente se podrá llevar a cabo cuando se haya aplicado algún filtrado de información a través de la sección de filtros. | US001.docx (confirmada) |
| RN04 | Filtros de la maqueta | Tipo, grupo económico, flota, proveedor, estado y fechas aparecen en el prototipo. Son referencia de diseño y requieren aprobación funcional. | Prototipo (propuesta) |
| RN05 | Paginación | La maqueta muestra opciones 10/25/50/100 por página, pero no consta aprobada como regla de negocio. | Prototipo (propuesta) |


---

# Diseños de Pantallas

## Pantalla Principal

Diseño o maqueta de la pantalla principal relacionada con la funcionalidad.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — Pantalla Devoluciones: tabla, filtros, cifras por estatus, estado vacío y carga/descarga. El orden/paginación de la maqueta es referencia no aprobada.

---

## Vista de Detalle

Diseño o maqueta que muestra el detalle de la información.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — No se define una vista de detalle dentro de esta historia; corresponde a US002.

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
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — Descarga Excel del listado en pantalla; layout visual no aprobado.

---

## Estado Sin Información

Diseño que se mostrará cuando no existan datos disponibles.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — Pantalla Devoluciones: mensaje de listado vacío.

---

## Mensajes de Error y Validaciones

Diseño de mensajes de error, advertencias y validaciones del sistema.

**Referencia:**

* Enlace: No definido
* Imagen: No definida
* Archivo: [Flujo Ejecutivo_v5_2 1.html](../Insumos/Flujo%20Ejecutivo_v5_2%201.html) — El prototipo muestra controles de validación de filtros; mensajes definitivos pendientes.

---

## Aprobación de Diseño

| Campo                | Valor |
| -------------------- | ----- |
| Aprobado por         |       |
| Rol                  |       |
| Fecha de Aprobación |       |

---

# Módulos de Construcción para el Equipo de Desarrollo

La funcionalidad se divide en módulos independientes para que el equipo de desarrollo pueda construirlos y probarlos por separado.

## Módulo 1 — Consulta de listado con filtros y visibilidad por perfil

**Objetivo:** Recuperar el listado de solicitudes de devolución aplicando filtros y respetando las reglas de negocio (excluyendo estatus "cancelada", mostrando solicitudes propias y de otros usuarios).

**Entradas:** Filtros (tipo de ingreso, grupo económico, flota, proveedor, estado, rango de fechas), número de página, tamaño de página, columna de ordenamiento, dirección de orden.

**Salidas:** Listado paginado de solicitudes con las 9 columnas definidas (ID SOLICITUD, TIPO, CREACIÓN, VIN, GRUPO ECONÓMICO, FLOTA, PROVEEDOR, ESTADO, ÚLT. ACTUALIZACIÓN), total de registros, total de páginas, cifras por estatus.

**Reglas aplicables:** RN01, RN02, RN04, RN05, RNF01, RNF02, RNF03, RNF06.

**Criterios de aceptación:** CA01, CA02, CA04, CA06, CA07.

**Servicios backend relacionados:** `obtenerListadoSolicitudes`, `contarSolicitudesPorFiltro`, `obtenerCifrasPorEstatus`, `obtenerVisibilidadPerfil`.

---

## Módulo 2 — Descarga de listado a Excel

**Objetivo:** Generar y descargar un archivo Excel con los registros del listado filtrado, incluyendo una pestaña adicional con los filtros aplicados.

**Entradas:** Mismos filtros y criterios de la consulta actual, condición de que se haya aplicado al menos un filtro.

**Salidas:** Archivo Excel (`.xlsx`) con los registros y pestaña de filtros; nombre de archivo "Devoluciones_aaaammdd_hhmi.xlsx"; si no hay registros o no se aplicó filtro, no se genera archivo.

**Reglas aplicables:** RN02, RN03, RNF05.

**Criterios de aceptación:** CA03, CA08, CA09.

**Servicios backend relacionados:** `descargarListadoExcel`.

---

## Módulo 3 — Resumen de cifras por estatus

**Objetivo:** Mostrar el resumen del listado con cifras agrupadas por estatus de solicitud (excluyendo "cancelada").

**Entradas:** Filtros aplicados (opcional).

**Salidas:** Conteo de solicitudes por cada estatus aprobado del proceso (excepto cancelada).

**Reglas aplicables:** RN01, RN02.

**Criterios de aceptación:** CA04, CA05 (valores en cero cuando no hay registros).

**Servicios backend relacionados:** `obtenerCifrasPorEstatus`.

---

# Script de Base de Datos (DDL)

Script SQL para crear las tablas y vistas que soportan la consulta de listado de solicitudes de devolución de unidad.

```sql
-- ============================================
-- Tabla: SOLICITUD_DE_DEVOLUCION
-- Registro principal de solicitudes de devolución
-- ============================================
CREATE TABLE SOLICITUD_DE_DEVOLUCION (
    folio VARCHAR(20) NOT NULL,
    folioPrefijo CHAR(1) NOT NULL CHECK (folioPrefijo IN ('E', 'R')),
    tipoIngreso VARCHAR(20) NOT NULL CHECK (tipoIngreso IN ('Entrega directa', 'Recoleccion')),
    fechaCreacion DATETIME NOT NULL DEFAULT GETDATE(),
    vin VARCHAR(17) NOT NULL,
    email VARCHAR(255) NOT NULL,
    placa VARCHAR(20) NOT NULL,
    plateType VARCHAR(20) NOT NULL CHECK (plateType IN ('Carga', 'Particular', 'Federal')),
    estadoPlaca VARCHAR(100) NOT NULL,
    motivo VARCHAR(100) NOT NULL,
    estatus VARCHAR(50) NOT NULL DEFAULT 'Pendiente',
    fechaActualizacion DATETIME NULL,
    grupoEconomico VARCHAR(200) NULL,
    flota VARCHAR(100) NULL,
    proveedor VARCHAR(100) NULL,
    fechaSolicitud DATETIME NULL,
    CONSTRAINT PK_SOLICITUD_DE_DEVOLUCION PRIMARY KEY (folio)
);

-- ============================================
-- Tabla: ESTADO_SOLICITUD
-- Catálogo de estatus de solicitud (excluye 'cancelada' del listado por RN02)
-- ============================================
CREATE TABLE ESTADO_SOLICITUD (
    nombre VARCHAR(50) NOT NULL,
    mostrarEnListado BIT NOT NULL DEFAULT 1,
    CONSTRAINT PK_ESTADO_SOLICITUD PRIMARY KEY (nombre)
);

-- ============================================
-- Tabla: UNIDAD_VEHICULO
-- Datos de la unidad vinculados al VIN
-- ============================================
CREATE TABLE UNIDAD_VEHICULO (
    vin VARCHAR(17) NOT NULL,
    grupoEconomico VARCHAR(200) NOT NULL,
    flota VARCHAR(100) NOT NULL,
    anio INT NOT NULL,
    marca VARCHAR(100) NOT NULL,
    modelo VARCHAR(100) NOT NULL,
    version VARCHAR(100) NOT NULL,
    CONSTRAINT PK_UNIDAD_VEHICULO PRIMARY KEY (vin)
);

-- ============================================
-- Tabla: CATALOGO_TIPOS_INGRESO
-- Catálogo de tipos de ingreso
-- ============================================
CREATE TABLE CATALOGO_TIPOS_INGRESO (
    valor VARCHAR(50) NOT NULL,
    CONSTRAINT PK_CATALOGO_TIPOS_INGRESO PRIMARY KEY (valor)
);

-- ============================================
-- Tabla: CATALOGO_PROVEEDORES
-- Catálogo de proveedores
-- ============================================
CREATE TABLE CATALOGO_PROVEEDORES (
    nombre VARCHAR(100) NOT NULL,
    CONSTRAINT PK_CATALOGO_PROVEEDORES PRIMARY KEY (nombre)
);

-- ============================================
-- Tabla: CATALOGO_FLOTAS
-- Catálogo de flotas
-- ============================================
CREATE TABLE CATALOGO_FLOTAS (
    nombre VARCHAR(100) NOT NULL,
    CONSTRAINT PK_CATALOGO_FLOTAS PRIMARY KEY (nombre)
);

-- ============================================
-- Tabla: CATALOGO_GRUPOS_ECONOMICOS
-- Catálogo de grupos económicos
-- ============================================
CREATE TABLE CATALOGO_GRUPOS_ECONOMICOS (
    nombre VARCHAR(200) NOT NULL,
    CONSTRAINT PK_CATALOGO_GRUPOS_ECONOMICOS PRIMARY KEY (nombre)
);

-- ============================================
-- Tabla: PERFIL_USUARIO
-- Perfiles de usuario con controles de visibilidad
-- ============================================
CREATE TABLE PERFIL_USUARIO (
    idPerfil INT NOT NULL IDENTITY(1,1),
    nombrePerfil VARCHAR(100) NOT NULL,
    puedeVerTodasSolicitudes BIT NOT NULL DEFAULT 1,
    puedeVerSoloPropias BIT NOT NULL DEFAULT 0,
    CONSTRAINT PK_PERFIL_USUARIO PRIMARY KEY (idPerfil)
);

-- ============================================
-- Tabla: USUARIO_PERFIL
-- Relación usuario-perfil
-- ============================================
CREATE TABLE USUARIO_PERFIL (
    idUsuario VARCHAR(100) NOT NULL,
    idPerfil INT NOT NULL,
    CONSTRAINT PK_USUARIO_PERFIL PRIMARY KEY (idUsuario, idPerfil),
    CONSTRAINT FK_USUARIO_PERFIL_PERFIL FOREIGN KEY (idPerfil) REFERENCES PERFIL_USUARIO(idPerfil)
);

-- ============================================
-- Vista: VISTA_LISTADO_SOLICITUDES
-- Vista para consulta paginada (excluye estatus 'cancelada' por RN02)
-- ============================================
CREATE VIEW VISTA_LISTADO_SOLICITUDES AS
SELECT
    s.folio,
    s.folioPrefijo,
    s.tipoIngreso,
    s.fechaCreacion,
    s.vin,
    s.email,
    s.placa,
    s.plateType,
    s.estadoPlaca,
    s.motivo,
    s.estatus,
    s.fechaActualizacion,
    s.grupoEconomico,
    s.flota,
    s.proveedor,
    s.fechaSolicitud
FROM SOLICITUD_DE_DEVOLUCION s
WHERE s.estatus <> 'cancelada';

-- ============================================
-- Índices para optimizar consultas frecuentes
-- ============================================
CREATE INDEX IX_SOLICITUD_ESTATUS ON SOLICITUD_DE_DEVOLUCION(estatus);
CREATE INDEX IX_SOLICITUD_FECHA_CREACION ON SOLICITUD_DE_DEVOLUCION(fechaCreacion);
CREATE INDEX IX_SOLICITUD_VIN ON SOLICITUD_DE_DEVOLUCION(vin);
CREATE INDEX IX_SOLICITUD_PLACA ON SOLICITUD_DE_DEVOLUCION(placa);
CREATE INDEX IX_SOLICITUD_TIPO_INGRESO ON SOLICITUD_DE_DEVOLUCION(tipoIngreso);
CREATE INDEX IX_SOLICITUD_GRUPO_ECONOMICO ON SOLICITUD_DE_DEVOLUCION(grupoEconomico);
CREATE INDEX IX_SOLICITUD_FLOTA ON SOLICITUD_DE_DEVOLUCION(flota);
CREATE INDEX IX_SOLICITUD_PROVEEDOR ON SOLICITUD_DE_DEVOLUCION(proveedor);
CREATE INDEX IX_SOLICITUD_FECHA_ACTUALIZACION ON SOLICITUD_DE_DEVOLUCION(fechaActualizacion);

-- ============================================
-- Función: obtenerCifrasPorEstatus
-- Retorna conteo de solicitudes por estatus aplicando filtros (excluye 'cancelada')
-- ============================================
CREATE FUNCTION dbo.obtenerCifrasPorEstatus (
    @tipoIngreso VARCHAR(20) = NULL,
    @grupoEconomico VARCHAR(200) = NULL,
    @flota VARCHAR(100) = NULL,
    @proveedor VARCHAR(100) = NULL,
    @estadoPlaca VARCHAR(100) = NULL,
    @fechaDesde DATETIME = NULL,
    @fechaHasta DATETIME = NULL
)
RETURNS TABLE
AS
RETURN
SELECT
    s.estatus,
    COUNT(*) AS total
FROM SOLICITUD_DE_DEVOLUCION s
WHERE s.estatus <> 'cancelada'
  AND (@tipoIngreso IS NULL OR s.tipoIngreso = @tipoIngreso)
  AND (@grupoEconomico IS NULL OR s.grupoEconomico = @grupoEconomico)
  AND (@flota IS NULL OR s.flota = @flota)
  AND (@proveedor IS NULL OR s.proveedor = @proveedor)
  AND (@estadoPlaca IS NULL OR s.estadoPlaca = @estadoPlaca)
  AND (@fechaDesde IS NULL OR s.fechaCreacion >= @fechaDesde)
  AND (@fechaHasta IS NULL OR s.fechaCreacion <= @fechaHasta)
GROUP BY s.estatus;
```

---

# Servicios Backend (API) para el frontend React

Listado de servicios backend que debe desarrollar el equipo para que el frontend React los consuma. Cada servicio expone un endpoint REST y devuelve respuestas JSON estandarizadas.

| # | Servicio | Endpoint | Método | Descripción | Módulo relacionado |
|---|----------|----------|--------|-------------|--------------------|
| 1 | `obtenerListadoSolicitudes` | `/api/solicitudes` | GET | Recupera el listado paginado de solicitudes aplicando filtros y excluyendo estatus "cancelada" (RN02). Devuelve las 9 columnas definidas. | Módulo 1 |
| 2 | `contarSolicitudesPorFiltro` | `/api/solicitudes/contar` | GET | Retorna el total de registros que coinciden con los filtros aplicados (para paginación, RNF03). | Módulo 1 |
| 3 | `obtenerCifrasPorEstatus` | `/api/solicitudes/cifras-estatus` | GET | Retorna el conteo de solicitudes agrupado por estatus (excluyendo "cancelada"), aplicando filtros opcionales. | Módulo 3 |
| 4 | `descargarListadoExcel` | `/api/solicitudes/descargar-excel` | GET | Genera y devuelve un archivo Excel con los registros filtrados y una pestaña adicional con los filtros aplicados. Solo habilitado si se aplicó al menos un filtro (RN03). Nombre: "Devoluciones_aaaammdd_hhmi.xlsx" (RNF05). | Módulo 2 |
| 5 | `obtenerCatalogoEstados` | `/api/catalogo/estados` | GET | Obtiene el catálogo de estados de solicitud y estados de placa (excluye "cancelada" del listado por RN02). | Módulo 1 |
| 6 | `obtenerCatalogoTiposIngreso` | `/api/catalogo/tipos-ingreso` | GET | Obtiene los tipos de ingreso: Entrega directa, Recolección. | Módulo 1 |
| 7 | `obtenerCatalogoProveedores` | `/api/catalogo/proveedores` | GET | Obtiene el catálogo de proveedores (solo valores con solicitudes registradas, RNF06). | Módulo 1 |
| 8 | `obtenerCatalogoFlotas` | `/api/catalogo/flotas` | GET | Obtiene el catálogo de flotas (solo valores con solicitudes registradas, RNF06). | Módulo 1 |
| 9 | `obtenerCatalogoGruposEconomicos` | `/api/catalogo/grupos-economicos` | GET | Obtiene el catálogo de grupos económicos (solo valores con solicitudes registradas, RNF06). | Módulo 1 |
| 10 | `limpiarFiltros` | `/api/solicitudes/limpiar-filtros` | POST | Limpia todos los valores de filtrado y retorna el listado inicial ordenado por CREACIÓN descendente (RNF04). | Módulo 1 |

**Respuesta estandarizada (éxito):**
```json
{
  "exito": true,
  "codigo": 200,
  "mensaje": "Operación exitosa",
  "datos": { ... },
  "errores": []
}
```

**Respuesta estandarizada (listado paginado):**
```json
{
  "exito": true,
  "codigo": 200,
  "mensaje": "Listado recuperado",
  "datos": {
    "items": [
      {
        "folio": "E000151",
        "folioPrefijo": "E",
        "tipoIngreso": "Entrega directa",
        "fechaCreacion": "2026-11-05T10:30:00",
        "vin": "3N1CN7AD5KL123456",
        "email": "flotas@empresa.com",
        "placa": "ABC-123",
        "plateType": "Particular",
        "estadoPlaca": "Ciudad de México",
        "motivo": "Término de arrendamiento",
        "estatus": "Pendiente",
        "fechaActualizacion": null,
        "grupoEconomico": "Transportes del Norte",
        "flota": "M1183",
        "proveedor": "Proveedor A",
        "fechaSolicitud": null
      }
    ],
    "totalRegistros": 145,
    "paginaActual": 1,
    "totalPaginas": 15,
    "tamanoPagina": 10
  },
  "errores": []
}
```

**Respuesta estandarizada (cifras por estatus):**
```json
{
  "exito": true,
  "codigo": 200,
  "mensaje": "Cifras por estatus recuperadas",
  "datos": [
    { "estatus": "Pendiente", "total": 45 },
    { "estatus": "En proceso", "total": 30 },
    { "estatus": "Completado", "total": 70 }
  ],
  "errores": []
}
```

**Error de validación:**
```json
{
  "exito": false,
  "codigo": 400,
  "mensaje": "Errores de validación",
  "datos": null,
  "errores": [
    { "campo": "fechaDesde", "mensaje": "La fecha desde no puede ser posterior a la fecha hasta" }
  ]
}
```

**Error de negocio (descarga sin filtro):**
```json
{
  "exito": false,
  "codigo": 400,
  "mensaje": "No se puede descargar sin aplicar al menos un filtro",
  "datos": null,
  "errores": [
    { "campo": "descargar", "mensaje": "La descarga a Excel requiere aplicar al menos un filtro (RN03)" }
  ]
}
```

# Tabla Comparativa HU-PB-001 vs US001

## 1. Resumen Ejecutivo

| Aspecto | HU-PB-001 | US001.docx |
|---------|-----------|------------|
| Autor | user-story-analyst / business-analyst | Guijarro, Gabriel |
| Versión | 1.3 | 1.0 |
| Fecha | 2026-11-05 | 11/04/2026 |
| Estado | Propuesta para revisión (no aprobada) | Creación del documento (pendiente aprobación) |
| Requerimiento Funcional | CMP000-RF001 | RF01 |
| Nivel de Impacto | Pendiente | Muy Alta |

---

## 2. Criterios de Aceptación — Comparación Detallada

| ID HU-PB-001 | Criterio (HU-PB-001) | ID US001 | Criterio (US001.docx) | Estado |
|--------------|----------------------|----------|----------------------|--------|
| CA01 | Consulta de listado con filtros por perfil | AC01 | Ingreso a la consulta cuando existen solicitudes previamente registradas | Parcial |
| CA02 | Ordenamiento y paginación | AC01 / AC03 / AC04 | Orden por columna CREACIÓN descendente (RNF01), paginación 10/25/50/100 (RNF03), ordenamiento por cualquier columna (RNF02) | Parcial |
| CA03 | Descarga a Excel | AC05 | Descargar Excel con misma información + pestaña de filtros + nombre "Devoluciones_aaaammdd_hhmi.xlsx" (RNF05) | Parcial |
| CA04 | Cifras por estatus | AC01 / AC02 / AC03 / AC04 | Cantidad total de solicitudes por estatus (Descripción + cantidad), valores en cero si no hay registros | Coincide |
| CA05 | Listado vacío sin registros | AC02 | Ingreso cuando no hay registros: mensaje de listado vacío, cantidades en cero | Solo en HU-PB-001 (nuevo) |
| CA06 | Filtros con resultados | AC03 | Filtros con resultados: botón "Limpiar" habilitado, "Descargar" habilitada | Solo en HU-PB-001 (nuevo) |
| CA07 | Filtros sin resultados | AC04 | Filtros sin resultados: "Descargar" deshabilitada, "Limpiar" habilitada | Solo en HU-PB-001 (nuevo) |
| CA08 | Descarga a Excel con filtros | AC05 | Descargar Excel con pestaña de filtros y nombre formato fecha-hora | Solo en HU-PB-001 (nuevo) |
| CA09 | Descarga condicionada a filtro | RN03, AC05 | "Descargar" solo habilitada si se aplicó filtrado | Solo en HU-PB-001 (nuevo) |

**Criterios solo en US001 (sin equivalente dedicado en HU-PB-001):** Ninguno. Todos los AC01-AC05 de US001 tienen al menos un criterio equivalente en HU-PB-001 (CA01-CA09).

---

## 3. Reglas de Negocio — Comparación

| ID US001 | Regla (US001.docx) | ID HU-PB-001 | Regla (HU-PB-001) | Estado |
|----------|-------------------|--------------|-------------------|--------|
| RN01 | Permisos de visualización: usuarios ven solicitudes propias y de otros | RN01 | Permisos de visualización de información — usuarios ven solicitudes propias y de otros | Coincide |
| RN02 | Estatus consultables: solo diferente a cancelada | RN02 | Estatus de solicitudes que pueden ser consultadas — excluye "cancelada" | Coincide |
| RN03 | Descarga Excel solo si se aplicó filtrado | RN03 | Condiciones para la descarga a Excel — solo con filtro aplicado | Coincide |
| — | — | RN04 | Filtros de la maqueta (referencia de diseño) | Solo en HU-PB-001 |
| — | — | RN05 | Paginación 10/25/50/100 (propuesta) | Solo en HU-PB-001 |

**Conflicto resuelto:** En la versión 1.2 de HU-PB-001 había un conflicto en RN01 (decía "limitar por perfil") vs US001 (decía "ver propias y de otros"). En la versión 1.3 se adoptó la regla de US001: los usuarios ven solicitudes propias y de otros.

---

## 4. Requisitos No Funcionales — Comparación

| ID US001 | RNF (US001.docx) | ID HU-PB-001 | RNF (HU-PB-001) | Estado |
|----------|-----------------|--------------|-----------------|--------|
| RNF01 | Orden original por CREACIÓN descendente | RNF01 | Orden original del listado por CREACIÓN descendente | Coincide |
| RNF02 | Ordenamiento asc/desc por cualquier columna (combinado con CREACIÓN) | RNF02 | Posibles ordenamientos (asc/desc, combinado con CREACIÓN) | Coincide |
| RNF03 | Paginación 10/25/50/100, ir a página inicial/final | RNF03 | Paginación (10/25/50/100, navegación de páginas) | Coincide |
| RNF04 | Limpieza de filtros ("Limpiar") | RNF04 | Limpieza de filtros (vuelve a estado inicial) | Coincide |
| RNF05 | Nombre archivo "Devoluciones_aaaammdd_hhmi.xlsx" | RNF05 | Nombre de archivo de descarga | Coincide |
| RNF06 | Valores de filtrado solo con información de solicitudes registradas | RNF06 | Valores seleccionables en campos de filtrado | Coincide |

---

## 5. Columnas del Listado — Comparación

| Columna | US001.docx (AC01) | HU-PB-001 | Estado |
|---------|-------------------|-----------|--------|
| ID SOLICITUD | Sí | Sí | Coincide |
| TIPO | Sí | Sí | Coincide |
| CREACIÓN | Sí | Sí | Coincide |
| VIN | Sí | Sí | Coincide |
| GRUPO ECONÓMICO | Sí | Sí | Coincide |
| FLOTA | Sí | Sí | Coincide |
| PROVEEDOR | Sí | Sí | Coincide |
| ESTADO | Sí | Sí | Coincide |
| ÚLT. ACTUALIZACIÓN | Sí | Sí | Coincide |

---

## 6. Botones y Opciones de Interfaz — Comparación

| Elemento | US001.docx | HU-PB-001 | Estado |
|----------|------------|-----------|--------|
| "Descargar" | Habilitada si hay resultados/filtro; deshabilitada si vacío | Habilitada solo si se aplicó filtro (RN03) | Coincide |
| "Carga masiva" | Habilitada (fuera de alcance, US004) | Fuera de alcance | Coincide |
| "Crear registro" | Habilitada (fuera de alcance, US003) | Fuera de alcance | Coincide |
| "Limpiar" | Habilitada cuando hay filtros aplicados | Habilitada (RNF04, CA06, CA07) | Coincide |

---

## 7. Elementos Exclusivos de HU-PB-001 (no en US001.docx)

| Elemento | Descripción |
|----------|-------------|
| Script DDL completo | 9 tablas, 1 vista, 1 función SQL, 9 índices |
| Servicios backend API | 10 servicios REST con endpoints y ejemplos JSON |
| Módulos de construcción | 3 módulos divididos para desarrollo |
| Tabla ESTADO_SOLICITUD | Catálogo de estatus con indicador mostrarEnListado |
| Función obtenerCifrasPorEstatus | Función SQL para conteo por estatus con filtros (excluye cancelada) |
| Ambigüedades detectadas | 3 ambigüedades documentadas (rango de fechas, alcance por perfil, cifras/estatus) |
| Tabla comparativa | Esta tabla comparativa HU-PB-001 vs US001 |

---

## 8. Elementos Exclusivos de US001.docx (no en HU-PB-001)

| Elemento | ID US001 | Descripción |
|----------|----------|-------------|
| Ninguno | — | Todos los elementos de US001 tienen equivalente en HU-PB-001 (versión 1.3) |

---

## 9. Recomendaciones para futuros ajustes

1. **Definir estados aprobados:** RN02 excluye solo "cancelada", pero no se lista cuáles son los estados válidos del proceso de devolución. Pendiente de negocio.
2. **Definir significado del rango de fechas:** No está claro si filtra por fecha de creación, solicitud o actualización. Pendiente de negocio.
3. **Definir alcance de datos por perfil:** Aunque RN01 indica que se ven solicitudes propias y de otros, no se define qué campos son visibles según el perfil. Pendiente de matriz de autorización.


* URL:
* Repositorio:
* Documento:

---

## Consideraciones Técnicas

### Arquitectura

Reutilizar los templates y la arquitectura existentes de Front-End y Back-End (RNF-001); detalle técnico pendiente.

### APIs e Integaciones

Lectura de solicitudes y mecanismos existentes de autenticación, perfilamiento y acceso a datos. Contratos y matriz de autorización pendientes. Los servicios REST listados en la sección 11 deben implementarse siguiendo el estándar de respuesta JSON definido.

### Modelo de Datos

El esquema se define en el Script DDL (sección 10). Entidades principales: SOLICITUD_DE_DEVOLUCION, ESTADO_SOLICITUD, UNIDAD_VEHICULO, catálogos (TIPOS_INGRESO, PROVEEDORES, FLOTAS, GRUPOS_ECONOMICOS), PERFIL_USUARIO, USUARIO_PERFIL. Vista: VISTA_LISTADO_SOLICITUDES (excluye estatus "cancelada"). Función: obtenerCifrasPorEstatus.

### Seguridad

Reutilizar autenticación, perfilamiento y controles existentes de acceso a datos/documentos (RNF-002); no se crean roles. La matriz concreta de permisos para la operación está pendiente. Conforme a RN01, los usuarios pueden ver solicitudes propias y de otros usuarios.

### Supuestos

- Se reutilizan los mecanismos existentes de autenticación, perfilamiento y acceso a datos; no se crean roles nuevos.
- El estatus "cancelada" se excluye del listado (RN02).
- La descarga a Excel requiere al menos un filtro aplicado (RN03).
- Los valores de los catálogos de filtrado solo incluyen información asociada a solicitudes registradas (RNF06).

### Riesgos

Si los estados aprobados, el significado del rango de fechas o el alcance de datos por perfil no se definen, la consulta podría mostrar información incompleta o inconsistentes. Si la matriz de autorización no se define, podría exponer información de solicitudes de otros usuarios de forma no intencionada.