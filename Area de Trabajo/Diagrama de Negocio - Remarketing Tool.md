# Diagrama de Negocio — Remarketing Tool

## Fuente

Generado a partir de `product-backlog-consolidado-remarketing.md` (sección A: Línea base funcional, sección B: Product Backlog, sección C: Reglas de negocio, sección D: Requisitos no funcionales). El archivo `ELEMENT-REMARKETING-Propuesta-V01.00@20261013-1800HRS.pptx` no pudo leerse (binario); se utilizó el backlog consolidado como fuente de verdad.

---

## Diagrama de Procesos de Negocio

```mermaid
flowchart TD
    %% Actores
    Usuario[Usuario con perfil]
    Sistema[Sistema Remarketing Tool]
    Xcelerate[Xcelerate]
    Collateral[Collateral]
    Batch[Proceso Batch]
    DMS[Servicios DMS]
    Correo[Servicio de Correo]
    API[APIs ELEMENT / DMS / Collateral]

    %% Procesos principales
    P1[PB-001: Buscar solicitudes de remarketing]
    P2[PB-002: Crear solicitud de remarketing]
    P3[PB-003: Modificar o cancelar solicitud]
    P4[PB-004: Mantener unidades de una solicitud]
    P5[PB-005: Cargar unidades masivamente]
    P6[PB-006: Validar solicitudes activas (Batch)]
    P7[PB-007: Asignar o desasignar patio a unidad]
    P8[PB-008: Programar o reprogramar pickup]
    P9[PB-009: Mantener documentos, placas y bajas]
    P10[PB-010: Solicitar y relacionar OT]
    P11[PB-011: Consultar pantalla tracking]
    P12[PB-012: Exportar tracking a XLSX]
    P13[PB-013: Exportar tracking a PDF]
    P14[PB-014: Registrar cierre de solicitud o unidades]
    P15[PB-015: Depurar solicitudes históricas (Batch)]

    %% Flujos de operación regular
    Usuario -->|Solicita búsqueda con filtros| P1
    P1 -->|Resultados limitados por perfil| Usuario

    Usuario -->|Captura información validada| P2
    P2 -->|Persiste solicitud| Sistema
    P2 -->|Envía solicitud a| Xcelerate
    Xcelerate -->|Bloquea modificación post-envío (RN-002)| P2

    Usuario -->|Cambios o cancelación| P3
    P3 -->|Valida y actualiza| Sistema

    Usuario -->|Alta/modificación unidades| P4
    P4 -->|Valida y actualiza repositorios| Sistema

    Usuario -->|Selecciona archivo hasta 1000 unidades| P5
    P5 -->|Valida layout y contenido| Sistema
    Sistema -->|Solicita confirmación (RN-004)| Usuario
    Usuario -->|Confirma| P5
    P5 -->|Rechaza integral si errores (RN-005)| Usuario
    P5 -->|Rechaza si solicitud ya tiene unidades (RN-006)| Usuario

    Usuario -->|Asigna/desasigna patio| P7
    P7 -->|Valida reglas de asignación| Sistema
    P7 -->|Persiste datos| Sistema

    Usuario -->|Programa/reprograma pickup| P8
    P8 -->|Actualiza estatus solicitud| Sistema
    P8 -->|Notifica por correo| Correo

    Usuario -->|Alta/modificación documentos, placas, bajas| P9
    P9 -->|Utiliza servicios DMS| DMS
    P9 -->|Valida y persiste| Sistema

    Usuario -->|Solicita OT cuando proceso lo requiere| P10
    P10 -->|Servicio solicitud OT| Collateral
    Collateral -->|Respuesta| P10
    P10 -->|Persiste relación| Sistema
    P10 -->|Gestiona notificaciones| Correo

    Usuario -->|Consulta vista tabular con filtros| P11
    P11 -->|Muestra columnas y aplica acceso por perfil| Usuario

    Usuario -->|Exporta última vista| P12
    P12 -->|Genera archivo XLSX descargable| Usuario

    Usuario -->|Exporta última vista| P13
    P13 -->|Genera archivo PDF descargable| Usuario

    Usuario -->|Captura registro de cierre| P14
    P14 -->|Valida y persiste registro| Sistema

    %% Flujos batch
    Batch -->|Recupera solicitudes activas| P6
    P6 -->|Valida contra catálogos y reglas| Sistema
    P6 -->|Genera notificación por observaciones| Correo
    P6 -->|Actualiza estatus y persiste| Sistema

    Batch -->|Evalúa reglas de depuración| P15
    P15 -->|Inactiva solicitudes correspondientes| Sistema
    P15 -->|Persiste cambios| Sistema

    %% Integraciones
    P2 -.->|APIs buscar clientes y flotas| API
    P4 -.->|API búsqueda VINs y clientes| API
    P7 -.->|API búsqueda proveedores| API
    P9 -.->|APIs DMS búsqueda y registro| DMS

    %% Estilos
    classDef proceso fill:#e1f5fe,stroke:#01579b,stroke-width:2px
    classDef sistema fill:#fff3e0,stroke:#e65100,stroke-width:2px
    classDef externo fill:#f3e5f5,stroke:#4a148c,stroke-width:2px
    classDef batch fill:#e8f5e9,stroke:#1b5e20,stroke-width:2px

    class P1,P2,P3,P4,P5,P7,P8,P9,P10,P11,P12,P13,P14 proceso
    class Sistema,Sistema sistema
    class Xcelerate,Collateral,DMS,Correo,API externo
    class P6,P15 batch
```

