# Técnicas de diseño de algoritmos
El Diseño es un plano bosquejo para antes de construir algo.

### Técnicas

* Divide y vencerás
* Backtracking
* Programación dinámica
* Algoritmos voraces
* Algoritmos genéticos
* Algoritmos probabilistas

###  Algoritmos genéticos
* se usan para la optimización de sistemas y resolver problemas de ingeniería
* basado en los procesos de evolución
* basado en conceptos: selección natural: mutación y herencia genética
* son algoritmos de búsqueda heuristicos adaptativos basados en genética
* usa un factor de búsqueda random para optimizar problemas (random + análisis de de información histórica)
* simula el proceso de selección natural
* herencia, mutación, selección y recombinación

### como se define un algoritmo genético
* representación genética para solución del problema
* escoger o elaborar una función fitness
* célula: cadena de adn
*cromosoma: bloques de adn
* genotipos: colección de genes responsable de un rasgo particular
* reproducción: combinación de genes de padres
* mutación: errores durante la reproduccion
* fitness: que tanto puede reproducirse un individuo antes de morir
como trabaja
### Función de algoritmo genético
* inicia con una población random (primera generación)
* calculo de fitness de cada individuo
* se selecciona los mejores individuos para reproducirlos
* se combinan los individuos para obtener nuevos individuos
* se pueden descartar los nuevos individuos por su fitness bajo

### cuando se detiene un algoritmo genético
* decidir el numero de generaciones
* cuando no exista cambio en el material genético en la población
* cuando encuentre la solución con ciertas condiciones del individuo
* en un algoritmo genético puede que no encuentre la solución
### Conceptos 
* individuo: posible solución
* población: grupo de individuos
* espacio de búsqueda: todas las posibles soluciones al problema
* cromosoma: identificador de un individuo
* rasgo: aspecto asociado a un individuo
* genoma: colección de cromosomas de un individuo

### representación de la solución
* la representación de la solución es con array de bits
* vector de bits: arreglo que guarda bits
* algunos lenguajes no tiene la representación de un bit sino en bits
* hacer uso eficiente de los recursos
* bit vector: usado en compresión de data y encriptacion de algoritmos

### función de fitness

* permite medir la calidad de todas las posibles soluciones, lo cual nos dice cuales soluciones tienen posibilidad de reproducirse y sobrevivir
### Proceso del algoritmo genético
* poblacioninicial> seleccion> cruzar> mutacion>introducir a la poblacion> termino?

*población inicial es random y el tamaño depende del problema, y puede mantenerse o aumentar depende si eliminamos o no individuos, población grandes requiere muchos recursos computacionales

* proceso de selección: los individuos son seleccionados con el valor de su fitness

* reproducción: se hace mediante le cruce la mutación y la inversión
*para una nueva solución se escogen partes de los padres(una parte del array de los padres)

*mutación: tiene una probabilidad baja, selecciona un bit random y se le agrega un 1 y se descarta el overflow

* inversión: la probabilidad mas baja que la mutacion, se selecciona una cadena de bits y se le aplica el complemento

## Divide y vencerás
* divide el problema en subproblemas y resolver los subproblemas y mediante recursividad 
* obtener la solución al combinar las soluciones de los subproblemas.
* caso recursivo es cuando un subproblema es básico y no se puede dividir mas

### Características
* posibilidad de aplicar recursividad, cada llamado es un subproblema, es eficiente y puede trabajar en paralelo
* ejemplos busqueda binaria, mergesort

## Backtraking
* forma metódica de probar varias secuencias de decisiones para encontrar una solucion
* el problema se puede representar como un árbol y es un algoritmo recursivo
* el problema consiste en nodos y acciones y las acciones es pasar de un nodo a otro

## Programación dinámica(DP)
* es un método para resolver problemas de forma optima.
### características de un problema para usar DP
* subestructuras optimas
* overlapping de subproblemas: el espacio de los subproblemas es pequeño
* ejemplo de programacion dinamica con el fibinacci
* en divide y venceras hay un enfoque top-down y en DP un subproblema puede ayudar a resolver otro y es un enfoque bottom-up
* memorizar es lo que diferencia de divide y vencerás

## ALGORITMOS VORACES
* un algoritmo voraz toma la mejor decisión en cada momento con la información que tiene en ese momento esperando que la opción que escoja sea vuelva la mas optima
* en algunas ocasiones no va a proveer la solución optima pero se obtiene una respuesta cercana a la mas optima
### partes para un algoritmo voraz
* un conjunto de candidatos
* una función de selección donde se agrega el mejor candidato en cada iteracion
* flexibilidad de la función, determina si un candidato es parte de la solución final
* función objetiva donde asigne un valor a la solución o la solución parcial
* función solución
## algoritmos probabilistico
* cuando en una de las fases del algoritmo puede ser ramdon para obtener una solución cercana a la optima pero con con un input puede tener resultados diferentes
* comparado con los algoritmos deterministicos, em los probabilisticos puede fallar o no terminar de ejecutarse.
* también puede encontrar diferentes soluciones
* errores en un algoritmo deterministico puede ser causado por un fallo de hardware
### algoritmos numéricos
* aproxima la solución de un 90% y entre mas tiempo se ejecute da una mejor solución
### algoritmo de las vegas
* decisiones random y si encuentra una solución lo notifica
### algoritmo de montecarlo 
* calcula la solución correcta con una probabilidad y entre mas se ejecute la respuesta es mas cercana
