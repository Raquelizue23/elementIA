# Plantilla de Historia de Usuario

## Índice

1. Control de Cambios
2. Historia de Usuario
3. Descripción
4. Roles Involucrados
5. Criterios de Aceptación
6. Fuera de Alcance
7. Reglas de Negocio
8. Requisitos No Funcionales
9. Diseños de Pantallas
10. Módulos de Construcción para el Equipo de Desarrollo
11. Script de Base de Datos (DDL)
12. Servicios Backend (API) para el frontend React
13. Documento de Solución Técnica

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
| ------- | ----------------- | ------------- | ----- |
| 1.0 | Refinamiento de US003_1 "Validar e identificar unidad" a partir del docx de origen; criterios de aceptación completos, reglas de negocio y requisitos no funcionales | business-analyst | 2026-11-06 |

---

# Historia de Usuario

| Campo                       | Valor |
| --------------------------- | ----- |
| Enlace Jira/Azure DevOps    | Pendiente |
| Resumen                     | Validar e identificar unidad para registro de solicitud de devolución |
| Título de la Historia      | US003_26057_MX_Returns Module_Validar e identificar unidad |
| Requerimiento Funcional     | RF033 |
| Estimación                 | Pendiente; no definida en el backlog |
| Sprint                      | Pendiente; no definido |
| Nivel de Impacto de Negocio | Alta |

---

# Descripción

La capacidad "Validar e identificar unidad" permite al Agente de EOL capturar el VIN de una unidad, validar su elegibilidad para el proceso de devolución y recuperar los datos identificados de la unidad (grupo económico, flota, año, marca, modelo y versión) cuando la validación es exitosa. Esta es la primera sección del flujo de "Crear registro" (US003).

Se distingue entre reglas confirmadas (origen: US003_1.docx, aprobadas) y aspectos pendientes de validación.

## Alcance funcional

La historia cubre exclusivamente la captura, validación e identificación de la unidad por VIN. Quedan fuera de alcance: captura de correo, placa, documentación, motivo, ubicación, odómetro/telemetría, tipo de ingreso, tenencias y daños (estas secciones corresponden al flujo completo de "Crear registro" documentado en HU-PB-003).

## Reglas confirmadas (origen US003_1.docx)

- **RN01:** Validación de VIN para generar solicitudes de devolución — el sistema permite crear solicitud únicamente cuando: (1) el VIN existe en registros de Element dentro de FSP, (2) la unidad tiene estatus elegible para devolución, (3) no existe solicitud de devolución activa para el VIN, (4) no existe solicitud previamente cerrada para el mismo proceso, (5) no existe proceso de venta con pago procesado. Si alguna condición no se cumple, se impide la creación y se muestra mensaje de validación.
- **RN02:** Validación de longitud y completado de VIN — el VIN debe contener exactamente 17 caracteres. Para unidades tipo montacargas, doble piso, caja seca, caja refrigerada, dolly y transpaleta con menos de 17 caracteres, se completan los faltantes al inicio con la letra "X".
- **NR03 (renumerado a RN03 en esta HU):** Validación del tercer carácter del VIN — el tercer carácter debe ser "E" o "L"; de lo contrario, la unidad no es sujeta a devolución.

## Reglas propuestas (pendientes de aprobación funcional)

- Ninguna identificada adicional a las confirmadas.

## Requisitos No Funcionales (confirmados en US003_1.docx)

| ID | Nombre | Descripción |
|----|--------|-------------|
| RNF01 | Normalización automática del VIN | Al seleccionar "Validar VIN", el sistema completa automáticamente con "X" a la izquierda cualquier VIN menor a 17 caracteres hasta alcanzar 17 posiciones, antes de ejecutar la validación. Ejemplo: 1234567890123 → XXXX1234567890123. |
| RNF02 | Gestión de completitud de captura | La aplicación debe proporcionar mecanismos visuales que informen el número de campos obligatorios pendientes mediante contador y enlace "Ver pendientes". El sistema no habilitará "Crear solicitud" hasta que todos los campos obligatorios estén completos y las validaciones funcionales y de negocio se encuentren cumplidas. El cálculo se realiza en tiempo real. |

