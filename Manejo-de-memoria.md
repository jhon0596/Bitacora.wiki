# Manejo de memoria
### El sistema operativo provee una API para abstraer recursos
### Principales Funciones:
### 1. Gestión de recursos
### 2. Gestión de memoria
### 3. Gestión de archivos y discos
### 4. Gestión de I/O
## Manejo de memoria
## Sin abstracción de memoria
### Gestión de la memoria física, se tiene que manejar con cuidado al borrar registros para evitar errores.Para evitar errores se usa la re-ubicación estática, la cual suma a todas las posiciones el valor de la posición donde inicia el programa, es una solución muy general y reduce la velocidad.
## Abstracción de memoria
### Tiene un limite base para ubicar, verifica si el espacio esta vació(0) o lleno(1), ubicación dinámica y se da la multiprogramación.
## Memoria Virtual
### Se usa la paginación con espacios de tamaño fijo.