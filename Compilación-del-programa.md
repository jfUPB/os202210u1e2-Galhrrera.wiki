Una vez clonado el repositorio, se utilizará **GCC** para realizar la compilación del programa en **C**

Es necesario utilizar el comando > **_gcc -Wall -c [nombre_archivo.c] -o [nombre_archivo.o]_** para cada uno de los archivos **.c** del repositorio. Estos archivos son:

* main.c
* canalYT.c
* suscriptor.c
* observer.c
* subject.c

Es necesario ingresar la ruta relativa de cada uno de los archivos en _[nombre_archivo.c]_

ejemplo: **_gcc -Wall -c ejemplo/modelos/suscriptor.c -o suscriptor.o_** para crear el **.o** del suscriptor.

Luego de ejecutar este comando para todos los archivos **.c**, será posible ver entonces los archivos**.o** correspondientes:


* main.o
* canalYT.o
* suscriptor.o
* observer.o
* subject.o

Luego, para terminar el proceso de compilación, es necesario utilizar el comando **_gcc -Wall canalYT.o main.o observer.o suscriptor.o function-pointer.o subject.o -o [nombre_ejecutable]_** para generar el ejecutable del programa.

Con esto, tendremos compilado el progama y habremos creado un archivo con el que se podrá ejecutar.

Si desea ejecutar el programa entonces solo tendrá que ir a la consola e ingresar el comando **_./[nombre_ejecutable]**

## Ejemplo de comandos de creación de ejecutable y de ejecución

### Creación de ejecutable

**_gcc -Wall canalYT.o main.o observer.o suscriptor.o function-pointer.o subject.o -o app_**

### Ejecución

**_./app_**

#### Nota:
Tenga en cuenta que estos comandos se ejemplifican bajo la premisa de estar ubicados en el folder raíz del programa




