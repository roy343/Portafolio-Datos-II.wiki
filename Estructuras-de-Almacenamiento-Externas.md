Los dispositivos de almacenamiento se clasifican en memoria principal y en memoria secundaria o periférica. La memoria principal se refiera a la memoria RAM y la secundaria a otros dispositivos de almacenamiento como los discos duros, dispositivos SSD, dispositivos USB y otros.

## Discos Duros##

Los discos duros o HDD por sus siglas en ingles, guarda información en platos rígidos con superficies magnéticas que giran a gran velocidad. Estos platos se encuentran apilados y sellados dentro de la unidad. Cabezas de lectura y escritura se encuentran por encima y debajo de cada plato. Acceder a cada archivo dentro de esta unidades toma casi el mismo tiempo para cada uno.

Cada plato contiene miles de círculos concentricos  conocidos como pistas, aquí es donde se almacena la información. La pista exterior se conoce como pista 0. Cada plato tiene pistas en cada lado. Las pistas se dividen en tramos conocidos como sectores. Los sectores son la unidad de medida básica de los discos duros. Una única pista puede llegar a contener miles de sectores.

Las cabezas se encargan de interactuar con los platos y escribir o leer la información. Convierte los bits en pulsos magnéticos para ser almacenado en cada plato. Cuando lee la información repite el mismo proceso pero al revés. 

## Tipos ##

IDE: Integrated Drive Electronics, fue un termino para diferenciar nueva tecnología de discos duros. Con este vino la interfaz ATA, Advanced Technology Atachement. Cuando se introdujo el SATA (Serial ATA) el termino antiguo se cambio a PATA(Parallel ATA)

## Arreglos del Disco ##

El Parity bit/Check Bit es un bit que se agrega al final de un string de un código binario que determina si el el numero de bits es par o impar. Es la forma de simple de detección de errores.

## RAID ##

Redundant Arrays of Inexpensive Disks.

RAID 0: No se acceptan fallos, si un disco falla se elimina todo el arreglo.

RAID 1:Los datos son los mismos en cada disco, es redundante.

RAID 2: No se usa mucho en la practica y tiene striping a nivel de cada bit.

RAID 3: Striping a  nivel de bit y paridad dedicada. La rotación de los discos esta sincronizada.

RAID 4: Striping a nivel de bloque. Paridad dedicada. Los archivos se dividen entre discos.

RAID 5: Los arreglos no se destruyen si hay un fallo en un disco. Puede soportar fallos si fallan incluso dos discos. Mientras se más drives se vuelven más eficiente sin perder redundancia.

RAID 6: Striping a nivel de disco. Doble distribucion de paridad y soporte de discos fallidos. 

RAID 10: Mirroring y striping, los datos se escriben en lineas a lo largo de los discos primarios. Excelente redundancia y desempeño.

## Archivos del sistema ##

Son una representación abstracta por parte del sistema operativo de los recursos de la maquina. Los archivos son unidades lógicas de información creada por procesos. Esta información debe ser persistente y no debe ser afectada por la creación o terminación de un proceso.

## Archivos ##

Los archivos son mecanismos abstractos que se encargan de proveer una forma de almacenar información para que luego pueda volver a ser leída. También    le proporciona una forma al usuario de manejar su información de una forma más fácil e intuitiva. Hay tres posibles estructuras para un archivo.

* Secuencia de bytes: El SO no sabe ni le importa que hay en la carpeta, solo ve bytes. Altamente flexible.

* Registros de largo fijo: Cada archivo contiene registros con una estructura interna propia. Leer devuelve un registro entero y escribir sobre escribe o agrega un registro.

* Árbol de registros: El archivo esta compuesto por arboles de registro, cada registro tiene su propia llave. El arbol se ordena en base a las llaves lo cual permite una búsqueda rápida.

## Tipos de archivos ##

* Archivos normales: Contienen información del usuario
* Directorios: Son archivos del sistema que mantienen la estructura del sistema de archivos.
* Archivos de carácter especial: Están relacionados al I/O y ayudan con dispositivos como impresoras.
* Archivos de bloque: Modelan discos


## Acceso de archivos ##

* Secuencial: Solo puede acceder a los archivos en orden empezando desde el inicio.
* Acceso aleatorio: Permite leer los bytes o registros de archivos en desorden.

## Directorios ##

Archivos especiales para mantener un orden de los archivos. Mantener todos los archivos en un solo directorio se volvió complicado para las aplicaciones por lo cual se tienen varios para evitar conflictos.

## Implementacion de los sistemas de archivos ##

Todos los bloques se un archivo se encuentran físicamente juntos en el disco duro.

Otro metodo es mantener cada archivo un lista de bloques enlasados.