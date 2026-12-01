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
| Proyecto             | 26057_MX_Returns Module (Remarketing Tool) |
| Autor                | user-story-analyst |
| Versión             | 2.5 |
| Fecha de Versión    | 2026-11-17 |
| Aprobado por         | Pendiente de aprobación |
| Fecha de Aprobación | Pendiente |

## Historial de Cambios

| Versión | Motivo del Cambio | Realizado por | Fecha |
| -------- | ----------------- | ------------- | ----- |
| 1.0 | Creación inicial de la historia de confirmación y registro en Confluence / Word | GGuijarroAvila / Beatriz Santos | 2026-11-04 |
| 2.0 | Refinamiento de análisis a partir del Peer Review preliminar | user-story-analyst | 2026-11-12 |
| 2.5 | Reestructuración total del alcance: la historia se acota exclusivamente a la **presentación de la información y resultados de la carga masiva** conforme a la interfaz oficial aprobada en Hu05.png y el prototipo Flujo Ejecutivo_v11_2 (1).html. Se asume la ejecución previa de las historias US004_1 a US004_4. Se formalizan los tres estados de resultado reconocidos por negocio (Carga parcial, Carga exitosa y Carga errónea), tarjetas de cifras de control, contenedor del archivo procesado, detalle de errores con scroll y acciones del pie del modal (Descargar plantilla, Cerrar, Cargar otro archivo). Eliminación de huecos funcionales y ambigüedades. | user-story-analyst | 2026-11-17 |

---

# Historia de Usuario

| Campo                       | Valor |
| --------------------------- | ----- |
| Enlace Jira/Azure DevOps    | Pendiente |
| Resumen                     | Visualizar el resultado consolidado del procesamiento del archivo de carga masiva en ventana modal con cifras de control, desglose de errores y opciones de continuidad operativa |
| Título de la Historia      | US004_5_26057_MX_Returns Module_Visualización del resultado de la carga masiva de devoluciones |
| Requerimiento Funcional     | CMP000-RF002 |
| Estimación                 | Pendiente |
| Sprint                      | Pendiente |
| Nivel de Impacto de Negocio | Alta |

---

# Descripción

Esta historia de usuario cubre **exclusivamente la presentación visual y la interacción del usuario con la ventana modal de resultados de la carga masiva** tras la ejecución del procesamiento del archivo Excel.

## Contexto y precondiciones del flujo

Las fases previas de acceso y descarga de layout (US004_1), validación de estructura de archivo y formato (US004_2), validación sintáctica de datos (US004_3) y validación de reglas de negocio / elegibilidad e inserción en base de datos de las filas válidas (US004_4) ya han sido ejecutadas en su totalidad por los servicios backend. La presente historia `US004_5` entra en acción cuando el backend entrega el objeto JSON de respuesta consolidada del procesamiento y el frontend de Remarketing Tool debe renderizar la pantalla final de estado.

## Comportamiento de la interfaz (Referencia: Hu05.png)

El sistema presenta una ventana modal titulada **"Carga masiva"** con subtítulo *"Sube un archivo de Excel con las devoluciones a registrar"*, compuesta por los siguientes bloques funcionales:

1. **Banner de Estado del Procesamiento:** Tarjeta informativa superior que adapta dinámicamente su color, icono y texto según el resultado:
   - **Carga parcial (Estado en Hu05.png):** Se muestra con fondo ámbar/amarillo e icono de advertencia (`⚠️`) cuando existen solicitudes válidas registradas y registros con error rechazados. Indica: *"Se registraron {X} devoluciones. {Y} registros tienen errores y no se cargaron; corrígelos y súbelos en un archivo nuevo."*
   - **Carga exitosa:** Se muestra con fondo verde claro e icono de verificación (`✔️`) cuando el 100% de los registros fueron válidos (`Con errores = 0`). Indica: *"Se registraron {X} devoluciones correctamente. No se encontraron errores en el archivo."*
   - **Carga errónea:** Se muestra con fondo rojo claro e icono de error (`❌`) cuando ninguna fila pudo registrarse (`Cargados correctamente = 0`). Indica: *"No se registró ninguna devolución. Los {Y} registros tienen errores; corrígelos y súbelos en un archivo nuevo."*
