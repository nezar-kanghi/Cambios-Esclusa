# CAMBIOS LA ESCLUSA

## PARTE 1: Corrección de la puerta:

### Problema 1:
El dron abría la puerta al cruzar la zona azul/el sensor. 

Al volver a pisar el sensor el contador de activaciones seguía subiendo en vez de quedarse en 1.

### Solucion:
La Máscara del sensor (Sensor -> Inspector -> Colisión -> Mask): antes estaba en la capa 3 por lo que el dron lo detectava pero el jugador no,
Al cambiarlo a la capa 2 el dron ya no lo detecta pero el jugador si por lo tanto ya no lo puede abrir el dron solo el jugador.

En esclusa.gd uso un contador 'activaciones' para saber si la puerta ya se ha abierto, y lo mantengo en 1 como máximo mediante un IF.

Ahora la puerta solo se abre si el jugador lleva las 2 baterías con el, gracias a un IF que lo comprueba.

### Pruebas

Prueba: El jugador pisa el sensor con las dos baterías | Esperado: se abre la puerta y el contador a 1 | Resultado obtenido?: Si

Prueba: El dron cruza antes que el jugador | Esperado: la puerta sigue cerrada y el contador a 0 | Resultado obtenido?: Si

Prueba: El jugador sale de la zona y vuelve a entrar | Esperado: la puerta sigue abierta y el contador a 1 | Resultado obtenido?: Si
