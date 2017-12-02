En la carpeta [comunicacion](https://github.com/MartinRandallC/RoCo/) se encuentran los archivos Python que se deben correr para establecer la comunicación entre los robots y la estación base. El código de GNU Radio es prácticamente igual para todos los nodos, excepto por la ganancia de los amplificadores asociados a cada antena. En el repositorio está **Full_CSMA_EB_B200_B200mini.grc** como ejemplo, donde se pueden modificar parámetros con facilidad. También está CSMA_estacion_base.py que es el archivo **top_block_EB.py** generado (también se le pueden modificar parámetros al .py).

Es más sencillo comprender el diagrama de flujo utilizado con el ejemplo de un chat. La única diferencia consiste en la comunicación por Socket, en este caso TCP y previamente UDP. Son los archivos Python **chat_example.py** y **chat_example.grc**.

Luego de correr el **chat_example.grc** (o **python chat_example.py**), se debe ejecutar la sentencia siguiente en una terminal (en la carpeta donde se encuentra **chat_client.py**):

> python chat_client.py 127.0.0.1 50007

Luego se debe escribir la dirección destino en un string sin espacios, luego un espacio, y luego el mensaje:

> -You- DireccionDestino Mensaje

Si se desea medir la QoS (medida como tasa de éxitos en 100 intentos) entre dos nodos, se debe modificar el archivo **chat_client.py**, quitando el % en la linea:

> %QoS_measure()

y ajustando la direccion de destino en la linea:

>        s.send('DireccionDestino Hola')

