# PathFiding
### 
Basado en el algoritmo disjkstra
Se ejecuta en una matriz (cada nodo es una celda).
Forma más simple sin obstáculos
## Tipos
### 
* Random Bouncing(aleatorio, pocas veces encuentra el objetivo)
* Object Tracing(rodea el obstaculo)
* Breadth-first search(visita todas las celdas alrededor del origen, ineficiente, si encuentra el objetivo)
* Distance- first search (igual al anterior, pero con un costo mayor en la diagonal)
* Heurístico (misma entrada no necesariamente misma salida) 
* A*: preciso, rápido, usado en programación de juegos, es configurable en el mapa.
## Función del A*
### 
Agrega el punto de inicio en una lista abierta, chequea los nodos adyacentes, se remueve el nodo en el que se trabajó y se agrega a una lista cerrada, escoge uno de los adyacentes y lo analiza otra vez se repite le ciclo.
Costo de celdas
F= G+H
G: costo de moverse de un punto inicial hacia cualquier celda de la matriz
H: costo de cualquier celda hacia el punto final
Se escoge la celda de menor valor de f
Costo a la vertical, horizontal y diagonal.
Cálculo del H
Hay varios métodos
## Distancia de Euclides:
### 
Dx finalx-celdax
Dy finaly-celday 
H= raíz((Dx))
## Manhattan
### 
H nunca cambia y se calcula una sola vez
Horizontal, vertical=10
Diagonal =14
G: formula consistente
