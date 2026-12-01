# Propuesta de Layout — Carga masiva de solicitudes de devolución

| Campo | Valor |
| --- | --- |
| Proyecto | 26057_MX_Returns Module |
| Autor | user-story-analyst |
| Versión | 1.0 (propuesta para revisión; **no aprobada**) |
| Fecha | 2026-11-06 |
| Fuente principal | Pantalla **Registro de unidad** (crear solicitud) del prototipo [Flujo Ejecutivo_v8 (1).html](../Insumos/Flujo%20Ejecutivo_v8%20%281%29.html) |
| Historias relacionadas | [HU-PB-004.01 a HU-PB-004.11](../Entregables/Carga-Masiva/) |
| Archivo de encabezados | [propuesta-layout-carga-masiva.csv](./propuesta-layout-carga-masiva.csv) |

> Este documento es una propuesta. Los nombres de columna, el orden, los formatos de valor y los separadores no están aprobados por negocio. Cada decisión pendiente se lista en la sección 6.

## 1. Principio de diseño

Lo que el usuario captura en una solicitud individual debe poder capturarse en la carga masiva. Cada renglón del archivo equivale a una solicitud (una unidad/VIN). En la sesión de definiciones MVP se confirmó que el layout debe ser idéntico al formulario, con la dirección en columnas separadas, y que el archivo no tendrá listas desplegables (se validan los valores contra catálogos).

## 2. Columnas del layout (36)

Leyenda de obligatoriedad: **O** = obligatoria; **C** = condicional (obligatoria si se cumple la condición indicada); **Op** = opcional.

### Sección 1 — Datos de la unidad (HU-PB-004.03)

| # | Columna | Tipo | Oblig. | Valores / formato | Regla de validación (origen) |
| --- | --- | --- | --- | --- | --- |
| 1 | VIN | Texto | O | 17 caracteres alfanuméricos; 3.ª posición "E" o "L" | Longitud y 3.ª posición (HU-PB-003/US003, confirmado). Equipos no vehiculares con menos de 17: se completa con "X" al inicio **[PROPUESTA]**. Debe existir en Element, ser elegible, sin devolución previa ni venta EOL en curso; no repetirse en el archivo. |
| 2 | Correo electrónico | Texto | O | usuario@dominio.extensión | Formato válido (confirmado). |
| 3 | Placa | Texto | O | 6 a 8 caracteres alfanuméricos, sin espacios ni guiones | Longitud 6-8 (US003 AC010; el prototipo v8 ya lo aplica). |
| 4 | Entidad de la placa | Catálogo | O | Los 32 estados/entidades del catálogo de estados | Pertenece al catálogo. |
| 5 | Tipo de placas | Catálogo | O | Carga / Particular / Federal | Pertenece al catálogo; estructura de placa consistente con tipo y entidad (confirmado, catálogo configurable). |

### Sección 2 — Documentación, solo placas de Carga (HU-PB-004.04)

| # | Columna | Tipo | Oblig. | Valores / formato | Regla de validación (origen) |
| --- | --- | --- | --- | --- | --- |
| 6 | Pago de revista físico-mecánica | Sí/No | C (Tipo de placas = Carga) | Sí / No | Obligatoria para Carga. Tratamiento cuando no es Carga: ignorar **[PROPUESTA]**. Bloqueo por "No": **pendiente** (HU-PB-003 y prototipo difieren). |
| 7 | Placas y tarjeta de circulación vigentes | Sí/No | C (Tipo de placas = Carga) | Sí / No | Obligatoria para Carga; "No" genera el error "Regularizar unidad" (confirmado). |

El adjunto de la tarjeta de circulación **no viaja en el archivo**; se propone capturarlo después con HU-PB-010 (pendiente de decisión).

### Sección 3 — Motivo de devolución (HU-PB-004.05)

| # | Columna | Tipo | Oblig. | Valores / formato | Regla de validación (origen) |
| --- | --- | --- | --- | --- | --- |
| 8 | Motivo de devolución | Catálogo | O | Desflote / Baja de personal / Término de arrendamiento / No cumple requisitos de operación / Otro motivo | Pertenece al catálogo (valores del prototipo; catálogo oficial por confirmar). |
| 9 | Descripción del motivo | Texto | C (Motivo = Otro motivo) | Texto libre; longitud máxima pendiente | Obligatoria si el motivo es "Otro motivo" (confirmado). |

### Sección 4 — Ubicación del vehículo (HU-PB-004.06)