2. **Cifras de Control (3 Tarjetas Numéricas):**
   - **Registros leídos:** Total de filas de datos procesadas en el archivo Excel (excluyendo encabezados). Número en color neutro.
   - **Cargados correctamente:** Total de solicitudes creadas y persistidas en el sistema. Número destacado en color verde.
   - **Con errores:** Total de filas que presentaron al menos una inconsistencia y fueron descartadas. Número destacado en color rojo.
   - *Invariante:* `Registros leídos = Cargados correctamente + Con errores`.
3. **Contenedor del Archivo Procesado:** Fila con borde estilizado que presenta el icono de Excel (`.xlsx`), el nombre del archivo cargado (ej. `Template Carga masiva solicitudes devolucion unidades.xlsx`), su tamaño formateado (ej. `129.3 KB`) y una barra de progreso completa en verde indicando procesamiento terminado al 100%.
4. **Detalle de Errores (Lista con Scroll):** Sección visible únicamente cuando existen registros con inconsistencias (`Con errores > 0`). Muestra cada error identificado agrupado por fila física del archivo, indicando el tipo de validación incumplida y los campos involucrados con el formato: `Fila: [N] - [Causa del error]: [Campo1, Campo2]`. Si la lista de errores excede la altura asignada, se activa el scroll vertical nativo. En carga 100% exitosa, esta sección permanece oculta.
5. **Acciones del Pie del Modal (Footer):**
   - **Descargar plantilla (Enlace inferior izquierdo con icono ⤓):** Permite descargar directamente el layout oficial en blanco para que el usuario pueda capturar los registros corregidos o generar un nuevo archivo.
   - **Cerrar (Botón secundario inferior derecho / Botón 'X' superior derecho):** Cierra la ventana modal y regresa al listado principal de Devoluciones. Si se registraron devoluciones exitosas, el listado se refresca automáticamente mostrando los nuevos folios generados.
   - **Cargar otro archivo (Botón primario azul inferior derecho):** Reinicializa el modal al estado inicial de carga para que el usuario pueda examinar y subir un nuevo archivo Excel de manera inmediata.

## Historia

**Como** Agente de EOL  
**Quiero** visualizar en una ventana modal el resultado consolidado del archivo de carga masiva con el desglose de cifras de control, el estado de la carga y el detalle de errores encontrados  
**Para** conocer de inmediato cuántas devoluciones se registraron exitosamente, identificar con precisión las filas y campos con inconsistencias para corregirlos, y decidir si descargar una plantilla nueva, cerrar la ventana o procesar otro archivo.

---

# Roles Involucrados

| Rol | Responsabilidad |
| --- | --------------- |
| Agente de EOL | Revisa en pantalla las cifras de control del procesamiento, analiza el detalle de errores desplegado por fila física, descarga la plantilla si lo requiere, cierra el modal para consultar las solicitudes creadas o selecciona cargar un nuevo archivo. |
| Sistema (Remarketing Tool) | Renderiza la ventana modal con base en el payload de resultado provisto por los servicios de validación y carga previa (US004_1 a US004_4), adapta visualmente los colores e iconos del banner según el estado (parcial, exitosa, errónea), muestra las cifras de control y el detalle de errores con scroll, gestiona la descarga del layout en blanco y actualiza la tabla de Devoluciones al cerrar el modal. |

---

# Criterios de Aceptación

## CA01 — Presentación del resultado de Carga Parcial (Registros exitosos y registros con error)

**Dado que** el Agente de EOL envió un archivo de carga masiva  
**Y** los servicios de validación y persistencia previa (US004_1 a US004_4) finalizaron el procesamiento registrando al menos una devolución exitosa y descartando al menos una fila con error (`Cargados correctamente > 0` y `Con errores > 0`)  
**Cuando** el sistema presenta la ventana modal de resultados de **"Carga masiva"**  
**Entonces** el sistema muestra en la parte superior un banner de advertencia con fondo ámbar/amarillo, icono de alerta (`⚠️`), el título en negrita **"Carga parcial"** y el mensaje dinámico:  
> *"Se registraron {Cargados correctamente} devoluciones. {Con errores} registros tienen errores y no se cargaron; corrígelos y súbelos en un archivo nuevo."*  

