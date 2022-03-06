Welcome to the os202210u1e2-Galhrrera wiki!
# Explicación conceptual del patrón observer

El patrón observer se utiliza cuando aparece la _necesidad de notificar cambios de estado_ a algún objeto.

En el patrón observer aparecen básicamente 2 _roles_:

1. **Observable (Sujeto o Publicador)** 
2. **Observador**


## Diagrama de clase para el patrón observer

![Diagrama de clase del patrón observer - caso general](https://github.com/jfUPB/os202210u1e2-Galhrrera/blob/main/Evidencias%20-%20wiki%20Evaluacion%202%20de%20la%20unidad%201/Diagrama%20de%20clase%20del%20patr%C3%B3n%20observer.png)

El observable, o publisher (subject), requiere de algún método para registrar a los observadores y, al mismo tiempo, para notificar el respectivo cambio de estado a cada uno de ellos.

## Observable

Cada objeto observable tiene _adentro_ a los observadores en una estructura de datos, por lo tanto, los observadores son accesibles desde el observable. Esto permite que más adelante se pueda aplicar la lógica para poder notificarlos.

El observable tiene métodos para añadir más observadores y para notificarles los cambios de estado

## Observador
Está _observando_ al observable y, tiene implementado un método para recibir las notificaciones por parte del observable o publicador.

Cuandos se construye un observador, el publicador u observable se pasa como parámetro, con el propósito de poder luego obtener la información del observable a través del observador. De esta forma, cada vez que recibe una notificación, puede obtener la información del nuevo estado del publicador
