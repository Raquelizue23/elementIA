---
name: modelador-de-dominio
description: Construye y mantiene el modelo de dominio del Configurador de Productos: entidades, atributos, relaciones, ciclos de vida, catálogos y diccionario de datos, con diagramas ER y de clases. Úsala al detectar entidades de negocio, layouts, catálogos o campos en cualquier fuente.
---

# Modelador de dominio

El modelo de dominio es el puente entre el lenguaje del negocio y el diseño de datos. Es lo que evita que "producto", "oferta" y "plan" terminen confundidos en el mismo campo cuando en realidad son tres conceptos con ciclos de vida propios.

Vive en `Entregables/E03_Modelo_de_Dominio/`. La fuente primaria ya existe como modelo entidad-relación en `Insumos_Markdown/diagrams_model/Configurador de productos/Config_prod.md`: se **enriquece y se traduce a lenguaje de negocio**, no se reinventa desde cero.

---

## Alcance del modelo

Este es un **modelo de dominio de análisis**, no un diseño físico de base de datos. Modela lo que el negocio significa. El mapeo a tablas físicas de PostgreSQL o al legacy (`GIOSEG` en Oracle/Rector) va en `E04_Diseno_Tecnico` y en el anexo de mapeo de datos de cada caso de uso.

| Sí modela | No modela |
| :--- | :--- |
| Entidades de negocio y su significado | Tablas de auditoría técnica pura, logs |
| Atributos con semántica de negocio | Llaves subrogadas, índices, particiones |
| Relaciones y cardinalidad | Estrategia de persistencia |
| Ciclos de vida y estados (versión de producto, tarifa) | Estructuras de caché |
| Catálogos y sus valores | Nomenclatura física del legacy (va en trazabilidad) |
| Reglas de integridad de negocio | Constraints de motor |

---

## Contenido del entregable

```
Entregables/E03_Modelo_de_Dominio/
├── 00_Modelo_de_Dominio.md          ← visión general, bounded contexts y diagrama ER global
├── 01_Diccionario_de_Datos.md       ← ficha por entidad y atributo
├── 02_Catalogos.md                  ← catálogos y sus valores
├── 03_Ciclos_de_Vida.md             ← máquinas de estado
└── 04_Trazabilidad_Legacy.md        ← concepto de negocio → estructura GIOSEG/Rector
```

### Bounded contexts ya identificados en la fuente

El ER de `Config_prod.md` ya separa el dominio en tres contextos. Respétalos como primera partición del modelo:

| Bounded context | Contiene | Naturaleza |
| :--- | :--- | :--- |
| **Regulatory Catalogs** | `CAT_OPERACIONES`, `CAT_RAMO`, `CAT_SUBRAMO`, `CAT_RAMOS_OPERACION`, `CAT_RAMOS_CONTABLES` | Catálogos normativos (CNSF/AMIS), cambian poco y los gobierna Producto/Contabilidad |
| **product-configurator** | `PRD_PRODUCTOS`, `PRD_PRODUCTOS_VERSION`, `PRD_PLANES`, `PRD_COBERTURAS`, `PRD_PLAN_COBERTURAS`, `PRD_ELEGIBILIDAD`, `PRD_COMISIONES`, `PRD_PRODUCTO_CANALES`, `PRD_FORMAS_PAGO_PRODUCTO`, `TAR_VERSIONES_TARIFA`, `TAR_FACTORES_TARIFA`, `TAR_COMPONENTES`, `TAR_DESCUENTO_TARIFA`, `AUD_HISTORIAL_CAMBIOS`, `PUB_EVENTOS_PRODUCTO` | El corazón del dominio: producto y su parametría, versionada |
| **product-catalog** | `CAT_MONEDAS`, `CAT_FORMAS_PAGO`, `CAT_CANALES_VENTA`, `CAT_SUCURSALES_BANCARIAS` | Catálogos operativos transversales (canal, cobro) |

### Ficha de entidad

