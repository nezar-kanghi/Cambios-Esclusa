# CAMBIOS LA ESCLUSA

## PARTE 1: Corrección de la puerta:

### Problema 1:

El dron abría la puerta al cruzar la zona azul/el sensor. 

Al volver a pisar el sensor el contador de activaciones seguía subiendo en vez de quedarse en 1.

### Solucion:

La Máscara del sensor (Sensor -> Inspector -> Colisión -> Mask): antes estaba en la capa 3 por lo que el dron lo detectaba pero el jugador no,
Al cambiarlo a la capa 2 el dron ya no lo detecta pero el jugador si por lo tanto ya no lo puede abrir el dron solo el jugador.

En esclusa.gd uso un contador 'activaciones' para saber si la puerta ya se ha abierto, y lo mantengo en 1 como máximo mediante un IF.

Ahora la puerta solo se abre si el jugador lleva las 2 baterías con el, gracias a un IF que lo comprueba.

### Pruebas

Prueba: El jugador pisa el sensor con las dos baterías | Esperado: se abre la puerta y el contador a 1 | Resultado obtenido?: Si

Prueba: El dron cruza antes que el jugador | Esperado: la puerta sigue cerrada y el contador a 0 | Resultado obtenido?: Si

Prueba: El jugador sale de la zona y vuelve a entrar | Esperado: la puerta sigue abierta y el contador a 1 | Resultado obtenido?: Si

## PARTE 2: Cambios

### Qué he cambiado

He añadido una cuenta atrás de 10 segundos que empieza al arrancar el nivel. Si el tiempo llega a 0, aparece **GAME OVER** en el centro de la pantalla y se paran el jugador y el dron hasta que se pulsa R para reiniciar.

También he hecho que el dron mate al jugador: le he puesto un área (Zona) que detecta al jugador, y si lo toca aparece el mismo GAME OVER.

Si el jugador llega a la salida con las 2 baterías, el contador se para y desaparece.

### Que tiene que hacer ahora el jugador:

Recoger las 2 baterías, abrir la puerta con el sensor y llegar a la salida antes de que pase el tiempo, esquivando al dron.

### Como probarlo:

abriendo el proyecto y iniciando la escena esclusa.tscn. El código de estos cambios esta en esclusa.gd específicamente en las funciones: '_game_over', '_on_temporizador_timeout' y '_on_dron_body_entered'.

### Pruebas

Prueba: Dejar pasar 10 segundos sin llegar a la salida | Esperado: sale GAME OVER y el jugador y el dron se paran, R reinicia | Resultado obtenido?: Si

Prueba: El jugador toca al dron | Esperado: sale GAME OVER y el jugador y el dron se paran, R reinicia | Resultado obtenido?: Si

Prueba: El jugador pasa cerca del dron sin tocarlo | Esperado: se puede seguir jugando | Resultado obtenido?: Si

Prueba: El jugador llega a la salida con las 2 baterías antes de 10 segundos | Esperado: sale "Entrega completada" y el contador desaparece | Resultado obtenido?: Si

### Los dos casos:

Caso que activa la regla: no llegar a la salida en 10 segundos o tocar al dron resultado Game over.

Caso con resultado distinto: llegar a la salida con las 2 baterías a tiempo. Resultado "Entrega completada"

### Prueba del compañero:

Un compañero probó el juego sin explicarle nada. La primera vez tocó al dron sin saber que mataba y le salió GAME OVER. En la segunda partida cogió las dos baterías, abrió la puerta con el sensor y llegó a la salida antes de que se acabara el tiempo.