**Y** muestra las tres tarjetas de cifras de control con los valores correspondientes:
* **Registros leídos:** Suma total de registros evaluados.
* **Cargados correctamente:** Cantidad de registros guardados, con el número en color verde.
* **Con errores:** Cantidad de registros rechazados, con el número en color rojo.

**Y** muestra la tarjeta informativa del archivo con el icono de Excel, el nombre del archivo cargado, su tamaño en KB/MB y la barra de progreso en verde al 100%.  
**Y** muestra la sección **"Detalle de errores"** desplegando cada fila errónea y sus motivos.  
**Y** muestra habilitadas las opciones: enlace *"Descargar plantilla"*, botón *"Cerrar"*, botón primario *"Cargar otro archivo"* y el icono de cierre *"X"*.

---

## CA02 — Presentación del resultado de Carga Exitosa (100% de registros válidos)

**Dado que** el Agente de EOL envió un archivo de carga masiva  
**Y** los servicios de validación y persistencia previa (US004_1 a US004_4) procesaron satisfactoriamente la totalidad de los registros sin encontrar ninguna inconsistencia (`Con errores = 0` y `Cargados correctamente = Registros leídos`)  
**Cuando** el sistema presenta la ventana modal de resultados de **"Carga masiva"**  
**Entonces** el sistema muestra en la parte superior un banner de éxito con fondo verde claro, icono de verificación (`✔️`), el título en negrita **"Carga exitosa"** y el mensaje:  
> *"Se registraron {Cargados correctamente} devoluciones correctamente. No se encontraron errores en el archivo."*  

**Y** muestra las tarjetas de cifras de control donde:
* **Registros leídos:** Total de registros del archivo.
* **Cargados correctamente:** Igual al total de registros leídos, con el número en color verde.
* **Con errores:** Valor `0`, con el número en color neutro o verde tenue.

**Y** muestra la tarjeta informativa del archivo procesado con su nombre, tamaño y barra completa.  
**Y** la sección **"Detalle de errores"** no se muestra en la pantalla.  
**Y** permanecen disponibles los botones *"Descargar plantilla"*, *"Cerrar"*, *"Cargar otro archivo"* y el icono de cierre *"X"*.

---

## CA03 — Presentación del resultado de Carga Errónea (100% de registros con error)

**Dado que** el Agente de EOL envió un archivo de carga masiva  
**Y** los servicios de validación previa determinaron que todas las filas del archivo contienen al menos un error de negocio o formato (`Cargados correctamente = 0` y `Con errores = Registros leídos`)  
**Cuando** el sistema presenta la ventana modal de resultados de **"Carga masiva"**  
**Entonces** el sistema muestra en la parte superior un banner de error con fondo rojo claro, icono de cancelación (`❌`), el título en negrita **"Carga errónea"** y el mensaje:  
> *"No se registró ninguna devolución. Los {Con errores} registros tienen errores; corrígelos y súbelos en un archivo nuevo."*  

**Y** muestra las tarjetas de cifras de control donde:
* **Registros leídos:** Total de filas leídas.
* **Cargados correctamente:** Valor `0`.
* **Con errores:** Igual al total de registros leídos, con el número en color rojo.

**Y** muestra la tarjeta del archivo procesado con su nombre y tamaño.  
**Y** muestra la sección **"Detalle de errores"** desplegando la totalidad de las filas inconsistentes.  
**Y** muestra habilitadas las opciones *"Descargar plantilla"*, *"Cerrar"*, *"Cargar otro archivo"* y el icono de cierre *"X"*.

---

## CA04 — Estructura, formato y navegación con scroll en el Detalle de Errores

**Dado que** la ventana modal de resultados presenta registros con error (`Con errores > 0`)  
**Cuando** el sistema renderiza la sección **"Detalle de errores"**  
**Entonces** el sistema presenta cada hallazgo ordenado de forma ascendente por el número físico de fila del archivo Excel original.  
**Y** cada línea de error sigue estrictamente la estructura estándar visualizada en Hu05.png:  
`Fila: [N] - [Causa de error]: [Nombre de Campo(s) involucrado(s)]`  
soportando los tipos de error identificados:
* *Fila: N - No cuenta con los siguientes campos obligatorios: C1, C2*
* *Fila: N - La longitud de los siguientes campos es incorrecta: C1*
* *Fila: N - Los siguientes campos tienen un valor inválido: C1*
* *Fila: N - Los siguientes campos tienen un tipo de dato inválido: C1, C2*
* *Fila: N - Los siguientes campos tienen una estructura inválida: C1*
* *Fila: N - No cumple con las condiciones para el proceso de devolución: C1*