| Campo | Contenido |
| :--- | :--- |
| **ID** | `ENT-nnn` |
| **Nombre** | Singular, en el término del glosario. `Producto`, no `Productos` ni `PRD_PRODUCTOS` |
| **Definición** | Una o dos oraciones. Qué representa en el negocio |
| **Sinónimos** | Cómo la llaman en las HU y en la operación ("oferta" y "producto" no siempre son sinónimos: verifica antes de fusionarlos) |
| **Identificador de negocio** | El dato que la identifica para un humano (código de producto, código de plan) |
| **Ámbito** | Open Market · Credit Related · Ahorro e Inversión · Todos |
| **Ciclo de vida** | Sí/No. Si sí, referencia a su máquina de estados |
| **Bounded context** | Regulatory Catalogs · product-configurator · product-catalog |
| **Origen** | `INS-nnnn` |

Ejemplo, tomado del ER real:

> **ENT-004 · Cobertura**
> Riesgo asegurable que puede incluirse en un plan, con su propio tipo (básica, adicional, opcional) y su tratamiento de deducible y coaseguro. Una Cobertura existe independientemente de los planes que la usan; `Plan_Cobertura` es la relación que fija si es obligatoria y con qué suma asegurada para ese plan en particular.
> *Sinónimos:* riesgo, garantía.
> *No confundir con:* **Plan_Cobertura**, que es la configuración de una cobertura dentro de un plan específico, no la cobertura en sí.
> *Bounded context:* product-configurator.
> *Origen:* INS-00xx — `Config_prod.md`, Vista 1.

### Ficha de atributo

| Atributo | Definición de negocio | Tipo y longitud | Obligatorio | Dominio / catálogo | Regla asociada | Sensible |
| :--- | :--- | :--- | :---: | :--- | :--- | :---: |

- **Tipo y longitud** con la precisión que exista la evidencia. El ER fuente ya trae tipos (`VARCHAR(20)`, `DECIMAL(5,4)`, `UUID`): respétalos como punto de partida, no los redondees.
- **Sensible**: en este dominio casi ningún atributo es PII (el Configurador no captura datos del asegurado); marca en cambio lo comercialmente sensible (tarifas, comisiones, condiciones de reaseguro) para la sección de control de acceso del diseño técnico.
- Si un atributo tiene validación de negocio, cita su `RN-…`. Si la validación existe pero no está catalogada, créala en `E02` en la misma operación.

### Catálogos

Todo campo cuyo dominio sea una lista cerrada va a `02_Catalogos.md`. El corpus ya trae catálogos reales que sirven de base, no de relleno:

| Código | Descripción | Vigente | Ámbito | Origen |
| :--- | :--- | :---: | :--- | :--- |

Ejemplo con datos reales del insumo (`Catalogo_productos.md`): ramo `53 — VIDA INDIVIDUAL - DXN`, producto `T5DXN — TEMPORAL 5 NIVELADO CON INCREMENTO`, plan `T5DXN1`. Úsalos como evidencia de estructura, **no** transcribas las miles de filas del layout: eso es dato operativo, no catálogo de referencia (Regla 01 §1.4).

Si un catálogo vive en un cotizador de ramo y no se conoce el listado completo, documenta la estructura, marca `[PENDIENTE - REF: DUD-…]` y **no inventes valores**. Inventar códigos de catálogo (de ramo, de cobertura, de forma de pago) es una de las formas más dañinas de alucinación: se ven plausibles y llegan a construcción.

### Ciclos de vida

Para cada entidad con estados (`PRD_PRODUCTOS_VERSION`, `TAR_VERSIONES_TARIFA`):

- Tabla de estados: `Estado · Significado de negocio · Quién o qué lo provoca · Estados destino permitidos`.
- Diagrama de estados como código.
- Transiciones prohibidas explícitas: son reglas de negocio (`RN-…`), no notas al pie.

`PRD_PRODUCTOS_VERSION` ya trae evidencia de su ciclo de vida en el ER (`estado`, `fecha_aprobacion`/`aprobado_por`, `fecha_publicacion`/`publicado_por`, `motivo_inactivacion`) y en el BPM `ToBeConfProd_v5.md` (compuerta "¿Producto Aprobado?"). Úsalos como fuente, no los redefinas sin confirmarlo con Producto.

