# Ejemplo: Canal de youtube

### Problema

un canal de youtube tiene un _estado concreto_ en un determinado momento. Este _estado_ puede ser los videos subidos por dicho canal.

La necesidad para el caso es entonces: Cada vez que se añade un nuevo video, se debe _notificar_ a todos los suscriptores de ese canal, para que luego puedan ir a verlo.

### roles dentro del patrón
EL canal de youtube será el **observable** (publicador)
El suscriptor o suscriptores serán los **observables**

### Solución

Para la solución del problema se implementa las estructuras en C como _interfaces_ para el _observable_ y para el _observador_ , la cuales se pueden observar en el folder [observer](https://github.com/jfUPB/os202210u1e2-Galhrrera/tree/main/observer) del repositorio.

Estas estructuras tienen los métodos requeridos por el patrón de diseño.

En el folder [ejemplo/modelos](https://github.com/jfUPB/os202210u1e2-Galhrrera/tree/main/ejemplo/modelos) se encuentran las declaraciones de las estructuras en C como clases de canal de youtube (canalYT) y de los suscriptores (suscriptores), las cuales, implementarán los métodos establecidos previamente en las estructuras como interfaces del observador y el observable según corresponde.

En el folder [ejemplo](https://github.com/jfUPB/os202210u1e2-Galhrrera/tree/main/ejemplo) se encuentra el archivo _main.c_ , el cual será el encargado de instanciar las clases y de ejecutar el ejemplo del patrón de diseño en funcionamiento.

### El ejemplo

Basicamente:
* Se instanciará un canalYT y un suscriptor 8o varios)
* Se agregarán al canalYT el o los suscriptores creados
* Se llama al metodo de canalYT que _sube un nuevo video_, el cual, llamará a los métodos correspondientes para las notificaciones a los suscriptores (se llamará al método notificar de la interfaz del observador, el cual llama al método de notificación de cada uno de los suscriptores en en canalYT)
* EL suscriptor verá el video del canal.

Por supuesto, estos pasos se verán reflejados como texto en la consola.

### El resultado de la ejecución
![Ejecución del programa](https://github.com/jfUPB/os202210u1e2-Galhrrera/blob/main/Evidencias%20-%20wiki%20Evaluacion%202%20de%20la%20unidad%201/Ejecuci%C3%B3n%20del%20programa.png)



