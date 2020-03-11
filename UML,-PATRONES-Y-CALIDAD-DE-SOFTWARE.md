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
Un objeto es una paquete de datos y procesos. Métodos = procesos, data = atributos
### Encapsulamiento
Evitar el acceso directo objeto, ocultar 
### firma de un método
Es el nombre, los parámetros y el retorno
el conjunto de firmas es la interfaz de un objeto
un objeto tiene un clase, la clase tiene la especificación de los atributos y la interfaz de un objeto
un objeto se crea por un proceso de instanciación 
## herencia
### es la forma de crear nuevas clases a partir de otra clase. No hereda métodos o atributos privados
Solo se puede extender una clase abstracta, la extención de una clase abstracta es una clase concreta
### override 
Asociado a herencia, modificar un comportamiento del metodo de una clase padre en la clase hija
### overloading 
puede tener diferentes tipos de parametros y en cantidad de parametros y tienen el mismo nombre
### Polimorfismo
se da cuando se tiene override y overloading, se da en tiempo de ejecución, se asocia el método en el momento de la solicitud.propositopropositoproposito
### Composición de objeto
se reutiliza los objetos a través de la herencia y composición 
### acoplamiento y cohesión
acoplamiento interdependencia entre dos clases
cohesión: grado de que los elementos de una clase esta relacionados.
bajo acoplamiento y alta cohesión
 
## UML
* unified modeling language es una herramienta profesional que se aplica en el SDLC(SOFTWARE DEVELOPMENT LIFE CYCLE)
* notación formal para ingeniero en desarrollo de software
### historia
entre 1989 y 1994 había mas de 50 formas de modelar software en medio del caos surge tres métodos:
* booch
* Rumbaugh
* Jacobson
1996 sale la primera versión de umlcreacionales
### porque es necesario modelar?
* comunicar en caso de que alguien deje el proyecto
* visualización y controlar
* entender 
* para gestionar riesgos
* porque se modela, ya que es una técnica de ingeniería
* modelo: simplificación de la realidad(abstracción)
### UML compuesto por tres modelos
* modelo funcional
* modelo de objetos
* modelo dinámico
cada modelo es compuesto por diferentes diagramas
### Diagramas de casos de usos
* captura el sistemas, subsistema, clases o componentes usados por el usuario
* "include": se da cuando una funcionalidad depende de otra
* "extend": una ejecución de una función puede hacer que se ejecute otra función
### Diagrama de clases(modelo de objeto)
* también conocido como vista estática, incluye la estructura de los datos y las operaciones de los datos.
* agregación relación débil
* composición relación fuerte
* generalización: herencia
### Diagrama de componentes(modelo de objetos) 
*es un diagrama de módulos del sistema
### diagrama de despliegue(modelo de objetos):
* tiene los paquetes para que funcione el sistema
diagrama de secuencia(modelo dinámico)
* se utiliza para formalizar el comportamiento del sistema, viendo la comunicación entre los objetos para la solicitud del usuario



## patrones de diseño
* es una regularidad incernible en el mundo 
* es una solución general re utilizable a un problema común en un contexto especifico en el contexto de diseño de software
* principales elementos de un patrón: nombre, problema(cuando aplica), solución y consecuencias(positivo o negativo de usar el patrón)

### los patrones se clasifican en dos  categorías
* propósito(tipos: creacionales, estructurales y comportamiento)
* alcance(clases u objetos)

### creacionales 
* como se crea el objeto
* abstrae el proceso de instanciacion
* Ejemplo: Builder
### estructural 
* composición entre clases y objetos
*Ejemplo: Facade
### comportamiento: 
* interacción entre clases u objetos para agregar una nueva funcionalidad.

### builder 
* Propósito: separa la construcción de un objeto completo en partes
* Estructura: buscar imagen  

### facade 
* interfaz unificada para las interfaces de subsistemas
### adapter
* convierte que dos objetos o clases que no son compatibcreacionalesles se comuniquen
patrones de comportamiento

