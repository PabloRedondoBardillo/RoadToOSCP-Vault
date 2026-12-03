## Directorios
En Windows cada disco (particion) tiene una letra propia, por ello no tiene un arbol de direcotorio unico. Tiene tantos como particiones tenga. La estructura de su particion principal (donde se aloja el sistema operativo y el boot) es:

**Perflogs** Logs del sistema

**Program Files** En sistemas x32 todos los programas de 16-32bit estan alojados aqui, en sistemas x64 solo los 64bit

**Program Files (x86)** Se alojan los programas de 32 y 16 bits en sistemas 64bit

**ProgramData** Es una carpeta oculta, esta informacion es accesible por cualquier usuario

**Users** Contiene una carpeta por cada usuario que se conecta al sistema, ademas contiene las carpetas Public y Default

**Default** Carpeta que contiene la plantilla basica de cada usuario al crearse

**Public** Carpeta pensada para que el resto de usuarios pueda acceder a la informacion de dicha carpeta, (compartir archivos)

**AppData** Cada usuario tiene la suya propia (a parte de la del sistema). Cada una de estas carpetas contiene 3 subdirectorios. El primero Roaming, que contiene informacion necesaria del usuario para que funcione cierto programa (por ejemplo librerias). El segundo es Local, la cual nunca se sincroniza a nivel de red. Por ultimo LocalLow, que es parecido a Local pero con una integridad menor.

**Windows** Contiene la mayor parte de los archivos que necesita Windows para funcionar

**System, System32, SysWOW64** Contiene todos los DLLS que necesita el kernel de Windows y su API.

**WinSxS** Contiene una copia de todos los componentes de Windows, actualizaciones y servicios

## Sistema de Archivos y Permisos

### FAT32
File Allocation Table, el 32 hace referencia a que usa 32bits para identificar los clusters del disco. Uno de sus puntos fuertes es la compatibilidad. Solo admite archivos de hasta 4GB, no tiene ni compresion de archivos ni proteccion, y para encriptarlo hay que usar herramientas de terceros.

### NTFS
New Technology File System, sistema de archivos por defecto de Windows. Es muy consistente y robusto, permite dar permisos tanto a ficheros como a directorios, soporta particiones muy largas y crea logs de modificaciones. Como puntos negativos tiene que este sistema no lo soportan los telefonos moviles y que no es compatible con dispositivos muy antiguos.
#### Permisos Básicos (Agrupados)

| Tipo de Permiso (Inglés) | Letra de Icacls | Traducción                         | Descripción y Alcance                                                                                         | Herencia            |
| :----------------------- | --------------- | :--------------------------------- | :------------------------------------------------------------------------------------------------------------ | :------------------ |
| **Full Control**         | F               | Control total                      | Permite leer, escribir, modificar, mover, eliminar archivos/carpetas, cambiar permisos NTFS y tomar posesión. | Archivos y carpetas |
| **Modify**               | M               | Modificar                          | Permite leer, escribir, modificar y eliminar archivos y carpetas.                                             | Archivos y carpetas |
| **List Folder Contents** |                 | Mostrar el contenido de la carpeta | Permite ver y listar carpetas/subcarpetas, así como ejecutar archivos.                                        | **Solo carpetas**   |
| **Read and Execute**     | RX              | Lectura y ejecución                | Permite ver y listar archivos/subcarpetas, además de ejecutar archivos.                                       | Archivos y carpetas |
| **Write**                | W               | Escritura                          | Permite agregar nuevos archivos a carpetas/subcarpetas y escribir datos dentro de un archivo.                 | Archivos y carpetas |
| **Read**                 | R               | Lectura                            | Permite ver y listar carpetas/subcarpetas, y visualizar el contenido de un archivo.                           | Archivos y carpetas |

---

#### Permisos Avanzados / Especiales (Granulares)

