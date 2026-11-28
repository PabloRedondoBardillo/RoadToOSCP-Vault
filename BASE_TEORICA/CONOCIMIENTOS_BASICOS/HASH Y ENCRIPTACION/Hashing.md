### Algoritmos de Hashing

**Concepto clave:** Un hash es **unidireccional** (no se desencripta). Las *rainbow tables* no "reconstruyen" el texto original matemáticamente, sino que buscan hashes precalculados en una tabla; se anulan añadiendo un **salt** (valor aleatorio único por usuario).

* **MD5 / SHA-256 / SHA-512 (Hashes rápidos):** Funciones diseñadas para verificar **integridad de archivos** a máxima velocidad.
  * *Uso:* Checksums de descargas, firmas digitales.
  * *Seguridad:* **No aptos para contraseñas sin capas extra.** Su extrema velocidad permite fuerza bruta masiva con GPUs. (MD5 tiene colisiones conocidas; en Linux `/etc/shadow` usa `sha512crypt` con prefix `$6$`, que añade *salt* y 5.000 rondas).

* **HMAC (Hash-based Message Authentication Code):** Construcción que combina una función hash (ej. `HMAC-SHA256`) con una **clave secreta compartida**.
  * *Uso:* Garantizar integridad y autenticidad de mensajes en tránsito (APIs, tokens JWT).

* **PBKDF2 (Password-Based Key Derivation Function 2):** Aplica miles de iteraciones de un hash con clave (`HMAC-SHA256` + *salt*) para ralentizar el cálculo.
  * *Seguridad:* Apenas consume memoria RAM, por lo que sigue siendo vulnerable a paralelización masiva en GPUs.

* **Blowfish:** **Cifrado simétrico por bloques** (reversible con clave), **no** es una función de hashing. Su algoritmo de expansión de claves (*Eksblowfish*) es la base sobre la que se construye `bcrypt`.

* **bcrypt (`$2a$`, `$2b$`, `$2y$`):** Función lenta de *password hashing* basada en Blowfish. Usa un *salt* y un factor de coste exponencial ($2^{\text{cost}}$ rondas) con 4 KB de estado interno.
  * *Seguridad:* Sólido y muy extendido en Unix/Linux, aunque su bajo consumo de RAM limita su resistencia frente a GPUs y ASICs modernos.

* **Argon2 (`$argon2id$`):** Estándar moderno recomendado para almacenamiento de contraseñas. No cifra ("capas de encriptación"), sino que aplica múltiples pasadas de hashing configurables en **tiempo (iteraciones)**, **memoria RAM** y **paralelismo**.
  * *Seguridad:* **El más seguro actualmente.** Exigir megabytes de RAM por cada intento bloquea el ataque paralelo con GPUs.

### Comandos

```bash 
md5sum file
```
Tambien funciona con pipes. Te devuelve el correspondiente calculo de md5

```
pip install hashid
hashid id
```
Ejecutar dentro de un entorno virtual de Python. Detecta el tipo de hash y devuelve el modo de hashcat.

```
hashcat
hashcat -a 0 -m (tipo) (fichero) (diccionario)
hashcat -a 1 -m (tipo) (fichero) (diccionario1) (diccionario2)
hashcat -a 3 -m (tipo) (fichero) (diccionario) (variables/mascara)
hashcat -a 6 -m (tipo) (fichero) (diccionario) (variables/mascara)
hashcat -a 7 -m (tipo) (fichero) (variables/mascara) (diccionario)
```
Herramienta de crackeo por de hashes por excelencia.
* *-m (hash-type)* Pone el foco en un hash concreto
* *-a (attack-mode)* Modos de ataque
	* *0* Normal
	* *1* Combinacion
	* *3* Fuerza bruta (Mascara)
	* *6* Lista + Mascara. Postfix.
	* *7* Mascara + Lista. Prefix.
* *--example-hashes*
* *--identify* Identifica el hash
* *-b* Opcion de benchmark para un hash concreto
* *-O* Optimiza a nivel de kernel el funcionamiento (no permite mas de 32 caracteres)
* *-w (n)* Por defecto es 2, si se quiere seguir usando el ordenador poner 1, si quiere centrar todo en hashcat poner 3
* *--force* Opcion **NO** recomendada
* *-r (archivo)* Para especificar una regla
Mascaras
* *?l* (a-z)
* *?u* (A-Z)
* *?d* (0-9)
* *?h* (0123456789abcdef)
* *?H* (0123456789ABCDEF)
* *?s* (Caracteres especiales)
* *?a* (?l?u?d?s)
* *?b* (0x00 - 0xff)
* *-x yy...* Creas una variable de nombre x con valores yy... que puede ser accedida ?x 
Reglas
* *c* Primera letra mayus, resto minus
* *C* Primera letra minus, resto mayus
* *l* Todas a minus
* *u* Todas a mayus
* *t* Inverte todas entre minus/mayus
* *d* Duplica palabras
* *q* Duplica caracteres
* *zN* Duplica primer caracter
* *ZN* Duplica ulitmo caracter
* *{* Rota hacia la izquierda
* *}* Rota hacia la derecha
* *^X* Annade X al principio
* *$X* Annade X al final
* *r* Reverse
* *sAB* Cambia A por B
Para ver el historial de todas las busquedas podemos encontrar el resultado de todos los crackeos exitosos en el archivo hashcat.potfile

```
crunch (lon min) (lon max) (charset)
```
Crea diccionarios propios
* *-t (pattern)*
	* *@* Lowercase caracter
	* *,* Uppercase caracter
	* *%* Number
	* *^* Simbolo
* *-o (fichero)* Exporta a un fichero
* *-d (n)* Limita la cantidad de veces consecutivas que puede repetirse un mismo caracter

```
cupp
```
Crea diccionarios a partir de datos de usuarios existentes
* *-i* Modo crear a partir de datos
* *-l* Importa diccionarios de bases de datos online

```
kwprocessor (archivo basechars) (archivo keymap) (archivo routes)
```
Genera diccionarios basados en keyboard-walks
* *-o (Archivo)* Guarda los resultados en un archivo
* *-c* Para que tenga en cuenta teclas adyacentes y diagonales
* *-n (num)* Minimo de salto entre teclas
* *-x (max)* Maximo de salto entre teclas

```
pp < diccionario
```
Princeprocessor es un generador de diccionarios basado en PRobability Infinite Chained Elements
* *-o (Archivo)* Guarda los resultados en un archivo
* *--pw-min=N* Longitud minima
* *--pw-max=N* Longitud maxima
* *--elem-cnt-min=N* Numero minimo de palabras encadenadas seguidas
* *--elem-cnt-max=N* Numero maximo de palabras encadenadas seguidas
* *--case-permute* Permuta la primera letra entre mayus y minus
* *--dupe-check-disable* Desactiva la comprobacion de duplicados en memoria (Ahorra mucha RAM si usamos diccionarios grandes)
* *--keyspace* Muestra el numero de combinaciones que produce el diccionario de entrada

```
cewl
```
Custom Word List Generator, dada una URL construye un diccionario de palabras clave rastreando dicha URL. Se centra en el contexto especifico del objetivo
* *-d (number)* Establece la profundida de escaneo
* *-m (number)* Establece el minimo de longitud de una palabra
* *-w (Archivo)* Gaurda los resultados en un archivo
* *-e* Extra tambien informacion de emails

```
mp (mascara)
```
Maskprocessor, genera diccionarios a partir de una mascara configurable, los charsets son los mismo que en hashcat
### Diccionario
[[SecLists#Hashing]]