## Ambigüedades y contrarídicciones detectadas (requieren decisión antes de construir)

1. **Inconsistencia en ID de regla de negocio:** El docx usa "NR03" para la validación del tercer carácter del VIN, mientras que las demás reglas usan el prefijo "RN". Se propone renumerar a RN03 para consistencia.
2. **Falta de criterios de aceptación para RN03 (tercer carácter):** No hay AC que cubra el escenario donde el tercer carácter del VIN no es "E" ni "L". Pendiente de definir mensaje y comportamiento.
3. **Falta de criterios de aceptación para "proceso de venta con pago procesado":** RN01 menciona esta condición de bloqueo pero no hay AC que la cubra explícitamente.
4. **Botón "Validar VIN" no mencionado en AC:** RNF01 menciona un botón "Validar VIN" pero ningún AC describe su comportamiento o ubicación en la pantalla.
5. **Descrepancia entre Summary y Descripción:** El Summary habla de "registrar nuevas solicitudes de devolución" mientras la Descripción habla de "capturar y registrar la información de los datos de la unidad". El alcance real es solo validar e identificar la unidad (sección 1 del flujo de Crear registro).
6. **Datos identificados de la unidad como solo lectura:** AC001 indica que Grupo económico, Flota, Año, Marca, Modelo y Versión son campos No obligatorios y No habilitados (solo lectura), pero no hay AC que confirme este comportamiento tras una validación exitosa.

## Dependencias

- Solicitudes registradas previamente (para validar duplicados y estatus).
- Registros de Element dentro de FSP (para validar existencia del VIN y estatus elegible).
- Catálogos de estados de unidad y tipos de unidad no vehicular.

Trazabilidad: [US003_1 docx](../Entregables/US003_1_26057_MX%20Returns_Module_Validar%20e%20identificar%20unidad.docx); [RF033].

---

# Historia

**Como** Agente de EOL autorizado para operar el módulo de devoluciones

**Quiero** capturar y validar el VIN de una unidad para identificarla y recuperar sus datos

**Para** determinar si la unidad es elegible para el proceso de devolución y continuar con el registro de la solicitud.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL | Captura el VIN, valida la elegibilidad de la unidad y consulta los datos identificados, conforme a su perfil. |
| Sistema | Valida el VIN contra registros de Element/FSP, recupera datos identificados de la unidad y presenta mensajes de validación de negocio. |

---

# Criterios de Aceptación

## CA01 — Acceso a la opción Crear registro y pantalla inicial

**Dado que** el Agente de EOL tiene el rol autorizado e ingresa al sistema de Devoluciones

**Cuando** selecciona la opción "Crear registro"

**Entonces** el sistema muestra la pantalla para captura de un nuevo registro, posicionada en la sección 1 "Datos de la unidad", con los siguientes elementos:

| Elemento | Obligatorio | Habilitado |
|----------|-------------|------------|
| VIN | Sí | Sí |
| Grupo económico | No | No (solo lectura) |
| Flota | No | No (solo lectura) |
| Año | No | No (solo lectura) |
| Marca | No | No (solo lectura) |
| Modelo | No | No (solo lectura) |
| Versión | No | No (solo lectura) |

---

## CA02 — Validación de VIN existente y unidad elegible

**Dado que** el Agente de EOL captura el VIN de una unidad en la sección "Datos de la unidad"

**Cuando** el VIN existe en los registros de Element dentro de FSP, la unidad tiene estatus autorizado para devolución y no cuenta con solicitud de devolución previamente registrada

**Entonces** el sistema recupera la información de la unidad [RN01] y muestra los datos identificados (grupo económico, flota, año, marca, modelo, versión) como solo lectura, y permite la creación de una nueva solicitud de devolución.

---

## CA03 — VIN con solicitud de devolución previamente registrada y cerrada

**Dado que** el VIN existe en los registros de Element dentro de FSP y la unidad cuenta con una solicitud de devolución previamente registrada con estatus "Cerrada"

