#  Algoritmos de compresión
La compresión quiere reducir la cantidad de bits de la representación actual.
compresión sin perdida: nos permite construir la data original a partir de la data comprimida
compresión con perdida: la información del mensaje original se pierde, el mensaje no puede ser reconstruido por medio de la comprensión generada, es un método que permite una aproximación no exacta del producto, se usa en compresión de data multimedia(audio, vídeo e imágenes).

porque es útil la compresión, nos permite reducir el nivel de recursos por ejemplo el tamaño de almacenamiento o la transmisión de capacidad de datos. 

## Algoritmos sin perdida
### Algoritmo de Huffman
Creado en 1950 por David Huffman asigna código binarios lo mas corto posible, a aquellos símbolos que se presenten en la data con mas frecuencia. Crea un árbol binario que se le asigna los valores de cada carácter
se ordena la lista con los caracteres seleccionados y con eso se construye el árbol.
* si solo tiene un nodo ahí termina
* toma los dos primeros nodos los que tengan menos probabilidad de aparecer
* creo un nuevo nodo que contiene los nuevos nodos y sumo la cantidad de apariciones de ambos y luego lo inserto de nuevo en la lista en la posición correspondiente
## LZ77

Creado por Abraham Lemper y Jacob Ziv
* El algoritmo de compresión LZ77, también conocido como LZ1, es un algoritmo sin pérdida, el cual se utiliza cuando la información a comprimir es crítica y no se puede perder información. 
* Actualmente, se sigue utilizando como base de los nuevos algoritmos. Es fácil de usar y muy eficiente.

* ¿como funciona?
Compuesta por dos partes para comprimir :
Buffer de anticipación
Buffer de búsqueda
Resultado es un diccionario de caracteres [offset, longitud, carácter siguiente]

### LZ78
* Similar a lz77 Diccionario = {indice,caracter}

### LZW 
* Diccionario ={indice,caracter}
* al comprimir se se tiene tres espacio pasado presente futuro
* futuro = pasado + presente
