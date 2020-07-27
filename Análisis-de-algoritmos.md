Un algoritmo se define como un conjunto finito de pasos e instrucciones precisas, para resolver un problema. Este termina después de un numero finito de paso. Cada algoritmo tiene datos de entrada y datos de salida.  

Se puede representar por:

* Código
* Pseudocódigo
* Diagramas de flujo
* Lenguaje Natural
* Definición Formal

Un algoritmo debe de ser:

* Preciso: Se puede correr el algoritmo n veces con un valor de entrada y en todas las ocasiones debe de devolver el mismo resultado.
* Finito: Debe terminar después de un numero finito de pasos.
* Entrada y salida: Debe de poder recibir un valor de entrada y devolver al menos un valor de salida. En algunos casos la entrada puede ser nula.
* Inambiguo: Cada uno de los pasos que define al algoritmo debe de estar bien definido y solo puede tener un objetivo.
* Efectivo: Cada operación debe ser básica y hacer lo que tiene que hace en un tiempo finito.


# Efectividad vs Eficiencia #

La efectividad se basa en realizar un trabajo, completando las actividades y objetivos necesarios para que se termine.

La eficiencia se basa en realizar un trabajo de la manera más optima posible. En otras palabras realizar un trabajo de la manera más rápida y que gaste la menor cantidad de recursos. La eficiencia de un algoritmo se mide en cuantos recursos computacionales consume, la métrica más común es el tiempo.


* Procesamiento
* Memoria 
* Almacenamiento

Se analizan para clasificaros y predecir su rendimiento y mejorar sus implementaciones

**Medidas**

Análisis empírico:
Es una medida que se obtiene corriendo el algoritmo y calculando el rendimiento promedio de este.

Análisis teórico de algoritmos:
Es al análisis que da un estimado de cuantos recursos puede consumir un algoritmo.

El análisis teórico de algoritmos se encarga de encontrar la complejidad computacional que cada algoritmo, la cantidad de recursos que va a necesitar para poder ser ejecutado. Esto se hace buscando una función que tome en cuenta el largo del valor de entrada del algoritmo y la cantidad de pasos que toma completarlo o cuanto espacio usa en la memoria. Para que sea eficiente los valores de la función deben de ser pequeños o crecer poco en base al valor de entrada.

Todo esto es útil para poder determinar si un algoritmos sirve para ciertas ocasiones y para comparar algoritmos entre si para mejorar encontrar la mejor opción. También es útil para clasificar los algoritmos y para predecir su comportamiento. Todo esto también permite tener mejor entendimiento de cada algoritmo.

# Instrucciones elementales #

Las instrucciones elementales son instrucciones que toman el mismo tiempo en ser ejecutadas, sin importar el tamaño de la entrada. Se usan para calcular la complejidad en función a la entrada. Para esto es necesario contar la cantidad de veces que se ejecuta una función elemental. El objetivo es calcular tres funciones:

* Mejor de los casos: El tiempo que toma con la entrada optima.

* Caso promedio: El tiempo que toma en base a todos las entradas posibles.

* Peor de los casos: El tiempo que toma para la peor entrada posible. 

# Análisis Asintotico #

En algunos casos contar no vale la pena por la naturaleza de la función. Para estos casos lo mejor es fijarse en en el crecimiento del algoritmo. Es necesario eliminar los términos que no afectan al crecimiento del algoritmo para que sea más fácil de calcular.

Para el análisis asintotico hay tres notaciones: 

* Big 0

Indica el tiempo máximo que puede llegar a tener un algoritmo.

* Big Ω

Indica el tiempo mínimo de un algoritmo.

# Crecimiento de cada función #

# Bueno #
* 1 constante
* logn logaritmico
* n lineal

# Regular #

* nlogn logaritmo lineal
* n^2 polinomial

# Malo #

* 2^n exponencial
* n! factorial






