# Análisis de Algoritmos
## Algoritmos
### 
* Finito
* Preciso
* Ordenado
* Efectivo
* I/O
* Determinístico
## Efectivo vs eficiencia.
### 
Efectivo que los hace y eficiencia que lo hace de la mejor manera.
## Representación de un algoritmo.
### 
* seudocódigo
* lenguaje natural
* lenguaje formal
* diagrama de flujo
## Análisis de algoritmos.
### 
Metodología para estimar el consumo de recursos de un algoritmo.
Evaluar si es sustentable a varias aplicaciones.
Comparar un algoritmo con otro
Clasificación de problemas y asignarle una dificultad
Se puede predecir el rendimiento, para mejorar su funcionamiento
## Factores que afectan
### 
* CPU
* compilador 
* lenguaje de programación
* S.O
* Desarrollador
* Tamaño del Input
* Aplicaciones que se estén ejecutando en el computador
## Características que nos interesa
### 
* Tiempo: tiempo de ejecución en un computador especifico
* Espacio: cuanto espacio requiere
## Métodos
### 
* Empírico (Benchmark)
* Simulación (simulación de datos, casos de prueba)
* Analítico (modelo matemático)
## Complejidad computacional
### 
* Complejidad de tiempo
* Complejidad de espacio
## Complejidad en tiempo
### 
Depende del tamaño del algoritmo, operaciones primitivas(base). Estimación de operaciones elementales, analizar donde crece la función. Se analiza el mejor, el peor y el caso intermedio, según el nivel de complejidad.
Instrucciones elementales con un valor "T" de tiempo
## Notación Asintotica
###
Analizar el limite del algoritmo(variar el input, hacer el input mas grande, entre otras situaciones).
La notación esta dada por el Big O.
# Algoritmos de búsqueda
## Búsqueda Secuencial
###
Es el mas simple tiene una complejidad de O(n)
## Búsqueda Binaria
###
* el input es ordenado
* usa un middle
* complejidad de O(log n)
## Búsqueda por interpolación
###
* es una modificación del algoritmo de búsqueda binaria
* tiene un mejor middle
* complejidad O(n)
## Hash
###
* Usa una llave para obtener un indice
* mapea un conjunto grande de datos en slots pequeños
* método rápido de búsqueda
* misma llave genera el mismo indice 
## Tipos de calculo de indice
### 
* Restas sucesivas
* Aritmética modular
* mid-square method
* método de truncacion
* folding method
## Colisiones
###
Mayor problema del hash, no se pueden evitar, se debe de escoger la mejor función para una situación y reducir las colisiones. 