**Y** cuando la lista de errores supera la altura visual definida del contenedor (más de 5 renglones de error), el sistema habilita una barra de desplazamiento vertical (scroll) que permite al usuario navegar por todos los errores sin deformar las dimensiones fijas del modal.

---

## CA05 — Acción Descargar plantilla desde la ventana de resultados

**Dado que** el Agente de EOL se encuentra en la ventana modal de resultados de carga masiva (en cualquiera de sus estados: parcial, exitosa o errónea)  
**Cuando** hace clic sobre el enlace/botón **"Descargar plantilla"** ubicado en el pie inferior izquierdo  
**Entonces** el navegador inicia la descarga inmediata del archivo de plantilla oficial en formato `.xlsx` limpio y con encabezados autorizados (Template Carga masiva solicitudes devolucion unidades.xlsx).  
**Y** la ventana modal de resultados se mantiene abierta, conservando visibles sus cifras y detalles de error sin reinicializarse.

---

## CA06 — Acción Cerrar modal y actualización del listado de Devoluciones

**Dado que** el Agente de EOL se encuentra en la ventana modal de resultados de carga masiva  
**Cuando** hace clic en el botón secundario **"Cerrar"** o en el icono **"X"** de la esquina superior derecha  
**Entonces** el sistema cierra la ventana modal y muestra la pantalla principal del listado de Devoluciones.  
**Y** si el procesamiento generó devoluciones (`Cargados correctamente > 0`), la tabla del listado de Devoluciones se actualiza automáticamente incorporando las nuevas solicitudes creadas en las primeras filas de la tabla con su respectivo folio generado y estatus inicial **"Programación"**.  
**Y** si no se registraron devoluciones (`Cargados correctamente = 0`), la tabla del listado de Devoluciones mantiene su contenido sin alteraciones.

---

## CA07 — Acción Cargar otro archivo

**Dado que** el Agente de EOL se encuentra en la ventana modal de resultados de carga masiva  
**Cuando** hace clic en el botón primario **"Cargar otro archivo"**  
**Entonces** el sistema reinicializa el estado del componente y presenta la interfaz de selección/arrastre de archivo nuevo (dropzone), permitiendo al usuario seleccionar inmediatamente un nuevo archivo Excel sin necesidad de cerrar el modal ni recargar la página.

---

# Fuera de Alcance

Quedan formalmente excluidos del alcance de esta historia de usuario:
1. **Descarga inicial del layout desde el menú principal:** Cubierta en `US004_1`.
2. **Validación técnica del archivo:** Validación de extensión `.xlsx`, tamaño máximo (10 MB), estructura de columnas y límite de hasta 1000 filas (cubierta en `US004_2`).
3. **Validaciones sintácticas de campos:** Longitud, obligatoriedad, tipos de dato y pertenencia a catálogos (cubierta en `US004_3`).
4. **Validaciones de negocio y elegibilidad:** Consulta contra FSP, validación de tercer carácter de breakdown/VIN, venta EOL pagada, rangos de odómetro y cálculo de fechas hábiles de recolección (cubierta en `US004_4`).
5. **Transacción de persistencia e inserción en base de datos:** La inserción de filas válidas en las tablas de Remarketing Tool y la reserva de folios correlativos `E/R` se ejecutan en backend previamente a la entrega del resultado a esta historia.
6. **Edición o corrección de datos en pantalla:** El modal no permite editar campos erróneos en línea; la corrección se realiza obligatoriamente mediante la carga de un nuevo archivo corregido.
7. **Exportación de bitácora de errores en archivo CSV:** La descarga de archivos de log o reportes de error separados corresponde a una capacidad adicional no contemplada en la interfaz de Hu05.png.

---

