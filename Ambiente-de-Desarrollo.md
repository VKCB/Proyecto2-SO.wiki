
El proyecto **RoboticTEC** se desarrolló en un entorno Linux **real y local**, sin máquinas virtuales, integrando programación de bajo nivel (drivers de kernel), aplicaciones de usuario y control físico con Arduino, todo conectado mediante USB. A continuación, se detalla el ambiente de desarrollo y herramientas utilizadas:

---

### Sistema Operativo

- **Distribución:** Ubuntu 22.04 LTS (64 bits)  
- **Kernel:** Linux 5.15.x  
- **Ejecución local:** Tanto el servidor como los nodos se ejecutan en la misma máquina (paralelismo virtual)  

---

### Lenguajes de Programación

| Componente                  | Lenguaje                  | Uso principal                            |
|----------------------------|---------------------------|----------------------------------------|
| Biblioteca, Cliente, Servidor y Driver Kernel | C                         | Desarrollo de código base y driver para Linux  |
| Firmware del prototipo      | Arduino (C)             | Control de servomotores y stepper del prototipo físico  |
| Automatización             | Bash                      | Scripts para compilación y pruebas automáticas   |

---

###  Herramientas y Utilidades

- **Compilación y construcción:**
  - `gcc` para compilar código C
  - `make` y Makefiles para gestión automatizada de compilación

- **Módulos Kernel:**
  - `insmod`, `rmmod`, `lsmod`, `dmesg` para cargar, descargar y monitorear módulos de kernel

- **Depuración:**
  - `gdb` para debug a nivel de usuario
  - Logs de sistema para analizar mensajes del kernel y del driver

- **Monitoreo de recursos:**
  - `htop`, `top` para verificar consumo CPU y memoria en nodos

- **Desarrollo Arduino:**
  - Arduino IDE para escribir, compilar y cargar el firmware al microcontrolador

---

### Librerías y Dependencias

- Uso exclusivo de librerías estándar del sistema (ej. `<unistd.h>`, `<fcntl.h>`, `<sys/ioctl.h>`)  
- No se integraron librerías externas ni frameworks adicionales, para mantener el proyecto ligero y portable

---

###  Hardware Utilizado

| Elemento                | Descripción                                                       |
|------------------------|-------------------------------------------------------------------|
| **Placa controladora**  | Arduino UNO (microcontrolador ATmega328P)                        |
| **Comunicación**        | Cable USB conectado entre PC y Arduino para transferencia serial |
| **Prototipo físico**    | Mano robótica con servomotores y stepper diseñada para simular digitación |

---

###  Repositorio y Control de Versiones

- El código fuente está alojado en GitHub:  
  [https://github.com/VKCB/Proyecto2-SO.git](https://github.com/VKCB/Proyecto2-SO.git)  
- Uso de `git` para gestión de versiones y coordinación entre integrantes del equipo

---

> **Importante:**  
> Aunque el proyecto incluye varios procesos (servidor y nodos), todos corren en la **misma máquina**. Por tanto, el paralelismo es **virtual**, no distribuido físicamente.


