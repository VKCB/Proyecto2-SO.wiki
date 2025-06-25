
El sistema se construyó bajo una arquitectura cliente-servidor distribuida, donde el servidor central es responsable de recibir, descifrar y dividir un archivo de texto enviado por el cliente, mientras que los tres nodos independientes (ejecutados en puertos distintos del `localhost`) procesan fragmentos del texto en paralelo.

---

### Funcionamiento General

1. **Recepción y descifrado del archivo:**
   - El servidor recibe un archivo cifrado desde el cliente mediante sockets TCP.
   - Utilizando un sencillo cifrado XOR, el archivo es descifrado y almacenado en disco.

2. **División por líneas:**
   - El texto recibido se divide línea por línea para lograr una distribución balanceada entre los tres nodos.

3. **Distribución a nodos:**
   - Se utiliza la función `enviar_a_nodo(...)` para enviar los fragmentos a cada nodo a través de sockets TCP.
   - Cada nodo corre como un pequeño servidor en un puerto diferente (`5001`, `5002`, `5003`).

4. **Procesamiento en los nodos:**
   - Cada nodo cuenta las palabras dentro de su fragmento.
   - Se ignoran las palabras con menos de dos letras y se normalizan todas a minúsculas.
   - Se envía de vuelta al servidor una lista con las palabras únicas y su cantidad de apariciones.

5. **Unificación de resultados:**
   - El servidor combina los datos recibidos de todos los nodos y calcula el conteo global.
   - Se determina la **palabra más repetida** entre todas.

6. **Escritura física con Mrobot:**
   - Usando la biblioteca `Mrobot.h`, el servidor envía coordenadas al robot para escribir la palabra más repetida en una matriz simulada o física, según la implementación.

---

###  Código del Servidor

El servidor coordina la recepción, procesamiento y unificación de los datos:

   **Inicialización y conexión:** Crea un socket TCP que escucha conexiones del cliente y recibe el archivo cifrado.

    **Descifrado:** Aplica XOR para descifrar el archivo recibido y guarda el texto en disco.

    **División del texto:** Divide el archivo en líneas para repartirlo equitativamente entre los tres nodos.

    **Envío a nodos:** Mediante la función enviar_a_nodo(), conecta con cada nodo vía socket TCP y envía el fragmento correspondiente.

    **Recepción y combinación:** Recibe de cada nodo el conteo de palabras y las combina en una estructura global.

    **Interacción con Mrobot:** Usa la biblioteca Mrobot.h para enviar las coordenadas necesarias que permiten al robot escribir la palabra más repetida.


## Código de los Nodos

Cada nodo actúa como un servidor independiente que procesa su fragmento:

    **Escucha en puerto propio:** Abre un socket TCP y espera conexión del servidor.

    **Recepción del fragmento:** Recibe el texto fragmentado enviado por el servidor.

    **Procesamiento:** Convierte palabras a minúsculas, ignora palabras de menos de dos letras y cuenta la frecuencia de cada palabra única.

    **Envió de resultados:** Envía al servidor la lista de palabras y sus frecuencias.

### Ejecución Local

Todo el sistema se ejecuta localmente utilizando `localhost`. Para iniciar los nodos y el servidor:

```bash
# Iniciar los nodos (cada uno en una terminal o en segundo plano)
./nodo 5001 &
./nodo 5002 &
./nodo 5003 &

# Iniciar el servidor
./servidor
