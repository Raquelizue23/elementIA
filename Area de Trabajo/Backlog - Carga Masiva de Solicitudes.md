# Backlog — Carga masiva de solicitudes de devolución

| Campo | Valor |
| --- | --- |
| Proyecto | 26057_MX_Returns Module |
| Autor | user-story-analyst |
| Versión | 1.0 (propuesta para revisión; **no aprobada**) |
| Fecha | 2026-11-06 |
| Requerimiento funcional | CMP000-RF002 |
| Origen del alcance | División de [HU-PB-004](../Entregables/HU-PB-004-Registrar-masivamente-solicitudes-de-devolucion-de-unidades.md) (no modificada) |
| Fuente del detalle | Pantalla Registro de unidad (crear solicitud) del prototipo [Flujo Ejecutivo_v8 (1).html](../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html) |
| Documento complementario | [Propuesta de Layout](./Propuesta%20de%20Layout%20-%20Carga%20Masiva%20de%20Solicitudes.md) |

## 1. Criterio de construcción del backlog

El principio es que **todo lo que se hace para una solicitud individual debe existir para la carga de varias**. Se tomaron las 7 secciones del formulario de crear solicitud del prototipo v8 y se definió, para cada una, la historia que valida el mismo contenido en cada renglón del archivo. A esto se suman las capacidades propias de una carga por archivo: descarga del layout, validación de estructura, reporte de errores y confirmación/registro atómico.

HU-PB-004 original describe la carga masiva en 4 criterios genéricos. Por su tamaño y por los pendientes que acumula, se propone dividirla en las 11 historias siguientes (sin imponer cambios de alcance; el alcance confirmado del backlog definitivo se conserva íntegro).

## 2. Historias propuestas

| ID | Historia | Equivalente en registro individual | Columnas del layout | Estado |
| --- | --- | --- | --- | --- |
| [HU-PB-004.01](../Entregables/Carga-Masiva/HU-PB-004.01-Acceder-a-la-carga-masiva-y-descargar-el-layout.md) | Acceder a la carga masiva y descargar el layout | Acceso a "Crear registro" (HU-PB-003 CA15) | Todas (1-36) | Propuesta |
| [HU-PB-004.02](../Entregables/Carga-Masiva/HU-PB-004.02-Cargar-archivo-y-validar-su-estructura.md) | Cargar el archivo y validar su estructura | — (propio de la carga por archivo) | Encabezados; VIN (duplicados) | Propuesta |
| [HU-PB-004.03](../Entregables/Carga-Masiva/HU-PB-004.03-Validar-los-datos-de-la-unidad-por-renglon.md) | Validar datos de la unidad (VIN, correo, placas) | Sección 1 "Unidad" (CA01-CA07, CA16) | 1-5 | Propuesta |
| [HU-PB-004.04](../Entregables/Carga-Masiva/HU-PB-004.04-Validar-la-documentacion-de-placas-de-carga-por-renglon.md) | Validar documentación de placas de carga | Sección 2 "Documentación" (CA08) | 6-7 | Propuesta |
| [HU-PB-004.05](../Entregables/Carga-Masiva/HU-PB-004.05-Validar-el-motivo-de-devolucion-por-renglon.md) | Validar motivo de devolución | Sección 3 "Motivo" | 8-9 | Propuesta |
| [HU-PB-004.06](../Entregables/Carga-Masiva/HU-PB-004.06-Validar-la-ubicacion-del-vehiculo-por-renglon.md) | Validar ubicación del vehículo | Sección 4 "Ubicación" (CA09) | 10-16 | Propuesta |
| [HU-PB-004.07](../Entregables/Carga-Masiva/HU-PB-004.07-Validar-odometro-y-telemetria-por-renglon.md) | Validar odómetro y telemetría | Sección 5 "Telemetría" (CA10) | 17-19 | Propuesta |
| [HU-PB-004.08](../Entregables/Carga-Masiva/HU-PB-004.08-Validar-tipo-de-ingreso-y-contactos-por-renglon.md) | Validar tipo de ingreso, recolección y contactos | Sección 6 "Ingreso" (CA11) | 20-31 | Propuesta |
| [HU-PB-004.09](../Entregables/Carga-Masiva/HU-PB-004.09-Validar-tenencias-y-danos-por-renglon.md) | Validar tenencias y daños | Sección 7 "Tenencias y daños" (CA12) | 32-36 | Propuesta |
| [HU-PB-004.10](../Entregables/Carga-Masiva/HU-PB-004.10-Consultar-y-descargar-el-reporte-de-errores-de-la-carga.md) | Consultar y descargar el reporte de errores | "Ver pendientes" / mensajes de error (CA14) | — | Propuesta |
| [HU-PB-004.11](../Entregables/Carga-Masiva/HU-PB-004.11-Confirmar-la-carga-y-registrar-las-solicitudes.md) | Confirmar la carga y registrar las solicitudes | Creación y folio (CA01, CA13) | — | Propuesta |

Estimación, sprint y nivel de impacto: **pendientes** en todas (no están definidos en las fuentes).

## 3. Cobertura frente a las validaciones del backlog definitivo

