# Modelo de Dominio — Remarketing Tool

## Fuente

Generado a partir de `product-backlog-consolidado-remarketing.md` (sección A: Línea base funcional, sección D: Requisitos no funcionales RNF-005). El archivo `ELEMENT-REMARKETING-Propuesta-V01.00@20261013-1800HRS.pptx` no pudo leerse (binario); se utilizó el backlog consolidado como fuente de verdad.

---

## Diagrama de Modelo de Dominio (Entidades y Relaciones)

```mermaid
erDiagram
    USUARIO ||--o{ SOLICITUD : crea y consulta
    USUARIO ||--o{ CIERRE : registra
    PERFIL ||--o{ USUARIO : asigna
    PERFIL ||--o{ SOLICITUD : limita acceso
    PERFIL ||--o{ TRACKING : limita acceso

    SOLICITUD ||--o{ UNIDAD : contiene
    SOLICITUD ||--o{ CIERRE : tiene
    SOLICITUD ||--o{ OT : relaciona
    SOLICITUD ||--o{ PICKUP : programa
    SOLICITUD }|--|| ESTADO : tiene
    SOLICITUD }|--|| CLIENTE : pertenece a
    SOLICITUD }|--|| FLOTA : asociada a

    UNIDAD ||--o{ PATIO_ASIGNADO : tiene
    UNIDAD ||--o{ DOCUMENTO : registra
    UNIDAD ||--o{ PLACA : registra
    UNIDAD ||--o{ BAJA : registra
    UNIDAD ||--o{ CIERRE : tiene
    UNIDAD }|--|| VIN : identificado por
    UNIDAD }|--|| ESTADO_UNIDAD : tiene

    PATIO ||--o{ PATIO_ASIGNADO : asigna a
    PROVEEDOR ||--o{ PATIO : gestiona

    VIN ||--o{ UNIDAD : identifica
    CLIENTE ||--o{ SOLICITUD : solicita
    FLOTA ||--o{ SOLICITUD : incluye
    ECO_GROUP ||--o{ SOLICITUD : clasifica

    OT ||--o{ SOLICITUD : relacionada con
    COLLATERAL ||--o{ OT : emite

    PICKUP ||--o{ SOLICITUD : programa
    CORREO ||--o{ NOTIFICACION : envía
    NOTIFICACION ||--o{ SOLICITUD : notifica

    BATCH_VALIDACION ||--o{ SOLICITUD : valida
    BATCH_DEPURACION ||--o{ SOLICITUD : inactiva

    CATALOGO ||--o{ PARAMETRO : contiene
    PARAMETRO ||--o{ SOLICITUD : valida

    REGLAS_CONFIGURACION ||--o{ SOLICITUD : aplica
    REGLAS_ASIGNACION_PATIO ||--o{ PATIO_ASIGNADO : aplica
    REGLAS_DEPURACION ||--o{ SOLICITUD : evalúa

    DOCUMENTO_DMS ||--o{ DOCUMENTO : respalda
```

---

## Entidades del Modelo de Dominio

| Entidad | Atributos principales (pendientes de definir) | Reglas asociadas |
|---------|-----------------------------------------------|------------------|
| **Solicitud** | ID, estado, fecha creación, cliente, flota, eco group, observaciones | RN-001, RN-002, RN-007, RN-008, RN-010, RN-012 |
| **Unidad** | ID, VIN, estado, patio asignado, fecha pickup | RN-003, RN-005, RN-006, RN-009 |
| **Usuario** | ID, perfil, permisos | RNF-002, RN-007 |
| **Perfil** | ID, nombre, matriz de permisos (pendiente) | RNF-002, RN-007, D-013 |
| **Patio** | ID, nombre, proveedor | RN-009 |
| **Proveedor** | ID, nombre, contacto | RN-009 |
| **Documento** | ID, tipo, fecha, referencia DMS | RN-009, RNF-003 |
| **Placa** | ID, número, fecha vigencia | RN-009 |
| **Baja** | ID, motivo, fecha | RN-009 |
| **OT** | ID, número Collateral, fecha, estado | RNF-004, D-009 |
| **Pickup** | ID, fecha programada, estado | RN-010, D-007 |
| **Cierre** | ID, nivel (solicitud/unidad), fecha, campos (pendientes) | D-010, R-006 |
| **Estado** | catálogo de estados y transiciones (pendiente) | D-001, R-001 |
| **Notificación** | ID, evento, destinatario, contenido, estado envío | R-005, D-006 |
| **Batch Validación** | ID, frecuencia, reglas ejecutadas | RN-008, D-005 |
| **Batch Depuración** | ID, frecuencia, reglas de inactivación | RN-012, D-005, D-011 |
| **Catálogo/Parámetro** | ID, tipo, valor | RN-008, RNF-003 |

---

## Reglas de Negocio por Entidad

| Entidad | Reglas aplicables |
|---------|-------------------|
| Solicitud | RN-001, RN-002, RN-007, RN-008, RN-010, RN-012 |
| Unidad | RN-003, RN-005, RN-006, RN-009 |
| Usuario/Perfil | RNF-002, RN-007, D-013 |
| Patio/Asignación | RN-009, RN-011 |
| Pickup | RN-010, D-007 |
| Documento/Placa/Baja | RN-009, RNF-003, D-008 |
| OT/Collateral | RNF-004, D-009 |
| Cierre | D-010, R-006 |
| Batch Validación | RN-008, D-005 |
| Batch Depuración | RN-012, D-005, D-011 |
| Tracking/Exportación | RN-007, R-007, D-012 |

---

## Restricciones Arquitectónicas (RNF)

| ID | Restricción | Impacto en modelo |
|----|-------------|-------------------|
| RNF-001 | Reutilizar templates y arquitectura existentes | No se construyen reemplazos particulares |
| RNF-002 | Reutilizar autenticación, perfilamiento, usuarios, perfiles, menú, controles de acceso | Entidades Usuario y Perfil se reutilizan sin cambios |
| RNF-003 | Reutilizar catálogos, carga masiva, gestión documental, notificaciones, bitácora | Entidades Catálogo, Documento, Notificación se reutilizan |
| RNF-004 | Integrar APIs ELEMENT/DMS y servicio OT de Collateral | Entidades externas: Collateral, APIs |
| RNF-005 | Soportar entidades internas del modelo de dominio | Esquema y relaciones pendientes de confirmar (S-004) |

---

## Supuestos del Modelo

| ID | Supuesto |
|----|----------|
| S-001 | Mecanismos de plataforma disponibles y reutilizables |
| S-002 | Xcelerate carga solicitudes respetando estructuras/integridad |
| S-003 | APIs ELEMENT/DMS y servicio Collateral disponibles |
| S-004 | Solución tendrá base propia que soporte entidades enumeradas; esquema y relaciones pendientes |

---

## Información Faltante del Modelo

- Diccionario de datos y modelo relacional detallado
- Catálogos de estados y reglas de transición (D-001)
- Matriz de perfiles y datos visibles por función (D-013)
- Campos detallados de cada entidad (D-002)
- Reglas de depuración y condiciones de inactivación (D-011)
- Volúmenes esperados y objetivos de calidad de servicio (D-014)