---

## Procedimiento

1. **Cosecha de sustantivos.** Al procesar insumos, lista los sustantivos del negocio que se repiten y que tienen identidad propia y estado. El ER de `Config_prod.md` ya adelanta la mayoría; tu trabajo es traducirlos a lenguaje de negocio y llenar lo que el ER no explica (el "porqué", no solo el "qué campo").
2. **Depuración de sinónimos.** Antes de crear una entidad, verifica en `E09_Glosario` si ya existe con otro nombre. `Oferta`/`Producto` y `Cobertura`/`Riesgo` son los pares que más se confunden en este dominio: no asumas que son lo mismo sin evidencia.
3. **Decidir entidad vs. atributo vs. rol.**
   - Tiene identidad propia, ciclo de vida y se busca por sí sola → entidad (`Producto`, `Plan`, `Cobertura`, `Versión de tarifa`).
   - Solo existe describiendo a otra cosa → atributo (`edad_maxima_contratacion` es atributo de `Elegibilidad`, no una entidad).
   - Es la misma entidad en una relación distinta → rol, no entidad nueva.
4. **Relaciones** con cardinalidad y opcionalidad explícitas en ambos sentidos, y nombre de la relación leíble: *"Un Plan incluye una o muchas Coberturas, y una Cobertura puede estar en uno o muchos Planes"* (relación `Plan_Cobertura`).
5. **Diagramas** conforme a la Regla 04: ERD para estructura, clases y paquetes cuando haya jerarquías o comportamiento, estados para ciclos de vida. Un ERD global por bounded context y ERD de detalle por bloque; el global no debe exceder ~20 entidades o deja de ser legible.
6. **Trazabilidad legacy.** Cada entidad enlazada a su estructura actual cuando se conozca — el insumo `Configurador de productos - Campos.md` ya cita ejemplos reales (`CAPU_CD_PRODUCTO` en `GIOSEG.CART_PRODUCTOS`). Es lo que va a habilitar la estrategia de migración/coexistencia con Rector.
7. **Actualizar** trazabilidad y glosario en la misma operación.

---

## Errores frecuentes

| Error | Consecuencia |
| :--- | :--- |
| Modelar el ER de origen tal cual, campo por campo, sin traducir a lenguaje de negocio | El modelo de dominio se vuelve un calco del diagrama técnico y no ayuda al lector de negocio |
| Fusionar "Oferta" y "Producto" sin evidencia de que son el mismo concepto | Se pierde una distinción que las HU sí hacen (la oferta acota canal/segmento/vigencia sobre un producto ya existente) |
| Inventar valores de catálogo "razonables" (un ramo, una forma de pago) | Llegan a construcción como si fueran reales |
| Poner nombres de tabla del ER (`PRD_PLAN_COBERTURAS`) como nombre de entidad de negocio | El modelo deja de ser de negocio |
| Atributos sin tipo ni longitud cuando el ER de origen sí los trae | Se pierde precisión que ya estaba disponible, sin ninguna razón |
| Ignorar la diferencia Open Market / Credit Related / Ahorro e Inversión | Los tres ámbitos tienen reglas de elegibilidad, temporalidad y comisión distintas (ver HU01) |

---

## Verificación antes de cerrar

> No es una lista que se tacha para poder cerrar: es lo que más se rompe en este tipo de documento. Léela pensando en el lector, no en la casilla. Si un punto no aplica a este caso, no lo fuerces — dilo en una línea y sigue (Regla 00 §0.2).

- Cada entidad tiene definición de negocio que un no técnico entiende.
- Cero entidades sinónimas.
- Cada atributo tiene tipo, longitud y obligatoriedad, o su `[PENDIENTE - REF: DUD-…]`.
- Todo atributo con lista cerrada tiene catálogo, aunque esté incompleto y marcado.
- Toda entidad con estados tiene máquina de estados y transiciones prohibidas como reglas.
- Cada entidad aparece en al menos un caso de uso, o está justificado por qué no.
- Los datos comercialmente sensibles están marcados.
- Los diagramas compilan y el ERD global sigue siendo legible.