| Tipo de Permiso (Inglés)           | Letra de Icacls | Traducción                           | Descripción y Alcance                                                                                                                                                | Aplica a            |
| :--------------------------------- | --------------- | :----------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------ |
| **Traverse folder / execute file** |                 | Atravesar carpeta / ejecutar archivo | Permite moverse por subcarpetas para llegar a un destino aunque no se tenga permiso para ver el contenido de las carpetas padre. También permite ejecutar programas. | Carpetas / Archivos |
| **List folder / read data**        |                 | Mostrar carpeta / leer datos         | Permite ver la lista de archivos y subcarpetas dentro de una carpeta padre, o abrir y leer el contenido de un archivo.                                               | Carpetas / Archivos |
| **Read attributes**                |                 | Leer atributos                       | Permite ver los atributos básicos de un archivo o carpeta (sistema, archivo, solo lectura, oculto).                                                                  | Archivos y carpetas |
| **Read extended attributes**       |                 | Leer atributos extendidos            | Permite ver los atributos extendidos asociados por aplicaciones específicas (varían según el programa).                                                              | Archivos y carpetas |
| **Create files / write data**      |                 | Crear archivos / escribir datos      | Permite crear archivos nuevos dentro de una carpeta y modificar/sobrescribir el contenido de un archivo existente.                                                   | Carpetas / Archivos |
| **Create folders / append data**   |                 | Crear carpetas / anexar datos        | Permite crear subcarpetas dentro de una carpeta. En archivos, permite añadir datos al final sin sobrescribir ni borrar el contenido previo.                          | Carpetas / Archivos |
| **Write attributes**               |                 | Escribir atributos                   | Permite modificar los atributos básicos (oculto, solo lectura, etc.), sin dar permiso para crear archivos ni carpetas.                                               | Archivos y carpetas |
| **Write extended attributes**      |                 | Escribir atributos extendidos        | Permite modificar los atributos extendidos definidos por programas específicos.                                                                                      | Archivos y carpetas |
| **Delete subfolders and files**    |                 | Eliminar subcarpetas y archivos      | Permite borrar todo el contenido interno (subcarpetas y archivos), pero impide borrar la carpeta padre en sí.                                                        | **Solo carpetas**   |
| **Delete**                         | D               | Eliminar                             | Permite eliminar directamente el archivo, la carpeta padre y sus subcarpetas/archivos.                                                                               | Archivos y carpetas |
| **Read permissions**               |                 | Leer permisos                        | Permite consultar quién tiene permisos asignados sobre el archivo o carpeta.                                                                                         | Archivos y carpetas |
| **Change permissions**             |                 | Cambiar permisos                     | Permite modificar la lista de control de acceso (ACL) del archivo o carpeta (dar o quitar permisos).                                                                 | Archivos y carpetas |
| **Take ownership**                 |                 | Tomar posesión                       | Permite reclamar la propiedad del archivo o carpeta. El propietario siempre tiene derecho a modificar los permisos del recurso.                                      | Archivos y carpetas |

--- 

#### Modos de icacls
En Windows existen los permisos y las flags de propagacion. Los flags de propagacion se asignan normalmente a carpetas e indican que permisos heredaran los elementos contenidos en la misma. Algunos de los flags de herencia son:

* *(CI)* Container Inherit: las subcarpetas herendaran el permiso
* *(OI)* Object Inherit: los archivos heredaran el permiso
* *(IO)* Inherit Only: el permiso no se aplica a la carpeta sino simplemente a la herencia
* *(NP)* Do Not Propagate Inherit: el permiso solo baja a los hijos directos
* *(I)* Inherited: solamente informativo, si no la tiene significa que tiene permisos puestos a mano

El permiso *N* no es un permiso como tal, sino que es un atajo de icacls para poder decir que no tiene acceso.

## Security Descriptors

Definen la seguridad de cada objeto de Windows. Cada parentesis es una regla.

