---
name: manual-usuario
description: 'Analiza historias de usuario, especificaciones funcionales, flujos de proceso y pantallas para generar manuales de usuario claros, profesionales y orientados a tareas. Aplica las mejores prácticas de redacción técnica y diseño instruccional (ISO/IEC/IEEE 26514, lenguaje claro y documentación centrada en el usuario).'
argument-hint: 'Indica los documentos fuente (HU, especificaciones, diagramas o pantallas) y el alcance/módulo del manual a generar.'
---

# Experto en Análisis y Generación de Manuales de Usuario

Esta skill transforma requerimientos funcionales, historias de usuario, flujos de proceso y diseños de interfaz en **manuales de usuario finales** estructurados, didácticos y orientados a la operación real del negocio.

---

## Cuándo usar esta skill

- Generar un manual de usuario integral para un nuevo módulo o sistema a partir de historias de usuario (HU), especificaciones o pantallas.
- Actualizar o complementar manuales de usuario existentes ante cambios de alcance o nuevas versiones del producto.
- Elaborar guías operativas rápidas (*Quick Reference Guides*) o manuales por rol/perfil de usuario.
- Traducir especificaciones técnicas y criterios de aceptación (Dado/Cuando/Entonces) a instrucciones paso a paso comprensibles para usuarios de negocio.

---

## Plantilla oficial recomendada

Usa preferentemente la plantilla incluida: [plantilla-manual-usuario.md](./assets/plantilla-manual-usuario.md).  
Si el usuario o la organización proporciona una plantilla institucional propia, respeta estrictamente su estructura, secciones, encabezados y estilos corporativos.

---

## Principios rectores y mejores prácticas (ISO/IEC/IEEE 26514)

1. **Enfoque orientado a tareas (*Task-Oriented*):** Organiza el contenido alrededor de lo que el usuario necesita lograr (ej. *"Registrar solicitud de devolución"*, *"Consultar historial de recolecciones"*), no alrededor de la arquitectura técnica o una simple lista de menús.
2. **Lenguaje claro y sin tecnicismos (*Plain Language*):**
   - Evita jerga de desarrollo o base de datos (no usar términos como *boolean*, *endpoints*, *null*, *primary key*, *queries*, *handlers*).
   - Usa la terminología del negocio y del dominio (ej. *folio*, *unidad*, *patio*, *proveedor*, *orden de trabajo*).
   - Redacta en segunda persona respetuosa (*"Haga clic en..."*, *"Seleccione..."*) o en infinitivo con verbos de acción directos.
3. **Estructura clara de cada tarea:** Toda tarea debe contener:
   - **Objetivo:** Qué se logra con esta acción.
   - **Perfil / Rol autorizado:** Quién tiene permiso para realizarla.
   - **Precondiciones:** Qué debe existir o estar configurado antes de empezar.
   - **Pasos secuenciales numerados:** Cada paso indica la acción precisa, el elemento de pantalla y el resultado inmediato visible.
   - **Resultado esperado (Postcondición):** Qué cambia en el sistema (mensaje de éxito, cambio de estatus, generación de folio).
4. **Claridad en elementos de interfaz:**
   - Destaca botones, campos, menús y pestañas en negrita y/o entre corchetes (ej. botón **[Guardar]**, campo **Fecha de Recolección**, menú **Operaciones**).
   - Usa llamadas de atención estándar de Markdown:
     - `> [!NOTE]` para aclaraciones o condiciones de contexto.
     - `> [!TIP]` para atajos, sugerencias de productividad o autocompletados.
     - `> [!WARNING]` para acciones destructivas, irreversibles o advertencias de bloqueo.
     - `> [!IMPORTANT]` para reglas de negocio obligatorias o plazos de corte.
5. **Placeholders visuales estandarizados:** Donde se requiera una imagen o captura de pantalla, incluye un bloque explicativo con el elemento visual que debe destacarse:
   ```markdown
   > **[IMAGEN XX - Nombre de Pantalla / Acción]**  
   > *Descripción visual recomendada:* Captura de la pantalla principal destacando con recuadro el botón **[+ Nueva Solicitud]**.
   ```
6. **Diagramas de flujo de proceso (Mermaid):** Incorpora diagramas de flujo funcionales en Mermaid cuando la navegación entre pantallas o la toma de decisiones del usuario involucre varios caminos o condiciones.
7. **Resolución de problemas y excepciones (*Troubleshooting*):** No documentes solo el camino feliz (*Happy Path*); incluye mensajes de validación comunes, causas probables y acciones correctivas que el usuario puede ejecutar por sí mismo.

---

## Procedimiento de análisis paso a paso

