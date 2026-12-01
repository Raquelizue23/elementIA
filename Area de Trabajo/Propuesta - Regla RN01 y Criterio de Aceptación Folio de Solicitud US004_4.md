# Propuesta de Regla de Negocio (RN01) y Criterio de Aceptación: Estructura del Folio de Solicitud

| Metadato | Detalle |
| :--- | :--- |
| **Proyecto** | 26057_MX_Returns Module (Remarketing Tool) |
| **Módulo** | Carga Masiva de Solicitudes de Devolución |
| **Historia de Usuario** | US004_4 — Validación de campos e incorporación de registros |
| **Regla de Negocio** | RN01 — Estructura, asignación y unicidad del folio de solicitud |
| **Fecha de Elaboración** | 2026-11-18 |
| **Autor** | user-story-analyst |
| **Estado** | Propuesta para revisión y aprobación |
| **Marco Metodológico** | [SKILL.md](../.github/skills/user-story-analyst/SKILL.md) / [PEP1-UserStoryTemplate.md](../.github/skills/user-story-analyst/assets/PEP1-UserStoryTemplate.md) |

---

## 1. Contexto y Justificación del Refinamiento

La regla de negocio original definía la asignación de prefijos `E` (Entrega Directa) y `R` (Recolección) con un consecutivo numérico único por prefijo. Sin embargo, para efectos de desarrollo, automatización de pruebas y consistencia operativa en cargas por lotes (de hasta 1000 registros), presentaba los siguientes vacíos técnicos y funcionales:

1. **Formato y separador no especificados:** No se definía si existía un guion medio de separación (ej. `E-000001` vs. `E000001`).
2. **Longitud fija y relleno de ceros:** No se establecía si el consecutivo cuenta con longitud fija rellenada con ceros a la izquierda para garantizar ordenamiento alfanumérico y uniformidad en reportes.
3. **Manejo de concurrencia en lotes masivos:** No se especificaba el mecanismo de reserva atómica para prevenir condiciones de carrera (*race conditions*) o duplicidad de folios ante solicitudes individuales o cargas masivas simultáneas.
4. **Independencia estricta de secuencias:** Se formaliza que las secuencias numéricas de `E` y `R` son independientes y avanzan por separado.

---

## 2. Comparativo: Regla Original vs. Regla Modificada

### 2.1 Texto Original de Negocio
> *"Toda solicitud de devolución deberá contar con un folio único generado por el sistema. La estructura del folio deberá componerse de un prefijo asociado al tipo de ingreso y un consecutivo numérico único por cada prefijo:*
> *- **E** para solicitudes de tipo **Entrega Directa**.*
> *- **R** para solicitudes de tipo **Recolección**.*
> *El consecutivo deberá asignarse de forma secuencial y garantizar la unicidad del folio dentro del sistema."*

### 2.2 Regla de Negocio Modificada (Propuesta Oficial)

| ID Regla | Nombre de la Regla | Descripción |
| :--- | :--- | :--- |
| **RN01** | **Estructura, asignación y unicidad del folio de solicitud** | Toda solicitud de devolución registrada en el sistema debe contar con un folio único, inalterable y generado automáticamente.<br><br>**1. Estructura estándar del folio:**<br>El folio se conforma bajo el patrón `[Prefijo]-[Consecutivo]`, donde:<br>• **Prefijo:** Letra **`E`** para solicitudes cuyo Tipo de Ingreso sea `Entrega Directa`, o letra **`R`** para solicitudes cuyo Tipo de Ingreso sea `Recolección`.<br>• **Separador:** Guion medio (`-`).<br>• **Consecutivo:** Número entero secuencial con longitud fija de **6 dígitos**, rellenado con ceros a la izquierda (rango `000001` a `999999`) *(propuesta estándar sujeta a confirmación si se requieren 8 dígitos)*.<br><br>**2. Independencia de secuencias numéricas:**<br>Las secuencias son independientes por cada prefijo; el consecutivo de `E` avanza de manera separada al consecutivo de `R`. Por tanto, pueden coexistir válidamente folios con el mismo número pero distinto prefijo (ej. `E-000001` y `R-000001`).<br><br>**3. Asignación atómica y prevención de colisiones concurrentes:**<br>Durante el procesamiento masivo de un archivo, el sistema debe reservar y asignar los folios dentro de la misma transacción atómica de persistencia, garantizando la estricta correlatividad según el orden físico de las filas válidas en el Excel y eliminando cualquier riesgo de colisión o duplicidad por concurrencia con otros usuarios o procesos individuales (US003). |

