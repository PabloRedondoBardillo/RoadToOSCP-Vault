### Uso

``` bash
nmap [parametros] direccionIP
```

### Parametros

``` bash
-p[puertos]
```
Los puertos se pueden especificar mediantes comas: a,b,c o mediante rangos: a-b. Si se quiere especificar todo el rango de puertos basta poner -

``` bash
-F
```
Top 100 puertos

``` bash
--top-ports [x]
```
Para escanear los x puertos mas comunes

``` bash
--open
```
Para que devuelva puertos exclusivamente abiertos

``` bash
-v
```
Verbose (Hasta 3 seguidas)

``` bash
-n
```
Para que no aplique resolucion DNS

``` bash
-T[n]
```
Para elegir la plantilla de temporizado (0-5 siendo 0 el mas lento)
* *0 = paranoid*
* *1 = sneaky*
* *2 = polite*
* *3 = normal*
* *4 = aggressive*
* *5 = insane*

``` bash
-sT
```
(TCP-Connect) Modo Completo, realiza un SYN, SYN ACK, ACK y luego cierra

``` bash
-sS
```
(TCP-SYN) Modo Stealth Scan, realiza un SYN, SYN ACK, RST

``` bash
-sV
```
Modo de deteccion de versiones

``` bash
-A
```
Modo de deteccion de servicios

``` bash
-O
```
Deteccion de sistema operativo

``` bash
-sC
```
Paquete de scripts por defecto

``` bash
-sI
```
(IP Idle) Modo de escaneo totalmente sigiloso, permite saber si un puerto esta abierto o no sin que la maquina sepa la IP desde la que realizamos el escaneo

``` bash
-Pn
```
No verifica que el hosts este activo y por ello realiza el escaneo inmediatamente, quita las trazas ICMP

``` bash
-sU
```
Para realizar un escaneo por UDP

``` bash
--min-rate x
```
Cambia la velocidad de envio de datos, no mas lentos que x por segundo

``` bash
--max-retries x
```
Especifica el numero de reintentos por puerto

``` bash
--packet-trace
```
Muestra la traza de los paquetes

``` bash
--reason
```
Muestra la razon por la cual llego a dicha conclusion 

``` bash
--stats-every x(s,m)
```
Muestra el proceso cada x (segundos, minutos)

``` bash
--min-rtt-timeout (xms)
--max-rtt-timeout (xms)
--initial-rtt-timeout (xms)
```
Establece el Round-Trip-Time (RTT)

### Descubrimiento de Hosts

``` bash
-sn
```
Deshabilita el escaneo de puertos

``` bash
-PE
```
Para que utilice trazas ICMP

``` bash
--disable-arp-ping
```
Deshabilita el uso de arp
### Evasion de firewalls

``` bash
-f
```
Para fragmentar paquetes

``` bash
-sA
```
(TCP-ACK) Envia paquetes con el flag ACK activado, sirve para mapear reglas de firewall

``` bash
--mtu [multiplo8]
```
Para especificar la cantidad de bytes a la hora de fragmentar peticiones, no se usa con *-f*

``` bash
-D [direccionesIP]
```
Para mandar solicitudes con distintas direcciones ip. Se puede usar RND:(x) siendo x el numero de direcciones ips aleatorias a generar

``` bash
--source-port x
```
Para cambiar el puerto de origen a x (del equipo propio)

``` bash
--data-length x
```
Para configurar el tamano del paquete a x

``` bash
--spoof-mac (nombre o direccion)
```
Para mandar solicitudes con distintas direcciones mac

``` bash
-e (nombre interfaz)
```
Para mandar todas las pateciones a traves de una interfaz concreta

``` bash
-S (direccion)
```
Para establecer la direccion IP origen

### Outputs

``` bash
-oA (nombre)
```
Exporta en todos los formatos posibles

``` bash
-oN (nombre)
```
Exporta en formato normal

``` bash
-oG (nombre)
```
Exporta en formato grepeable

``` bash
-oX (nombre)
```
Exporta en formato XML

### Tipos de puertos y significado

* *OPEN* Se ha establecido la conexion con el puerto a traves de TCP, UDP o SCTP
* *CLOSED* La maquina a devuelto una sennal RST en el protocolo TCP
* *FILTERED* NMAP no puede determinar correctamente si el puerto esta abierto o no, puede ser que la maquina no responda en dicho puerto
* *UNFILTERED* Suce solo durante (TCP-ACK), significa que se puede acceder al puerto sin saber si esta abierto o no
* *OPEN|FILTERED* Indica que un firewall esta protegiendo el puerto
* *CLOSED|FILTERED* Suce solo durante un escaneo IP Idle, sucede cuando hay un firewall que impide saber si ese puerto esta abierto o no

### Nmap Script Engine (NSE)

``` bash
--script (categoria/nombre)
```
Las posibles categorias son:
* *auth* Credenciales
* *broadcast* Descubrimiento de hosts
* *brute* Brute-Forcing de credenciales
* *default* Opcion -sC
* *discovery* Detecta servicios disponibles
* *dos* Resiva si se puede hacer un ataque de denegacion de servicios
* *exploit* Intenta emplear vulnerabilidades comunes
* *external* Usan ayuda externa para una mayor capacidad de procesamiento
* *fuzzer* Modifica los campos en las peticiones en busqueda de servicios nuevos
* *intrusive* Atacan directamente a la maquina
* *malware* Investiga si algun malware puede infectar a la maquina
* *safe* Scripts seguros que no destruyen la posibilidad de acceso
* *version* Deteccion de versiones
* *vuln* Identificacion de vulnerabilidades

### DNS Proxing

Es posible que en el firewall no se haya contemplado la resolucion DNS del propio server de dentro de la red de la empresa. Si cambiamos el puerto de origen al 53 puede ser que podamos hacer el descubrimiento de la red sin problemas.

