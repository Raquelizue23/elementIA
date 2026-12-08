# Manual de Usuario: Módulo de Devoluciones (Returns Module)
## Sistema Remarketing Tool · Element Fleet Management

---

### Control de Versiones del Documento

| Versión | Fecha (DD/MM/AAAA) | Autor / Rol | Descripción del Cambio |
| :---: | :---: | :--- | :--- |
| 1.0 | 08/12/2026 | Equipo de Análisis Funcional y Documentación · Element | Elaboración y emisión del manual de usuario integral del Módulo de Devoluciones, cubriendo el ciclo de vida completo (Etapas 1 a 8), registro individual, carga masiva, logística, patio, gestoría de placas y cierre comercial, basado en las especificaciones funcionales oficiales (US001 a US014) y el prototipo interactivo institucional (v15.3). |

---

## 1. Introducción y Objetivo

### 1.1 Propósito del Documento
El presente manual tiene como objetivo guiar al usuario operativo en la operación integral del **Módulo de Devoluciones (*Returns Module*)**, perteneciente a la plataforma **Remarketing Tool** de **Element Fleet Management**.

A través de este documento, el usuario conocerá paso a paso cómo gestionar el ciclo de vida de devolución de un vehículo desde su registro inicial o carga masiva, la coordinación logística de recolección o entrega directa, el ingreso físico al patio de resguardo, la validación documental, el trámite de baja de placas mediante Órdenes de Trabajo (OT) y la formalización de la venta o subasta hasta el cierre definitivo del expediente.

### 1.2 Alcance del Módulo
El Módulo de Devoluciones abarca las siguientes capacidades operativas:
1. **Consulta y gestión de la bandeja general de solicitudes:** Búsqueda avanzada por VIN, filtros por cliente, flota, proveedor, tipo de ingreso, estatus y rango de fechas, con exportación de reportes.
2. **Registro individual de solicitudes de devolución:** Asistente guiado de captura con validación en línea de VIN ante el inventario de Element, datos de contacto, placas, motivo, ubicación, odómetro, selección de logística, tenencias y registro de daños.
3. **Carga masiva de solicitudes:** Descarga de plantilla oficial en Excel/CSV, procesamiento automatizado de hasta 1,000 registros por archivo, validaciones estructurales y de reglas de negocio, e informe detallado de resultados con bitácora de errores.
4. **Detalle, trazabilidad y seguimiento:** Ficha consolidada con línea de tiempo interactiva de 8 etapas, estados de avance y bitácora de auditoría histórica.
5. **Programación y reprogramación logística (Etapa 2 y 3):**
   - Modalidad **Recolección:** Asignación de proveedor logístico/grúa, patio de destino, ventana horaria en días hábiles y envío automático de notificación formal por correo electrónico.
   - Modalidad **Entrega Directa:** Calendarización de cita en patio y confirmación de recepción.
   - Mecanismos de reprogramación con justificación operativa.
6. **Recepción física en patio (Etapa 3 - Check-in):** Confirmación formal de llegada de la unidad, registro de odómetro de entrada y cambio de estatus a *Recibida en patio*.
7. **Gestión y validación documental (Etapa 4):** Carga, previsualización, descarte y validación de documentos obligatorios (checklist de inspección física, tarjeta de circulación, tenencias, verificación vehicular y factura).
8. **Baja de placas y gestoría vehicular (Etapas 5 y 6):** Solicitud y vinculación de Orden de Trabajo (OT) en el sistema Collateral, monitoreo automático de estatus y registro de comprobante de baja.
9. **Cierre comercial por Venta o Subasta (Etapa 7):** Registro de canal comercial, proveedor comprador, fechas de subasta/venta, importe adjudicado en moneda nacional y carga de comprobante de liquidación.
10. **Consulta consolidada y archivo histórico (Etapa 8):** Consulta de expediente cerrado con tres tarjetas de control (Unidad, Baja de Placas y Venta/Subasta) y descarga del expediente oficial en formato PDF.

*Exclusiones del Módulo:* Facturación electrónica directa al comprador final, reparación mecánica mayor de vehículos siniestrados y administración interna de contratos de arrendamiento (gestionados en sus módulos corporativos correspondientes).

### 1.3 Audiencia y Perfiles de Usuario
Este manual está diseñado para los siguientes roles del ecosistema operativo de Element:

| Rol / Perfil | Nombre en Sistema | Responsabilidades Principales | Permisos Clave | Frecuencia de Uso |
| :--- | :--- | :--- | :--- | :--- |
| **Ejecutivo de Cuenta / Agente EOL** | `Ejecutivo Element` / `Agente EOL` | Operación principal del módulo. Registra solicitudes individuales, ejecuta cargas masivas, coordina recolecciones y entregas directas, monitorea OTs de gestoría, registra ventas/subastas y descarga reportes. | Creación, Edición (Etapas 1-2), Consulta, Cancelación, Calendarización, Carga Masiva y Exportación. | Diario |
| **Cliente / Administrador de Flota** | `Cliente` | Captura solicitudes de devolución de unidades asignadas a su grupo económico o contrato, consulta estatus y proporciona documentos iniciales. | Registro individual, Consulta de solicitudes propias, Carga documental inicial. | Periódico |
| **Supervisor de Patio / Receptor** | `Supervisor Patio` | Registra la confirmación física de llegada de las unidades al patio de resguardo (Check-in), elabora el checklist de inspección y valida la documentación física. | Confirmación de llegada a patio, Carga y validación del checklist físico y documentos de patio. | Diario |
| **Proveedor Logístico (Transporte / Grúa)** | `Proveedor Recolección` | Recibe notificaciones automáticas por correo electrónico, coordina la ruta de retiro en origen y confirma fechas estimadas de recolección. | Recepción de notificaciones, consulta de datos de contacto de retiro. | Según servicio |
| **Gestor Vehicular (Collateral / Trámites)** | `Gestor Vehicular` | Gestiona ante las dependencias de tránsito la baja de placas asociada a la Orden de Trabajo (OT) y emite el comprobante oficial de baja. | Consulta de datos vehiculares, actualización y cierre de OT de placas. | Diario |

---

## 2. Requisitos Previos y Acceso al Sistema

### 2.1 Requisitos de Acceso
Para garantizar un desempeño óptimo en la plataforma, verifique el cumplimiento de los siguientes requisitos:
1. **Navegador Web Compatible:** Google Chrome (versión 110 o superior) o Microsoft Edge (versión 110 o superior), con soporte habilitado para JavaScript y cookies.
2. **Conexión de Red:** Conexión segura a la red corporativa de Element o conexión VPN activa en caso de trabajo remoto.
3. **Credenciales Activas:** Cuenta de usuario institucional (@elementfleet.com o usuario corporativo de cliente) con rol asignado para el Módulo de Devoluciones.
4. **Visualizador de Archivos:** Aplicación para lectura de archivos PDF (Adobe Reader o visualizador nativo del navegador) y software de hoja de cálculo compatible con `.xlsx` y `.csv` (Microsoft Excel, Google Sheets o similar).

### 2.2 Procedimiento de Ingreso
1. Abra su navegador web e ingrese a la dirección oficial del sistema:  
   `https://remarketing.elementfleet.com/returns` (o el ambiente institucional asignado).
2. En la pantalla de autenticación corporativa (Single Sign-On / SSO), capture su **Correo Electrónico Institucional** y **Contraseña**.
3. Haga clic en **[Iniciar Sesión]**. Si su cuenta cuenta con autenticación de doble factor (MFA), complete el código de seguridad enviado a su dispositivo móvil.
4. Una vez autenticado, visualice el menú principal en la barra lateral izquierda y haga clic en **Devoluciones**.
5. El sistema desplegará de forma predeterminada la **Bandeja General de Solicitudes**.

> [!NOTE]
> Si al ingresar no visualiza la opción **Devoluciones** en el menú principal, comuníquese con el Administrador del Sistema para confirmar la asignación del rol correspondiente en el catálogo de seguridad.

---

## 3. Mapa de Navegación y Ciclo de Vida de las Devoluciones

El ciclo de vida de una devolución en Element transita por **8 etapas secuenciales**, garantizando control físico, legal y financiero sobre el activo:

