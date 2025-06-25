## Introduccion

La integración entre software y hardware es un componente esencial en los sistemas actuales. Es de gran utilidad para la implementacion de muchos dispositivos desde aplicaciones y dispositivos inteligentes en el hogar hasta sistemas industriales automatizados, la capacidad de un sistema para comunicarse eficazmente con componentes físicos mediante drivers y protocolos adecuados es crucial para el correcto funcionamiento de los mismos.

Este proyecto busca simular una aplicación real mediante la implementación de un sistema distribuido en el cual se utiliza procesamiento paralelo, comunicación cliente-servidor, cifrado de datos y control físico de una simulacion robotica del movimiento de una mano. Esta simulacion tiene aplicaciones en la vida real que pueden ser solucion de multiples problematicas:

* Robótica para asistencia: Tecnologías similares se usan para ayudar a personas con discapacidades motoras a interactuar con teclados físicos o pantallas táctiles. Por ejemplo, sistemas como el brazo robótico JACO permiten que personas con movilidad limitada puedan realizar tareas cotidianas mediante control por software【1】.

* Automatización de procesos repetitivos: En la industria, los robots físicos interactúan con interfaces humanas o dispositivos de entrada convencionales, especialmente se utilizan para automatizar tareas en distintos sistemas【2】.

* Ciberseguridad y comunicaciones seguras: El uso de cifrado para proteger la información durante la transmisión entre cliente y servidor responde a una necesidad fundamental de los sistemas distribuidos modernos, como se emplea en protocolos como TLS, SSH, y en infraestructura crítica【3】.

* Procesamiento distribuido: Utilizar herramientas como OpenMPI para paralelizar tareas refleja cómo funcionan plataformas como Hadoop o Spark, donde grandes cantidades de datos son procesados en clústeres para mejorar tiempos de respuesta【4】.

RoboticTEC es un proyecto que busca precisamente llevar el código a la vida real, integrando diferentes capas de software con un prototipo físico que simula una mano capaz de escribir. RoboticTEC es un prototipo de hardware, el cual utiliza un device driver para la interaccion del hardware y SO.

Este sistema tiene como propósito aplicar conocimientos fundamentales en sistemas operativos, conectando el desarrollo de un driver personalizado en C con una biblioteca que permite que otras aplicaciones controlen dicho driver. Como mencionan Tanenbaum y Bos (2015), los drivers del sistema operativo son una parte esencial de la arquitectura, ya que actúan como una capa de abstracción entre el hardware y el software de alto nivel, permitiendo que los programas interactúen con dispositivos físicos sin preocuparse por sus detalles internos.

Una parte central del diseño es la arquitectura de procesamiento. Aunque no se utilizó una infraestructura distribuida como OpenMPI, se implementó un modelo de paralelismo virtual, donde un servidor reparte el trabajo entre tres nodos que se ejecutan simultáneamente en la misma máquina (localhost). Esta simulación de paralelismo permite comprender principios fundamentales de los sistemas distribuidos, tales como la segmentación de tareas, la comunicación entre procesos y la sincronización (Silberschatz, Galvin, & Gagne, 2018).

El ciclo completo inicia cuando un cliente envía un archivo de texto cifrado. El servidor recibe este archivo, lo divide y asigna fragmentos a los nodos, quienes se encargan de descifrar y analizar el texto para encontrar la palabra más repetida. Una vez identificada, esta palabra se envía al prototipo físico, que la digita letra por letra, completando la interacción entre software y hardware.

