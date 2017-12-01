A continuación se encuentra una breve descripción del código utilizado para la navegación de los robots.

El código y librerías se encuentran disponible en la carpeta [navegacion](https://github.com/MartinRandallC/RoCo) del Git del proyecto.

El propósito que se desea cumplir es que un robot, manejado por Arduino, reciba órdenes desde un Raspberry Pi. Para esto el robot averigua su posición y la envía, y se orienta y avanza hacia una dirección que le es transmitida. La comunicación con Raspberry Pi se realiza por serial. Las librerías del Raspberry Pi se encuentran en [Raspberry Pi](raspberrypi).

El código se divide en dos partes: 
* manejo de los motores (): se establecen las funciones de adelante y atrás, así como de giro sobre sí mismo.
* ubicación y orientación ():

Utiliza librerías ajenas, como ser: TinyGPS, (ladelmagnetometro), .