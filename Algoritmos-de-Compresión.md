Reducir el tamaño de un archivo puede traer varios beneficios, para esto se debe codificar información usando menos bits que el original, a esto se le llama compresión y hay varios tipos:

## Lossy compression ##

Se reducen el numero de bits identificando y eliminando información inútil. Cuando se descomprime, no vuelve a ser el mismo. Por lo general esto implica que se va a perder calidad y no hay manera de recuperar la información perdida. Sin embargo si se realiza bien se puede reducir bastante antes de que le perdida de información sea notable.

## Losless Compression ## 

Se reducen la cantidad de bits identificando y eliminando redundancias. Estos algoritmos permiten que la información que se comprime sea exactamente la que se descomprima. 

* Aritmethic encoding: Se usa en los anteriores. Los símbolos frecuentes se codifican en menos bits que los símbolos más raros. Se codifica todo el mensaje en un solo numero.

## Código de Huffman ##

El código de Huffman es un algoritmo de compresión que no pierde datos en el proceso. Para esto primero se hace una pasada de los datos a comprimir para tener una estadística de los símbolos. Luego se acomodan los símbolos en base a su probabilidad de aparición en una lista. Esta lista es el nodo inicial de un árbol de nodos, este árbol asigna códigos a los símbolos introducidos. En caso de que la lista solo contenga un nodo se termina el algoritmo.  Después, se seleccionan los dos nodos con menor probabilidad y se les denominan L y R. Luego, se crea un nuevo nodo y este actúa como nodo padre de L y R. El arco entre L y F se le llama 0 y el arco entre F y R 1. Por ultimo F se agrega a la lista con la probabilidad sumada de L y R.

Para descomprimir un archivo el descompresor lee el primer bit de los datos comprimidos, si es cero se mueve al hijo izquierdo, si es uno se mueve al hijo izquierdo. Luego se repite el proceso y con el siguiente bit de datos comprimidos. Cuando el proceso llega a una hoja se busca el código original y devuelve el valor del símbolo como datos descomprimidos. Por ultimo, el descompresor se sitúa en la raíz y se repite el proceso. 

# LZ77 #

En este algoritmo se usa parte de la entrada como un diccionario. Se basa en una ventana movible. Para esto primer se encuentra el resultado más largo de un string empezando en el cursor y que se encuentre en la ventana  comparándolo con uno en el diccionario. Devuelve una tripleta con tres datos la posición del resultado encontrado, largo del resultado, y el próximo carácter mas allá del resultado.
Para descomprimirlo lee cada tripleta y pueden pasar dos resultados. Si el largo es 0 se escribe el resultado, en caso contrario se

# LZ78 # 

Este algoritmo no usa una ventana, pero si un diccionario. Usa un puntero y un espacio donde almacena el ultimo carácter en ser procesado. Este algoritmo funciona en un loop done siempre y cuando haya algo en la entra este seguirá.

# LZW #

Este algoritmo también funciona con un diccionario iniciado con los 256 posibles valores de byte. A medida que el algoritmo progresa se agregan más valores si llega a una valor ya existente por lo cual va agregando combinaciones de valores de dos o más caracteres.







