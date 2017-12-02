En la carpeta [comunicacion](https://github.com/MartinRandallC/RoCo/) se encuentran los archivos Python que se deben correr para establecer la comunicación entre los robots y la estación base. Cada cual tiene el nombre del nodo correspondiente, y están los archivos .grc que los generaron, donde se pueden visualizar mejor y modificar parámetros con facilidad.

Es más sencillo comprender el diagrama de flujo utilizado con el ejemplo de un chat. La única diferencia consiste en la comunicación por Socket, en este caso TCP y previamente UDP. Los archivos Python y .grc están en la carpeta chat_example.

Luego de correr el .grc (o top_block.py correspondiente), se debe ejecutar la sentencia siguiente en una terminal (en la carpeta donde se encuentra chat_client.py):

> python chat_client.py 127.0.0.1 50007

Luego se debe escribir la dirección destino en un string sin espacios, luego un espacio, y luego el mensaje:

> -You- DireccionDestino Mensaje

Si se desea medir la QoS (medida como tasa de éxitos en 100 intentos) entre dos nodos, se debe modificar el archivo chat_client.py, quitando el % en la linea:

> %QoS_measure()

y ajustando la direccion de destino en la linea:

>        s.send('DireccionDestino Hola')

