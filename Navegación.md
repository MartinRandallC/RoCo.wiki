A continuación se encuentra una breve descripción del código utilizado para la navegación de los robots.

El código y librerías se encuentran disponible en la carpeta [navegacion](https://github.com/MartinRandallC/RoCo) del Git del proyecto.

El propósito que se desea cumplir es que un robot, manejado por Arduino, reciba órdenes desde un Raspberry Pi. Para esto el robot averigua su posición y la envía, y se orienta y avanza hacia una dirección que le es transmitida. La comunicación con Raspberry Pi se realiza por serial. Las librerías del Raspberry Pi se encuentran en [Raspberry Pi](raspberrypi).

El código se divide en tres partes: 
* motores: se establecen las funciones de adelante y atrás, giro sobre sí mismo y orientación hacia una determinada posición.
* ubicación: contiene las funciones para obtener la ubicación del robot según el GPS, calcular la distancia entre dos posiciones, calcular el ángulo de giro necesario para dirigirse a determinada posición e intercambiar los mensajes de posición con Raspberry Pi. 
* compass: contiene las funciones necesarias para calibrar y obtener la lectura del magentómetro.

Utiliza librerías ajenas, que se encuentran en la carpeta librerías dentro de Navegación.