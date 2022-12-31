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
Para aceptar el software de packages.osrfoundation.org:
~~~
