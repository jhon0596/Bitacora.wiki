##  Data striping
Es una tecnica para dividir logicamente datos secuenciales de un archivo
##  Mirriring
replicar discos duros en espacios fisicos diferentes para garantizar continuidad
## bit de paridad(bit de chequeo)
es un bit que se agrega añ final de una cadena de bits, indica si el numero de bits en el string es par o impar y permite chequeo de errores.
### bit de paridad par
pone un 1 si el numero de 1 en la cadena es impar
### bit de paridad impar 
pone un 1 si el numero de 1 en la cadena es par
## Raid 0
tiene stripping a nivel de bloque, pero no tiene paridad, no tiene mirroring, no tiene redundancia(si no se tiene redundancia no tiene mirroring), permite almacenamiento adicional, necesit minimo 2 discos.
## raid 1
tiene mirriring, no tiene paridad dedicada, no tiene striping minimo dos discos tiene redundancia
## raid 2
no se usa normalmente, tiene striping a nivel de bit, tiene un disco para paridad dedicada
## raid 3
tiene striping a nivel de byte, tiene un disco de paridad dedicada, no es comun
## raid 4
striping a nivel de bloque, tiene paridad, los archivos son distribuido en los discos, tiene un disco para la paridad dedicada
## raid 5
striping a nivel de bloque, paridad distribuida, tolerancia a fallos minimo dos discos, tiene buen rendimiento, lectura rapida escritura lenta, espacio disponible es (cantida de discos - 1)* el tamñano del disco mas pequeño, mas dispositivos mas eficiente, usa XOR para reconstruir la data
## raid 6
striping a nivel de bloque, doble paridad distribuida y tolerancia a fallos
## raid 10
tiene mirriring y striping, la data se escribe en los discos primarios y se clona en los secundarios
tiene excelente redundancia, es la mejor opcion en aplicaciones criticas

