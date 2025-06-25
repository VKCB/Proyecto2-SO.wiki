El cliente representa el punto de partida de todo el flujo de procesamiento. Su función principal es leer un archivo desde el sistema local, cifrar su contenido con una operación XOR y enviarlo al servidor mediante una conexión TCP. Este paso inicial activa el resto del sistema distribuido.
------------------


##Funcionamiento General

   ** Lectura del archivo desde disco:

        El cliente recibe como argumento la ruta de un archivo de texto plano que será procesado.

        Se abre el archivo y se lee en bloques para facilitar el manejo eficiente de la memoria.

    Cifrado XOR:

        Antes de enviar los datos, el contenido se cifra utilizando una operación XOR con una clave predefinida (KEY).

        Esta técnica simple actúa como una capa de codificación ligera para simular privacidad en la transmisión.

    Conexión con el servidor:

        El cliente establece una conexión TCP hacia el servidor usando sockets.

        El servidor debe estar escuchando previamente en el puerto especificado (PORT), definido en el archivo Cliente.h.

    Envío del archivo cifrado:

        El archivo se envía en bloques de 1024 bytes, ya cifrados.

        Cada bloque es transmitido al servidor a través del socket abierto.

    Cierre de la conexión:

        Una vez que se ha transmitido todo el contenido, el cliente cierra la conexión de manera ordenada.

        Se imprime un mensaje indicando que el archivo ha sido enviado exitosamente.

Observaciones

    El cliente debe ejecutarse después de que el servidor esté en espera de una conexión entrante.

    El cifrado XOR implementado es sencillo pero funcional, ideal para fines académicos o de demostración.

    La arquitectura modular permite reutilizar funciones (conectarServidor(), enviarArchivoCifrado()) en otros contextos o versiones del sistema.