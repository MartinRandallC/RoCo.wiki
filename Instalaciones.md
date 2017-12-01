Instalación de Arch Linux en una tarjeta SD para usar en un Raspberry Pi 3.

La guía oficial de Arch Linux ARM para Raspberry Pi 3 se encuentra en: https://archlinuxarm.org/platforms/armv8/broadcom/raspberry-pi-3

Para comenzar, se debe contar con una computadora con lector de tarjetas SD. Se recomienda usar alguna distribución de Linux como sistema operativo para trabajar sobre la tarjeta SD, o en su defecto, instalar un emulador de terminal Linux (para el caso de Windows, el emulador más conocido es Cygwin https://www.cygwin.com/).\\

- Insertar la tarjeta SD en el lector de la computadora. Verificar el nombre con el que es reconocida la tarjeta. De aquí en más, se la mencionará como sdX.
- La partición de la tarjeta SD se realiza usando el software fdisk. Para iniciar la partición, ejecutar el siguiente comando:
**fdisk /dev/sdX**

- En el prompt de fdisk, eliminar las particiones existentes y crear una nueva:

* Tipear **o**. Con esto se borrarán todas las particiones existentes en la tarjeta.
* Tipear **p** para listar las particiones. No se debería ver ninguna.
* Tipear **n**, luego **p** por primario, **1** para la primera partición, apretar ENTER para aceptar el primer sector por defecto, después tipear **+100M** para el último sector.
* Tipear **t**, luego **c** para setear la primera partición al tipo W95 FAT32 (LBA).
* Tipear **n**, luego **p** por primario, **2** para la segunda partición, apretar ENTER dos veces para aceptar el primer y último sectores por defecto.
* Escribir la tabla de particiones y salir tipeando **w**.


**Instalación de GNU Radio**

Se debe instalar GNU Radio:

**#pacman -S gnuradio**

Para lo que se necesita instalar pacman, y es deseable tener instalado python2.7:

**#sudo pacman -S python2**
**Instalación de GR-GWN**

Para poder trabajar con las herramientas implementadas por el proyecto GR-GWN, es necesario instalar el repositorio. Para esto se ejecutaron los siguientes comandos indicados en la wiki del proyecto (https://github.com/vagonbar/gr-gwn/wiki/Installation):

git clone https://github.com/vagonbar/gr-gwn.git  
cd gr-gwn
mkdir build  
cd build  
cmake ../  
make
sudo make install
sudo ldconfig

Hay que asegurarse luego que los caminos de búsqueda de python carguen las librerías de GWN en GNU Radio y GNU Radio companion. Para esto se puede agregar en el archivo .bashrc (asegurarse de modificar el archivo del usuario que correrá gnuradio):

export PYTHONPATH=$PYTHONPAYH:/direccion_para_llegar_a/gr-gwn/libgwn/:direccion_para_llegar_a/gr-gwn/python/:/usr/local/lib/python2.7/site-packages/:/usr/local/lib/python2.7/dist-packages/

Esto debería resolver el error que aparece cuando se corre algo que utiliza gr-gwn en gnuradio y que reza:

ImportError: No module named gwn

Ojo que /usr/local/lib/ puede variar.



**Descarga de las imágenes para la utilización de SDR USRP B200 mini**

Hay que tener cuidado de bajar las imágenes que son compatibles con el gnuradio instalado para eso hay que mirar en el  
archivo  /usr/lib/uhd/utils/uhd_images_downloader.py qué versión de las imágenes baja.

Se descargan desde: http://files.ettus.com/binaries/uhd_stable/.

Nosotros utilizamos la versión 3.10.2 (http://files.ettus.com/binaries/uhd_stable/uhd_003.010.002.000-release/ ).

Copiamos las imágenes a /usr/share/uhd/images.

Esto debería resolver un problema que se da en gnuradio bajo el nombre de:

uhd::usb error

o

UHD Error:
An unexpected exception was caught in a task loop.
The task loop will now exit, things may not work.
RuntimeError: usb rx8 transfer status: 5

También fueron útiles estos sitios:

cd <install-path>/lib/uhd/utils
sudo cp uhd-usrp.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules
sudo udevadm trigger

https://stackoverflow.com/questions/33304828/when-trying-to-use-my-usrp-in-gnu-radio-i-get-a-no-devices-found-for
http://files.ettus.com/manual/page_transport.html#transport_usb_udev

https://www.raspberrypi.org/forums/viewtopic.php?f=66&t=158239&p=1029509

Sitios con el error uhd::usb…:
https://github.com/EttusResearch/uhd/issues/68
https://github.com/EttusResearch/uhd/issues/10

**Creación de un bloque en GWN** (https://github.com/vagonbar/gr-gwn/wiki/Extending-GWN).

El script de GNU Radio gr_modtool realiza todas las tareas necesarias para crear un nuevo bloque y mantenerlo integrado al módulo gr-gwn. Se ejecuta con el siguiente comando:

gr_modtool add -t sync -l python

Con esto se agrega un bloque del tipo sync usando lenguaje Python.

Al crear el bloque se generan dos archivos Python: uno corresponde al bloque propiamente dicho (en este caso se encuentra bajo el nombre CSMA_FSM.py) y el otro al código de prueba (qa_CSMA_FSM.py), el cual permite testear el bloque para los casos de prueba que se definan.