# Reglas de Negocio

| ID Regla | Nombre de la Regla | Descripción |
| -------- | ------------------ | ------------ |
| RN01 | Determinación del Estado de Carga | El sistema determina el banner y mensaje a desplegar evaluando los contadores del resultado:<br>1. **Carga parcial:** Si `Cargados correctamente > 0` y `Con errores > 0`.<br>2. **Carga exitosa:** Si `Cargados correctamente > 0` y `Con errores = 0`.<br>3. **Carga errónea:** Si `Cargados correctamente = 0` y `Con errores > 0`. |
| RN02 | Invariante Matemática de Cifras de Control | La cifra de `Registros leídos` debe ser estrictamente igual a la suma aritmética de `Cargados correctamente` más `Con errores`. No puede existir discrepancia entre el total leído y la suma de sus componentes. |
| RN03 | Nomenclatura Estándar del Detalle de Errores | Cada línea de error debe formularse con el prefijo `Fila: [N] - `, seguido de la descripción comprensible del tipo de error y la lista separada por comas de los nombres de las columnas/campos involucrados tal como aparecen en el encabezado del layout oficial. |
| RN04 | Visibilidad Condicional del Detalle de Errores | La sección "Detalle de errores" solo se muestra cuando `Con errores > 0`. En caso de carga exitosa (`Con errores = 0`), el contenedor se oculta para no saturar la vista. |
| RN05 | Trazabilidad del Archivo Procesado | La tarjeta de archivo debe mostrar el nombre del archivo físico subido por el usuario y su tamaño formateado en KB (o MB si es >= 1024 KB), con la barra de progreso en verde al 100%. |
| RN06 | Sincronización Automática de la Vista Principal | Al ejecutarse el cierre de la ventana modal (mediante la acción 'Cerrar' o el icono 'X'), el sistema debe sincronizar automáticamente la vista principal de Devoluciones sin requerir la recarga manual de la página web (F5), reflejando de forma inmediata las solicitudes registradas exitosamente en las primeras posiciones de la tabla de solicitudes, ordenadas cronológicamente de la más reciente a la más antigua y con estatus inicial 'Programación'. |
| RN07 | Reusabilidad de Cargar Otro Archivo | El botón "Cargar otro archivo" no debe provocar una recarga completa de la página web (`F5`), sino una transición de estado en el componente modal hacia la vista de selección de archivo. |

---

# Diseños de Pantallas

## Pantalla Principal

Listado principal de solicitudes de devolución del módulo de Remarketing Tool, donde el Agente de EOL hace clic en el botón *"Carga masiva"* para abrir el flujo.

**Referencia:**

* Enlace: N/A
* Imagen: Insumos/Flujo Ejecutivo_v11_2 (1).html (Vista principal `Devoluciones.dc.html`)
* Archivo: `Insumos/Flujo Ejecutivo_v11_2 (1).html`

---

## Vista de Detalle

No aplica para esta historia (la vista de detalle corresponde a la consulta individual de solicitud en US002).

**Referencia:**

* Enlace: N/A
* Imagen: N/A
* Archivo: N/A

---

## Ventanas Modales

Modal emergente **"Carga masiva"** en estado de resultados, que despliega el banner de estado, cifras de control en tarjetas horizontales, tarjeta de archivo procesado, contenedor de errores con scroll y botones de acción.

**Referencia:**

* Enlace: N/A
* Imagen: Insumos/Hu05.png
* Archivo: `Insumos/Hu05.png` y prototipo `Insumos/Flujo Ejecutivo_v11_2 (1).html` (modal `simular-carga="Carga parcial"`)

---

## Exportaciones

Descarga de la plantilla vacía de carga masiva en formato `.xlsx`.

**Referencia:**

* Enlace: N/A
* Imagen: N/A
* Archivo: Insumos/Template Carga masiva solicitudes devolucion unidades.xlsx

---

## Estado Sin Información

Aplica cuando un archivo no contiene registros de error (Carga Exitosa): en este caso la sección "Detalle de errores" no se despliega y el cuerpo del modal muestra únicamente el banner verde, las cifras de control y la tarjeta del archivo.

**Referencia:**

* Enlace: N/A
* Imagen: N/A
* Archivo: N/A

