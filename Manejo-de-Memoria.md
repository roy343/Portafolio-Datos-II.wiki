## Antes de empezar

**Sistema Operativo**

El sistema operativo es una capa de software que se encuentra por encima del hardware, por ende esta escrito a muy bajo nivel y es el software encargado de administrar el equipo. Entre sus funciones principales están:

* Administración de memoria
* Administración de archivos y el disco duro
* Administración del I/O (Input/Output)

## Gestión de la memoria

Hay diferentes formas de gestionar la memoria en un ordenador, los métodos o esquemas para gestionar la memoria en un equipo han cambiado y se han adaptado a lo largo de los años para poder cumplir requerimientos más estrictos, principalmente relacionados con la multiprogramación (múltiples programas corriendo en el mismo equipo).

La memoria RAM (Random Access Memory) es un recurso muy valioso en el equipo ya que en esta se cargan todas las instrucciones que ejecuta el procesador y otros componentes del computador, ademas que contiene los datos que manipulan los programas. Por esto se debe manejar con cuidado para que el equipo funcione apropiadamente. La parte del sistema operativo que se encarga de administrar la memoria RAM se conoce como administrador de memoria.

**Reubicación Estática**

Con el tiempo cambiaron los esquemas 

**Espacio de direcciones**

Cada programa tiene una sección de la memoria asignado a mismo

* Registro base y registro limite
* Reubicación  dinámica
* Cambiado debido a la multiprogramación 

## Manejar la memoria (Programación) 

**Stack**

Es una sección de la memoria que se comporta de forma LIFO (Last In First Out). Un stack compone de un stack de frames o marcos donde cada frame es una llamada a una función, cuando se llama a una función se inserta un nuevo stack de frames en el stack. Cuando la función termina de ejecutarse, el stack frame se elimina de la pila. Cada stack frame debe contener al menos los siguientes elementos:

* Almacenamiento para cada variable automática para la función.

* Numero de linea de la función llamada

* Argumentos parámetros de la función llamada

Es stack administra la memoria por uno por lo cual es conveniente para el programador y transparente. Cuando un frame se extrae del stack, se libera todo el espacio automáticamente. 

Hay un limite bien conocido de tamaño de variables, el enfoque de variables puede ayudar a entender mejor como funciona el stack.

## Heap (Sección de ligado de memoria)

No se maneja automáticamente por lo cual hay que tener cuidado

* El programador debe interactuar directamente con el heap

* Alojar memoria

* Liberar memoria 

* Cambiar el tamaño de la memoria

Para que el programador pueda comunicarse con el heap se usa un API que facilita el lenguaje, en el caso de C:

* malloc
* calloc
* realloc
* free

Se puede evitar usar el heap por facilidad pero esto limita al programador. Algunos lenguajes no permiten que se pueda manipular el heap. Sin la ayuda del heap no se pueden hacer estructuras de datos complejas.