### observer
* define una dependencia de uno a muchos, donde si se realiza un cambio los objetos son notificados, cuando ocupo saber que tipo de cambio se realizó, se solicita mas información 
* dependencia de uno a otros.
* consecuencias desacopla el sujeto al observer, permite comunicación masiva, es difícil para los observadores saber el cambio

### cadena de responsabilidad
* se envía una solicitud para ser atendida por algún miembro de la cadena
* comunicación de uno a muchos. cuando aplica cuando mas de un objeto puede atender la solicitud.
* consecuencias: reduce el acoplamiento, permite flexibilidad en la asignación de responsabilidades, puede que una solicitud no sea recibida

# Calidad en el software
cuando se habla de calidad se habla de calidad en el proceso y calidad en el producto
### QA: quality assurance. 
* actividades diseñadas para que el proceso de desarrollo o mantenimiento, con el finalidad de garantizar el objetivo del producto(auditoria)
### QC: quality control
* control actividades diseñadas para evaluar el desarrollo del producto.
### testing 
* parte del qc, proceso que se ejecuta en el sistema para identificar defectos
qa y qc es esencial para crear código de calidad
### ISO 
* define la calidad como el grado que cumplir las características requeridas
* requerimiento funcional: algo que debe de hacer el producto
* requerimiento no funcional: como debe de funcionar
* estándar usado "ISO/IEC 9126-1"
*se divide en cuatro partes: calidad del modelo, métricas internas, métricas externas y calidad en el uso de métricas. Enfocado en el producto no en el proceso.
* atributos internos: la estructura del software, código, la arquitectura(atributos estáticos).
* atributos externos: como el sistemas se comporta ante ciertas circunstancias.
* atributos hacia funcionalidad, confiabilidad, usabilidad(que tan fácil es entender el sistema), eficiencia(cuantos recursos usa y de manera adecuada), mantenimiento y portabilidad(su sistema trasladado de un ambiente a otro).
###  Testing
*proceso de ejecutar un programa para identificar errores.
*testing es caro en tiempo y dinero. sino se aplica puede provocar errores potenciales
*test driven desing codifica primero las pruebas antes del código real
*prueba de caja negra: ve el programa como una caja negra, se aplica una serie de pruebas para probar el programa tenga un comportamiento adecuado. Las pruebas diseñadas se basan en la especificación del programa. Para encontrar errores se aplica pruebas exhaustivas. Se debe de encontrar el máximo numero de errores encontrados en un finito casos de pruebas
* prueba de caja blanca: nos permite examinar la estructura interna de un programa, deriva casos de prueba de acuerdo a la estructura del código. trata de ejecutar la mayoría del código al menos una vez. Existen varios tipos de pruebas
### también existen niveles de pruebas
* pruebas unitarias, pruebas de integración, pruebas de interfaces de componentes, pruebas de sistema
###  pruebas unitarias. 
* enfocado en pruebas de caja blanca, se enfoca en un modulo de software
* una prueba unitaria es una parte del código que invoca otras partes del código para asegurar que esas partes se ejecuten de forma correcta. Lo que se prueba son métodos o funciones.
### una buena prueba unitaria debe de ser
*automatizadas y repetibles, fácil de implementar, una vez escritas se pueden volver a usar en el futuro, tienen que ser tan fáciles como pulsar un botón y tienen que corren mas rápido

### software "apestoso":
* Rigidez: dificultad en realizar cambio en el software
* fragilidad. tendencia que tiene un software a dañarse por un cambio simple.
* inmovilidad: cuando parte de un sistema puede ser utilizado, pero es difícil y riesgoso de separar de otras partes.
* viscosidad: hacer las cosas bien es mas difícil que hacerlo de mala manera.
* complejidad innecesaria: contiene elementos que casi no se usan.
* repetición innecesaria: estructuras repetidas que se pueden poner en un solo lugar.
* opacidad: el código es difícil de entender
### Principios de diseño para que el software no "apeste"