---

## 3. Criterio de Aceptación Propuesto (Gherkin BDD)

El siguiente criterio de aceptación debe incorporarse en la sección correspondiente de la historia de usuario **US004_4**:

### **CA — Generación y asignación correlativa de folios por tipo de ingreso (E / R)**

**Dado que** el archivo de carga masiva contiene registros que superaron satisfactoriamente la totalidad de las validaciones de negocio y elegibilidad de US004_4  
**Y** las filas válidas se encuentran listas para su registro y persistencia en el sistema  
**Cuando** el sistema procesa el registro de cada solicitud de devolución válida [RN01]  
**Entonces** el sistema genera y asigna a cada solicitud un folio único e inmutable con la estructura `[Prefijo]-[Consecutivo]` de 6 dígitos numéricos con ceros a la izquierda:  
* Para solicitudes cuyo Tipo de Ingreso es **"Entrega Directa"**, asigna el prefijo **`E-`** seguido del siguiente consecutivo disponible de su secuencia (ej. `E-000045`).  
* Para solicitudes cuyo Tipo de Ingreso es **"Recolección"**, asigna el prefijo **`R-`** seguido del siguiente consecutivo disponible de su secuencia (ej. `R-000128`).  

**Y** el sistema garantiza que la asignación sea correlativa y estrictamente secuencial para las filas del archivo según el orden físico en que aparecen en el Excel  
**Y** no permite la generación de folios duplicados ante operaciones concurrentes de otros usuarios o cargas simultáneas  
**Y** asocia el folio generado a la entidad de la solicitud de devolución recién creada, quedando disponible para su consulta y trazabilidad en el sistema.

---

### 3.1 Tabla de Ejemplos de Verificación (Scenario Outline)

| Fila Excel | VIN | Tipo de Ingreso en Archivo | Último Consecutivo Registrado | Folio Generado Esperado | Estado de Solicitud |
| :---: | :--- | :--- | :---: | :---: | :---: |
| 2 | `3C6UR5FL8NG123456` | `Entrega Directa` | `E-000010` | `E-000011` | `Programación` |
| 3 | `1FTFW1ED4NFC98765` | `Recolección` | `R-000005` | `R-000006` | `Programación` |
| 4 | `2C4RDGBG2MR543210` | `Recolección` | `R-000006` | `R-000007` | `Programación` |
| 5 | `3FA6P0HD8LR112233` | `Entrega Directa` | `E-000011` | `E-000012` | `Programación` |

---

## 4. Consideraciones Técnicas y de Base de Datos

1. **Objeto de Secuencia en Base de Datos:**
   * Se recomienda implementar secuencias nativas de base de datos independientes para cada prefijo (`seq_folio_entrega_directa` y `seq_folio_recoleccion`).
   * Para cargas masivas de $N$ registros, el servicio backend puede solicitar un bloque de $N$ valores consecutivos mediante `nextval` para evitar múltiples llamadas atómicas por fila.
2. **Restricción de Unicidad (Unique Constraint):**
   * La columna `folio_solicitud` en la tabla `solicitud_devolucion` debe contar con un índice único (`UNIQUE INDEX uk_solicitud_folio`) para garantizar a nivel de motor de base de datos la imposibilidad física de duplicados.
3. **Inmutabilidad:**
   * Una vez asignado el folio a la solicitud, este dato no puede ser editado, recalculado ni reutilizado, incluso si la solicitud es posteriormente cancelada o rechazada.

---

## 5. Puntos de Decisión Pendientes con Negocio y Arquitectura

* [ ] **Confirmación de máscara de longitud:** Validar si se autoriza el estándar propuesto de 6 dígitos (`E-000001`) o si Arquitectura requiere 8 dígitos (`E-00000001`).
* [ ] **Política de agotamiento de secuencia:** Confirmar si la numeración es acumulativa histórica indefinida o si contempla reinicio anual mediante prefijo de ejercicio fiscal (ej. `E-2026-000001`).
