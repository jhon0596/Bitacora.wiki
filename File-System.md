# File System
Abstracción del usuario(procesos, espacio de memoria. archivos)<OS> hardware
que es un file system, es una abstracción que proviene el sistema del archivo, los archivos son unidades lógicas creadas por un proceso un archivo es independiente de otro. La información de los archivos sea persistente y no es afectado por otro proceso.
Tipos de sistemas de archivos: Ext2, Ext3(linux), NTFS, FAT, FAT32(windows)
los programadores usan una API para interactuar con el file system
### Requerimientos para sistemas de archivos
* persistencia
* velocidad
* capacidad de almacenamiento
* sharing: compartir información de mis archivos
* proteger archivos
* fácil de usar
* accceso random

### Terminología
* discos
* bloque/sector: unidad mas pequeña de discos
* partición conjunto de bloques
* volumen nombre que se le asigna al conjunto de bloques
* superbloque: donde se almacena la información critica(nombre, tamaño, etc)
 ##archivo
Una abstracción que nos permite ver la información que hay en el disco, oculta los detalles de la implementación para obtener un archivo de la memoria

# Estructura de los archivos
* Byte de secuencia: es una secuencia de bytes y al SO no le importa el archivo, usado en UNIX Y WINDOWS 98
*  records de tamaño fijo: secuencia de records de tamaño fijo, cuando  se hace la operacion READ retorna todo el records, usado en mainframe/midrange
* árbol de records: los records no son del mismo tamaño y tienen un key asociado

### Diferentes tipos de archivos
* archivos regulares: almacenan información del usuario
* directorios: mantienen la estructura del file system
* archivos de caracteres especiales: se relacionan con I/O para interactuar con impresoras y redes
* archivos binarios: permiten ejecutar programas

## Acceso secuencial
proceso que lee los bytes y records de un archivo en orden
## Acceso aleatorio
puede ingresar a cualquier parte de la secuencia
## file metadata
 directorio: forma mas simple de un directorio es hacer un solo directorio contenga todo. Se debe de aplicar un directorio jerárquico para organizar de buena manera la información del disco.

### Layout
Los archivos del sistema esta en discos.
Sector 0 del disco es llamado master boot record(MBR) y se una para el boot de la maquina

### Acceso secuencial
Asignación contigua todos lo bloques están seguidos uno del otro, su problema es la fragmentario
Lista enlazada los los bloques de discos están en una lista donde almacena los archivos, no hay acceso random

### Acceso aleatorio
iNodos asocia el archivos con una estructura de datos con una lista de atributos y la dirección del disco para ese bloque del archivo el inodo esta en memoria cuando el archivo esta abierto