```mermaid
flowchart TD
    E1[Etapa 1: Solicitud Registrada<br/>Captura individual o Carga masiva] --> E2[Etapa 2: Programación<br/>Calendarizar recolección o entrega directa]
    E2 --> E3[Etapa 3: Entrega a Patio<br/>Traslado y Confirmación de llegada / Check-in]
    E3 --> E4[Etapa 4: Documentación en Patio<br/>Validación de checklist, tenencias y tarjeta]
    E4 --> E5[Etapa 5: Baja de Placas<br/>Generación y vinculación de OT en Collateral]
    E5 --> E6[Etapa 6: Monitoreo Baja de Placas<br/>Gestoría vial y cierre formal de OT]
    E6 --> E7[Etapa 7: Venta o Subasta<br/>Asignación comercial, monto y comprobante]
    E7 --> E8[Etapa 8: Cerrada<br/>Expediente consolidado y exportación a PDF]

    subgraph Acciones Transversales
        CANC[Cancelación de Solicitud<br/>Permitida en Etapas 1 y 2 con justificación]
        REPR[Reprogramación de Cita<br/>Permitida en Etapa 2 y 3 por causa justificada]
    end

    E1 -.-> CANC
    E2 -.-> CANC
    E2 -.-> REPR
    E3 -.-> REPR
```

### 3.1 Estructura General de la Interfaz
La pantalla de la plataforma se compone de cuatro zonas fundamentales:
- **Barra Superior (Header):** Logotipo institucional de Element, selector de módulo, buscador global, indicador del rol activo y menú de perfil de usuario con opción de cierre de sesión.
- **Barra de Acciones Rápidas:** Botones principales para **[Crear registro]** (solicitud individual), **[Carga masiva]** y **[Descargar]** (exportar información de la bandeja).
- **Barra de Filtros y Búsqueda Avanzada:** Segmentación por VIN, Tipo de ingreso, Grupo económico, Flota, Proveedor logístico, Rango de fechas de creación y pestañas de estatus con contadores de volumen.
- **Área Principal de Contenido:** Listado dinámico de solicitudes con paginador configurable (10, 25, 50 o 100 registros por página), o formulario de captura por pasos y panel de detalle.

---

## 4. Guía Operativa Paso a Paso (Orientada a Tareas)

---

### Tarea 1: Consultar y Filtrar el Listado de Solicitudes (Bandeja Principal)

**Objetivo:** Localizar, filtrar y consultar el estado operativo de las solicitudes de devolución registradas en el sistema, permitiendo la exportación de reportes.  
**Perfil Autorizado:** Ejecutivo Element, Agente EOL, Cliente, Supervisor de Patio.  
**Precondiciones:** Tener sesión activa en el sistema con permisos de visualización.

#### Procedimiento de Ejecución:

1. **Acceder a la bandeja:**
   - Ingrese al menú lateral y seleccione **Devoluciones**.
   - El sistema mostrará la tabla con todas las solicitudes activas e históricas asociadas a su ámbito de permisos.

   > **[IMAGEN 01 - Bandeja Principal de Devoluciones]**  
   > *Descripción visual recomendada:* Captura de la pantalla principal mostrando la barra superior, los filtros de búsqueda, los contadores de estado y la tabla con columnas Folio, Tipo, VIN, Cliente, Proveedor y Estatus.

2. **Aplicar filtros de búsqueda:**
   - **Búsqueda por VIN:** En el campo de texto **VIN**, capture los 17 caracteres (o los últimos dígitos) del vehículo y presione la tecla *Enter*.
   - **Tipo de Ingreso:** Despliegue el filtro **TIPO** y seleccione *Todos los tipos*, *Entrega directa* o *Recolección*.
   - **Grupo Económico:** Despliegue **GRUPO ECONÓMICO** y seleccione el cliente corporativo deseado (ej. *Grupo Alfa*, *Grupo Orión*).
   - **Flota:** Seleccione la clave de flota correspondiente en el selector **FLOTA** (ej. *M3217*, *M1183*).
   - **Proveedor:** Filtre por el proveedor logístico asignado (**PROVEEDOR**: *Kavak*, *Element*, *Logística Norte*, etc.).
   - **Rango de Fechas:** Defina **FECHA DESDE** y **FECHA HASTA** mediante el selector de calendario interactivo.
   - **Pestañas de Estatus:** Haga clic en cualquiera de las pestañas superiores para ver únicamente solicitudes en esa fase (*Todas*, *Registradas*, *En Programación*, *En Patio*, *En Gestoría*, *Cerradas*, *Canceladas*).

3. **Interpretar los resultados:**
   - La tabla se actualizará automáticamente mostrando:
     - **ID / Folio:** Identificador único del trámite (ej. `SOL-2026-00148` o con prefijo de tipo `R00148`).
     - **Tipo:** Modalidad logística (*Recolección* o *Entrega directa*).
     - **Fecha de creación:** Fecha en que se ingresó la solicitud.
     - **VIN:** Número de identificación vehicular de 17 posiciones.
     - **Grupo Económico:** Razón social del cliente.
     - **Flota:** Código de flota asignado.
     - **Proveedor:** Empresa responsable del traslado o patio.
     - **Estatus:** Etiqueta (*badge*) de color que indica la etapa exacta de la solicitud.
     - **Última actualización:** Fecha y hora del movimiento más reciente.

4. **Exportar información (Descargar reporte):**
   - Haga clic en el botón **[Descargar]** ubicado en la esquina superior derecha.
   - El sistema generará y descargará automáticamente un archivo de hoja de cálculo con los registros filtrados en pantalla.

5. **Acceder al detalle de una solicitud:**
   - Haga clic sobre cualquier renglón o sobre el Folio subrayado de la solicitud para abrir su expediente completo.

---

### Tarea 2: Registrar una Solicitud de Devolución Individual

**Objetivo:** Registrar una nueva solicitud de devolución para una unidad vehicular a través del asistente paso a paso, validando su elegibilidad y generando un folio oficial.  
**Perfil Autorizado:** Ejecutivo Element, Agente EOL, Cliente.  
**Precondiciones:**
- La unidad debe estar registrada en el inventario vehicular de Element.
- La unidad no debe contar con otra solicitud activa en proceso (no cancelada ni cerrada).
- El usuario debe tener a la mano el VIN, datos del contacto, odómetro actual y dirección de ubicación.

#### Procedimiento de Ejecución:

```mermaid
flowchart TD
    A[Clic en '+ Crear registro'] --> B[Paso 1: Validar VIN de 17 posiciones]
    B --> C{¿VIN existe y elegible?}
    C -- No / Duplicado --> D[Mostrar error de validación en pantalla]
    C -- Sí --> E[Prellenar automáticamente datos de unidad]
    E --> F[Capturar Placas, Entidad y Correo]
    F --> G[Paso 2: Documentación inicial]
    G --> H[Paso 3: Motivo de Devolución]
    H --> I[Paso 4: Ubicación física del vehículo]
    I --> J[Paso 5: Odometría actual]
    J --> K[Paso 6: Seleccionar Tipo de Ingreso]
    K --> L[Paso 7: Detalles de Recolección o Patio]
    L --> M[Paso 8: Tenencias y Registro de Daños]
    M --> N[Revisión y Clic en 'Enviar Solicitud']
    N --> O[Folio único generado y estatus 'Registrada']
```

1. **Iniciar el asistente:**
   - En la bandeja principal, haga clic en el botón **[Crear registro]** (o **[+ Nueva Solicitud]**).
   - Se abrirá la pantalla **Registro de unidad**, mostrando el encabezado: *"Compártenos los datos de tu unidad"* y las secciones operativas.

   > **[IMAGEN 02 - Pantalla de Registro de Unidad - Paso 1: Validación de VIN]**  
   > *Descripción visual recomendada:* Captura del formulario mostrando el campo VIN con contador de 17 caracteres, botón [Validar] y la tarjeta de lectura de datos del vehículo prellenados tras la validación exitosa.

2. **Paso 1: Validación e Identificación de la Unidad (VIN):**
   - Ingrese los 17 caracteres alfanuméricos en el campo **VIN \***.
   - Haga clic en el botón **[Validar]**.
   - El sistema validará en tiempo real:
     - Longitud exacta de 17 posiciones (sin caracteres especiales).
     - Existencia del vehículo en las bases de datos de Element.
     - Que la unidad esté activa para devolución (verificación del tercer carácter del breakdown corporativo).
     - Que no exista otra solicitud activa previa para ese mismo VIN.
   - Al ser válido, el sistema mostrará el mensaje en verde:  
     *"VIN validado. La unidad puede continuar con la devolución."*
   - Los campos de **Grupo económico**, **Flota**, **Año**, **Marca**, **Modelo** y **Versión** se completarán automáticamente en modo de solo lectura.

