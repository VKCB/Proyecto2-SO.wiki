
El prototipo del brazo robótico mrobot está basado en el video [https://www.youtube.com/watch?v=WtUIBxfddjw](https://www.youtube.com/watch?v=WtUIBxfddjw).

El dispositivo se conecta al computador mediante USB, lo que permite la comunicación directa con el sistema operativo.

Para controlar el hardware, desarrollamos desde cero un driver de dispositivo tipo carácter en Linux que:

- Registra un dispositivo llamado `"mrobot"` accesible desde `/dev/mrobot`.
- Permite abrir, cerrar y escribir comandos en el dispositivo.
- Recibe comandos en formato texto enviados por USB desde el espacio de usuario.
- Procesa estos comandos para controlar motores y servos usando interfaces de hardware.
- Muestra mensajes de estado y comandos recibidos en el log del kernel para facilitar la depuración.

Este enfoque modular permite que aplicaciones en espacio usuario interactúen fácilmente con el brazo robótico vía USB y el driver personalizado.
<p align="center">
  <img src="https://media.discordapp.net/attachments/1381836702536175708/1387317597070168095/photo_5107244808694509442_y1.jpg?ex=685ce7b2&is=685b9632&hm=9dec63e8c4a0c068cdd16359b2e2a7bd0892527d9aa74fac37b579fcb9ac0550&=&format=webp&width=553&height=891" alt="Prototipo físico" width="300">
</p>
