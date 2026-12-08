# Plantilla Oficial: Manual de Usuario

> **Nota para el Analista / Redactor:** Esta plantilla define la estructura estándar para los manuales de usuario del sistema. Conserva las secciones aplicables, ajusta la nomenclatura según el módulo/proyecto y reemplaza el texto entre corchetes `[ ... ]` con la información correspondiente.

---

# [NOMBRE DEL SISTEMA / MÓDULO]
## Manual de Usuario

---

### Control de Versiones

| Versión | Fecha (DD/MM/AAAA) | Autor / Rol | Descripción del Cambio |
| :---: | :---: | :--- | :--- |
| 1.0 | [Fecha] | [Nombre y Rol del Analista] | Versión inicial del manual de usuario |

---

## 1. Introducción y Objetivo

### 1.1 Propósito del Documento
El presente manual tiene como objetivo guiar al usuario final en la comprensión y operación de las funcionalidades de **[Nombre del Sistema / Módulo]**, detallando paso a paso los procesos de negocio, las pantallas, las reglas aplicables y la resolución de dudas frecuentes.

### 1.2 Alcance
Este manual cubre:
- [Proceso o funcionalidad 1]
- [Proceso o funcionalidad 2]
- [Proceso o funcionalidad 3]

*Exclusiones:* Este manual no cubre [procesos fuera de alcance, configuración técnica de infraestructura, etc.].

### 1.3 Audiencia y Perfiles de Usuario
Este documento está dirigido a los siguientes roles operativos:

| Rol / Perfil | Descripción del Rol | Permisos Principales | Frecuencia de Uso |
| :--- | :--- | :--- | :--- |
| `[Nombre del Perfil 1]` | [Responsable de ...] | [Creación, Consulta, Edición...] | [Diario / Periódico] |
| `[Nombre del Perfil 2]` | [Supervisor de ...] | [Aprobación, Reportes...] | [Semanal / Eventual] |

---

## 2. Requisitos Previos y Acceso al Sistema

### 2.1 Requisitos de Acceso
Para operar este módulo, el usuario debe contar con:
1. Equipo con navegador web compatible (Google Chrome, Microsoft Edge en versiones actualizadas).
2. Conexión de red corporativa / VPN activa (si aplica).
3. Credenciales de acceso válidas asignadas por el área de soporte/administrador.
4. Perfil o rol asignado: `[Roles requeridos]`.

### 2.2 Procedimiento de Ingreso
1. Ingrese a la URL: `[URL del sistema o ambiente]`.
2. Capture su usuario y contraseña institucional.
3. Haga clic en el botón **[Iniciar Sesión]**.
4. En el menú principal, diríjase a: **[Ruta de navegación, ej. Operaciones > Devolución de Unidades > Registro]**.

> [!NOTE]
> Si no visualiza el módulo en el menú lateral, verifique con su supervisor que su usuario cuente con el perfil adecuado.

---

## 3. Mapa de Navegación y Estructura General

```mermaid
flowchart TD
    A[Inicio / Dashboard] --> B[Módulo Principal]
    B --> C[Bandeja de Consultas / Listado]
    C --> D[Detalle de Registro]
    C --> E[Nuevo Registro / Carga]
    E --> F[Confirmación / Folio Generado]
```

### 3.1 Elementos Comunes de la Interfaz
- **Barra Superior:** Búsqueda rápida, notificaciones y perfil de usuario.
- **Menú Lateral:** Navegación entre módulos autorizados.
- **Área de Trabajo:** Tabla de datos, formularios y acciones principales.
- **Paginador y Filtros:** Permite segmentar por fecha, estatus, cliente o identificador.

---

## 4. Guía Operativa Paso a Paso (Orientada a Tareas)

<!-- Repetir esta estructura por cada tarea o caso de uso principal -->

### 4.1 Tarea: [Nombre de la Tarea, ej. Registrar Solicitud de Devolución]

**Objetivo:** Permitir al usuario registrar una nueva solicitud en el sistema para dar inicio al flujo operativo.  
**Perfil Autorizado:** `[Perfil que ejecuta la tarea]`  
**Precondiciones:**
- El usuario debe tener sesión activa en el sistema.
- `[Dato previo necesario, ej. La unidad debe encontrarse en estatus 'Activa' y sin solicitud duplicada en proceso]`.

#### Procedimiento de Ejecución:

1. **Acceder a la pantalla:**
   - En el menú principal, seleccione **[Nombre de Módulo]** > **[Submenú / Acción]**.
   - El sistema mostrará la pantalla principal de `[Nombre de Pantalla]`.

   > **[IMAGEN 01 - Pantalla Principal / Botón de Acción]**  
   > *Descripción visual recomendada:* Captura del listado principal destacando con recuadro rojo el botón **[+ Nueva Solicitud]**.

2. **Iniciar captura:**
   - Haga clic en el botón **[+ Nueva Solicitud]** ubicado en la esquina superior derecha.
   - Se abrirá el formulario de captura.