**PRIMERA PARTE**
* *D:* Discretionary Access Control List (DACL) Controla el acceso
* *S:* System Access Control List (SACL) Controla la auditoria

**SEGUNDA PARTE (Estructura de parentesis)**

Principio: *X;;*
* *A* Allow, permite toda la regla
* *D* Deny, deniega toda la regla
Mitad: *XX* (de dos en dos)
* *CC* Consultar la configuracion
* *LC* Consultar el estado
* *SW* Ver dependencias
* *RP* Arrancar
* *LO* Ver estado en tiempo real
* *RC* Leer los permisos
* *DC* Cambiar configuarcion del servicio
* *WD* Modificar permisos
* *WO* Cambiar propietario
Fin: *;;;X*
* *AU* Authenticated Users
* *BA* Administradores
* *SY* Sistema
* *WD* Everyone
## Herramientas de Administración y Diagnóstico

### Computer Management (`compmgmt.msc`)
Consola centralizada que agrupa las principales utilidades administrativas de Windows en una sola ventana:
* **Task Scheduler (Programador de tareas):** Gestión de tareas automatizadas y persistencia.
* **Event Viewer (Visor de eventos):** Acceso directo a los registros del sistema.
* **Shared Folders (Carpetas compartidas):** Ver recursos SMB compartidos, sesiones activas y archivos abiertos en red.
* **Local Users and Groups (`lusrmgr.msc`):** Creación y gestión de usuarios locales y pertenencia a grupos (ej. *Administrators*, *Remote Desktop Users*).
* **Disk Management (`diskmgmt.msc`):** Gestión de discos, particiones y volúmenes.
* **Services (`services.msc`):** Control de servicios del sistema (arranque, detención, permisos y binarios asociados).

### Event Viewer (`eventvwr.msc`)
Visor de registros (logs) donde Windows audita toda la actividad del sistema, seguridad y aplicaciones. Es clave para diagnóstico de errores y análisis forense/defensivo. Los registros principales (*Windows Logs*) son:
* **Application:** Errores y eventos generados por programas instalados.
* **Security:** Auditoría de inicios de sesión (éxitos y fallos, ej. Event ID `4624` y `4625`), cambios de permisos y creación de procesos.
* **System:** Eventos del propio sistema operativo, controladores (*drivers*) y servicios.

### Registry (`regedit`)

Contiene gran parte de la configuracion del sistema, es una gran base de datos que se divide a traves de hives, keys, subkeys y values:

| Componente (Inglés) | Traducción | Descripción y Analogía |
| :--- | :--- | :--- |
| **Hive** | Colmena / Sección raíz | Sección de nivel superior del Registro que agrupa configuraciones globales (ej. configuración general del sistema en `HKEY_LOCAL_MACHINE` o del usuario actual en `HKEY_CURRENT_USER`). Equivale a una unidad o raíz principal. |
| **Key** | Clave | Contenedor dentro de una *Hive*, equivalente a una **carpeta**. Puede alojar tanto otras claves (*Subkeys*) como configuraciones individuales (*Values*). |
| **Subkey** | Subclave | Clave ubicada dentro de otra clave (equivalente a una **subcarpeta**). Sirve para organizar los ajustes relacionados de forma jerárquica. |
| **Value** | Valor | Ajuste o configuración individual almacenada dentro de una clave (equivalente a un **archivo**). Cada valor consta de tres partes: **nombre**, **tipo de dato** (ej. `REG_SZ`, `REG_DWORD`) y el **dato** asociado. |
El valor tiene tres columnas:
* *Name* Identifica la configuracion
* *Type* Almacena el tipo de dato que hay en data
* *Data* Almacena informacion del tipo que hay en type

#### Principales Hives

