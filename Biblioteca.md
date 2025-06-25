
Esta biblioteca en C es la encargada de controlar el prototipo físico del proyecto. Para lograrlo, se mueve en dos ejes (X/Y) y utiliza un servo (eje Z) para “presionar” las teclas.

Se comunica con el hardware a través de un archivo de dispositivo ubicado en `/dev/`, usando llamadas al sistema típicas de Linux (`open()`, `write()`, `close()`).

---

###  Funcionamiento

1. **Inicialización del dispositivo**
   - Se utiliza `mrobot_init(...)` para abrir la conexión con el robot.
   - Si no se logra abrir el archivo del dispositivo, se lanza un mensaje de error.

2. **Mapeo físico de letras**
   - Cada letra tiene asignada una posición (en centímetros) similar a un teclado QWERTY real.
   - Estas posiciones se convierten a pasos de motor usando la constante `PASOS_POR_CM`.

3. **Movimiento en X/Y**
   - Con `mrobot_move(x, y)` se envía al dispositivo la nueva posición a la que debe ir el actuador.
   - Internamente, se envía un arreglo con las coordenadas al driver.

4. **Presión sobre la tecla**
   - Cuando el robot llega a la posición deseada, se llama a `mrobot_press()`, que envía el comando `'P'` al driver para activar el servo y simular la presión.

5. **Traducción de letras a coordenadas**
   - Con `letra_a_pasos(...)`, cada carácter es buscado en una tabla que contiene las posiciones físicas de todas las letras.
   - Si se encuentra, se calcula su posición exacta y se traduce a pasos de motor.

6. **Cierre de conexión**
   - Al finalizar el proceso, `mrobot_close()` cierra el archivo del dispositivo y libera el recurso.