**Cuando** el sistema valida el historial de devoluciones asociado al VIN

**Entonces** el sistema impide la creación de una nueva solicitud de devolución [RN01], muestra un mensaje indicando que la unidad ya cuenta con un proceso de devolución concluido y no genera registros duplicados.

---

## CA04 — VIN inexistente en FSP

**Dado que** el VIN no existe en los registros de Element dentro de FSP

**Cuando** el sistema valida la existencia del VIN

**Entonces** el sistema impide continuar con la creación de la solicitud y muestra el mensaje "Esta unidad no cumple con las condiciones para el proceso de devolución" [RN01].

---

## CA05 — Longitud del VIN y completado con "X" para unidades no vehiculares

**Dado que** el VIN capturado tiene menos de 17 caracteres y la unidad es de tipo montacargas, doble piso, caja seca, caja refrigerada, dolly o transpaleta

**Cuando** el Agente de EOL solicita la validación del VIN

**Entonces** el sistema completa los caracteres faltantes al inicio con la letra "X" hasta alcanzar 17 caracteres [RN02] antes de ejecutar la validación [RNF01].

---

## CA06 — VIN con solicitud de devolución activa (no cerrada)

**Dado que** el VIN existe en los registros de Element dentro de FSP y la unidad cuenta con una solicitud de devolución previamente registrada con estatus diferente de "Cancelada"

**Cuando** el sistema valida el historial de devoluciones asociado al VIN

**Entonces** el sistema impide la creación de una nueva solicitud de devolución [RN01] y muestra un mensaje indicando que la unidad no cumple con las condiciones para el proceso de devolución.

---

## CA07 — Validación del tercer carácter del VIN (E o L)

**Dado que** el VIN capturado tiene exactamente 17 caracteres

**Cuando** el sistema valida la estructura del VIN

**Entonces** verifica que el tercer carácter sea la letra "E" o "L" [RN03]; si el tercer carácter es diferente, el sistema impide continuar y muestra un mensaje indicando que la unidad no es sujeta a devolución.

---

## CA08 — Proceso de venta con pago procesado (bloqueo)

**Dado que** el VIN existe en los registros de Element dentro de FSP

**Cuando** existe un proceso de venta para la unidad para el cual ya se haya procesado pago

**Entonces** el sistema impide la creación de la solicitud de devolución [RN01] y muestra el mensaje de validación correspondiente.

---

## CA09 — Datos identificados de la unidad como solo lectura

**Dado que** la validación del VIN fue exitosa y se recuperaron los datos identificados de la unidad

**Cuando** el Agente de EOL visualiza la sección "Datos identificados de la unidad"

**Entonces** los campos Grupo económico, Flota, Año, Marca, Modelo y Versión se muestran como solo lectura (no editables) y no son obligatorios para continuar.

---

## CA10 — Gestión de completitud de captura y contador de pendientes

**Dado que** el Agente de EOL está capturando datos en el formulario de registro

**Cuando** existen campos obligatorios pendientes de captura

**Entonces** el sistema muestra un contador de campos pendientes y un enlace "Ver pendientes", y el botón "Crear solicitud" permanece deshabilitado hasta que todos los campos obligatorios estén completos y las validaciones funcionales y de negocio se encuentren cumplidas [RNF02]. El cálculo de pendientes se realiza en tiempo real.

---

# Fuera de Alcance

- Integración con Audatex, REPUVE, proveedores, Xcelerate y automatizaciones adicionales.
- Captura de correo electrónico, placa, documentación, motivo de devolución, ubicación, odómetro/telemetría, tipo de ingreso, tenencias y daños (corresponden al flujo completo de "Crear registro" en HU-PB-003).
- Carga masiva de solicitudes (corresponde a US004).
- Definición de perfiles nuevos o matriz de autorización.

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción | Origen |
| -------- | ------------------ | ----------- | ------ |
| RN01 | Validación de VIN para generar solicitudes de devolución | El sistema permite crear solicitud únicamente cuando: el VIN existe en Element/FSP; la unidad tiene estatus elegible; no existe solicitud activa; no existe solicitud previamente cerrada; no existe proceso de venta con pago procesado. | US003_1.docx (confirmada) |
| RN02 | Validación de longitud y completado de VIN | El VIN debe contener exactamente 17 caracteres. Para unidades no vehiculares (montacargas, doble piso, caja seca, caja refrigerada, dolly, transpaleta) con menos de 17 caracteres, se completan los faltantes al inicio con "X". | US003_1.docx (confirmada) |
| RN03 | Validación del tercer carácter del VIN | El tercer carácter del VIN debe ser "E" o "L"; de lo contrario, la unidad no es sujeta a devolución. | US003_1.docx (confirmada; renumerado de NR03 a RN03) |