| Hive (Nombre Completo) | Abreviatura | Descripción y Alcance |
| :--- | :---: | :--- |
| **HKEY_CURRENT_USER** | `HKCU` | Almacena la configuración específica del **usuario que tiene la sesión iniciada** actualmente (preferencias de escritorio, variables de entorno del usuario, aplicaciones). En realidad es un enlace directo a su subclave dentro de `HKU`. |
| **HKEY_LOCAL_MACHINE** | `HKLM` | Almacena la configuración **global del sistema** (hardware, software instalado, controladores, servicios y seguridad) que aplica a todos los usuarios del equipo. |
| **HKEY_CLASSES_ROOT** | `HKCR` | Almacena las **asociaciones de extensiones de archivo** (qué programa abre cada tipo de archivo) y la información de registro de aplicaciones y objetos COM. Combina datos de `HKLM` y `HKCU`. |
| **HKEY_USERS** | `HKU` | Contiene los perfiles y configuraciones de **todos los usuarios cargados actualmente** en el sistema (identificados por su SID), además del perfil por defecto (`.DEFAULT`) para nuevos usuarios. |
| **HKEY_CURRENT_CONFIG** | `HKCC` | Contiene información sobre el **perfil de hardware actual** que utiliza el sistema operativo durante el arranque (es un enlace directo a una sección dentro de `HKLM`). |
#### Tipos de Datos en el Registro

