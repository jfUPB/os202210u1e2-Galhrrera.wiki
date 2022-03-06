## Observables (publicadores)

Para añadir nuevos observables se puede guiar de los archivos **_canalYT.h_** y **_canalYT.c_**

Es necesario crear una nueva _clase_, creando un archivo _[nombre de clase].h_ y un archivo _[nomhbre de clase].c_

El archivo de extensión **.h** tendrá la declaración de la estructura de la clase. Recuerde incluir los archivos **observer.h** y **subject.h**. Estos archivos mencionados son los archivos en los que se crearon las estructuras como interfaces con los métodos necesarios para el correcto funcionamiento del patrón observer.

En el archivo de extensión **.c** deberá escribir la lógica que requiera para los métodos declarados en el archivo de extensión **.h**

## Observadores

Para añadir nuevos observadores se sigue un procedimiento practicamente igual que el recién indicado para añadir nuevos observables. En este caso, basta con incluir el archivo **observer.h**. 
Realice la declaración e implementación de los métodos según lo requiera.

## ¿y luego qué?

Compile nuevamente el programa teniendo en cuenta los nuevos observadores y observables que creó.
Recuerde hacer uso del programa **main.c**, en el cual podrá crear instancias de sus nuevos observadores y observables.