---

## Reglas de Negocio Aplicables

| ID | Regla | Elementos afectados | Estado |
|----|-------|---------------------|--------|
| RN-001 | Xcelerate carga solicitudes respetando estructuras y reglas de integridad | PB-002 | Confirmado; contrato de carga pendiente |
| RN-002 | Bloquea modificación de solicitud una vez enviada a Remarketing Tool | PB-003 | Confirmado |
| RN-003 | Archivo masivo limitado a 1000 unidades | PB-005 | Confirmado |
| RN-004 | Usuario confirma carga masiva tras validación previa | PB-005 | Confirmado |
| RN-005 | Archivo incorrecto se rechaza en su totalidad | PB-005 | Confirmado |
| RN-006 | No carga masiva a solicitudes con unidades asignadas | PB-005 | Confirmado |
| RN-007 | Búsqueda y tracking limitan alcance visible por perfil | PB-001, PB-011, PB-012, PB-013 | Confirmado; matriz concreta pendiente |
| RN-008 | Batch valida solicitudes activas contra catálogos y reglas | PB-006 | Confirmado; reglas de detalle pendientes |
| RN-009 | Asignación de patios conforme a reglas o manualmente | PB-007 | Capacidad confirmada; condiciones pendientes |
| RN-010 | Programación/reprogramación pickup actualiza estatus | PB-008 | Confirmado; estado y transición pendientes |
| RN-011 | Reglas de configuración y asignación usan mecanismos existentes | PB-002, PB-006, PB-007 | Confirmado |
| RN-012 | Batch de depuración inactiva solo si reglas lo determinan | PB-015 | Proceso confirmado; condición pendiente |

---

## Requisitos No Funcionales y Restricciones

| ID | Necesidad | Estado |
|----|-----------|--------|
| RNF-001 | Reutilizar templates y arquitectura existentes de Front-End y Back-End | Restricción confirmada |
| RNF-002 | Reutilizar autenticación, perfilamiento, usuarios, perfiles, menú y controles de acceso | Restricción confirmada |
| RNF-003 | Reutilizar catálogos, carga masiva, gestión documental, notificaciones y bitácora | Restricción confirmada |
| RNF-004 | Integrar APIs y servicios ELEMENT/DMS y servicio OT de Collateral | Supuesto; validar contratos |
| RNF-005 | Soportar entidades internas del modelo de dominio | Modelo conceptual confirmado |

---

## Riesgos Identificados

| ID | Riesgo | Elementos afectados |
|----|--------|---------------------|
| R-001 | Reglas y estados incompletos | PB-002 a PB-008, PB-014, PB-015 |
| R-002 | Carga masiva sin especificación de layout | PB-005 |
| R-003 | Contratos externos no documentados | PB-002, PB-004, PB-006, PB-007, PB-008, PB-009, PB-010 |
| R-004 | Privacidad y acceso sin matriz de permisos | PB-001, PB-011, PB-012, PB-013 |
| R-005 | Notificaciones indefinidas | PB-006, PB-008, PB-010 |
| R-006 | Cierre y depuración sin campos/condiciones definidos | PB-014, PB-015 |
| R-007 | Exportación sin semántica de "última vista" | PB-012, PB-013 |

---

## Decisiones Pendientes

D-001 a D-014 conforme al backlog (estados/transiciones, campos, layout masivo, reglas de configuración, frecuencia batch, notificaciones, pickup, documentos, OT, cierre, depuración, tracking, perfiles, indicadores de calidad).