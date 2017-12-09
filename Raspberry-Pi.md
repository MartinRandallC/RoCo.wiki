En la carpeta [Raspberry Pi](https://github.com/MartinRandallC/RoCo/tree/master/Raspberry%20Pi) se encuentran los archivos Python que se deben correr en el Raspberry Pi para generar la inteligencia del sistema.

Dentro de esta carpeta, se presentan tres esquemas distintos de funcionamiento:

* Esquema 1: Respuesta a órdenes directas de movimiento (adelante, atrás, izquierda, derecha, parar) ingresadas desde el teclado de la estación base.
* Esquema 2: Respuesta a órdenes de traslado de nueva posición. La estación base le indica al robot las coordenadas (latitud y longitud) a las que debe dirigirse, y este es capaz de tomar todas las decisiones necesarias para trasladarse a ese punto. 
* Esquema 3: Colaboración entre robots. En este esquema se involucra también al robot Repetidor. En caso de baja calidad de señal, se activa al Repetidor para posicionarse entre la estación base y el robot Explorador de forma de mejorar la QoS.

Para completar la lógica del sistema, la carpeta [Estación Base](https://github.com/MartinRandallC/RoCo/tree/master/Estaci%C3%B3n%20Base) contiene los códigos Python que se deben correr en la computadora que oficia de control central.

