Instalación de Arch Linux, GNU Radio y GWN en una tarjeta SD para usar en un Raspberry Pi 3.

La guía oficial de Arch Linux ARM para Raspberry Pi 3 se encuentra en: https://archlinuxarm.org/platforms/armv8/broadcom/raspberry-pi-3

Para comenzar, se debe contar con una computadora con lector de tarjetas SD. Se recomienda usar alguna distribución de Linux como sistema operativo para trabajar sobre la tarjeta SD, o en su defecto, instalar un emulador de terminal Linux (para el caso de Windows, el emulador más conocido es Cygwin https://www.cygwin.com/).\\

*Insertar la tarjeta SD en el lector de la computadora. Verificar el nombre con el que es reconocida la tarjeta. De aquí en más, se la mencionará como sdX.
*La partición de la tarjeta SD se realiza usando el software fdisk. Para iniciar la partición, ejecutar el siguiente comando:
{\ttfamily fdisk /dev/sdX}
*En el prompt de fdisk, eliminar las particiones existentes y crear una nueva:

\begin{enumerate}
\item Tipear {\ttfamily o}. Con esto se borrarán todas las particiones existentes en la tarjeta.
\item Tipear {\ttfamily p} para listar las particiones. No se debería ver ninguna.
\item Tipear {\ttfamily n}, luego {\ttfamily p} por primario, {\ttfamily 1} para la primera partición, apretar ENTER para aceptar el primer sector por defecto, después tipear {\ttfamily +100M} para el último sector.
\item Tipear {\ttfamily t}, luego {\ttfamily c} para setear la primera partición al tipo W95 FAT32 (LBA).
\item Tipear {\ttfamily n}, luego {\ttfamily p} por primario, {\ttfamily 2} para la segunda partición, apretar ENTER dos veces para aceptar el primer y último sectores por defecto.
\item Escribir la tabla de particiones y salir tipeando {\ttfamily w}.
\end{enumerate}


\end{enumerate}

\section{Instalación de GR-GWN}

Para poder trabajar con las herramientas implementadas por el proyecto GR-GWN, es necesario instalar el repositorio. Para esto se ejecutaron los siguientes comandos indicados en la wiki del proyecto (\href{https://github.com/vagonbar/gr-gwn/wiki/Installation}{https://github.com/vagonbar/gr-gwn/wiki/Installation}):  \\

\noindent
{\ttfamily git clone https://github.com/vagonbar/gr-gwn.git\\  
		   cd gr-gwn\\
	mkdir build\\  
cd build  \\
cmake ../  \\
make $\&\&$ sudo make install\\
sudo ldconfig \\}


\section{Creación del bloque}

El script de GNU Radio {\ttfamily gr\_modtool} realiza todas las tareas necesarias para crear un nuevo bloque y mantenerlo integrado al módulo {\ttfamily gr-gwn}. Se ejecuta con el siguiente comando:\\

{\ttfamily gr\_modtool add -t sync -l python}\\

Con esto se agrega un bloque del tipo {\ttfamily sync} usando lenguaje Python.\\

Al crear el bloque se generan dos archivos Python: uno corresponde al bloque propiamente dicho (en este caso se encuentra bajo el nombre {\ttfamily CSMA\_FSM.py}) y el otro al código de prueba ({\ttfamily qa\_CSMA\_FSM.py}), el cual permite testear el bloque para los casos de prueba que se definan.\\