3. **Paso 2: Datos de Contacto y Placas:**
   - **Correo electrónico \*:** Ingrese la dirección del contacto responsable de la entrega.
   - **Placa \*:** Capture el número de placa (entre 6 y 8 caracteres alfanuméricos, sin guiones ni espacios).
   - **Estado / Entidad de la placa \*:** Seleccione en la lista desplegable la entidad federativa de emisión (ej. *Ciudad de México*, *Estado de México*, *Jalisco*, etc.).
   - **Tipo de placas \*:** Seleccione si corresponden a servicio *Particular*, *Federal* o *Carga*.

4. **Paso 3: Carga Documental Inicial (Opcional en registro):**
   - En la sección **Documentación**, si cuenta con copia digitalizada de la tarjeta de circulación o tenencias, haga clic en **[Examinar / Subir archivo]** y adjunte los archivos en formato PDF o imagen (máximo 10 MB).

5. **Paso 4: Motivo de Devolución:**
   - En la lista desplegable **Motivo de devolución \***, seleccione la causa: *Término de contrato / Fin de arrendamiento*, *Siniestro*, *Renovación de flota*, *Insolvencia / Rescisión* u *Otro*.
   - Si selecciona *Otro*, se habilitará de forma obligatoria el campo **Descripción del motivo**, donde deberá redactar la justificación.

6. **Paso 5: Ubicación Física del Vehículo:**
   - Capture el domicilio exacto donde se encuentra la unidad:
     - **Calle y Número Exterior / Interior \***
     - **Código Postal \*:** Al ingresar los 5 dígitos, el sistema sugerirá Estado y Municipio.
     - **Estado / Entidad Federativa \*** y **Municipio / Alcaldía \***
     - **Colonia \***
     - **Referencias del domicilio:** Datos adicionales para el chofer de la grúa (ej. *"Portón blanco frente a parque industrial, timbre 3"*).

7. **Paso 6: Odometría:**
   - **Odómetro \*:** Ingrese el kilometraje actual de la unidad en números enteros positivos (mayor a 0).
   - **Unidad de medida \*:** Seleccione *Kilómetros (km)* o *Millas (mi)*.
   - **Fotografía del odómetro:** Adjunte de forma opcional una fotografía legible del tablero del vehículo.

8. **Paso 7: Tipo de Ingreso y Logística:**
   - Seleccione una de las dos modalidades disponibles:
     - **Recolección:** Seleccione esta opción si requiere que un proveedor de grúa o chofer de Element retire la unidad en el domicilio capturado.
       - Capture **Contacto en sitio \*:** Nombre completo, teléfono a 10 dígitos y correo electrónico de la persona que entregará la llave y unidad.
       - Capture **Posible fecha de retiro:** Propuesta tentativa para coordinar la cita (sujeta a confirmación en Etapa 2).
     - **Entrega Directa en Patio:** Seleccione esta opción si el propio conductor o cliente trasladará la unidad por sus propios medios hasta un patio oficial de Element.
       - Seleccione el **Patio receptor sugerido \*** del catálogo maestro.

9. **Paso 8: Tenencias y Daños Visibles:**
   - **Tenencias:** Indique si la unidad cuenta con pagos de tenencia al corriente (*Al corriente* / *Con adeudos*) y señale el último año pagado.
   - **Registro de Daños:** Indique si la unidad presenta daños estéticos o mecánicos (*Sí / No*). Si marca *Sí*, seleccione las zonas afectadas en el diagrama interactivo de la carrocería (frente, costado izquierdo, costado derecho, trasero, cristales, llantas) y escriba una descripción breve.

10. **Confirmación y Envío:**
    - Revise el resumen general de los datos capturados en pantalla.
    - Haga clic en el botón **[Enviar Solicitud]**.
    - El sistema mostrará un diálogo de confirmación: *"¿Desea formalizar el registro de la solicitud de devolución?"*.
    - Confirme haciendo clic en **[Aceptar]**.
    - El sistema desplegará la pantalla de confirmación:  
      **"¡Registro enviado con éxito!"**  
      Mostrando el número de folio asignado (ej. `SOL-2026-00452`).
    - Haga clic en **[Volver a Devoluciones]** para regresar a la bandeja principal. La solicitud quedará situada en **Etapa 1: Solicitud Registrada**.

---

### Tarea 3: Registrar Solicitudes Masivamente mediante Layout (Carga Masiva)

**Objetivo:** Cargar y procesar de manera simultánea múltiples solicitudes de devolución mediante un archivo de Excel o CSV estandarizado, validando datos y emitiendo folios en bloque.  
**Perfil Autorizado:** Ejecutivo Element, Agente EOL.  
**Precondiciones:**
- Contar con la plantilla oficial actualizada de carga masiva descargada desde el sistema.
- El archivo no debe superar los 1,000 registros de unidades.
- Todas las unidades deben pertenecer al inventario de Element y no tener trámites duplicados activos.

#### Procedimiento de Ejecución:

1. **Acceder a Carga Masiva:**
   - En la bandeja principal, haga clic en el botón **[Carga masiva]** situado en la barra de herramientas superior.
   - Se abrirá la ventana modal interactiva de **Carga Masiva de Devoluciones**.

   > **[IMAGEN 03 - Modal de Carga Masiva y Descarga de Layout]**  
   > *Descripción visual recomendada:* Captura de la ventana modal mostrando el enlace para descargar el layout oficial, la zona de arrastre de archivo (*drag & drop*), el botón [Seleccionar archivo] y las instrucciones de formato.

2. **Descargar el Layout Oficial (Plantilla):**
   - En el modal de carga, haga clic en el enlace **[Descargar plantilla oficial (.xlsx)]**.
   - Guarde el archivo en su equipo. La plantilla contiene las cabeceras predefinidas y listas desplegables integradas para campos como *Entidad de Placas*, *Tipo de Placas*, *Motivo de Devolución* y *Tipo de Ingreso*.

   > [!IMPORTANT]
   > No modifique el nombre ni el orden de las columnas de la plantilla. Modificar la estructura provocará el rechazo automático del archivo.

3. **Llenar la información en la plantilla:**
   - Capture un vehículo por renglón respetando los formatos:
     - `VIN`: 17 caracteres alfanuméricos.
     - `Placa`: 6 a 8 caracteres alfanuméricos.
     - `EntidadFederativa`: Seleccionar de la lista desplegable.
     - `CorreoContacto`: Formato de correo válido (`usuario@dominio.com`).
     - `TelefonoContacto`: Exactamente 10 dígitos numéricos.
     - `Odometro`: Número entero mayor a 0.
     - `CalleNumero`, `CodigoPostal`, `Municipio`, `Estado`: Domicilio de ubicación.
     - `TipoIngreso`: `Recoleccion` o `Entrega Directa`.
   - Guarde el archivo en formato `.xlsx` o `.csv` (tamaño máximo: 15 MB).

4. **Subir el archivo al sistema:**
   - Regrese a la ventana de **Carga masiva** en la plataforma.
   - Arrastre el archivo hacia la zona punteada o haga clic en **[Seleccionar archivo]** para buscarlo en su explorador de archivos.
   - El sistema iniciará la lectura preliminar indicando el nombre del archivo y su peso.

5. **Procesar y validar el archivo:**
   - Haga clic en el botón **[Procesar archivo]**.
   - El sistema ejecutará una validación en dos capas:
     - **Capa 1 (Estructural):** Formato correcto, cabeceras intactas, menos de 1,000 registros, ausencia de renglones vacíos intercalados.
     - **Capa 2 (Reglas de Negocio por Renglón):** Existencia de VIN en Element, no duplicidad de VIN en el archivo ni en el sistema, validez de placas y correos.