---

# Requisitos No Funcionales

| ID | Nombre | Descripción | Origen |
|----|--------|-------------|--------|
| RNF01 | Normalización automática del VIN | Al seleccionar "Validar VIN", el sistema completa automáticamente con "X" a la izquierda cualquier VIN menor a 17 caracteres hasta alcanzar 17 posiciones, antes de ejecutar la validación. Ejemplo: 1234567890123 → XXXX1234567890123. | US003_1.docx (confirmado) |
| RNF02 | Gestión de completitud de captura | Mecanismos visuales que informan el número de campos obligatorios pendientes mediante contador y enlace "Ver pendientes". "Crear solicitud" deshabilitado hasta completar todos los campos obligatorios y validaciones de negocio. Cálculo en tiempo real. | US003_1.docx (confirmado) |

---

# Diseños de Pantallas

## Pantalla Principal

**Referencia:**

* Archivo: [US003_1 docx](../Entregables/US003_1_26057_MX%20Returns_Module_Validar%20e%20identificar%20unidad.docx) — Pantalla "Crear registro", sección 1 "Datos de la unidad": campo VIN (obligatorio, habilitado) y datos identificados de la unidad (Grupo económico, Flota, Año, Marca, Modelo, Versión — no obligatorios, no habilitados / solo lectura).

## Vista de Detalle

**Referencia:**

* No se define vista de detalle para esta historia; el resultado de la validación muestra los datos identificados de la unidad en la misma pantalla.

## Ventanas Modales

**Referencia:**

* No se define modal específico para esta historia.

## Exportaciones

**Referencia:**

* No se define exportación para esta historia.

## Estado Sin Información

**Referencia:**

* No se define estado sin información para esta historia.

## Mensajes de Error y Validaciones

**Referencia:**

* Mensaje "Esta unidad no cumple con las condiciones para el proceso de devolución" (AC004, AC006, AC008).
* Mensaje de unidad ya cuenta con proceso de devolución concluido (AC003).
* Mensaje de unidad no es sujeta a devolución por tercer carácter distinto de E o L (CA07, pendiente de texto definitivo).

---

# Módulos de Construcción para el Equipo de Desarrollo

La funcionalidad se divide en módulos independientes para que el equipo de desarrollo pueda construirlos y probarlos por separado.

## Módulo 1 — Captura y validación de VIN

**Objetivo:** Capturar el VIN, normalizarlo (completar con X si es necesario), validar su existencia, elegibilidad y tercer carácter, y recuperar datos identificados de la unidad.

**Entradas:** VIN (texto, hasta 17 caracteres).

**Salidas:** Estado de validación (ok / bloqueado), datos identificados de la unidad (grupo económico, flota, año, marca, modelo, versión), mensaje de error si aplica.

**Reglas aplicables:** RN01, RN02, RN03, RNF01.

**Criterios de aceptación:** CA01, CA02, CA03, CA04, CA05, CA06, CA07, CA08, CA09.

**Servicios backend relacionados:** `normalizarVIN`, `validarVIN`, `obtenerDatosUnidad`.

---

## Módulo 2 — Gestión de completitud de captura

**Objetivo:** Contar campos obligatorios pendientes, mostrar enlace "Ver pendientes" y habilitar/deshabilitar el botón "Crear solicitud".

**Entradas:** Estado de todos los campos del formulario de registro.

