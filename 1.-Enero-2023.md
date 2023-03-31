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

# Reto 2: Visualizar mundo vacío en las Oculus Quest 2

Para ello he seguido las instrucciones de [Meta Quest](https://developer.oculus.com/documentation/unity/book-unity-gsg/) y he seguido tanto el link se SetUp Development Environment como Setup Headset for Development and Testing. En mi caso el path donde se encontraba adb era:  C:\Archivos de programa\Unity\Hub\Editor\2021.3.16f1\Editor\Data\PlaybackEngines\AndroidPlayer\SDK\platform-tools.  
Además he configurado Unity según el siguiente [enlace ](https://developer.oculus.com/documentation/unity/unity-conf-settings/).  
Tras compilar el programa desde File -> Build Settings -> Build (dentro de la pestaña Android), instalo el apk generado en las Oculus (conectadas al ordenador vía USB):
~~~
cd C:\Archivos de programa\Unity\Hub\Editor\2021.3.16f1\Editor\Data\PlaybackEngines\AndroidPlayer\SDK\platform-tools
adb install "C:\Users\patyc\My project\myapp.apk"
~~~

Ahora, en las Oculus pincho en Library -> Unknown Sources -> myapp.apk. El resultado fue el siguiente: 
![](https://github.com/patricia241/TFG/blob/main/wiki_images/1aproximacion.jpg?raw=true)

Como la intención de este reto no era el ver una simple escena en una pantalla como se muestra en la imagen sino meterte dentro de la escena hecha en Unity, seguí los tutoriales de los siguientes vídeos:  
1. [Oculus Integration installation](https://www.youtube.com/watch?v=T9PDHioZazM&ab_channel=RealaryVR)
2. [Create Simple VR Scene](https://www.youtube.com/watch?v=tmDzusVRpL4&ab_channel=RealaryVR)
3. [Build and install apk](https://www.youtube.com/watch?v=MJjj-EzMVTc&ab_channel=RealaryVR)  

Gracias a estos tutoriales conseguí entrar dentro de la escena creada:
[![Watch the video](https://github.com/patricia241/TFG/blob/main/wiki_images/video_reto2.jpg?raw=true)](https://youtube.com/shorts/E-EQ_CxTKaU?feature=share)

Si en algún momento se obtiene el error: `To use Unity's dashboard services, you need to link your Unity project to a project ID. To do this, go to Project Settings to select your organization, select your project and then link a project ID. You also need to make sure your organization has access to the required products.` Enlazar el proyecto siguiendo las siguientes [indicaciones](https://docs.unity.com/authentication/LinkYourProject.html).

# Reto 3: Cambiar la orientación de un cubo y publicarlo en un topic

Para ello lo primero que hice es seguir los pasos reflejados en el siguiente [enlace](https://github.com/Unity-Technologies/Unity-Robotics-Hub/blob/main/tutorials/ros_unity_integration/setup.md#ros2-environment). Seguí los pasos para ROS2 (asegurarse muy bien al clonar el repositorio de [ROS-TCP-Endpoint](https://github.com/Unity-Technologies/ROS-TCP-Endpoint/tree/main-ros2) de estar en la rama main-ros2 antes de compilar).  
Para familiarizarme con el entorno se recomendaba incluir en el repo dos nuevos paquetes de Unity-Robotic-Hub: `unity_robotics_demo` and `unity_robotics_demo_msgs`. Luego tenía que compilar, la compilación la hacía con colcon en una terminal cmd de VisualStudio 2022, tuve un error de módulo de python no encontrado (em, catkin_pkg y lark). Para solucionarlo ejecuté los siguientes comandos:  
~~~
py -3 -m pip install empy 
py -3 -m pip install catkin-pkg
py -3 -m pip install lark
~~~
Otro problema que me encontré es que para que funcione la conexión ROS, en el sistema en el que corra la aplicación debe haber ROS2 instalado, para ello decidí que lo más sencillo sería que la aplicación corriera en el ordenador (Windows) y simplemente se mostrara en la gafas. Para ello voy a hacer uso de Oculus Link, hay que instalarse la Oculus App en Windows en modo desarrollador y permitir desde la configuración aplicaciones de orígenes desconocidos. Tuve un problema con Oculus Link y era que al introducirme en las Oculus en el Virtual Desktop la pantalla aparecía en negro, busqué en internet y seguí el siguiente [tutorial](https://www.youtube.com/watch?v=ah8dxotubtI&ab_channel=IAmCyrus).  
Con OculusIntegration de Unity tuve problemas al usar este método de OculusLink, chasheaba el editor de Unity asique busqué otra solución. Me hice un nuevo proyecto y seguí el siguiente [video](https://www.youtube.com/watch?v=sSD798Ov2oY&ab_channel=GameDevBill).  
Con esto ya había conseguido volver a adentrarme en el escenario de Unity pero esta vez corriendo en el ordenador, el siguiente paso sería volver a importar todo lo relacionado con ROS al nuevo proyecto.  
Después, seguí los siguientes [pasos](https://github.com/Unity-Technologies/Unity-Robotics-Hub/blob/main/tutorials/ros_unity_integration/publisher.md) para hacer el publicador que en función del mensaje publicado cambie la orientación de un cubo.  
Para ejecutarlo hice lo siguiente:  
1. Abrir una CMD (Terminal de windows) y ejecutar los siguientes comandos:
~~~
cd TFG
call install\setup.bat
call C:\dev\ros2_foxy\local_setup.bat
ros2 run ros_tcp_endpoint default_server_endpoint --ros-args -p ROS_IP:=127.0.0.1
~~~
2. Conectar las Oculus al ordenador por OculusLink y darle al play de Unity.  
El resultado fue:  
[![Watch the video](https://github.com/patricia241/TFG/blob/main/wiki_images/reto3.png?raw=true)](https://youtu.be/p-wzkkcEU44)

## Lo anterior no funcionó, fallaba el registro del publicador. SOLUCIÓN!
En la máquina virtual con Ubuntu 20.04 creada en VMWare con ros2 Foxy instalado me creé un workspace nuevo dentro del cual me cloné el repo [ROS-TCP-Endpoint](https://github.com/Unity-Technologies/ROS-TCP-Endpoint/tree/main-ros2) y me cambié a la rama **main-ros**, compilé con colcon build. Posteriormente me bajé las carpetas `tutorials/ros_unity_integration/ros2_packages` del siguiente [enlace](https://github.com/Unity-Technologies/Unity-Robotics-Hub/tree/v0.7.0/tutorials/ros_unity_integration/ros2_packages). Para bajarme la carpeta hice uso de [DownGit](https://downgit.github.io/#/home) donde simplemente pegando la url y dando a descargar obtienes un zip con lo que quieres. Pegué dichas carpetas en mi WS en src y volví a compilar.  
En el siguiente vídeo se muestra la ejecución:  
[![Watch the video](https://github.com/patricia241/TFG/blob/main/wiki_images/reto3_solved.png?raw=true)](https://youtu.be/CBy7H9r3hHk)

# Reto 4: Crear un launcher que me abra un mundo de gazebo

Para ello me he copiado un mundo **cafe.world** del siguiente [enlace](https://drive.google.com/drive/folders/1kM2Ak4DSU5XF2go8Z4eriWQ6YmrRYr5g), tanto el mundo como los modelos. Para ejecutar el launcher del mundo:  
~~~
ros2 launch oculus_gz_navigator view_cafe_wrld.launch.py
~~~

# Reto 5: Crear una camara dentro del mundo y publicar en un topic la imagen que capta  

Para comenzar me descargué el modelo camera de [osrf/gazebo_models](https://github.com/osrf/gazebo_models) y lo añadí a la carpeta models, le cambié el nombre a la carpeta descargada por mycamera. Después, añadí el modelo al mundo **cafe.world**, incluyendo las siguientes líneas a partir de la línea 76:
~~~
<include>
    <name>oculus_camera</name>
    <pose>0 -18 8.0 0 0.523 1.5707</pose>
    <uri>model://mycamera</uri>
</include>
~~~
Posteriormente, me he instalado **gazebo_ros_pkgs** con el siguiente comando:  
~~~
sudo apt install ros-foxy-gazebo-ros-pkgs
~~~
Seguí el siguiente [tutorial](https://classic.gazebosim.org/tutorials?tut=ros2_installing&cat=connect_ros) para ver si ya podía hacer uso de los plugins del paquete instalado. Me fue correctamente.  
Luego añadí las siguientes líneas en el model.sdf de mycamera dentro del tag <sensor> para hacer uso del plugin libgazebo_ros_camera:
~~~
<plugin name="plugin_name" filename="libgazebo_ros_camera.so">
  <!-- Set camera name. If empty, defaults to sensor name (i.e. "sensor_name") -->
  <camera_name>global_camera</camera_name>
  <!-- Set TF frame name. If empty, defaults to link name (i.e. "link_name") -->
  <frame_name>gazebo_camera_frame</frame_name>
  <hack_baseline>0.07</hack_baseline>
  <!-- No need to repeat distortion parameters or to set autoDistortion -->
</plugin>
~~~
Consulté el siguiente [enlace](https://github.com/ros-simulation/gazebo_ros_pkgs/wiki/ROS-2-Migration:-Camera#gazebo_ros_depth_camera) para saber como usar el plugin en ros2. 
Luego, para comprobar que suscribiéndome al topic visualizaría la imagen de la cámara añadida al mundo lancé mi mundo con el launcher del reto anterior y con el rviz2 me suscribí, este fue el resultado:  
![](https://github.com/patricia241/TFG/blob/main-CameraPlugin/wiki_images/rviz2_camera.png?raw=true)
