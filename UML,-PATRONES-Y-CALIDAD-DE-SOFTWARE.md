# UML, PATRONES Y CALIDAD DE SOFTWARE
METODOLOGIAS de manejo de proyecto
metodologia de desarrollo
stamdards y frameworks
mejores practicas y herramientas
enfoque
uml
oop
patrones de diseño
calidad de software
## OOP
### Objeto
### un objeto es ina paquete de datos y procesos.metodos = procesos, data = atributos
###Encapsulamiento
### evitar el acceso directo objeto, ocultar 
firma de un metodo es el nombre, los parametros y el retorno
el conjunto de firmas es la interfaz de un objeto
un objeto tiene un clase, la clase tiene la especificacion de los atributos y la interfaz de un objeto
un objeto se crea por un proceso de instanciacion 
## herencia
### es la forma de crear nuevas clases apartir de otra clase. no hereda metodos o atributos privados
solo se puede extender una clase abstracta, la extencion de una clase abstracta es una clase concreta
override: asosciado a herencia, modificar un comportamiento del metodo de una clase padre en la clase hija
overloading: puede tener diferentes tipos de parametros y en cantidad de parametros y tienen el mismo nombre
Polimorfismo: se da cuando se tiene override y overloading, se da en tiempo de ejecucion, se asocia el metodo en el momento de la solicitud.
Composicion de objeto
se reutiliza los objetos a traves de la herencia y composicion 
acoplamiento y cohesion
acoplamiento interdependencia entre dos clases
cohesion: grado de que los elementos de una clase esta relacionados.
bajo acoplamiento y alta cohesion 
uml
unified modeling language es una herramienta profesional que se aplica en el SDLC(SOFTWARE DEVELOPMENT LIFE CYCLE)
notacion formal para ingenieron en desarrollo de software
historia
entre 1989 1994 habia mas de 50 formas de modelar software
en medio del caos surge tres metodos
* booch
*
*
1996 sale la primera version de uml
porque es necesario modelar
comunicar en caso de que alguien deje el proyecto
visualizacion y controlar
entender 
para gestionar riesgos
porque se modela, ya que es una tecnica de ingenieria
modelo:simplificacion de la realidad(abstraccion)
uml compuesto por tres modelos
* modelo funcional
* modelo de objetos
* modelo dinamico
cada modelo es compuesto por diferentes diagramas
diagramas de casos de usos: campura el sistemas, subsistema, clases o componentes usados por el usuario
"include": se da cuando una funcionalidad depende de otra
"extend": una ejecucion de una funcion puede hacer que se ejecute otra funcion
diagrama de clases(modelo de objeto): tambien conocido como vista estatica, incluye la esstructura de los datos y las operaciones de los datos.
agregacion relacion debil
composicion relacion fuerte
generalizacion: herencia
diagrama de componentes(modelo de objetos): es un diagrama de modulos del sistema
diagrama de despiegue(modelo de objetos): tiene los paquetes para que funcione el sistema
diagrama de secuencia(modelo dinamico): se utiliza para formalizar el comportamiento del sistema, viendo la comunicacion entre los objetos para la solicitud del usuario


12/09/2019
###patrones de diseño
es una regularidad incernible en el mundo 
es una solucion general reutilizable a un problema comun en un contexto especifico en el contexto de diseño de software
principales elementos de un patron: nombre, problema(cuando aplica), solucion y consecuencias(positivo o negativo de usar el patron)

los patrones se clasifican en dos  categorias
proposito(tipos:creacionales, estructurales y comportamiento) que hace y alcance(clases u objetos)
creacionales: como se crea el objeto
estructural: composion entre clases y objetos
comportamiento: interaccion entre clases u objetos para agregar una nueva funcionalidad.
patrones creacionales: abstraen el proceso de instanciacion, encapsula la creacion del objeto.
##builder proposito: separa la construccion de un objeto completo en partes  
patrones estucturales
describe como la composion de objetos y clases para proveer nuevas funcionalidades
facade: interfaz unificada para las interfaces de subsistemas
adapter: convierte que dos objetos o clases que no son compatibles se comuniquen
patrones de comportamiento

