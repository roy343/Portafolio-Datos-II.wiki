UML(Unified Model Language) es un lenguaje de modelado que se usa al rededor del mundo para planear cual va a ser la estructura base de un programa antes de empezar a desarrollarlo con el código. Gracias a esto se puede lograr un mejor orden y planeamiento antes de empezar a desarrollar el software.

UML tiene una relación estrecha con la programación orientada a objetos por lo cual es recomendable entender POO antes de aprender UML.

El modelado no solo es recomendable si no que es necesario ya que gracias a esto se puede crear mejor software el que se haría sin modelar previamente, ademas que es una técnica aceptada en el mundo de la ingeniería.

El modelado también permite comunicar adecuadamente la estructura de un sistema, visualizar y controlar la arquitectura de un sistema, entender mejor al propio sistema y manejar los riesgos.

UML se compone de tres tipos de modelos, cada uno se compone de un conjunto de diagramas
* Modelo funcional
* Modelo de objeto
* Modelo dinámico

**Diagrama de caso de uso**

Es una unidad de funcionalidad expresada en términos de mensajes intercambiados entre el sistema y los actores. Es como una descripción lógica de funcionalidad.

**Diagrama de clase**

Captura la estructura de los objetos incluyendo todos los datos, estructuras de datos y operaciones.

**Diagrama de Secuencia **

Se usan para entender mejor el el comportamiento dinámico de un sistema u visualizarlo mejor.

## Patrones de diseño ##

Singleton

Se asegura que otra instancia de una clase ya existente no pueda ser creada y que pose un punto global.

Abstract factory

Crea clases abstractas cuando se necesita tener más de una instancias diferentes de la misma clase.

Fachada

Es una interfaz unificada para una serie de interfaces de un sub sitema. La fachadas definen un nivel de interfaz a más alto nivel para que su uso sea mas sencillo para el usuario. Proporciona acceso mas sencillo a elementos más complejos del sistema. Tiene una funcionalidad limitada comparada a trabajar directamente en el sub sistema. Sin embargo, incluye únicamente características que el cliente necesita.


Adaptador

Convierte la interfaz de una clase a otra clase que espera el cliente. Permite que clases puedan trabajar juntas que en cualquier otro caso seria imposible debido a la incompatibilidad. Usar cuando:

Quiera usar una clase existente y su interfaz no concuerda con la que necesita.
Quiere crear una clase re utilizable que coopere con clases no relacionadas.
Consecuencias en la clase adaptador

No va a funcionar cuando se quiera para adaptar a una clase y todas sus subclases.
Sobrescribir
Código


Observer

Define una o varias dependencias entre objetos para que cuando un objeto cambie de estado, notifique y actualice a todos los dependientes.

## Calidad de Software ##

Cuando se habla de calidad se puede hablar de calidad al momento de crear software o calidad del producto.

Quality Asurance: Asegurar que el proceso de creación de software sea el optimo.

Quality Control: Actividades para evaluar el producto final.

Para decir un software es de calidad este debe pasar una serie de requerimientos y estándares. Para esto se presta atención a atributos de calidad internos y externos. Interno basándose en el código, estructuras y arquitecturas. Externo en como se comporta en ciertas circustancias.