6. **Revisar el Resultado de la Carga (Cifras de Control):**
   - El sistema desplegará el panel de resultados con el resumen matemático exacto:
     - **Total de registros leídos:** Cantidad de filas analizadas en el archivo.
     - **Registros exitosos:** Solicitudes creadas con folio asignado.
     - **Registros con error:** Renglones rechazados por incumplimiento de reglas.

   > [!NOTE]
   > El sistema aplica la regla de invariante matemática:  
   > *Total Leídos = Registros Exitosos + Registros con Error*.

   - **Escenario A: Carga 100% Exitosa:** Se muestra un banner verde. Todas las unidades cuentan con folio y se integran a la bandeja principal.
   - **Escenario B: Carga Parcial o con Errores:** Se muestra un banner informativo en ámbar o rojo. Se habilita el botón **[Descargar reporte de errores (.xlsx)]**.

7. **Descargar y Corregir Errores:**
   - Haga clic en **[Descargar reporte de errores]**.
   - El reporte descargado incluirá los datos originales junto con dos columnas adicionales al final:
     - `Numero_Renglon`: Fila exacta del archivo original donde ocurrió el error.
     - `Detalle_Error`: Motivo puntual del rechazo (ej. *"El VIN ya cuenta con la solicitud activa SOL-2026-00089"*, *"Teléfono no cumple con 10 dígitos"* o *"Placa con caracteres inválidos"*).
   - Corrija los renglones señalados y vuelva a cargarlos en un nuevo archivo únicamente con las filas corregidas.
   - Haga clic en **[Cerrar]** para finalizar.

---

### Tarea 4: Consultar Detalle y Seguimiento de una Solicitud

**Objetivo:** Visualizar el expediente completo de una solicitud, su avance en la línea de tiempo de 8 etapas, los documentos adjuntos y el historial de cambios.  
**Perfil Autorizado:** Todos los roles (según su ámbito de acceso).  
**Precondiciones:** La solicitud debe existir registrada en el sistema.

#### Procedimiento de Ejecución:

1. **Abrir el expediente:**
   - Desde la bandeja principal, localice la solicitud deseada y haga clic sobre su folio.
   - Se abrirá la pantalla **Detalle de Solicitud**.

   > **[IMAGEN 04 - Pantalla de Detalle de Solicitud y Línea de Tiempo]**  
   > *Descripción visual recomendada:* Captura del expediente destacando el encabezado con Folio, Cliente, VIN, Estatus, botones de acción contextuales [Editar], [Descargar PDF], y la línea de tiempo horizontal con las 8 etapas marcando la etapa actual.

2. **Revisar el encabezado de control:**
   - Visualice en la parte superior:
     - **Folio oficial:** Identificador único (ej. `SOL-2026-00148`).
     - **Estatus actual:** Etiqueta destacada en color (*Registrada*, *En Programación*, *En Patio*, *En Gestoría*, *Cerrada*, *Cancelada*).
     - **Cliente y Activo:** Razón social del cliente y número de VIN.
     - **Fechas clave:** Fecha y hora de creación, fecha de última modificación y tiempo transcurrido desde el inicio del trámite.

3. **Interpretar la línea de tiempo interactiva (Stepper de 8 Etapas):**
   - La barra horizontal representa el avance secuencial:
     - **Etapa 1:** Registro concluido.
     - **Etapa 2:** Programación de logística.
     - **Etapa 3:** Traslado y entrega a patio.
     - **Etapa 4:** Validación documental en patio.
     - **Etapa 5:** Solicitud y relación de OT de baja de placas.
     - **Etapa 6:** Monitoreo y cierre de OT de placas.
     - **Etapa 7:** Venta o subasta comercial.
     - **Etapa 8:** Solicitud cerrada y archivada.
   - Las etapas completadas se muestran con un icono de marca de verificación (check verde); la etapa activa se muestra resaltada en azul brillante, y las etapas futuras en gris atenuado.

4. **Navegar por las pestañas de información:**
   - **Datos Generales:** Especificaciones técnicas del vehículo (marca, modelo, año, motor, color, placas vigentes) y datos del cliente corporativo.
   - **Logística y Citas:** Modalidad de ingreso (Recolección o Entrega directa), patio de destino asignado, proveedor logístico, fechas y horarios de citas programadas o reprogramadas.
   - **Documentos:** Repositorio digital donde se listan los archivos adjuntos con su estado de validación (*Aprobado*, *Pendiente*, *Rechazado*).
   - **Baja de Placas:** Folio de la Orden de Trabajo (OT) de Collateral, estatus del trámite y comprobante oficial.
   - **Venta / Subasta:** Canal comercial, proveedor comprador, monto adjudicado y comprobante de pago.
   - **Bitácora de Eventos:** Registro cronológico inalterable que detalla quién, cuándo y qué acción realizó sobre la solicitud.

---

### Tarea 5: Modificar o Cancelar una Solicitud de Devolución

**Objetivo:** Actualizar datos permitidos de una solicitud o cancelarla formalmente cuando el trámite no deba continuar.  
**Perfil Autorizado:** Ejecutivo Element, Agente EOL.  
**Precondiciones:**
- **Para Modificar:** La solicitud debe encontrarse en **Etapa 1 (Solicitud Registrada)** o **Etapa 2 (Programación)**. Una vez que la unidad es recibida en patio (Etapa 3 en adelante), los datos base quedan bloqueados para proteger la integridad operativa.
- **Para Cancelar:** La solicitud debe estar antes de la confirmación física de llegada a patio (Etapas 1 y 2).

#### Procedimiento de Modificación:

1. Ingrese al detalle de la solicitud deseada.
2. En la barra de acciones superior, haga clic en el botón **[Editar]**.
3. El sistema entrará en **Modo Edición** (resaltado con un marco ámbar informativo).
4. Actualice los campos permitidos:
   - Datos de contacto (nombre, teléfono, correo).
   - Domicilio de ubicación del vehículo (si aún no se ha despachado la grúa).
   - Motivo de devolución y observaciones.
   - Corrección de odómetro o placas.
5. Haga clic en el botón **[Guardar Cambios]**.
6. El sistema confirmará: *"Solicitud actualizada correctamente"*, y registrará el evento en la bitácora histórica.

#### Procedimiento de Cancelación:

1. Ingrese al detalle de la solicitud (que se encuentre en Etapa 1 o 2).
2. En la esquina superior derecha, haga clic en el botón **[Cancelar solicitud]**.
3. Se abrirá la ventana modal: **"Confirmar Cancelación de Solicitud"**.
4. Seleccione obligatoriamente el **Motivo de cancelación** en la lista desplegable:
   - *Cancelación solicitada por el cliente*
   - *Unidad asignada a otro contrato / Renovación interna*
   - *Error en captura de unidad*
   - *Unidad no disponible para entrega*
5. En el campo **Nota explicativa \***, capture una justificación detallada de al menos 15 caracteres.
6. Haga clic en el botón rojo **[Confirmar Cancelación]**.
7. La solicitud pasará inmediatamente al estatus **Cancelada**, se liberará el VIN para permitir futuros trámites y el expediente quedará bloqueado para cualquier acción posterior.

---

### Tarea 6: Programar y Reprogramar Logística (Etapas 2 y 3)

**Objetivo:** Confirmar la asignación de patio, proveedor de transporte y fecha/hora para la entrega directa o recolección de la unidad, enviando las notificaciones automáticas correspondientes.  
**Perfil Autorizado:** Ejecutivo Element, Agente EOL.  
**Precondiciones:** La solicitud debe encontrarse en **Etapa 2 (Programación)** o **Etapa 3 (Entrega a patio)** para reprogramaciones.

```mermaid
flowchart TD
    A[Solicitud en Etapa 2: Programación] --> B{¿Tipo de Ingreso?}
    B -- Recolección --> C[Asignar Proveedor de Grúa, Patio Destino, Fecha hábil y Ventana Horaria]
    C --> D[Confirmar Programación]
    D --> E[Envío automático de Correo formal al Proveedor con datos de retiro]
    E --> F[Avanza a Etapa 3: En Traslado a Patio]

    B -- Entrega Directa --> G[Asignar Patio Receptor, Fecha hábil y Horario de cita]
    G --> H[Confirmar Cita]
    H --> I[Generar confirmación de cita para el conductor]
    I --> F

    F --> J{¿Surge imprevisto?}
    J -- Sí --> K[Reprogramar: Seleccionar nueva fecha hábil + Motivo]
    K --> L[Notificación de Reprogramación y actualización de cita]
```

