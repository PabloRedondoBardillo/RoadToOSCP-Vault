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