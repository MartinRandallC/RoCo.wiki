**Pruebas para confirmar recepción de pulsos en GNU Radio con GWN**

A continuación el script utilizado para las pruebas realizadas en octave sobre muestras recibidas en un bloque File Sink de GNU Radio. El archivo en que recibimos las muestras se llama, en nuestro caso, muestras.dat. Eso, así como el directorio donde se ejecuta el script, debe ajustarse.

Lo más sustancial del script se ejecuta en un código, read_complex_binary.m que se encuentra en https://github.com/gnuradio/gnuradio/blob/master/gr-utils/octave/read_complex_binary.m .

Hay que tener cuidado con que los archivos generados por el File Sink en GNU Radio pueden ser muy grandes, y puede trancarse la PC corriendo los siguientes comandos. Se recomienda en todo caso correr el primero, y luego seleccionar del vector v las muestras que se desean analizar.

Luego ejecutar en octave:

>> v=read_complex_binary('output.dat');

(Deja en el vector v las muestras complejas recibidas.)

>> plot(abs(v));

Grafica las muestras en función del tiempo (que de ser medido debe ser obtenido a partir de las tasas de muestreo, símbolo, etc de GNU Radio).

>>plot(v);

Grafica la constelación recibida.

Para graficar únicamente un pulso, de estar recibiendo pulsos, deben seleccionarse las muestras que ocupa (del vector v).

**Pruebas de la inteligencia del sistema**