#### Opción A: Programar Recolección con Proveedor (US007 / US008)

1. En el detalle de la solicitud, ubíquese en el panel **Programación de Logística**.
2. Complete los campos obligatorios:
   - **Proveedor de Recolección \*:** Seleccione el proveedor de transporte en la lista desplegable (ej. *Kavak Transportes*, *Grúas y Logística del Centro*, etc.).
   - **Patio de Destino \*:** Seleccione el patio de Element donde se entregará el vehículo (ej. *Patio Tlalnepantla*, *Patio Guadalajara*, *Patio Monterrey*).
   - **Fecha de Recolección \*:** Seleccione una fecha válida en el calendario.

   > [!IMPORTANT]
   > **Regla de días hábiles:** Las fechas de recolección y entrega únicamente pueden programarse de **Lunes a Viernes**. Quedan inhabilitados automáticamente los sábados, domingos y los días festivos oficiales conforme a la Ley Federal del Trabajo en México (1 de enero, primer lunes de febrero, tercer lunes de marzo, 1 de mayo, 16 de septiembre, 1 de octubre cada 6 años, tercer lunes de noviembre y 25 de diciembre).

   - **Ventana Horaria \*:** Seleccione el turno acordado: *Matutino (09:00 - 13:00 hrs)* o *Vespertino (13:00 - 18:00 hrs)*.
3. Revise los datos de origen (dirección completa de retiro y datos del contacto en sitio).
4. Haga clic en el botón **[Confirmar Programación]**.
5. **Resultado automático (US008):**
   - El sistema genera y envía automáticamente un correo electrónico formal al proveedor logístico asignado conteniendo: Folio de trámite, VIN (17 posiciones), N° económico, Razón social del cliente, Patio de entrega con dirección y contacto, Fecha programada, Ventana horaria, Dirección completa de retiro y Teléfono del contacto en sitio.
   - La solicitud avanza automáticamente a **Etapa 3: Entrega a patio**.

#### Opción B: Programar Entrega Directa en Patio (US006)

1. En el panel de programación, seleccione:
   - **Patio de Destino \*:** Patio oficial de Element donde el cliente entregará la unidad.
   - **Fecha de Entrega Directa \*:** Fecha hábil seleccionada en el calendario.
   - **Horario de Cita \*:** Rango de atención del patio seleccionado.
2. Haga clic en **[Confirmar Entrega Directa]**.
3. El sistema emitirá el comprobante de cita para el conductor y situará el trámite en **Etapa 3: Entrega a patio**.

#### Reprogramación de Recolección o Entrega (US006_1 / US007_1)

1. Si el cliente, transportista o patio no pueden atender la cita en la fecha pactada, ingrese a la solicitud en Etapa 3.
2. En el panel de logística, haga clic en el botón **[Reprogramar Cita]**.
3. Capture:
   - **Nueva Fecha de Cita \*:** Fecha hábil posterior a la fecha actual.
   - **Nuevo Horario / Ventana Horaria \***.
   - **Motivo de la Reprogramación \*:** Seleccione la justificación (*Unidad no disponible en domicilio*, *Imprevisto mecánico de grúa*, *Condiciones climáticas / Bloqueo vial*, *Solicitud expresa del cliente*).
   - **Comentarios adicionales:** Explicación puntual.
4. Haga clic en **[Confirmar Reprogramación]**.
5. El sistema recalendarizará la cita, notificará nuevamente a las partes y registrará el cambio en la bitácora de auditoría.

---

### Tarea 7: Registrar Confirmación de Llegada a Patio (Etapa 3 - Check-in)

**Objetivo:** Formalizar la recepción física del vehículo en las instalaciones del patio de resguardo asignado, registrando fecha/hora real de arribo y habilitando la etapa documental.  
**Perfil Autorizado:** Supervisor de Patio, Agente EOL, Ejecutivo Element.  
**Precondiciones:**
- La solicitud debe encontrarse en **Etapa 3 (Entrega a patio)**.
- El vehículo debe encontrarse físicamente presente en el patio.

#### Procedimiento de Ejecución:

1. Localice la solicitud en la bandeja principal o escanee el folio/código de la unidad en la app de patio.
2. En el panel de **Entrega a Patio**, haga clic en el botón **[Registrar Llegada a Patio]**.
3. Se abrirá el formulario de Check-in físico:
   - **Modalidad Recolección (Folios R-XXXXX):**
     - Verifique la fecha y hora en que la grúa retiró el vehículo y la fecha/hora en que ingresó a la caseta del patio.
   - **Modalidad Entrega Directa:**
     - Capture la **Fecha de Recepción Real \*** (no puede ser futura) y **Hora de Ingreso \***.
   - **Odómetro de Entrada en Patio \*:** Capture la lectura física exacta del odómetro al ingresar a las instalaciones.
   - **Estatus de Recepción \*:** Seleccione *Recibida Conforme* o *Recibida con Observaciones*.
   - **Comentarios de Recepción:** Anote detalles preliminares (ej. *"Unidad arriba en grúa sin llave de repuesto"* o *"Batería descargada"*).
4. Haga clic en el botón **[Confirmar Recepción en Patio]**.
5. **Resultado esperado (Postcondición):**
   - El sistema cambia el estatus de la solicitud a **Recibida en patio**.
   - Se concluye la Etapa 3 y se desbloquea de inmediato la **Etapa 4: Documentación**.

---

### Tarea 8: Cargar y Validar Documentación de la Solicitud (Etapa 4)

**Objetivo:** Adjuntar, revisar y validar la documentación física y legal obligatoria requerida para deslindar la unidad y habilitar el trámite de baja de placas.  
**Perfil Autorizado:** Supervisor de Patio, Agente EOL, Ejecutivo Element.  
**Precondiciones:** La unidad debe estar confirmada como recibida en patio (Etapa 4 activa).

#### Procedimiento de Ejecución:

1. Ingrese a la solicitud y diríjase a la pestaña **Documentos**.
2. Revise la lista de documentos clasificados por obligatoriedad:
   - **Checklist de Inspección Física de Patio (Obligatorio):** Inventario de estado de carrocería, llantas, interiores, accesorios y fotos del vehículo en patio.
   - **Tarjeta de Circulación (Obligatorio):** Documento original o copia legible.
   - **Comprobantes de Pago de Tenencias (Obligatorio):** Historial de los últimos 5 ejercicios fiscales pagados.
   - **Comprobante de Verificación Vehicular (Obligatorio para entidades aplicables):** Certificado y holograma vigente.
   - **Copia de Factura / Carta Factura (Opcional o según cliente).**
   - **Llave de repuesto / Control (Opcional):** Constancia de entrega.

   > **[IMAGEN 05 - Panel de Carga y Validación Documental]**  
   > *Descripción visual recomendada:* Captura de la tabla de documentos con botones [Subir], [Ver previsualización], [Eliminar] y la casilla de verificación [x] Validar contenido con el indicador de estatus verde 'Aprobado'.

3. **Subir un documento:**
   - En la fila del documento correspondiente, haga clic en el botón **[Subir]** (o **[Examinar]**).
   - Seleccione el archivo en su equipo (Formatos admitidos: `.pdf`, `.jpg`, `.jpeg`, `.png`; tamaño máximo por archivo: 10 MB).
   - El sistema cargará el archivo y mostrará el nombre del archivo, fecha de carga y tamaño.

4. **Previsualizar y verificar el contenido:**
   - Haga clic en el icono de **Ojo / Previsualizar** para inspeccionar el documento en el visor integrado sin necesidad de descargarlo.
   - Si el archivo subido es incorrecto o ilegible, haga clic en el icono de **Bote de basura / [Eliminar]**; el sistema solicitará confirmación: *"¿Deseas eliminar este documento?"* y permitirá cargar uno nuevo.

5. **Aprobar / Validar el documento:**
   - Una vez comprobada la legibilidad y veracidad del archivo, marque la casilla de verificación **[x] Validar contenido**.
   - El estado del documento cambiará de *Pendiente* a **Aprobado** (badge verde).

6. **Completar la etapa documental:**
   - Una vez que todos los documentos marcados como **Obligatorios** se encuentren en estatus **Aprobado**, se habilitará el botón **[Aprobar Etapa Documental]**.
   - Haga clic en **[Aprobar Etapa Documental]**.
   - La solicitud avanzará automáticamente a **Etapa 5: Baja de placas**.