---

## Mensajes de Error y Validaciones

Sección "Detalle de errores" integrada dentro del propio modal con formato por fila, lista de campos y barra de desplazamiento vertical conforme a Hu05.png.

**Referencia:**

* Enlace: N/A
* Imagen: Insumos/Hu05.png (Sección *Detalle de errores*)
* Archivo: `Insumos/Hu05.png`

---

## Aprobación de Diseño

| Campo                | Valor |
| -------------------- | ----- |
| Aprobado por         | Equipo de UX / Producto Element |
| Rol                  | Diseñador UX / Product Owner Remarketing Tool |
| Fecha de Aprobación | 2026-11-17 |

---

# Documento de Solución Técnica

## Enlace al Documento Técnico

* URL: Pendiente
* Repositorio: `Raquelizue23/elementIA`
* Documento: Arquitectura Frontend — Componente Modal Carga Masiva (`ModalCargaMasivaResultados.tsx`)

---

## Consideraciones Técnicas

### Arquitectura

El componente frontend (desarrollado en React / TypeScript) recibe el objeto de respuesta provisto por el servicio de orquestación de carga masiva al terminar el procesamiento en backend (historias US004_1 a US004_4). El componente desacopla la lógica de procesamiento y se limita al renderizado condicional de los estados:
* `status: 'PARTIAL' | 'SUCCESS' | 'ERROR'`
* `fileInfo: { fileName: string, fileSize: string, progress: 100 }`
* `summary: { totalRead: number, successCount: number, errorCount: number }`
* `errors: Array<{ rowNumber: number, errorType: string, fields: string[] }>`

### APIs e Integraciones

Consumo de la respuesta de la API REST de procesamiento batch de carga masiva:
* **Endpoint:** `POST /api/v1/returns/bulk-upload`
* **Contrato de Salida esperado por el Modal:**
```json
{
  "status": "PARTIAL",
  "fileName": "Template Carga masiva solicitudes devolucion unidades.xlsx",
  "fileSize": "129.3 KB",
  "summary": {
    "totalRead": 22,
    "successCount": 18,
    "errorCount": 4
  },
  "errors": [
    { "row": 4, "message": "No cuenta con los siguientes campos obligatorios", "fields": ["Cliente", "Flota"] },
    { "row": 4, "message": "La longitud de los siguientes campos es incorrecta", "fields": ["VIN"] },
    { "row": 7, "message": "Los siguientes campos tienen un valor inválido", "fields": ["Flota"] },
    { "row": 12, "message": "Los siguientes campos tienen un tipo de dato inválido", "fields": ["Teléfono", "Fecha de recolección"] },
    { "row": 12, "message": "Los siguientes campos tienen una estructura inválida", "fields": ["Correo electrónico"] },
    { "row": 15, "message": "No cuenta con los siguientes campos obligatorios", "fields": ["Placa"] }
  ]
}
```

### Modelo de Datos

Manejo de estado en memoria del cliente:
* Estado de visibilidad del modal (`isOpen: boolean`).
* Estado de vista del modal (`view: 'upload' | 'processing' | 'result'`).
* Manejo de la lista paginada o virtualizada en el DOM si el número de errores excede 100 elementos para evitar caídas de rendimiento en el navegador.

### Seguridad

* Validación de rol y permisos mediante token JWT (`Agente de EOL`).
* Sanitización contra ataques XSS en la renderización de nombres de archivo y valores de campos devueltos en la lista de errores.
* Validación de que la descarga de la plantilla provenga de un origen seguro HTTPS autorizado.

### Supuestos

* Se asume que el backend ya persistió de forma definitiva en la base de datos las solicitudes contabilizadas en `Cargados correctamente` y que ya cuentan con sus folios asignados.
* Se asume que los nombres de los campos reportados en la lista de errores coinciden exactamente con los encabezados visibles en el archivo Excel descargable.

### Riesgos

* **Sobrecarga de visualización en archivos masivos:** Si un archivo con 1000 filas falla en su totalidad con múltiples errores por fila, la lista podría contener más de 3000 renglones. Se mitiga mediante el scroll vertical con altura fija (`max-height: 240px; overflow-y: auto`) y virtualización de lista.
