# Reto 1: Conectar un sistema anfitrión windows con una máquina virtual corriendo Ubuntu 20.04 por medio de ros2 foxy
Para realizar esto primero he intalado ROS2 Foxy siguiendo la [guía de instalación](https://docs.ros.org/en/foxy/Installation/Windows-Install-Binary.html#windows-install-binary-installing-prerequisites).  
Después de esto se necesita que cada vez que se abra una CMD se ejecute:  
`call C:\dev\ros2_foxy\local_setup.bat`  
Para ello he seguido el tutorial x para que se ejecute automáticamente cada vez que se abre una nueva terminal. 
TODO

Me he instalado VirtualBox y en ella Ubuntu 20.04, donde intalaré ros2 Foxy. Tuve problemas con la virtualización debido a que antes usaba WSL, lo solucioné con el siguiente comando:
~~~
bcdedit /set hypervisorlaunchtype off
~~~
Esto desactiva Hyper-V, después hay que reiniciar el ordenador. En caso de querer volver a activarlo sería el mismo comando pero en lugar de off, auto.