17/09/2019
observer
proposito: define una dependencia de uno a muchos, donde si se realiza un cambio los objetos son notificados, cuando ocupo saber que tipo de cambio se realizó, se solicita mas informacion 
dependencia de uno a otros.
consecuencias desacopla el sujeto al observer, permite comunicacion masiva, es dificil para los observadores saber el cambio
### cadena de responsabilidad:se envia una solicitud para ser atendida por algun miembro de la cadena, comunicacion de uno a muchos. cuando aplica cuando mas de un objeto puede atender la solicitud.
consecuencias: reduce el acoplamiento, permite flexibilidad en la asignacion de responsabilidades, puede que una solicitud no sea recibida
cuando aplicar un patron: saber que problema tengo que rosolver
# calidad en el software
cuando se habla de calidad se habla de calidad en el proceso y calidad en el producto
QA: quality assurance. actividades diseñadas para que el proceso de desarrollo o mantenimiento, con el finalidad de garantizar el objetivo del producto(auditoria)
QC: quality control actividades diseñadas para evaluar el desarrollo del producto.
testing parte del qc, proceso que se ejecuta en el sistema paa identificar defectos
qa y qc es esencial para crear codigo de calidad
ISO define la calidad como el grado que cumplir las caracteristicas requeridas
requrimiento funcional: algo que debe de hacer el producto
requerimiento no funcinal: como debe de funcionar
estandar usado "ISO/IEC 9126-1"
se divide en cuatro partes
calidad del modelo, metricas internas, metricas externas y calidad en el uso de metricas. Enfocado en el producto no en el proceso.
atributos internos: la estructura del software, codigo, la arquitectura(atributos estaticos).
atributos externos: como el sistemas se comporta ante ciertas circunstancias.
atributos hacia funcionalidad, confiabilidad, usabilidad(que tan facil es entender el sistema), eficiencia(cauntos recursos usa y de manera adecuada), mantenimiento y portabilidad(sun sistema trasladado de un ambiente a otro).
## Testing
proceso de ejecutar un programa para identificar errores.
testing es caro en tiempo y dinero. sino se aplica puede provocar errores potenciales
test driven desing codifica primero las pruebas antes del codigo real
prueba de caja negra: ve el programa como una caja negra, se aplica una serie de pruebas para probar el programa tenga un comportamiento adecuado. las pruebas diseñadas se basan en la especificacion del programa. para encontrar errores se aplica pruebas exahustivas. se debe de encontrar el maximo numero de errores encontradeos en un finito casos de pruebas
prueba de caja blanca: nos permite examinar la estructura interna de in programa, deriva casos de prueba de acuerdo a la estuctura del codigo. trata de ejecutar la mayoria del codigo al menos una vez.
existen varia tipos de pruebas
tambien existen niveles de pruebas
pruebas unitarias, pruebas de integracion, pruebas de interfaces de componentes, pruebas de sistema
## pruebas unitarias. enfocado en pruebas de caja blanca, se enfoca en un modulo de software
unaprueba unitaria es una parte del codigo que invoca otras partes del codigo para asegurar que esas partes se ejecuten de forma correcta. lo que se prueba son metodos o funciones.
una buena prueba unitaria debe de ser:
automatizadas y repetibles, facil de implementar, una vez escritas se pueden volver a usar en el futuro, tienen que ser tan faciles como pulsar un boton y tienen que corren mas rapido
software "apestoso":
Rigidez: dificultad en realizar cambio en el software
fragilidad. dendencia que tiene un software a dañarse por un cambio simple.
inmobilidad: cuando parte de un sistema puede ser utilizado, pero es dificil y riesgoso de separar de otras partes.
viscosidad: hacer las cosas bien es mas dificil que hacerlo de mala manera.
complejidad innecesaria: contiene elementos que casi no se usan.
repeticion innecesaria: estructuras repetidad que se pueden porner en un solo lugar.
opacidad: el codigo es dificil de entender
19/09/2019
# tecnicas de diseño de algoritmos
## algoritmos geneticos
se usan para la optimizacion de sistemas y resolver problemas de ingenieria
basado en los procesos de evolucion
basado en conceptos: seleccion natural
mutacion
herencia genetica

son algoritmos de busqueda heuristicos adaptativos basados en genetica
factor de busqueda random para optimizar problemas (random + analisis de de informacion historica)
simula el proceso de seleccion natural
herencia mutacion seleccion y recombinacion

como se define un algoritmo
representacion genetica para solucion del problema
escoger o elaborar una funcion fitness
celula: cadena de adn
cromosoma: bloques de adn
genotipos: coleccion de genes responsable de un rasgo particular
reproduccion: combinacion de genes de padres
mutacion: errores durante la reproduccion
fitness:que tanto puede reproducirse un individuo antes de morir
como trabaja
inicia con una poblacion random (primera generacion)
calculo de fitness de cada individuo
se selecciona los mejores individuos para reproducirlos
se combinan los individuos para obtener nuevos individuos
se pueden descartar los nuevos individuos por su fitness bajo
cuando se detiene un algoritmo genetico
decidir el numero de generaciones
cuando no exista cambio en el material genetico en la poblacion
cuando encuentre la solucion con ciertas condiciones del individuo
en un algoritmo genetico puede que no encuentre la solucion

