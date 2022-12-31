* El primer paso ha sido instalar ros2 humble en windows 10 siguiendo las indicaciones de [ros2_humble_install_windows](https://docs.ros.org/en/humble/Installation/Windows-Install-Binary.html), yo lo tengo instalado en C:\dev\.
* El segundo paso es instalar gazebo en windows, para ello he instalado wsl, abriendo una powerShell ejecutada como adminstrador:  
~~~
wsl --list --online  
~~~
Con este comando aparecerán las distros disponibles y en mi caso elegí la Ubuntu-20.04:
~~~  
wsl --install -d Ubuntu-20.04 
~~~
Dentro de la nueva terminal Ubuntu-20.04 tras poner usuario y contraseña, se hace:  
~~~
sudo apt-get update    
sudo apt-get upgrade
~~~
Para saber donde se guardarán los ficheros de Ubuntu en nuestro windows, ejecutamos los siguientes comandos en nuestra terminal Ubuntu:
~~~
cd ~
explorer.exe .
~~~
El siguiente paso es instalar las dependencias de Gazebo:  
1. Para aceptar el software de packages.osrfoundation.org:
~~~
sudo sh -c 'echo "deb http://packages.osrfoundation.org/gazebo/ubuntu-stable `lsb_release -cs` main" > /etc/apt/sources.list.d/gazebo-stable.list'
~~~
2. Configurar y actualizar claves:
~~~
wget https://packages.osrfoundation.org/gazebo.key -O - | sudo apt-key add -
sudo apt-get update
~~~
3. Instalar prerrequisitos:
~~~
wget https://raw.githubusercontent.com/ignition-tooling/release-tools/master/jenkins-scripts/lib/dependencies_archive.sh -O /tmp/dependencies.sh
GAZEBO_MAJOR_VERSION=version ROS_DISTRO=dummy . /tmp/dependencies.sh
echo $BASE_DEPENDENCIES $GAZEBO_BASE_DEPENDENCIES | tr -d '\\' | xargs sudo apt-get -y install
~~~
Instalamos las dependencias manejadas por OSRF:
~~~
sudo apt-get install libsdformat9-dev
sudo apt-get install libignition-msgs5-dev
sudo apt-get install libignition-transport8-dev
sudo apt-get install libignition-common3-dev
sudo apt-get install libignition-fuel-tools4-dev
~~~
Si hay algún error de compilación relacionado con la versión de sdformat, ir a el fichero SearchForStuff.cmake (que está dentro de la carpeta cmake) línea 617 y cambiar 9.8 por 9.7.  
Clonamos el repositorio de gazebo11:
~~~
git clone https://github.com/gazebosim/gazebo-classic.git
cd gazebo-classic
mkdir build
cd build
cmake ../
make -j4
sudo make install
~~~
Luego intentamos ejecutar `gazebo`, si obtenemos error del tipo:  
gazebo: error while loading shared libraries: libgazebo_common.so.11: cannot open shared object file: No such file or directory   
Ejecutar:  
~~~
echo '/usr/local/lib' | sudo tee /etc/ld.so.conf.d/gazebo.conf
sudo ldconfig 
~~~
Si después de esto obtenemos el error: gzclient: error while loading shared libraries: libQt5Core.so.5: cannot open shared object file: No such file or directory.  
Ejecutamos:  
~~~
sudo strip --remove-section=.note.ABI-tag /usr/lib/x86_64-linux-gnu/libQt5Core.so.5
~~~
Posteriormente en una powerShell con permisos de administrador vamos a cambiar la version wsl a wsl2:
~~~
wsl.exe --set-version Ubuntu-20.04 2
~~~
Ahora si ejecutamos `gazebo` en la terminal Ubuntu se abrirá el gui de gazebo.