**Salidas:** Contador de campos pendientes, estado del botón "Crear solicitud".

**Reglas aplicables:** RNF02.

**Criterios de aceptación:** CA10.

**Servicios backend relacionados:** `obtenerCamposPendientes`.

---

# Script de Base de Datos (DDL)

```sql
-- ============================================
-- Tabla: SOLICITUD_DE_DEVOLUCION
-- Registro principal de solicitudes de devolución
-- ============================================
CREATE TABLE SOLICITUD_DE_DEVOLUCION (
    folio VARCHAR(20) NOT NULL,
    folioPrefijo CHAR(1) NOT NULL CHECK (folioPrefijo IN ('E', 'R')),
    vin VARCHAR(17) NOT NULL,
    estatus VARCHAR(50) NOT NULL DEFAULT 'Pendiente',
    fechaCreacion DATETIME NOT NULL DEFAULT GETDATE(),
    fechaActualizacion DATETIME NULL,
    CONSTRAINT PK_SOLICITUD_DE_DEVOLUCION PRIMARY KEY (folio)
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
    estatusElegible BIT NOT NULL DEFAULT 0,
    CONSTRAINT PK_UNIDAD_VEHICULO PRIMARY KEY (vin)
);

-- ============================================
-- Tabla: TIPO_UNIDAD_NO_VEHICULAR
-- Catálogo de tipos de unidades no vehiculares que permiten completado con X
-- ============================================
CREATE TABLE TIPO_UNIDAD_NO_VEHICULAR (
    tipo VARCHAR(50) NOT NULL,
    CONSTRAINT PK_TIPO_UNIDAD_NO_VEHICULAR PRIMARY KEY (tipo)
);

-- ============================================
-- Índices para optimizar consultas frecuentes
-- ============================================
CREATE INDEX IX_SOLICITUD_VIN ON SOLICITUD_DE_DEVOLUCION(vin);
CREATE INDEX IX_SOLICITUD_ESTATUS ON SOLICITUD_DE_DEVOLUCION(estatus);
CREATE INDEX IX_SOLICITUD_FECHA_CREACION ON SOLICITUD_DE_DEVOLUCION(fechaCreacion);
CREATE INDEX IX_UNIDAD_VIN_ELEGIBLE ON UNIDAD_VEHICULO(vin, estatusElegible);

-- ============================================
-- Función: validarElegibilidadVIN
-- Retorna si el VIN es elegible para devolución y el motivo de bloqueo si aplica
-- ============================================
CREATE FUNCTION dbo.validarElegibilidadVIN (
    @vin VARCHAR(17)
)
RETURNS TABLE
AS
RETURN
SELECT
    CASE
        WHEN NOT EXISTS (SELECT 1 FROM UNIDAD_VEHICULO uv WHERE uv.vin = @vin) THEN 'no_existe'
        WHEN NOT EXISTS (SELECT 1 FROM UNIDAD_VEHICULO uv WHERE uv.vin = @vin AND uv.estatusElegible = 1) THEN 'no_elegible'
        WHEN EXISTS (SELECT 1 FROM SOLICITUD_DE_DEVOLUCION s WHERE s.vin = @vin AND s.estatus <> 'Cancelada') THEN 'solicitud_activa'
        WHEN EXISTS (SELECT 1 FROM SOLICITUD_DE_DEVOLUCION s WHERE s.vin = @vin AND s.estatus = 'Cerrada') THEN 'solicitud_cerrada'
        ELSE 'elegible'
    END AS resultado,
    CASE
        WHEN NOT EXISTS (SELECT 1 FROM UNIDAD_VEHICULO uv WHERE uv.vin = @vin) THEN 'El VIN no existe en los registros de Element dentro de FSP.'
        WHEN NOT EXISTS (SELECT 1 FROM UNIDAD_VEHICULO uv WHERE uv.vin = @vin AND uv.estatusElegible = 1) THEN 'La unidad no tiene un estatus configurado como elegible para devolución.'
        WHEN EXISTS (SELECT 1 FROM SOLICITUD_DE_DEVOLUCION s WHERE s.vin = @vin AND s.estatus <> 'Cancelada') THEN 'Existe una solicitud de devolución activa para el VIN capturado.'
        WHEN EXISTS (SELECT 1 FROM SOLICITUD_DE_DEVOLUCION s WHERE s.vin = @vin AND s.estatus = 'Cerrada') THEN 'La unidad ya cuenta con un proceso de devolución concluido.'
        ELSE NULL
    END AS mensaje;
```