```mermaid
flowchart TD
    A[1. Inspeccionar insumos funcionales y pantallas] --> B[2. Mapear roles, perfiles y alcance]
    B --> C[3. Identificar tareas operativas y flujos]
    C --> D[4. Redactar procedimientos paso a paso]
    D --> E[5. Construir tablas de campos y reglas]
    E --> F[6. Documentar excepciones y preguntas frecuentes]
    F --> G[7. Revisión de calidad y verificación cruzada]
```

### Paso 1: Recolección e inspección exhaustiva de insumos
- Identifica y lee los documentos disponibles: historias de usuario (HU), especificaciones funcionales, diagramas de negocio, maquetas/pantallas HTML o imágenes, tablas de validación y matrices de permisos.
- No asumas comportamientos que no estén respaldados en las fuentes. Si hay ambigüedades o vacíos, regístralos explícitamente como notas `[Pendiente de confirmar con el equipo funcional]`.

### Paso 2: Perfilado de audiencia y alcance
- Define qué perfiles de usuario operan el sistema (ej. Analista de Devoluciones, Supervisor de Patio, Proveedor de Transporte, Administrador).
- Identifica qué módulos y funcionalidades están dentro del alcance del manual y cuáles quedan excluidas explícitamente.

### Paso 3: Mapeo de navegación y estructura de tareas
- Modela la jerarquía de menús y el flujo de navegación mediante un diagrama Mermaid.
- Agrupa las actividades por módulos o procesos de negocio lógicos (ej. Consulta, Registro, Modificación, Aprobación, Carga Masiva).

### Paso 4: Redacción de procedimientos operativos (Guía paso a paso)
Por cada tarea identificada:
1. Define el objetivo, perfil autorizado y precondiciones.
2. Escribe pasos secuenciales, directos y numerados.
3. Especifica los datos de entrada requeridos y las acciones sobre controles (clic, selección en lista, carga de archivo).
4. Describe la retroalimentación del sistema (mensajes emergentes, confirmaciones, advertencias).
5. Especifica la postcondición verificable (folio emitido, cambio de estatus, envío de notificación).

### Paso 5: Catálogo de pantallas y descripción de campos
Para cada formulario o pantalla de captura:
- Genera una tabla de campos con: `#`, `Nombre del Campo`, `Tipo de Control` (Texto, Lista desplegable, Fecha, etc.), `Obligatorio (Sí/No)`, `Formato / Valores permitidos`, y `Regla de Negocio / Descripción operativa`.
- Asegura que las validaciones descritas coincidan con las reglas de negocio (RN) documentadas en las HU.

### Paso 6: Reglas de negocio aplicables al usuario
- Sintetiza las reglas de negocio en un lenguaje comprensible para la operación (tiempos de corte, restricciones de edición según estatus, reglas de duplicidad, límites de archivos adjuntos).

### Paso 7: Matriz de errores frecuentes y solución (Troubleshooting)
- Construye una tabla con tres columnas:
  1. **Situación o Mensaje de Error:** El texto exacto que el usuario ve en pantalla.
  2. **Causa Probable:** Por qué ocurre (ej. falta de permisos, dato duplicado, formato inválido).
  3. **Acción Correctiva:** Pasos claros que el usuario debe seguir para resolverlo antes de levantar un ticket de soporte.

### Paso 8: Glosario de términos y soporte
- Define acrónimos, términos de negocio y conceptos clave del dominio.
- Agrega los canales de soporte técnico y escalamiento (mesa de ayuda, horarios, información que se debe proporcionar al reportar una falla).

### Paso 9: Control de calidad y consistencia
Verifica el manual contra la siguiente lista de chequeo:
- [ ] ¿Cubre todas las HU y flujos funcionales del alcance solicitado?
- [ ] ¿Los nombres de botones y campos coinciden con los de la interfaz/HU?
- [ ] ¿Cada tarea tiene precondiciones y resultado esperado?
- [ ] ¿Se omitieron tecnicismos de programación y base de datos?
- [ ] ¿Las reglas de negocio están explicadas desde la perspectiva del usuario?
- [ ] ¿Las tablas de campos detallan obligatoriedad y formatos válidos?
- [ ] ¿Se incluyen secciones de solución de problemas y glosario?

---

## Reglas esenciales del analista

- **Fidelidad estricta:** No inventes campos, botones, flujos ni permisos que no existan en las fuentes proporcionadas.
- **Transparencia en vacíos:** Si falta información sobre alguna pantalla o regla (por ejemplo, el mensaje exacto de confirmación o un catálogo de valores), documenta la estructura y agrega un indicador visible: `[Pendiente de validar: catálogo de valores oficial]`.
- **Orientación al usuario final:** El lector es un operador de negocio, no un desarrollador ni un QA. La documentación debe enseñarle a realizar su trabajo diario con autonomía, confianza y sin fricción.