| Tipo de Dato       | Significado                            | Descripción y Uso Habitual                                                                                                              |
| :----------------- | :------------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------- |
| **`REG_SZ`**       | *String Value* (Cadena de texto)       | Cadena de texto estándar legible (rutas de archivos, nombres de programas, descripciones).                                              |
| **`REG_DWORD`**    | *Double Word* (Entero de 32 bits)      | Número de 32 bits. Se utiliza habitualmente para valores booleanos (`0` = desactivado, `1` = activado) o pequeños parámetros numéricos. |
| **`REG_QWORD`**    | *Quad Word* (Entero de 64 bits)        | Número de 64 bits utilizado para valores numéricos grandes o marcas de tiempo (*timestamps*).                                           |
| **`REG_MULTI_SZ`** | *Multi-String Value* (Cadena múltiple) | Lista de varias cadenas de texto almacenadas en un mismo valor (separadas internamente por caracteres nulos).                           |
| **`REG_BINARY`**   | *Binary Value* (Datos binarios)        | Datos binarios sin procesar (*raw*), representados normalmente en formato hexadecimal (claves cifradas, configuraciones de hardware).   |
Tiene una interfaz grafica muy potente, pero si queremos usarlo por consola hay que usar el comando `reg` [[BASE_TEORICA/CONOCIMIENTOS_BASICOS/WINDOWS/Comandos_basicos#Inormacion y Gestion del Entorno]]

### Services (`services.msc`)
Es el Service Control Manager (SCM), se puede acceder a traves de powershell [[BASE_TEORICA/CONOCIMIENTOS_BASICOS/WINDOWS/Comandos_basicos#Inormacion y Gestion del Entorno]]. Algunos de los servicios mas importantes son:

| Proceso / Servicio | Significado | Descripción y Función |
| :--- | :--- | :--- |
| **`smss.exe`** | *Session Manager SubSystem* | Responsable de gestionar e iniciar las sesiones de usuario en el sistema (crea las variables de entorno y arranca `csrss.exe` y `wininit.exe`/`winlogon.exe`). |
| **`csrss.exe`** | *Client Server Runtime Process* | Parte en modo usuario (*user-mode*) del subsistema gráfico y de consola de Windows; gestiona ventanas, hilos y el cierre de procesos. |
| **`wininit.exe`** | *Windows Initialization Process* | Ejecuta las tareas de inicialización en segundo plano durante el arranque (procesa el archivo `wininit.ini` con cambios pendientes tras instalar programas y lanza `services.exe` y `lsass.exe`). |
| **`logonui.exe`** | *Logon User Interface* | Interfaz gráfica que facilita el inicio de sesión del usuario en el equipo (pantalla de bloqueo y credenciales). |
| **`lsass.exe`** | *Local Security Authority Subsystem Service* | Verifica la validez de los inicios de sesión en el equipo o servidor, gestiona las políticas de seguridad locales y genera los tokens de autenticación para `winlogon.exe`. *(Objetivo habitual en auditorías para extracción de credenciales en memoria).* |
| **`services.exe`** | *Service Control Manager (SCM)* | Gestiona el arranque, detención e interacción de todos los servicios de Windows configurados en el Registro. |
| **`winlogon.exe`** | *Windows Logon Application* | Gestiona la secuencia de atención segura (`Ctrl + Alt + Supr`), carga el perfil del usuario al iniciar sesión y bloquea el equipo cuando se activa el salvapantallas. |
| **`System`** | *NT Kernel & System (PID 4)* | Proceso en segundo plano en modo kernel que aloja los hilos del núcleo de Windows (*kernel-mode*) y los controladores (*drivers*). |
| **`svchost.exe` (con RPCSS)** | *Service Host (RPC Service)* | Proceso contenedor que aloja servicios del sistema ejecutados desde bibliotecas dinámicas (`.dll`) —como *Actualizaciones automáticas*, *Firewall de Windows* o *Plug and Play*— apoyándose en el servicio de Llamada a Procedimiento Remoto (**RPCSS**). |
| **`svchost.exe` (con DCOM/PnP)** | *Service Host (DCOM / PnP)* | Proceso contenedor que aloja servicios `.dll` del sistema utilizando los servicios *Distributed Component Object Model* (**DCOM**) y *Plug and Play* (**PnP**). |
Los dos atributos mas importantes de cada servicio son:
* *BINARY_PATH_NAME*
* *SERVICE START NAME*

### Windows Sysinternals

Conjunto oficial de utilidades portables de Microsoft (creadas por Mark Russinovich) para administrar, diagnosticar y monitorizar procesos, red, archivos y el Registro de Windows a bajo nivel.

* **Ejecución directa desde red (WebDAV):** Si hay salida a Internet y el servicio `WebClient` está activo, se pueden ejecutar sin instalar nada mediante `\\live.sysinternals.com\tools\<herramienta>.exe -accepteula`.
* **En entornos aislados:** Se transfieren y ejecutan como binarios portables individuales.

| Herramienta | Función Principal | Equivalente / Uso habitual |
| :--- | :--- | :--- |
| **`Process Explorer` (`procexp.exe`)** | Administrador de tareas avanzado en tiempo real. Muestra árbol de procesos, DLLs cargadas, *handles* abiertos y rutas de ejecución. | Equivalente gráfico vitaminado de `ps` / `htop` + `lsof`. |
| **`Process Monitor` (`procmon.exe`)** | Monitoriza en vivo toda la actividad del sistema de archivos, el Registro, red y procesos/hilos. | Equivalente a combinar `strace` + `inotify` en Linux. |
| **`Autoruns` (`autoruns.exe`)** | Lista absolutamente todo lo que se ejecuta automáticamente al iniciar Windows (servicios, claves `Run`, tareas programadas, DLLs). | Clave para detectar persistencia y malware. |
| **`PsExec` (`psexec.exe`)** | Permite ejecutar comandos o abrir consolas interactivas en equipos remotos vía SMB (o elevar una consola local a `NT AUTHORITY\SYSTEM` con `psexec -i -s cmd.exe`). | Muy usado en administración remota y movimiento lateral. |
| **`ProcDump` (`procdump.exe`)** | Genera volcados de memoria (*crash dumps*) de procesos específicos bajo demanda o ante picos de CPU (usado habitualmente para volcar la memoria de `lsass.exe`). | Diagnóstico de procesos y extracción de credenciales. |
| **`TCPView` (`tcpview.exe`)** | Muestra en tiempo real todas las conexiones TCP/UDP activas y qué proceso exacto las ha abierto. | Equivalente gráfico en vivo de `netstat -ano`. |