---

# Servicios Backend (API) para el frontend React

Listado de servicios backend que debe desarrollar el equipo para que el frontend React los consuma.

| # | Servicio | Endpoint | Método | Descripción | Módulo relacionado |
|---|----------|----------|--------|-------------|--------------------|
| 1 | `normalizarVIN` | `/api/vin/normalizar` | POST | Completa con "X" a la izquierda VINs menores a 17 caracteres para unidades no vehiculares, antes de validar. | Módulo 1 |
| 2 | `validarVIN` | `/api/vin/validar` | POST | Valida existencia, elegibilidad, tercer carácter (E/L) y solicitudes activas/cerradas del VIN. Retorna resultado y mensaje. | Módulo 1 |
| 3 | `obtenerDatosUnidad` | `/api/unidad/{vin}` | GET | Recupera datos identificados de la unidad (grupo económico, flota, año, marca, modelo, versión). | Módulo 1 |
| 4 | `obtenerCamposPendientes` | `/api/captura/pendientes` | GET | Retorna el contador de campos obligatorios pendientes y el estado de habilitación del botón "Crear solicitud". | Módulo 2 |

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

**Respuesta estandarizada (validación de VIN exitosa):**
```json
{
  "exito": true,
  "codigo": 200,
  "mensaje": "VIN validado correctamente",
  "datos": {
    "vin": "3N1CN7AD5KL123456",
    "esElegible": true,
    "datosIdentificados": {
      "grupoEconomico": "Transportes del Norte",
      "flota": "M1183",
      "anio": 2020,
      "marca": "JEEP",
      "modelo": "GRAND CHEROKEE",
      "version": "3.6 LIMITED LUJO V6 AUTO"
    }
  },
  "errores": []
}
```

**Respuesta estandarizada (VIN no elegible):**
```json
{
  "exito": false,
  "codigo": 400,
  "mensaje": "Esta unidad no cumple con las condiciones para el proceso de devolución",
  "datos": null,
  "errores": [
    { "campo": "vin", "mensaje": "El VIN no existe en los registros de Element dentro de FSP." }
  ]
}
```

**Error de negocio (tercer carácter no es E o L):**
```json
{
  "exito": false,
  "codigo": 400,
  "mensaje": "La unidad no es sujeta a devolución",
  "datos": null,
  "errores": [
    { "campo": "vin", "mensaje": "El tercer carácter del VIN debe ser 'E' o 'L'." }
  ]
}
```

---

# Documento de Solución Técnica

## Consideraciones Técnicas

### Arquitectura

Reutilizar los templates y la arquitectura existentes de Front-End y Back-End; detalle técnico pendiente.

### APIs e Integaciones

Lectura de registros de Element/FSP para validar VIN y estatus de unidad. Los contratos de API con FSP para consulta de VIN y estatus elegible deben definirse.

### Modelo de Datos

El esquema se define en el Script DDL (sección 11). Entidades: SOLICITUD_DE_DEVOLUCION, UNIDAD_VEHICULO, TIPO_UNIDAD_NO_VEHICULAR.

### Seguridad

Reutilizar autenticación y controles de acceso existentes; no se crean roles nuevos para esta historia.

### Supuestos

- El VIN se normaliza (completa con X) antes de validar para unidades no vehiculares.
- El tercer carácter del VIN se valida después de la normalización de longitud.
- Los datos identificados de la unidad son de solo lectura tras una validación exitosa.

### Riesgos

- Si FSP no expone API de consulta de VIN y estatus, la validación no puede implementarse.
- Si no se definen los estados elegibles para devolución, la regla RN01 no puede codificarse completamente.
