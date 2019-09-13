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
patronees de comportamiento
observer

