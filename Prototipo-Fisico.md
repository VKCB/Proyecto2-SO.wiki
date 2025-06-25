
El prototipo del brazo robótico mrobot está basado en el video [https://www.youtube.com/watch?v=WtUIBxfddjw](https://www.youtube.com/watch?v=WtUIBxfddjw).

El dispositivo se conecta a la computadora mediante USB, lo que permite la comunicación directa con el sistema operativo.

Para controlar el hardware, desarrollamos desde cero un driver de dispositivo tipo carácter en Linux que:

- Registra un dispositivo llamado `"mrobot"` accesible desde `/dev/mrobot`.
- Permite abrir, cerrar y escribir comandos en el dispositivo.
- Recibe comandos en formato texto enviados por USB desde el espacio de usuario.
- Procesa estos comandos para controlar motores y servos usando interfaces de hardware.
- Muestra mensajes de estado y comandos recibidos en el log del kernel para facilitar la depuración.

Este enfoque modular permite que aplicaciones en espacio usuario interactúen fácilmente con el brazo robótico vía USB y el driver personalizado.

<h3 align="center">Prototipo físico final</h3>

<p align="center">
  <img src="https://media.discordapp.net/attachments/1381836702536175708/1387317597070168095/photo_5107244808694509442_y1.jpg?ex=685ce7b2&is=685b9632&hm=9dec63e8c4a0c068cdd16359b2e2a7bd0892527d9aa74fac37b579fcb9ac0550&=&format=webp" alt="Vista frontal" width="200">
  &nbsp;&nbsp;&nbsp;
  <img src="https://media.discordapp.net/attachments/1381836702536175708/1387317962247245915/photo_5105081622646075164_y2.jpg?ex=685ce809&is=685b9689&hm=2ea1aab322337c2265d899a13c218d2675a3f3c9ea995ac0dcfce6e197170987&=&format=webp" alt="Vista lateral" width="200">
  &nbsp;&nbsp;&nbsp;
  <img src="https://media.discordapp.net/attachments/1381836702536175708/1387317962817536070/photo_5107244808694509437_y.jpg?ex=685ce809&is=685b9689&hm=053996f7c83e7ae210ba07d6a417984fd5e7cf4e613eaca77e4263f02cbec878&=&format=webp&width=442&height=787" alt="Vista lateral" width="200">
  &nbsp;&nbsp;&nbsp;
</p>
 
