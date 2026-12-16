# FutbolWebApp — DataFlex 2025 (Web Mobile) · DAM / DataControl

Aplicación web de gestión de fútbol sobre MySQL 8.0, desarrollada con DataFlex 2025 y metodología GitFlow.
**Estado actual:** Sprints 1, 2, 3, 4 y y 6 completados.

> ⚠️ **LEE ANTES DE EJECUTAR:** Al clonar el repo la app NO arranca tal cual: las credenciales (`Data/dfconndd.ini`) están excluidas del versionado por seguridad (`.gitignore`) y la base de datos (`futbol.sql`) vive en un MySQL local, no en el repo. No es un fallo del proyecto, es la puesta a punto estándar. Sigue los 4 pasos de la sección "Puesta a punto" más abajo.

## Requisitos

* DataFlex 2025 (Web Mobile Project) + Visual Studio.
* MySQL 8.0 con ODBC Connector 64 bit.
* Usuario/servidor MySQL accesibles (ver paso 3).

## Puesta a punto (la app NO conecta sin esto)

1. **Base de datos:** importa el script `futbol.sql` (raíz del repo) en MySQL: `mysql -u root -p < futbol.sql` (o vía Workbench → Data Import). Crea la BD `futbol` con las tablas liga, equipo, entrenador, jugador, posicion, jugadorposicion (y las embebidas migradas WebApp*).
2. **DSN ODBC 64 bit:** crea un DSN de sistema llamado `futbolmysq` apuntando a la BD `futbol` (Control Panel → Administrador de Orígenes de datos ODBC → 64-bit).
3. **Credenciales de conexión** (NO versionadas por seguridad): crea el archivo `Data/dfconndd.ini` con tus credenciales de MySQL (formato DataFlex: usuario/contraseña/DSN). Este archivo está en `.gitignore` a propósito; cada entorno genera el suyo.
4. **Abrir y ejecutar:** abre el workspace en DataFlex, Build (Ctrl+Shift+B) y Run (F5). Login por defecto de la plantilla: `admin` / `admin`.

## GitFlow

Ramas: `main` = entregable estable (Sprints 1 a 4, tags `v1.0` a `v1.4`) | `develop` = rama de integración. Cada hito del sprint se desarrolló en una rama `feature/*` y se integró a `develop` mediante Pull Request con *merge commit* (historial auditable en la pestaña Pull requests > Closed).

## Changelog
- **v1.6 (Sprint 6): Filtros y Subida de Ficheros.**
  - **Filtros combinados (AND)** por Liga, Equipo y Nacionalidad en `Selectjugador` y `Selectentrenador`.
  - **Arquitectura:** `OnConstrain` en los DDOs con herencia padre-hijo (doc Constrain).
  - **Combos manuales:** `OnFill` + `AddComboItem` (clave, visible) y lectura con `OnChange(sNewValue)` + `pbServerOnChange` (doc cWebCombo).
  - **Nacionalidad:** usa `Description` como clave porque la tabla guarda texto, no código (doc cWebCombo: value=description).
  - **Subida de PDFs:** vista `oSubirFiles` con `cWebFileUploadButton` (`psAccept ".pdf"`) y `cWebDragDropFileHelper` con 2 `cWebGroup` como zonas de drop (blanco/negro).
  - **Validación:** `Right(sFileName, 4)` para comprobar extensión; `Function_Return ""` cancela la subida si no es PDF (doc OnFileUpload).
  - **Seguridad:** `RegisterUploadFolder` en `End_Construct_Object` del `WebResourceManager` (doc).
- **v1.5 (Sprint 5): JugadorPosición (Muchos a Muchos).** Gestión completa de la relación entre jugadores y posiciones. 
  - **Zoomjugador:** WebList de posiciones del jugador con nombres (patrón de dos `DDO_Server` para padres simultáneos + `Constrain_File`).
  - **Selectjugadorposicion:** Vista con dos `cWebList` (todas las posiciones y las del jugador). Pobladado mediante "seeding" (`Find` en `OnLoad`) según documentación oficial.
  - **Botones:** "Añadir" (con validación de duplicados vía `Request_Find EQ` + `Found` + `UserError`) y "Quitar" (`Request_Delete` + refresco).
  - **Drag & Drop:** Implementación de `cWebDragDropHelper` con registro bidireccional. Lógica en `OnDrop` usando `FindByRowID` y `DeserializeRowID` para gestionar el arrastre entre listas sin depender del buffer del DDO.
- **v1.4 (Sprint 4): Data Dictionaries 1.** Construcción de clases DD (protección de PKs con `Key_Field_State`, `DD_NOENTER` en Nombre/Apellido, `DD_REQUIRED` en campos NOT NULL). Manejo de NULL en MySQL (botón "Despedir Entrenador" usando `DF_FIELD_IS_NULL` sobre el file buffer + `SaveRecord` directo). Validación dinámica de Nacionalidad con `CodeValidationTable` (`Type_Value = "NACION"`) y `cWebCombo` alimentado desde tablas `codetype`/`codemast`.
- **v1.3 (Sprint 3): Mejoras visuales.** Personalización de títulos de cabecera (`SetHeaderCaption`) y migas de pan (`SetBreadcrumbCaption`) en las vistas Zoom, mostrando nombre y apellido de la entidad consultada (ej: "Jugador: Thibaut Courtois").
- **v1.2 (Sprint 2): Navegación entre vistas.** Implementación de navegación contextual mediante `InvokingObject` y `NavigateData`: navegación From main→Select→Zoom, From child→Zoom hijo→Select padre, From parent→Zoom liga (con botón que muestra equipos de esa liga), y navegación Undefined→Zoom jugador→Select posición (relación jugador↔posición a través de la tabla intermedia `jugadorposicion`).
- **v1.1 (Sprint 1): Vistas y Dashboard.** Configuración inicial del proyecto, migración de tablas embebidas DataFlex a MySQL 8.0, creación de vistas Select + Zoom por entidad (posición, liga, equipo, entrenador, jugador) y dashboard-tiles con contadores (Posiciones 6, Ligas 2, Equipos 6, Entrenadores 7, Jugadores 60).

## Estructura del Proyecto

- `AppSrc/`: Código fuente de las vistas web (`.wo`).
- `DDSrc/`: Clases de Data Dictionary (`.dd`).
- `Data/`: Archivos de configuración y conexión (excluidos de Git).
- `database/`: Scripts SQL (`futbol.sql`).
- `Programs/`: Ejecutables y compilados.