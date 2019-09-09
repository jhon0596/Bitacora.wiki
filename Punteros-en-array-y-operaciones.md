# Punteros en array y operaciones 
###
* Array: espacios contiguos de memorias
* Apunta al primer espacio en memoria de ese arreglo
### 
**Referencias**: Es casi lo mismo que punteros solo que para otros lenguajes de programación generalmente. Esta palabra es más usada en el contexto de paso de parámetros.
###
Existen dos tipos de paso de parámetros:  **Por valor y por referencia**.  Por valor se copia el dato por lo tanto no se ven los cambios realizados, por referencia si se ven los cambios realizados. 
## Uso del heap:
### 
* Malloc, free -> C.
* New, delete -> C++.
### 
Programas como Java tienen un garbage collector que elimina automáticamente los espacios en memoria que no están siendo referenciados. En C si no libera ese espacio con free y pierde la referencia queda ese espacio eternamente en el olvido hasta que se acabe el programa