---

### Tarea 9: Solicitar y Monitorear la Baja de Placas (Etapas 5 y 6)

**Objetivo:** Generar y asociar la Orden de Trabajo (OT) de gestoría en el sistema Collateral para tramitar la baja de placas vehicular, y monitorear su resolución definitiva.  
**Perfil Autorizado:** Ejecutivo Element, Agente EOL, Gestor Vehicular.  
**Precondiciones:** La Etapa 4 (Documentación) debe estar completada y aprobada al 100%.

```mermaid
flowchart TD
    A[Etapa 5: Baja de Placas Activa] --> B[Capturar o Vincular No. de OT de Collateral<br/>Numérico de hasta 6 dígitos]
    B --> C[Clic en 'Relacionar OT']
    C --> D[OT vinculada con estatus 'En trámite']
    D --> E[Avanza a Etapa 6: Monitoreo de Baja de Placas]
    E --> F[Proceso Batch diario monitorea estatus en Collateral]
    F --> G{¿OT cerrada con comprobante?}
    G -- No --> F
    G -- Sí / Cierre Manual --> H[Estatus de OT cambia a 'Cerrada'<br/>Se adjunta Comprobante Oficial de Baja]
    H --> I[Avanza a Etapa 7: Venta o Subasta]
```

#### Procedimiento en Etapa 5: Solicitar y Relacionar OT (US011)

1. En el expediente de la solicitud, sitúese en la sección **Baja de Placas (Gestoría Vehicular)**.
2. Ingrese el identificador oficial de la orden de trabajo:
   - **Número de OT \*:** Capture el número de OT asignado por el sistema Collateral (valor numérico de hasta 6 dígitos, ej. `56094`).
   - **Entidad de Gestoría:** Estado donde se tramita la baja (autocompletado según la entidad de las placas).
   - **Proveedor / Gestor asignado:** Despacho de gestoría vehicular asignado.
3. Haga clic en el botón **[Relacionar OT]**.
4. El sistema validará que el número de OT no esté duplicado con otra unidad activa, asociará el folio y cambiará el estado de gestoría a **En trámite**.
5. La solicitud avanzará a **Etapa 6: Monitoreo de baja de placas**.

#### Procedimiento en Etapa 6: Monitorear y Concluir Baja de Placas (US012)

1. **Monitoreo Automatizado:** El sistema cuenta con un proceso batch nocturno que consulta la interfaz con Collateral para detectar el cambio de estado de la OT.
2. **Cierre y Verificación:**
   - Cuando el gestor concluye el trámite ante la dependencia gubernamental, la OT cambia a estatus **Cerrada**.
   - Se adjunta automáticamente (o de manera manual por el Ejecutivo) el **Comprobante Oficial de Baja de Placas** (documento sellado por la Secretaría de Movilidad/Finanzas).
   - Verifique que el documento de baja sea visible en la sección de documentos.
3. Haga clic en **[Confirmar Conclusión de Baja de Placas]**.
4. La solicitud avanza de inmediato a **Etapa 7: Venta o subasta**.

---

### Tarea 10: Registrar Información Comercial de Venta o Subasta (Etapa 7)

**Objetivo:** Capturar los datos de la transacción comercial de adjudicación de la unidad (canal, comprador, fechas, monto) y cargar el comprobante financiero para autorizar el paso a cierre.  
**Perfil Autorizado:** Ejecutivo Element, Agente EOL (Equipo de Remarketing).  
**Precondiciones:**
- La Etapa 6 (Baja de Placas) debe estar concluida satisfactoriamente con su comprobante respectivo.
- La unidad debe haber sido adjudicada mediante subasta o venta directa.

#### Procedimiento de Ejecución:

1. Ingrese al expediente de la solicitud situada en **Etapa 7: Venta o subasta**.
2. En el panel comercial, haga clic en **[Registrar Datos de Venta / Subasta]**.
3. Complete la información requerida en el formulario:
   - **Tipo de Canal Comercial \*:** Seleccione entre **Venta** (venta directa a cliente/empleado/tercero) o **Subasta** (subasta digital o física con proveedores mayoristas).
   - **Proveedor Comprador \*:** Seleccione la razón social del comprador en el catálogo dinámico de compradores autorizados (ej. *Kavak*, *Copart*, *Subastas en Línea México*, etc.).
   - **Fecha de Inicio del Proceso \*:** Fecha en que se publicó la unidad en subasta o se inició la negociación de venta (no puede ser anterior a la llegada de la unidad a patio).
   - **Fecha de Fin del Proceso \*:** Fecha de adjudicación o cierre comercial (debe ser igual o posterior a la fecha de inicio).
   - **Monto de Venta / Subasta (MXN) \*:** Importe total de adjudicación en moneda nacional, sin comisiones (ej. `$ 285,000.00`).
4. **Carga del Comprobante Financiero:**
   - En la sección **Comprobante de Venta o Subasta \*:** Adjunte la factura de liquidación, ficha de depósito en firme o constancia de liquidación emitida por la casa de subasta (formato PDF o imagen, máx. 10 MB).
5. **Casilla de Autorización Formal:**
   - Marque obligatoriamente la casilla:  
     `[x] Confirmo que la información comercial y el comprobante de venta/subasta han sido validados y autorizo el paso al cierre definitivo del expediente.`
6. Haga clic en el botón verde **[Confirmar y Avanzar a Cierre]**.
7. El sistema guardará el registro en la bitácora de auditoría y trasladará la solicitud a su etapa final: **Etapa 8: Cerrada**.

---

### Tarea 11: Consulta Consolidada de Solicitud Cerrada y Exportación a PDF (Etapa 8)

**Objetivo:** Consultar el expediente histórico consolidado de una solicitud concluida y descargar el documento oficial en formato PDF para archivo o entrega al cliente.  
**Perfil Autorizado:** Todos los perfiles con acceso a consultas.  
**Precondiciones:** La solicitud debe encontrarse en estatus **Cerrada**.

#### Procedimiento de Ejecución:

1. En la bandeja principal, localice la solicitud cerrada (marcada con badge gris o verde oscuro: **Cerrada**).
2. Haga clic en el folio para abrir la **Vista de Cierre Consolidada**.
3. La pantalla presentará el expediente estructurado en **tres tarjetas maestras de control**:

   > **[IMAGEN 06 - Vista Consolidada de Solicitud Cerrada]**  
   > *Descripción visual recomendada:* Captura de la pantalla final mostrando las tres tarjetas: Tarjeta 1 (Información de la Unidad y Logística), Tarjeta 2 (Baja de Placas y OT) y Tarjeta 3 (Venta o Subasta con Comprador y Monto), junto con el botón superior [Descargar PDF].

   - **Tarjeta 1: UNIDAD**
     - Grupo económico / Cliente
     - VIN (17 posiciones)
     - Placa histórica y entidad federativa
     - Tipo de ingreso ejecutado (*Recolección* o *Entrega directa*)
     - Patio receptor asignado
     - Odómetro final registrado
   - **Tarjeta 2: BAJA DE PLACAS**
     - Folio de la Orden de Trabajo (OT)
     - Estatus final de gestoría (*Cerrada*)
     - Fecha de conclusión de la baja
     - Enlace al documento oficial de baja digitalizado
   - **Tarjeta 3: VENTA O SUBASTA**
     - Tipo de canal comercial (*Venta* o *Subasta*)
     - Periodo de comercialización (*Fecha Inicio* a *Fecha Fin*)
     - Proveedor comprador adjudicado
     - Monto final obtenido en Moneda Nacional (`$ XXX,XXX.00 MXN`)
     - Enlace al comprobante de liquidación
4. **Descargar Expediente en PDF (US014):**
   - En la parte superior derecha, haga clic en el botón **[Descargar PDF]**.
   - El sistema generará y descargará en segundos el documento:  
     `Expediente_Cierre_[Folio]_[VIN].pdf`  
     con membrete oficial de Element, código QR de verificación de autenticidad y el resumen ejecutivo de las 8 etapas.

---

## 5. Catálogo de Pantallas y Descripción de Campos

### 5.1 Pantalla: Bandeja Principal (Listado de Devoluciones)

