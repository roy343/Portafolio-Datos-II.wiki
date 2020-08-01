Los algoritmos de búsqueda se usan para encontrar cierta información en un grupo de datos, el más básico siendo buscar un dato en una lista.

# Búsqueda secuencial #

Es el algoritmo de búsqueda más básico ya que busca un dato en una lista o vector comparando con cada elemento desde el principio de la lista. Si el dato a buscar esta en el ultimo nodo entonces el algoritmo tendrá que repetir los pasos la misma cantidad de veces que le largo de la lista, que es el peor de los casos y se dice que tiene una complejidad O(n).

# Búsqueda Binaria #

La búsqueda binaria busca un numero en una lista que ya esta ordenada. Para esto compara el valor a buscar con el valor que se encuentra en el medio, si es igual entonces devuelve la ubicación del elemento. En caso contrario realizara la misma operación con la sublista de la izquierda o derecha del valor inicial comparando si el primer valor que se proceso es menor o mayor al valor que se busca. El algoritmo realiza este proceso hasta que encuentra el valor que se busca. Tiene una complejidad O(log(N)).

# Búsqueda Interpolar #

Es una modificación de la búsqueda binaria. En cada uno de los pasos trata de calcular donde va a estar el valor que se busca de una forma parecida a como cuando se busca una palabra en un diccionario, si la palabra empieza con A se sabe que debe estar al principio del diccionario.

# Hashing #

El método hash codifica grandes sets de datos en sets más pequeños, es un método rápido de búsqueda, esto lo hace otorgándole un indice a un valor clave.

Las colisiones son prácticamente inevitables y ocurren cuando dos o más keys tienen el mismo indice o se usa al función equivocada.

# Pathfinfing #

Es un algoritmo que se usa para encontrar la ruta más corta entre dos puntos, se usa para resolver laberintos. Basado en algoritmo de dijkstra se puede considerar que explora los nodos adyacentes y selecciona el más corto. Generalmente se usa sobre una matriz.

Cuando se trata de lidiar con obstáculos hay varias formas de hacerlo. Una de estas es Random Bouncing, este método debe evitar de usarse ya que el algoritmo se comporta de una forma antinatural. Es ineficiente dado que lo hace de una forma aleatoria lo cual lo hace poco fiable.

Otro método es el object tracing, la cual se basa en el principio que si se necesita resolver un laberinto se debe seguir la pared que se encuentra a mano izquierda. Esto se traduce a ir directamente al objetivo y cuando se encuentre un obstáculo se selecciona una pared y se sigue hasta rodearla.

El método Breadth-First se basa en la búsqueda de grafos. Se establecen un punto inicial y un punto final,desde el primer punto se revisan los que se encuentran a un salto de distancia. Si no se encuentra el punto final entonces vuelve a revisar las celdas que se encuentras a dos saltos de distancia, este proceso se repite hasta encontrar el objetivo y lo va a encontrar, sin embargo es muy poco eficiente.

El método Distance-First Search asume la misma distancia entre movimientos, horizontales, verticales y diagonales.

Better heuristic pathfindig: Basado en la menor distancia hacia el objetivo el algoritmo se encargara de tomar la mejor ruta procesando menos celdas, también tomara menos tiempo en calcular la ruta y tendrá la mejor ruta posible.

A*: Es preciso y rápido, por esto es uno de los más usados en programación de vídeo juegos y es altamente configurable al tipo de mapa. Para esto toma el punto de inicio y lo agrega a una lista de elementos,. Luego verifica las celdas continuas que se pueden visitar y los agrega a la lista. Despues elimina el punto inical de la lista 