la compresión quiere reducir la cantidad de bits de la representación actual.
compresión sin perdida: nos permite construir la data original a partir de la data comprimida
compresión con perdida: la información del mensaje original se pierde, el mensaje no puede ser reconstruido por medio de la comprensión generada, es un método que permite una aproximación no exacta del producto, se usa en compresión de data multimedia(audio, vídeo e imágenes).

porque es útil la compresión, nos permite reducir el nivel de recursos por ejemplo el tamaño de almacenamiento o la transmisión de capacidad de datos. 

algoritmos sin perdida
* Algoritmo de Huffman(creado en 1950 por David Huffman): asigna código binarios lo mas corto posible, a aquellos símbolos que se presenten en la data con mas frecuencia. Crea un árbol binario que se le asigna los valores de cada carácter
se ordena la lista con los caracteres seleccionados y con eso se construye el árbol.
* si solo tiene un nodo ahí termina
* toma los dos primeros nodos los que tengan menos probabilidad de aparecer
* creo un nuevo nodo que contiene los nuevos nodos y sumo la cantidad de apariciones de ambos y luego lo inserto de nuevo en la lista en la posición correspondiente