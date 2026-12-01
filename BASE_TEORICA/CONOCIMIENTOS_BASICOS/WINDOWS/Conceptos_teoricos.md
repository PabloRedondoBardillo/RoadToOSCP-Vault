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