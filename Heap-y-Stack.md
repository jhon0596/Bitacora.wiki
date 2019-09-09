# Heap y Stack
### 
* Heap: no se gestiona de manera automática, el programador tiene que interactuar directamente, comandos (malloc, calloc, realloc y free).   Java evita utilizar el heap
* Stack: se comporta como LIFO, compuesto por stack frames, cada frame corresponde a una llamada de una función. Función de return libera el espacio de memoria del frame. El frame almacena un espacio a las variables automáticas de la función que se llama, numero de línea que estoy llamando y argumentos o parámetros de la función llamada. Gestiona la memoria por sí mismo. Heap y stack no se deben de encontrar, ya que puede haber errores.
Memory leak pérdida de memoria por espacio de memoria no liberado.
Memoria fragmentada después de malloc y free, proceso complejo de resolver.
## Cuando declarar variables en el stack o en el heap.
### 
* En el heap bloques largo de memoria(array), variable que se mantiene mucho tiempo (variable global) o estructuras que crecen dinámicamente(lista)
* En el stack variables pequeñas de tipos conocidos, variables que no crecen dinámicamente.
## Ventajas y desventajas del heap
### 
Ventajas del heap: 
* tiempo de vida: cuando asigno o libero memoria
* definir el tamaño de la variable
### 
Desventajas del heap:
* tiene más trabajo
* más errores
## Ventajas y desventajas del stack
### 
Ventajas del stack:
* conveniente: las variables de la ejecución del método
* eficiente en tiempo y espacio
* evita copias locales (no hay daños colaterales)
### 
Desventajas del stack:
* tiempo de vida corto: solo existe en el método
* no permite comunicación entre quien hace el llamado y el que llamó
## Punteros
### 
Con ellos se puede manipular la memoria. El puntero es un tipo de dato especial. Los punteros tienen un valor de int