individuo: posible solucion
poblacion: grupo de individuos
espacio de busqueda: todas las posibles soluciones al problema
cromosoma: identificador de un individuo
rasgo: aspecto asociado a un individuo
genoma: coleccion de cromosomas de un individuo

representacion de la solucion
la representacion de la solucion es con array de bits
vector de bits: arreglo que guarda bits
algunos lenguajes no tiene la representacion de un bit sino en bits
hacer uso eficiente de los recursos

bit vector: usado en compresion de data y encriptacion de algoritmos

funcion de fitness

permite medir la calidad de todas las posibles soluciones, lo cual nos dice cuales soluciones tienen posibilidad de reproducirse y sobrevivir

poblacioninicial> seleccion> cruzar> mutacion>introducir a la poblacion> termino?

poblacion inicial es random y el tamaño depende del problema, y puede mantenerse o aumentar depende si eliminamos o no individuos, poblacion grandes requiere muchos recursos computacionales

proceso de seleccion: los individuos son seleccionados con el valor de su fitness

reproduccion: se hace mediante le cruce la mutacion y la inversion
para una nueva solucion se escogen partes de los padres(una parte del array de los padres)
mutacion:tiene una probabilidad baja, selecciona un bit random y se le agrega un 1 y se descarta el overflow
inversion:la probabilidad mas baja que la mutacion, se selecciona una cadena de bits y se le aplica el complemento

24/09/2019
diseño es un plan de como se deberia ver un producto
tecnicas de diseño de algoritmo
## divide y venceras
divide el problema en subproblemas y resolver los subproblemas y mediante recursividad obtener la solucion al combinar las soluciones de los subproblemas.
caso recursivo es cuando un subproblema es basico y no se puede dividir mas
(actuacion de divide y venceras)

caracteristicas
posibilidad de aplicar recursividad, cada llamado es un subproblema, es eficiente y puede trabajar en paralelo
ejemplos busqueda binaria, mergesort

## backtraking
forma metodica de probar varias secuencias de decisiones para encontrar una solucion

el problema se puede representar como un arbol y es un algoritmo recursivo
el problema consiste en nodos y accciones y las acciones es pasar de un nodo a otro
(actuacion de backtraking)
26/09/2019
## programacion dinamica
es un metodo para resolver priblemas de forma optima.
caracteristicas de un problema para usar DP
subestructuras optimas
overlapping de subproblemas: el espacio de los subproblemas es pequeño
ejemplo de programacion dinamica con el fibinacci
en divide y venceras hay un enfoque top-down y en DP un subproblema puede ayudar a resolver otro y es un enfoque bottom-up
memorizacio es lo que diferencia de divide y venceras
TAREA RESOLVER ALGORITMO DE LA MOCHILA CON ALGORITMO GENETICOS Y PROGRAMACION DINAMICA 2000 CALORIAS MAXIMO
## ALGORITMOS VORACES
un algortimo voraz toma la mejor decision en cada momento con la informacion que tiene en ese momento esperando que la opcion que escoja sea vuelva la mas optima
en algunas ocasiones no va a proveer la solucion optima pero se obtiene una respuesta cercana a la mas optima
partes para un algortimo voraz
un conjunto de candidatos
una funcion de seleccion donde se agrega el mejor candidato en cada iteracion
flexibilidad de la funcion, determina si un cadidato es parte de la solucion final
funcion objetiva donde asigne un valor a la solucion o la solucion parcial
funcion solucion
## algoritmos probabilisticos
cuando en una de las fases del algoritmo puede ser ramdon para obtener una solucion cercana a la optima pero con con un input puede tener resultados diferentes
comparado con los algortimos deterministicos, em los probabilisticos puede fallar o no terminar de ejecutarse.
tambien puede encontrar diferentes soluciones
errores en un algoritmo deterministico puede ser causado por un fallo de hardware
algoritmos numericos: aproxima la solucion de un 90% y entre mas tiempo se ejecute da una mejor solucion
algoritmo de las vegas: decisiones random y si encuentra una solucion lo notifica
algoritmo de montecarlo: calcula la solucion correcta con una probabilidad y entre mas se ejecute la respuesta es mas cercana

geek corner
web page: pagina web en codigo html,xml,js
pagina estatica
pagina dinamica: cambia la informacion que consume de una base de datos

web application software que se corre en el web browser
compuesta por tres capas
ui
capa logica
data

ajax mas usado en web applications