| # | Nombre del Campo / Control | Tipo de Control | Obligatorio | Formato / Valores Permitidos | Regla de Negocio / Descripción Operativa |
| :-: | :--- | :--- | :---: | :--- | :--- |
| 1 | **Buscar VIN** | Caja de texto | No | Hasta 17 caracteres alfanuméricos | Filtra en tiempo real las solicitudes que coincidan con el VIN ingresado. |
| 2 | **TIPO** | Lista desplegable | No | *Todos los tipos*, *Entrega directa*, *Recolección* | Segmenta por la modalidad logística de ingreso pactada. |
| 3 | **GRUPO ECONÓMICO** | Lista desplegable | No | Catálogo de clientes activos | Limita la visualización a las razones sociales seleccionadas. |
| 4 | **FLOTA** | Lista desplegable | No | Claves de flota alfanuméricas | Filtra por código de flota corporativa. |
| 5 | **PROVEEDOR** | Lista desplegable | No | Catálogo de transportistas y patios | Filtra por el proveedor logístico asignado. |
| 6 | **FECHA DESDE / HASTA** | Selector de fecha | No | `DD/MM/AAAA` | Delimita el periodo de creación de las solicitudes. |
| 7 | **Pestañas de Estatus** | Filtro de botones | No | *Todas*, *Registradas*, *En Programación*, *En Patio*, etc. | Filtra instantáneamente por la etapa del ciclo de vida. |
| 8 | **Botón [Crear registro]** | Botón de acción | N/A | Clic | Redirige al asistente de captura individual. |
| 9 | **Botón [Carga masiva]** | Botón de acción | N/A | Clic | Despliega la ventana modal de carga de archivos Excel/CSV. |
| 10 | **Botón [Descargar]** | Botón de acción | N/A | Clic | Exporta a Excel los renglones coincidentes con los filtros aplicados. |

---

### 5.2 Pantalla: Asistente de Registro Individual de Unidad

| # | Nombre del Campo | Tipo de Control | Obligatorio | Formato / Valores Permitidos | Regla de Negocio / Descripción Operativa |
| :-: | :--- | :--- | :---: | :--- | :--- |
| 1 | **VIN** | Texto + Botón Validar | **Sí** | 17 caracteres alfanuméricos | Identificador vehicular. Debe existir en Element, estar activo y no tener trámites en curso. |
| 2 | **Grupo económico** | Texto (Solo lectura) | N/A | Razón social corporativa | Poblado automáticamente tras la validación exitosa del VIN. |
| 3 | **Flota / Marca / Modelo / Año** | Texto (Solo lectura) | N/A | Datos técnicos del auto | Extraídos de la ficha maestra del vehículo en el inventario. |
| 4 | **Correo electrónico** | Caja de texto | **Sí** | Formato de email (`texto@dominio.ext`) | Correo de contacto del conductor o administrador que entrega. |
| 5 | **Placa** | Caja de texto | **Sí** | 6 a 8 caracteres alfanuméricos | Placa física asignada a la unidad. Sin guiones ni caracteres especiales. |
| 6 | **Estado / Entidad de la placa** | Lista desplegable | **Sí** | 32 entidades federativas de México | Estado emisor de la matrícula vehicular. |
| 7 | **Tipo de placas** | Lista desplegable | **Sí** | *Particular*, *Federal*, *Carga*, *Arrendamiento* | Determina el procedimiento fiscal y de gestoría para la baja. |
| 8 | **Motivo de devolución** | Lista desplegable | **Sí** | *Fin de arrendamiento*, *Siniestro*, *Renovación*, *Otro* | Causa de la devolución. Si elige *Otro*, habilita campo de descripción obligatoria. |
| 9 | **Calle y Número** | Caja de texto | **Sí** | Alfanumérico (máx. 100 caracteres) | Domicilio donde se encuentra físicamente el vehículo. |
| 10 | **Código Postal** | Caja de texto | **Sí** | 5 dígitos numéricos | Autocompleta entidad y alcaldía/municipio. |
| 11 | **Odómetro** | Numérico entero | **Sí** | Enteros positivos > 0 | Kilometraje actual de la unidad reportado por el conductor. |
| 12 | **Unidad de medida** | Selector radial | **Sí** | *Kilómetros (km)* / *Millas (mi)* | Unidad de calibración del tablero. |
| 13 | **Tipo de ingreso** | Selector de tarjetas | **Sí** | *Recolección* o *Entrega directa* | Define si requiere grúa corporativa o traslado por el usuario. |
| 14 | **Contacto en sitio** | Cajas de texto | **Sí** (en Recolección) | Nombre, Teléfono (10 dígitos) y Correo | Persona que entregará llaves y auto al chofer del transporte. |
| 15 | **Patio sugerido** | Lista desplegable | **Sí** (en Entrega) | Catálogo de Patios Element | Instalación donde el cliente entregará el automóvil. |
| 16 | **Tenencias al corriente** | Selector radial | **Sí** | *Al corriente* / *Con adeudos* | Registro del historial tributario vehicular. |
| 17 | **Registro de daños** | Selector + Diagrama | **Sí** | *Sí* / *No* + Zonas marcadas | Inventario gráfico de golpes, rayones o siniestros visibles. |

---

### 5.3 Pantalla: Programación Logística y Recepción en Patio

| # | Nombre del Campo | Tipo de Control | Obligatorio | Formato / Valores Permitidos | Regla de Negocio / Descripción Operativa |
| :-: | :--- | :--- | :---: | :--- | :--- |
| 1 | **Proveedor de Recolección** | Lista desplegable | **Sí** (en Recolección) | Catálogo maestro de proveedores logísticos | Empresa transportista asignada para la ruta de retiro. |
| 2 | **Patio de Destino** | Lista desplegable | **Sí** | Catálogo oficial de patios | Instalación de resguardo donde ingresará la unidad. |
| 3 | **Fecha de Recolección / Entrega** | Selector de calendario | **Sí** | Fechas hábiles (Lunes a Viernes, no festivos) | Fecha de cita logística. Bloquea fines de semana y días festivos de ley. |
| 4 | **Ventana Horaria / Horario** | Lista desplegable | **Sí** | *Matutino (09:00 - 13:00)* o *Vespertino (13:00 - 18:00)* | Rango de horario autorizado para la operación. |
| 5 | **Odómetro de Entrada en Patio** | Numérico entero | **Sí** (en Check-in) | Entero positivo >= Odómetro de registro | Lectura física tomada por el supervisor de patio al recibir el auto. |
| 6 | **Checklist de Recepción** | Carga de archivo | **Sí** (en Etapa 4) | Archivo PDF o JPG (máx. 10 MB) | Documento de inspección física firmado en caseta de patio. |

---

### 5.4 Pantalla: Baja de Placas (OT) y Venta / Subasta

| # | Nombre del Campo | Tipo de Control | Obligatorio | Formato / Valores Permitidos | Regla de Negocio / Descripción Operativa |
| :-: | :--- | :--- | :---: | :--- | :--- |
| 1 | **Número de OT** | Numérico | **Sí** | Numérico de 1 a 6 dígitos (ej. `56094`) | Folio de la Orden de Trabajo generado en Collateral. |
| 2 | **Comprobante de Baja** | Carga de archivo | **Sí** (en Etapa 6) | Archivo PDF (máx. 10 MB) | Constancia oficial de baja de placas emitida por autoridad vial. |
| 3 | **Tipo de Canal Comercial** | Lista desplegable | **Sí** (en Etapa 7) | *Venta* o *Subasta* | Mecanismo de colocación comercial de la unidad. |
| 4 | **Proveedor Comprador** | Lista desplegable | **Sí** (en Etapa 7) | Catálogo de compradores y casas de subasta | Razón social adjudicataria del activo. |
| 5 | **Fecha Inicio del Proceso** | Selector de fecha | **Sí** (en Etapa 7) | `DD/MM/AAAA` | Fecha de arranque de la subasta o negociación. |
| 6 | **Fecha Fin del Proceso** | Selector de fecha | **Sí** (en Etapa 7) | `DD/MM/AAAA` (>= Fecha Inicio) | Fecha de conclusión comercial y adjudicación en firme. |
| 7 | **Monto (MXN)** | Numérico con decimales | **Sí** (en Etapa 7) | Moneda Nacional (`$ #,###.## MXN`) | Precio total de venta alcanzado. |
| 8 | **Comprobante de Pago** | Carga de archivo | **Sí** (en Etapa 7) | Archivo PDF o JPG (máx. 10 MB) | Ficha de liquidación bancaria o factura de liquidación. |
| 9 | **Casilla de Confirmación** | Casilla de verificación | **Sí** (en Etapa 7) | Booleano marcado (`true`) | Aceptación formal obligatoria para liberar el paso a Cierre. |

