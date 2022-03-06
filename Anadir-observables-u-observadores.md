## Observables (publicadores)

Para añadir nuevos observadores se puede guiar de los archivos **_canalYT.h_** y **_canalYT.c_**

Es necesario crear una nueva _clase_, creando un archivo _[nombre de clase].h_ y un archivo _[nomhbre de clase].c_

El archivo de extensión **.h** tendrá la declaración de la estructura de la clase. Recuerde incluir los archivos **observer.h** y **subject.h**. Estos archivos mencionados son los archivos en los que se crearon las estructuras como interfaces con los métodos necesarios para el correcto funcionamiento del patrón observer.

En el archivo de extensión **.c** deberá escribir la lógica que requiera para los métodos declarados en el archivo de extensión **.h**