Los algoritmos de búsqueda se usan para encontrar cierta información en un grupo de datos, el más básico siendo buscar un dato en una lista.

# Búsqueda secuencial #

Es el algoritmo de búsqueda más básico ya que busca un dato en una lista o vector comparando con cada elemento desde el principio de la lista. Si el dato a buscar esta en el ultimo nodo entonces el algoritmo tendrá que repetir los pasos la misma cantidad de veces que le largo de la lista, que es el peor de los casos y se dice que tiene una complejidad O(n).

# Búsqueda Binaria #

La búsqueda binaria busca un numero en una lista que ya esta ordenada. Para esto compara el valor a buscar con el valor que se encuentra en el medio, si es igual entonces devuelve la ubicación del elemento. En caso contrario realizara la misma operación con la sublista de la izquierda o derecha del valor inicial comparando si el primer valor que se proceso es menor o mayor al valor que se busca. El algoritmo realiza este proceso hasta que encuentra el valor que se busca. Tiene una complejidad O(log(N)).

# Búsqueda Interpolar #

Es una modificación de la búsqueda binaria. En cada uno de los pasos trata de calcular donde va a estar el valor que se busca de una forma parecida a como cuando se busca una palabra en un diccionario, si la palabra empieza con A se sabe que debe estar al principio del diccionario.

# Hash #

El método hash codifica grandes sets de datos en sets más pequeños, es un método rápido de búsqueda, esto lo hace otorgándole un indice a un valor clave.