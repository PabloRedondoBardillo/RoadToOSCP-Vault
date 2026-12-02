
### Inormacion del Entorno
```ps 
Get-WmiObject -Class win32_OperatingSystem
```

### Gestion de archivos y directorios
```ps 
dir (ruta) (opciones)
```
* */a* Indica que hay que mostrar archivos ocultos y de sistema

```ps 
net share
```
Para listar carpetas compartidas
### Control de Flujo, Procesos y Operadores Logicos
``` ps
comando | comando ...
```
Concatena el output de un comando con el siguiente

### Exploracion y Busqueda
``` ps
tree (ruta) (opciones)
```
* */f* Hace que los nombres de archivos tambien se muestren

### Administracion de Usuarios y Permisos
``` ps
icacls (ruta) (opciones)
```
Integrity Control Access Control Lists, para ver permisos o modificarlos con las opciones
* */grant Usuario/Grupo:Permisos* Annade permisos (con :r los reemplaza)
* */deny Usuario/Grupo:Permisos* Tiene mas poder sobre el grant, deniega permisos
* */remove Usuario* Borra todas las entradas del usuario de la lista
* */setowner Usuario* Cambia el usuario
* */inhereitance:(e,d,r)* Con e activa herencia, con d convierte heredados en explicitos y con r la desactiva
* */reset* Borra permisos personalizados y los permisos se configuran por herencia
* */save (fichero)* Guarda todos los permisos en un fichero
* */restore (fichero)* Establece los permisos segun un archivo creado con /save