3. **Completar datos requeridos:**
   - Ingrese los datos solicitados de acuerdo con la tabla de campos detallada en la Sección 5.
   - Ingrese el `[Campo Identificador, ej. VIN o Placa]` y haga clic en **[Validar / Buscar]**.
   - El sistema autocompletará la información del catálogo si la unidad es válida.

   > [!TIP]
   > Puede utilizar el autocompletado tecleando los primeros 4 dígitos del identificador.

4. **Confirmar y Guardar:**
   - Revise que los datos sean correctos.
   - Haga clic en el botón **[Guardar / Enviar Solicitud]**.
   - El sistema solicitará confirmación mediante un diálogo emergente: *"¿Desea registrar la solicitud?"*.
   - Seleccione **[Confirmar]**.

5. **Resultado esperado (Postcondición):**
   - El sistema muestra un mensaje de éxito: *"Solicitud registrada correctamente"*.
   - Se genera y muestra en pantalla el número de folio único: `[Ej. SOL-2026-XXXX]`.
   - La solicitud pasa al estatus: `[Estatus inicial, ej. Pendiente de Validación]`.
   - El registro se visualiza en la bandeja general de solicitudes.

---

## 5. Catálogo de Pantallas y Descripción de Campos

### 5.1 Pantalla: [Nombre del Formulario / Pantalla de Captura]

> **[IMAGEN 02 - Formulario de Captura]**  
> *Descripción visual recomendada:* Captura del formulario completo con números de referencia (1, 2, 3...) asociados a las secciones de la tabla de campos.

#### Tabla de Campos y Reglas de Captura:

| # | Campo | Tipo de Control | Obligatorio | Formato / Valores Permitidos | Regla de Negocio / Descripción |
| :-: | :--- | :--- | :---: | :--- | :--- |
| 1 | `[Nombre Campo 1]` | Texto / Numérico | Sí | [Ej. 17 caracteres alfanuméricos] | [Regla RN-XX: Identificador único del activo] |
| 2 | `[Nombre Campo 2]` | Lista desplegable | Sí | [Catálogo de Patios activos] | [Solo muestra patios con capacidad disponible] |
| 3 | `[Nombre Campo 3]` | Selector de fecha | Sí | [DD/MM/AAAA, no menor a hoy + 48 hrs] | [Regla RN-XX: Días hábiles de anticipación] |
| 4 | `[Nombre Campo 4]` | Área de texto | No | [Máximo 250 caracteres] | [Comentarios u observaciones adicionales] |

---

## 6. Reglas de Negocio Clave para el Usuario

En esta sección se resumen las directrices de negocio que el usuario debe considerar al operar el sistema:

- **[RN-01] Validación de duplicidad:** No es posible registrar una nueva solicitud si el activo ya cuenta con una solicitud activa en estatus diferente a *Cancelada* o *Concluida*.
- **[RN-02] Tiempos de atención y corte:** Las solicitudes ingresadas después de las [17:00 hrs] serán procesadas al día hábil siguiente.
- **[RN-03] Restricción de permisos por estatus:** Una vez que la solicitud pasa a estatus `[Estatus bloqueante]`, no podrá ser editada directamente; requerirá solicitar una rectificación con el rol Supervisor.

---

## 7. Preguntas Frecuentes y Solución de Problemas (Troubleshooting)

| Situación / Mensaje de Error | Causa Probable | Acción Correctiva Recomendada |
| :--- | :--- | :--- |
| *"El folio/identificador no fue encontrado"* | El dato fue capturado incorrectamente o el activo no está dado de alta en la base de datos. | 1. Verifique que no existan espacios en blanco.<br>2. Confirme con el área de flota que el activo esté vigente. |
| *"Acceso denegado / No autorizado"* | Su sesión expiró por inactividad o carece del rol necesario. | 1. Cierre sesión e ingrese nuevamente.<br>2. Si persiste, solicite a su administrador el permiso `[NombrePermiso]`. |
| *"El archivo adjunto excede el tamaño permitido"* | El documento supera los 10 MB o el formato no es PDF/JPG/PNG. | Comprima el archivo o conviértalo a formato PDF antes de subirlo nuevamente. |
| Botón de **[Guardar]** deshabilitado | Falta completar uno o más campos obligatorios. | Revise los campos marcados con asterisco rojo (*) y complete la información requerida. |

---

## 8. Glosario de Términos del Negocio

| Término / Sigla | Definición en Lenguaje de Usuario |
| :--- | :--- |
| **[Término 1, ej. Folio]** | Número identificador único asignado automáticamente por el sistema a cada trámite. |
| **[Término 2, ej. Patio]** | Ubicación física autorizada para la recepción, resguardo e inspección de unidades. |
| **[Término 3, ej. OT]** | Orden de Trabajo; documento formal que autoriza un servicio mecánico o trámite vehicular. |

---

## 9. Canales de Soporte y Escalamiento

Si experimenta incidentes técnicos o requiere asistencia con su usuario:
- **Mesa de Ayuda (Help Desk):** `[soporte@empresa.com / Extensión telefónica]`
- **Horario de Atención:** Lunes a Viernes de 08:00 a 18:00 hrs.
- **Para reportar un error:** Proporcione captura de pantalla completa, número de folio (si aplica), fecha/hora y descripción de los pasos ejecutados antes del error.