| # | Columna | Tipo | Oblig. | Valores / formato | Regla de validación (origen) |
| --- | --- | --- | --- | --- | --- |
| 10 | Código postal | Texto | O | 5 dígitos | Existe en el catálogo de códigos postales (confirmado). |
| 11 | Estado | Catálogo | O | Estado del catálogo | Coherente con el código postal **[derivado del formulario; pendiente de validar para archivo]**. |
| 12 | Municipio / Alcaldía | Catálogo | O | Municipio del estado | Coherente con estado y código postal (ídem). |
| 13 | Colonia | Catálogo | O | Colonia del código postal | Pertenece al código postal (ídem). |
| 14 | Calle | Texto | O | Texto libre | Obligatoria. |
| 15 | Número exterior | Texto | O | Texto libre | Obligatoria. |
| 16 | Referencias (entre calles) | Texto | Op | Texto libre | Sin validación. |

### Sección 5 — Odómetro y telemetría (HU-PB-004.07)

| # | Columna | Tipo | Oblig. | Valores / formato | Regla de validación (origen) |
| --- | --- | --- | --- | --- | --- |
| 17 | Odómetro (km) | Numérico | O | Entero positivo sin separadores **[PROPUESTA]** | Obligatorio y numérico; rango pendiente. |
| 18 | Dispositivo de telemetría instalado | Sí/No | O | Sí / No | Obligatorio. |
| 19 | Dispositivo de telemetría retirado | Sí/No | C (Instalado = Sí) | Sí / No | "No" genera el error "Retiro de dispositivo de telemetría" (confirmado). |

### Sección 6 — Tipo de ingreso y contactos (HU-PB-004.08)

| # | Columna | Tipo | Oblig. | Valores / formato | Regla de validación (origen) |
| --- | --- | --- | --- | --- | --- |
| 20 | Tipo de ingreso | Catálogo | O | Entrega directa / Recolección | Obligatorio (confirmado). |
| 21 | Fecha de recolección | Fecha | C (Ingreso = Recolección) | AAAA-MM-DD **[PROPUESTA]** | A partir de mañana y de lunes a viernes **[PROPUESTA del prototipo]**. |
| 22 | Horario de recolección | Catálogo | C (Ingreso = Recolección) | 8:00 a 10:00 am / 10:00 a 12:00 pm / 12:00 a 2:00 pm / 2:00 a 4:00 pm | Pertenece al catálogo de horarios (prototipo). |
| 23 | Contacto 1 — Nombre | Texto | C (Ingreso = Recolección) | Texto | Obligatorio para Recolección. |
| 24 | Contacto 1 — Teléfono | Texto | C (Ingreso = Recolección) | 10 dígitos | 10 dígitos (prototipo). |
| 25 | Contacto 1 — Correo | Texto | Op | usuario@dominio.extensión | Formato válido si se captura. |
| 26 | Contacto 2 — Nombre | Texto | C (si se captura algún dato del contacto 2) | Texto | **[PROPUESTA]** |
| 27 | Contacto 2 — Teléfono | Texto | C (ídem) | 10 dígitos | **[PROPUESTA]** |
| 28 | Contacto 2 — Correo | Texto | Op | Formato de correo | Formato válido si se captura. |
| 29 | Contacto 3 — Nombre | Texto | C (si se captura algún dato del contacto 3) | Texto | **[PROPUESTA]** |
| 30 | Contacto 3 — Teléfono | Texto | C (ídem) | 10 dígitos | **[PROPUESTA]** |
| 31 | Contacto 3 — Correo | Texto | Op | Formato de correo | Formato válido si se captura. |

### Sección 7 — Tenencias y daños (HU-PB-004.09)

| # | Columna | Tipo | Oblig. | Valores / formato | Regla de validación (origen) |
| --- | --- | --- | --- | --- | --- |
| 32 | Administra tenencias | Catálogo | O | Element / Arrendatario | Obligatorio (confirmado). |
| 33 | Administra baja de placas | Catálogo | O | Element / Arrendatario | Obligatorio (confirmado). |
| 34 | ¿Tiene daños? | Catálogo | O | Sí / No, ninguno | Obligatorio (modelo del prototipo v8). |
| 35 | Tipos de daño | Catálogo (múltiple) | C (Daños = Sí) | Daños estéticos / Daños mecánicos / Unidad inoperativa; varios separados por ";" **[PROPUESTA]** | Al menos un tipo (prototipo v8). |
| 36 | Descripción del daño | Texto | C (Daños = Sí) | Texto libre; longitud máxima pendiente | Obligatoria con daños (prototipo v8; por confirmar). |

