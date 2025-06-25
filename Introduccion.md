## Introduccion

La integración entre software y hardware es un componente esencial en los sistemas actuales. Es de gran utilidad para la implementacion de muchos dispositivos desde aplicaciones y dispositivos inteligentes en el hogar hasta sistemas industriales automatizados, la capacidad de un sistema para comunicarse eficazmente con componentes físicos mediante drivers y protocolos adecuados es crucial para el correcto funcionamiento de los mismos.

Este proyecto busca simular una aplicación real mediante la implementación de un sistema distribuido en el cual se utiliza procesamiento paralelo, comunicación cliente-servidor, cifrado de datos y control físico de una simulacion robotica del movimiento de una mano. Esta simulacion tiene aplicaciones en la vida real que pueden ser solucion de multiples problematicas:

* Robótica para asistencia: Tecnologías similares se usan para ayudar a personas con discapacidades motoras a interactuar con teclados físicos o pantallas táctiles. Por ejemplo, sistemas como el brazo robótico JACO permiten que personas con movilidad limitada puedan realizar tareas cotidianas mediante control por software【1】.

* Automatización de procesos repetitivos: En la industria, los robots físicos interactúan con interfaces humanas o dispositivos de entrada convencionales, especialmente se utilizan para automatizar tareas en distintos sistemas【2】.

* Ciberseguridad y comunicaciones seguras: El uso de cifrado para proteger la información durante la transmisión entre cliente y servidor responde a una necesidad fundamental de los sistemas distribuidos modernos, como se emplea en protocolos como TLS, SSH, y en infraestructura crítica【3】.

* Procesamiento distribuido: Utilizar herramientas como OpenMPI para paralelizar tareas refleja cómo funcionan plataformas como Hadoop o Spark, donde grandes cantidades de datos son procesados en clústeres para mejorar tiempos de respuesta【4】.

RoboticTEC es un prototipo de hardware, el cual utiliza un device driver para la interaccion del hardware y SO.