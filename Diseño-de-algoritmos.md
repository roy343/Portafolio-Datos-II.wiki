## Definición ##
El diseño es el planeamiento o dibujo que se le da a un objeto antes de construirlo para visualizar su funcionalidad. Esto es útil para tener un idea de lo que se va a hacer y que quede mejor estructurado. En el caso de los algoritmos se puede realizar esto para poder definir y saber que va a hacer el algoritmo antes de que se codifique y ejecute.

Para diseñar un algoritmo se deben tomar en cuenta el siguiente proceso:

Primero, se debe formular el problema con la suficiente precisión matemática. Luego, se debe construir el algoritmo en base a la matemática necesaria para completarlo. Por ultimo se debe analizar el algoritmo para verificar que funciona apropiadamente y evaluar su eficiencia. 

Hay varias técnicas que se pueden usar para diseñar un algoritmo adecuadamente, cada técnica se puede aplicar a diferentes problemas y a medida que se usan es más fácil darse cuenta para que tipo de problema sirve cada uno

## Divide y vencerás ##

Este diseño se trata de dividir un problema grande en funciones más pequeñas y que luego los resultados de estas funciones se unan y le den un resultado al problema.Se puede entender fácilmente con los siguientes pasos:

Dividir: Separar el problema en varios problemas más pequeños y fáciles de resolver

Conquistar: Se resuelve cada problema por separado de una manera recursiva.

Juntar: Se conectan todas las partes para resolver el problema en general.

## Backtracking ##

En este diseño se intenta resolver un problema y si de una manera no se logra resolver entonces se devuelve al inicio y se intenta con otro camino. Esto generalmente se usa con nodos ya que es más fácil de visualizar el camino que toma el algoritmo. La solución se vera como un árbol. Con este método se pueden encontrar todas las posibles soluciones. 

## Programación Dinámica ##

Tiene una aproximación parecida al divide y vencerás pero este busca la solución más optima. Esto lo logra resolviendo los subproblemas la menor cantidad de veces posible resolviendo el subproblema y guardando su valor, cuando se vuelve a llamar no tiene que volver a resolverlo.

Este método busca mejorar los tiempos de ejecución de una algoritmo.

## Algoritmo Heuristico ##

Estos algoritmos buscan encuentran las soluciones más cercanas a lo optimo. Por lo general se usan en casos donde la precisión se puede sacrificar por el desempeño.

## Algoritmos genéticos ##

Se basan en la teoría de la evolución para optimizar la solución de problemas.

Estos algoritmos son algoritmos de búsqueda adaptables. Es una manera inteligente de usar la búsqueda aleatoria, aunque no es totalmente aleatoria. Usan información histórica para guiar la búsqueda. Muchos conceptos se basan en la la evolución biológica. La representación de las soluciones es un array de bits que se le conoce como bit vectors, estos son eficientes y no consumen mucho espacio, se pueden usar para comprimir. 

La estrategia a seguir con los algoritmos genéticos se puede resumir en empezar con una población inicial y se calcula la aptitud de cada individuo. Se seleccionan varios individuos en base a su aptitud. Luego, se toman los individuos seleccionados y se combinan para obtener nuevos individuos. Por ultimo con estos nuevos individuos se vuelve a repetir el proceso.

## Greedy Algorithms(Algoritmo voraz) ##

Los algoritmos voraces construyen una solución con pequeños pasos, en cada paso se toma una decisión. El algoritmo toma la decisión que se vea mejor en el momento con la esperanza de que se llegue a la mejor solución en el momento. Este proceso permite que se llegue a una solución cercana a la optima de una manera rápida, sin embargo, no siempre llega a esta solución.

##Algoritmos Probabilisticos ##

Estos algoritmos dependen de números aleatorios para  decidir que hacer en el siguiente paso y poder llegar a una solución. Llegar a la solución optima toma mucho tiempo y recursos. Al ser aleatorios los tiempos de ejecución tienden a variar aun con el mismo valor de entrada.