## 3. Datos que el archivo NO captura (se prellenan desde el VIN)

Grupo económico, flota, año, marca, modelo, versión y tipo de equipo se obtienen al identificar la unidad por VIN, igual que en el formulario individual (respuestas a dudas, punto 3). El prototipo actual de carga masiva incluye las columnas *Cliente* y *Flota*; el formulario v8 ya no las captura, por lo que no se incluyen en esta propuesta (decisión pendiente).

## 4. Reglas generales del archivo

| Regla | Estado |
| --- | --- |
| Un renglón = una solicitud; máximo 1000 renglones por archivo | Confirmado |
| Rechazo total si hay un solo error; sin registros parciales | Confirmado |
| Se reportan todos los errores por línea y columna | Confirmado |
| Sin listas desplegables; validación contra catálogos al cargar | Confirmado |
| Encabezado en la línea 1; el primer renglón de datos es la línea 2 | Propuesta del prototipo |
| Formatos .xlsx / .xls / .csv; tamaño máximo 10 MB | Propuesta del prototipo |
| VIN no repetido dentro del archivo | Confirmado |
| Hojas adicionales "Instrucciones" y "Catálogos" en el archivo descargable | Propuesta |

## 5. Ejemplo ilustrativo de un renglón

Los valores son **ficticios** y solo ilustran el formato; no corresponden a unidades reales.

| Columna | Valor |
| --- | --- |
| VIN | 1CEAB1234LC118339 |
| Correo electrónico | flotas@empresa.mx |
| Placa | AB123CD |
| Entidad de la placa | Ciudad de México |
| Tipo de placas | Particular |
| Pago de revista físico-mecánica | (vacío; no aplica) |
| Placas y tarjeta de circulación vigentes | (vacío; no aplica) |
| Motivo de devolución | Término de arrendamiento |
| Descripción del motivo | (vacío) |
| Código postal | 03100 |
| Estado | Ciudad de México |
| Municipio / Alcaldía | Benito Juárez |
| Colonia | Del Valle Centro |
| Calle | Av. Insurgentes Sur |
| Número exterior | 1602 |
| Referencias (entre calles) | (vacío) |
| Odómetro (km) | 45230 |
| Dispositivo de telemetría instalado | No |
| Dispositivo de telemetría retirado | (vacío) |
| Tipo de ingreso | Recolección |
| Fecha de recolección | 2026-11-12 |
| Horario de recolección | 10:00 a 12:00 pm |
| Contacto 1 — Nombre / Teléfono / Correo | Nombre Apellido / 5512345678 / (vacío) |
| Contactos 2 y 3 | (vacíos) |
| Administra tenencias | Element |
| Administra baja de placas | Element |
| ¿Tiene daños? | No, ninguno |
| Tipos de daño / Descripción del daño | (vacíos) |

## 6. Decisiones pendientes que afectan el layout

1. **Aprobación del layout:** nombres de columna, orden y obligatoriedad (la sesión MVP indica que faltan los campos obligatorios del layout que compartió el cliente).
2. **Layout del cliente:** en la sesión se mencionó un layout/Excel compartido en el que la dirección viene en una sola columna; no se encontró ese archivo entre los insumos. Si existe, debe contrastarse con esta propuesta.
3. **Cliente y Flota:** decidir si se eliminan del layout (esta propuesta los elimina) o se conservan como validación contra el VIN.
4. **Tarjeta de circulación y demás documentos:** capturar después del registro (HU-PB-010) o definir otra vía.
5. **Revista físico-mecánica sin pago:** ¿bloquea el registro? (HU-PB-003 sí; prototipo v8 solo bloquea por vigencia = No).
6. **Contacto en Entrega directa:** respuestas a dudas lo marcan obligatorio; el formulario v8 solo en Recolección.
7. **Formatos de valor:** fecha, odómetro (separadores), múltiples tipos de daño, tratamiento de acentos y mayúsculas.
8. **Estado y Municipio:** columnas del archivo validadas contra el código postal (propuesta) o derivadas automáticamente y omitidas.
9. **Formato y tamaño del archivo**, y cómputo del límite de 1000 (con o sin encabezado).
10. **Catálogos oficiales** de motivos, horarios, estados, municipios, colonias y reglas de placas (los del prototipo son muestras).
11. **Criterio de "Breakdown no corresponde"** del prototipo y su equivalente por renglón.
12. **Confirmación previa al registro:** exigida por backlog consolidado y HU-PB-004; no existe en el prototipo.
