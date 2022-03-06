# Ejemplo: Canal de youtube

### Problema

un canal de youtube tiene un _estado concreto_ en un determinado momento. Este _estado_ puede ser los videos subidos por dicho canal.

La necesidad para el caso es entonces: Cada vez que se añade un nuevo video, se debe _notificar_ a todos los suscriptores de ese canal, para que luego puedan ir a verlo.

### roles dentro del patrón
EL canal de youtube será el **observable** (publicador)
El suscriptor o suscriptores serán los **observables**