| Validación del backlog definitivo (Registrar masivamente solicitudes) | Historia |
| --- | --- |
| Descarga del layout para la carga | HU-PB-004.01 |
| Validación de estructura del archivo | HU-PB-004.02 |
| Archivo sin solicitudes | HU-PB-004.02 |
| Archivo con más de 1000 solicitudes | HU-PB-004.02 |
| Completes de datos obligatorios | HU-PB-004.03 a 004.09 |
| Tipos de datos | HU-PB-004.03 a 004.09 |
| Datos correctos según estructura de negocio (placas, código postal) | HU-PB-004.03 (placas), HU-PB-004.06 (código postal) |
| Duplicidad de unidades en el mismo archivo | HU-PB-004.02 |
| Existencia de la unidad (VIN) en Element | HU-PB-004.03 |
| Sin proceso de devolución previo | HU-PB-004.03 |
| Sin proceso de venta EOL en proceso | HU-PB-004.03 |
| Información contra catálogos u otros sistemas | HU-PB-004.03, 004.05, 004.06, 004.08 |
| Rechazo de toda la carga si algún registro tiene error | HU-PB-004.02, 004.10, 004.11 |
| Reporte de errores por renglón y columna (todos) | HU-PB-004.10 |

## 4. Dependencias y orden sugerido

```
HU-PB-003 (registro individual: datos y reglas)  ──┐
HU-PB-004.01 (layout)  ─►  HU-PB-004.02 (estructura)  ─►  HU-PB-004.03 … 004.09 (validaciones por sección, en paralelo)
                                                              │
                                                              ▼
                                            HU-PB-004.10 (reporte de errores)  ─►  HU-PB-004.11 (confirmar y registrar)
HU-PB-004.04 ··► HU-PB-010 (carga documental posterior al registro)
```

- 004.03 a 004.09 comparten el motor de validación por renglón y pueden construirse en paralelo una vez definido el layout.
- Para evitar divergencias, las reglas de cada renglón deben ser las mismas que usa HU-PB-003 (una sola implementación reutilizada).
- 004.10 y 004.11 requieren que existan las validaciones que generan los errores y el registro individual.
- Estas historias **no cambian** HU-PB-004 original; se propone refinarla o reemplazarla por esta división una vez aprobada (requiere autorización explícita del analista).

## 5. Contradicciones entre fuentes (visibles, sin resolver)

| # | Contradicción | Fuentes | Tratamiento en las HU |
| --- | --- | --- | --- |
| 1 | Layout de ejemplo del prototipo (VIN, Cliente, Flota) vs. datos del formulario v8, que ya no captura Cliente ni Flota | Devoluciones/Carga masiva vs. Registro de unidad (v8) | Se propone un layout de 36 columnas basado en el formulario; Cliente/Flota fuera (pendiente) |
| 2 | Prototipo registra al cargar el archivo; backlog consolidado (RN-004) y HU-PB-004 exigen confirmación previa | Prototipo v8 vs. backlog consolidado/HU-PB-004 | HU-PB-004.11 incluye confirmación como propuesta |
| 3 | 1000 *solicitudes* (backlog definitivo) vs. 1000 *unidades* (consolidado); RN-006 consolidado habla de solicitudes con unidades asignadas | Backlog definitivo vs. consolidado | Una solicitud por renglón; RN-006 no se aplica; confirmar |
| 4 | Longitud de placa: HU-PB-003 menciona 4-17 (prototipo anterior); US003 y prototipo v8: 6-8 | HU-PB-003 vs. US003/v8 | Se usa 6-8 (confirmado). HU-PB-003 conserva texto desactualizado en esa regla; no se modificó |
| 5 | Daños: HU-PB-003 usa "Tipo de daño" con opción "Ninguno"; v8 usa "¿Tiene daños?" + selección múltiple + descripción | HU-PB-003 vs. v8 | HU-PB-004.09 sigue v8; confirmar |
| 6 | Revista físico-mecánica sin pago: HU-PB-003 bloquea; v8 solo bloquea por vigencia = No | HU-PB-003 vs. v8 | Pendiente en HU-PB-004.04 |
| 7 | Contacto obligatorio en general (respuestas a dudas) vs. solo en Recolección (v8) | Dudas vs. v8 | Pendiente en HU-PB-004.08 |
| 8 | La sesión MVP menciona un layout/Excel del cliente con la dirección en una sola columna; no está entre los insumos | Sesión MVP | Se pide el archivo para contrastar el layout |

## 6. Preguntas abiertas para negocio

1. ¿Se aprueba el layout propuesto (nombres, orden, obligatoriedad)? ¿Puede compartirse el layout del cliente mencionado en la sesión?
2. ¿Se conservan o eliminan las columnas Cliente y Flota?
3. ¿Cómo se adjuntan tarjeta de circulación y demás documentos de solicitudes cargadas masivamente? ¿Después del registro (HU-PB-010)?
4. ¿La revista físico-mecánica sin pago bloquea el registro?
5. ¿Se exige contacto también en Entrega directa?
6. ¿Estado y Municipio son columnas del archivo o se derivan del código postal?
7. ¿Formatos (.xlsx/.xls/.csv) y tamaño máximo (10 MB) definitivos? ¿El tope de 1000 incluye encabezado?
8. ¿Se exige confirmación del usuario antes de registrar? ¿Se revalida al confirmar?
9. ¿Cuál es el criterio de "Breakdown no corresponde" y qué hacer con él en un archivo?
10. ¿Fuente oficial y actualización de los catálogos (motivos, horarios, estados, municipios, colonias, formatos de placa)?
11. ¿Qué rendimiento se espera para validar 1000 renglones (consultas de VIN a Element)?

## 7. Notas de método

- Los hechos confirmados provienen del backlog definitivo, las respuestas a dudas y la sesión de definiciones MVP; las reglas del prototipo v8 sin respaldo en esas fuentes se marcan **[PROPUESTA]** en las HU y en el layout.
- No se modificaron fuentes, HU existentes, el template ni el product backlog; todo el material nuevo está en `Entregables/Carga-Masiva/` y `Area de Trabajo/`.
- Ninguna HU está marcada como aprobada o validada.