---

## 6. Reglas de Negocio Clave para el Usuario

Para garantizar la correcta operación del sistema y evitar demoras en el flujo, tenga presentes las siguientes reglas de negocio:

- **[RN-01] Unicidad y Duplicidad de Solicitudes:** No se permite crear una nueva solicitud de devolución para un vehículo que ya cuente con un trámite activo (no cerrado ni cancelado) en la plataforma.
- **[RN-02] Restricción de Días Hábiles en Citas Logísticas:** Las fechas de recolección y entrega únicamente pueden programarse de **Lunes a Viernes**. Quedan automáticamente inhabilitados los sábados, domingos y los días festivos oficiales conforme al artículo 74 de la Ley Federal del Trabajo en México (1 de enero, primer lunes de febrero, tercer lunes de marzo, 1 de mayo, 16 de septiembre, 1 de octubre cada 6 años, tercer lunes de noviembre y 25 de diciembre).
- **[RN-03] Límite de Etapas para Modificación y Cancelación:**
  - Una solicitud solo puede ser **editada** o **cancelada** mientras se encuentre en **Etapa 1 (Solicitud Registrada)** o **Etapa 2 (Programación)**.
  - Una vez confirmada la llegada física de la unidad a patio (**Etapa 3 en adelante**), los datos del vehículo y cliente quedan bloqueados en modo de solo lectura.
- **[RN-04] Límite y Estructura en Carga Masiva:**
  - El archivo de carga masiva admite hasta un máximo de **1,000 registros por carga**.
  - Si un archivo contiene un VIN duplicado dentro del mismo documento, ambos renglones serán rechazados con el mensaje de advertencia correspondiente.
- **[RN-05] Notificación Automática de Recolección:** Al confirmar una cita de recolección en Etapa 2 (o una reprogramación formal en Etapa 3), el sistema envía en automático un correo electrónico al buzón maestro del proveedor con los datos de retiro.
- **[RN-06] Integridad de Cierre Comercial:** No es posible avanzar a la Etapa 8 (Cerrada) si no se ha cargado el comprobante de venta o subasta, verificado el monto adjudicado y marcado la casilla de autorización formal.

---

## 7. Preguntas Frecuentes y Solución de Problemas (Troubleshooting)

| Situación o Mensaje de Error en Pantalla | Causa Probable | Acción Correctiva Recomendada |
| :--- | :--- | :--- |
| *"El VIN capturado no existe en los registros de Element"* | El VIN fue escrito con error tipográfico (confusión entre letra O y número 0, o letra I y número 1) o la unidad pertenece a otra entidad. | 1. Verifique que el VIN contenga exactamente 17 caracteres alfanuméricos.<br>2. Coteje el número contra la tarjeta de circulación.<br>3. Si el VIN es correcto pero el sistema no lo reconoce, contacte a Gestión de Flota para validar el alta del activo. |
| *"La unidad ya cuenta con una solicitud de devolución activa: SOL-2026-XXXXX"* | La unidad ya está en proceso de devolución bajo otro folio. | Ingrese a la bandeja principal, busque el VIN en el filtro y dé seguimiento al folio activo indicado. |
| *"Fecha de recolección inválida: Seleccione un día hábil"* | Se seleccionó un sábado, domingo o día festivo oficial de ley. | Abra nuevamente el calendario y elija una fecha de lunes a viernes marcada en color habilitado. |
| *"La estructura del archivo no corresponde al layout oficial"* | Se modificaron los nombres, orden o cantidad de columnas de la plantilla de carga masiva. | Descargue nuevamente la plantilla oficial en blanco desde el botón **[Descargar plantilla oficial]** y traslade los datos sin alterar los encabezados. |
| *"El archivo excede el límite máximo permitido (1000 registros)"* | El archivo de carga masiva contiene más de 1,000 renglones con información. | Fraccione el archivo en dos o más lotes de hasta 1,000 registros y cárguelos por separado. |
| Botón de **[Guardar]** o **[Enviar Solicitud]** deshabilitado | Uno o más campos obligatorios marcados con asterisco (*) están vacíos o tienen formato inválido. | Revise las secciones marcadas con un icono de advertencia rojo y complete los datos faltantes (ej. teléfono a 10 dígitos o placa válida). |
| *"Error al cargar archivo: El tamaño excede 10 MB"* | El documento adjunto supera el peso máximo permitido de 10 MB. | Comprima el documento PDF o guarde la imagen en formato JPG con menor resolución antes de adjuntarla nuevamente. |
| No aparece el botón de **[Editar]** en la solicitud | La solicitud ya se encuentra en Etapa 3 (En Patio) o superior. | Por regla de auditoría (RN-03), los datos están bloqueados. Si requiere una corrección excepcional, solicite apoyo al Supervisor de Remarketing. |

---

## 8. Glosario de Términos del Negocio

| Término / Sigla | Definición Operativa en Lenguaje de Usuario |
| :--- | :--- |
| **VIN (*Vehicle Identification Number*)** | Código alfanumérico único e irrepetible de 17 posiciones grabado por el fabricante automotriz en el chasis del vehículo. |
| **Folio de Solicitud** | Identificador consecutivo institucional (ej. `SOL-2026-00148` o con prefijo `R00148`) generado automáticamente por el sistema para dar trazabilidad a cada trámite de devolución. |
| **Patio de Resguardo** | Instalación física autorizada y acondicionada por Element o sus socios estratégicos para la recepción, custodia, inspección y resguardo temporal de vehículos devueltos. |
| **Recolección** | Modalidad logística en la cual Element envía una grúa o chofer asignado para retirar el vehículo directamente en el domicilio del cliente. |
| **Entrega Directa** | Modalidad logística en la cual el propio cliente o conductor traslada y entrega la unidad en el patio asignado de Element. |
| **Check-in de Patio** | Procedimiento operativo de registro físico de entrada de la unidad en la caseta del patio, donde se valida el VIN, placas y kilometraje de arribo. |
| **OT (*Orden de Trabajo*)** | Número de trámite formal registrado en el sistema Collateral para coordinar las gestiones vehiculares ante las autoridades de tránsito. |
| **Baja de Placas** | Trámite administrativo y fiscal ante la Secretaría de Movilidad o Finanzas mediante el cual se cancela la matrícula de circulación del vehículo para permitir su venta legal. |
| **Subasta / Venta Directa** | Canales comerciales utilizados por el área de Remarketing para comercializar y transferir la propiedad del vehículo adjudicado a un tercero. |
| **EOL (*End of Lease*)** | Término que hace referencia al proceso de fin de arrendamiento de un vehículo de la flota corporativa. |
| **Layout** | Plantilla predefinida en formato Excel o CSV con campos estructurados para la captura e importación de datos en bloque. |

---

## 9. Canales de Soporte y Escalamiento

Si experimenta anomalías técnicas, interrupciones en el servicio o requiere aclaraciones sobre permisos de usuario:

- **Mesa de Ayuda Técnica (IT Help Desk Element):**
  - Correo electrónico: `mesadeayuda@elementfleet.com`
  - Teléfono directo: `+52 (55) 5010-8000` · Extensión `4357` (HELP)
  - Horario de atención: Lunes a Viernes de 08:00 a 19:00 hrs (Tiempo del Centro de México).
- **Mesa Operativa de Remarketing / Devoluciones:**
  - Correo de atención a ejecutivos: `remarketing.mx@elementfleet.com`
  - Horario de atención operativa: Lunes a Viernes de 08:30 a 18:00 hrs.
- **Protocolo para levantar un reporte de incidencia:**
  Al reportar una falla, proporcione siempre:
  1. Número de Folio de la solicitud afectada (o archivo de carga masiva utilizado).
  2. Número de VIN del vehículo en cuestión.
  3. Captura de pantalla completa donde se aprecie el mensaje de error o pantalla bloqueada.
  4. Breve descripción de la acción que se encontraba ejecutando antes de la falla.
