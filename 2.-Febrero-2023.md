# Reto 6: Visualizar la imagen de la cámara creada en Unity

Para ello hice un suscriptor al topic de la imagen y la muestro en un UI Diplay como RawImage. Esto lo hice con el siguiente script en C#, llamado CamScript.cs: 
~~~
using UnityEngine;
using UnityEngine.UI;
using Unity.Robotics.ROSTCPConnector;
using RosMessageTypes.Sensor;

public class CamScript : MonoBehaviour
{
    Texture2D texRos;
    public RawImage display;
    ROSConnection m_Ros;
    string webcamiagetopic = "/global_camera/image_raw";

    void Start()
    {
        // start the ROS connection
        m_Ros = ROSConnection.GetOrCreateInstance();
        // register topic name
        m_Ros.Subscribe<ImageMsg>(webcamiagetopic, StartStopCam_Clicked);

    }

    public void StartStopCam_Clicked(ImageMsg img)
    {
        texRos = new Texture2D((int)img.width, (int)img.height, TextureFormat.RGB24, false);
        texRos.LoadRawTextureData(img.data);

        texRos.Apply();
        display.texture = texRos;
    }
}
~~~

En el apartado Hierarchy me creo un UI/RawImage y un Create Empty donde añadiré el script anterior y dentro del apartado RawImage incluiré la RawImage creada.  
![](https://github.com/patricia241/TFG/blob/main/wiki_images/show_image_unity.png?raw=true)

# Reto 7: Cambiar la posición de la cámara de Gazebo en función de lo publicado en un topic

Para ello hice mi propio plugin al cual llamé **CameraPositionPlugin**, como era la primera vez que realizaba un plugin, en este caso un ModelPlugin me documenté y fijé de varios ejemplos, aquí dejo los enlaces:  
- [Tello Robot (plugin)](https://github.com/TIERS/tello-ros2-gazebo/tree/master/tello_ros/tello_gazebo/src)  
- [Gazebo Link Class Reference](https://osrf-distributions.s3.amazonaws.com/gazebo/api/dev/classgazebo_1_1physics_1_1Link.html#a4328b63aebe97e678e12effa1101cd77)  
- [Ignition Math Library](https://osrf-distributions.s3.amazonaws.com/ign-math/api/1.0.0/classignition_1_1math_1_1Vector3.html)  
- [Gazebo Tutorial: Model Plugin](https://classic.gazebosim.org/tutorials?tut=plugins_model&cat=write_plugin)

Consulté muchos más, pero estos son los que más información me han aportado para el desarrollo del plugin. El código que he hecho es el siguiente:  
~~~
#include <chrono>

#include "gazebo/gazebo.hh"
#include "gazebo/physics/physics.hh"
#include "gazebo/common/common.hh"

#include "gazebo_ros/node.hpp"
#include "geometry_msgs/msg/pose.hpp"

using namespace std::chrono_literals;

namespace oculus_gz_navigator
{
  class CameraPositionPlugin : public gazebo::ModelPlugin
  {

    public: 
        void Load(gazebo::physics::ModelPtr _model, sdf::ElementPtr _sdf) {
            std::cout << "-----------------------------------------" << std::endl;
            std::cout << "CAMERA POSITION PLUGIN" << std::endl;
            std::cout << "-----------------------------------------" << std::endl;
            std::cout << std::endl;

            link_ = _model->GetLink("link");

            // ROS node
            node_ = gazebo_ros::Node::Get(_sdf);

            // ROS subscription
            pose_sub_ = node_->create_subscription<geometry_msgs::msg::Pose>("camera_position", 10,
                                                                              std::bind(&CameraPositionPlugin::camera_position_callback,
                                                                                        this, std::placeholders::_1));
        }
    private:
        gazebo::physics::LinkPtr link_;

        // GazeboROS node 
        gazebo_ros::Node::SharedPtr node_;

        // ROS subscriptor
        rclcpp::Subscription<geometry_msgs::msg::Pose>::SharedPtr pose_sub_;

        // If in msg Position I get (0, 0, 1) increment z position 1m. Rotation set directly with msg info. 
        void camera_position_callback(const geometry_msgs::msg::Pose::SharedPtr msg) {
          ignition::math::Vector3d accel(0, 0, 0); 
          ignition::math::Pose3d pose = link_->WorldPose();

          pose.Pos().X() = pose.Pos().X() + msg->position.x;
          pose.Pos().Y() = pose.Pos().Y() + msg->position.y;
          pose.Pos().Z() = pose.Pos().Z() + msg->position.z;
          link_->SetWorldPose(pose);

          link_->SetLinearVel(accel);
        }
  };

  GZ_REGISTER_MODEL_PLUGIN(CameraPositionPlugin)

} // namespace oculus_gz_navigator
~~~
Y lo añadí al model.sdf de /models/mycamera poniendo la siguiente línea dentro del apartado **\<model\>**:  
~~~
 <!-- Camera position plugin -->
 <plugin name="CameraPositionPlugin" filename="libCameraPositionPlugin.so"></plugin>
~~~
Para entender la generación del plugin ver mi CMakeLists.txt. Algo que he aprendido es que se genera un .so que identifica el plugin, este se encuentra en /install/oculus_gz_navigator/lib en el workspace.  
En cuanto al funcionamiento del plugin es bastante simple de entender, es simplemente un suscriptor al topic **camera_position** cuyo mensaje es del tipo geometry_msgs::msg::Pose. En el callback de este suscriptor lo que se hace es sumar a la posición actual del modelo la que se le indica en el campo position del msg, de tal manera que si el modelo comienza en el (0, 0, 0) y se le manda en position (0, 0, 1) el modelo se elevará en z 1m. También seteo la velocidad linear a 0 cada vez que cambio la posición del modelo en el mundo para evitar la deriva, también bajé la masa de la cámara y la inercia mucho para ayudar a evitar esto.  

[![Watch the video](https://github.com/patricia241/TFG/blob/main/wiki_images/prueba_funcionamiento_plugin.png?raw=true)](https://youtu.be/saKNBM4UKpE)

# Reto 8: Publicador del mensaje de tipo Pose en Unity en función de la posición del joystick del controlador derecho de las Oculus

Para este reto he consultado sobre todo los siguientes enlaces:  
- [Manual UnityEngine.XR](https://docs.unity3d.com/ScriptReference/XR.InputDevice.html)
- [Managing Controller Input](https://sneakydaggergames.medium.com/vr-in-unity-managing-controller-input-and-hand-presence-part-1-controller-set-up-792682dd024d)
- [How to get controller data](https://www.youtube.com/watch?v=Kh_94glqO-0&ab_channel=FistFullofShrimp)  

He de decir que fue el último vídeo el que más ayuda me proporcionó ya que intenté directamente buscar el controlador por característica y al empezar a ejecutar no lo encontraba y fallaba.  
También me fue de ayuda el siguiente [video](https://www.youtube.com/watch?v=O23-mcVhOeY&ab_channel=LuisCanary) para tener un editor, en mi caso Visual Studio 2022, que autocompletara y así hiciera más fácil la tarea de programar.  
Finalmente la solución a la que llegué fue realizar 2 scripts, uno que encontrara el controlador derecho (InputRightController.cs) y otro que obtuviera los datos del joystick y publicara el mensaje que corresponda en cada situación (JoystickInteraction.cs).  

### InputRightController.cs
~~~
using System;
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.XR;

public class InputRightController : MonoBehaviour
{
    public InputDevice right_controller_;

    // Update is called once per frame
    void Update()
    {
        if (!right_controller_.isValid)
        {
            InitializeInputDevice(InputDeviceCharacteristics.Controller | InputDeviceCharacteristics.Right, ref right_controller_);
        }
    }

    private void InitializeInputDevice(InputDeviceCharacteristics inputCharacteristics, ref InputDevice inputDevice)
    {
        List<InputDevice> devices = new List<InputDevice>();
        // Call InputDevices to see if it can find any devices with characteristics we're looking for
        InputDevices.GetDevicesWithCharacteristics(inputCharacteristics, devices);

        // Our hands might not be active and so they will not be generated from the search
        // Check if any devices are found 
        if (devices.Count > 0)
        {
            inputDevice = devices[0];
        }

    }
}
~~~
### JoystickInteraction.cs
~~~
using System;
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.XR;
using Unity.Robotics.ROSTCPConnector;
using RosMessageTypes.Geometry;

[RequireComponent(typeof(InputRightController))]
public class JoystickInteraction : MonoBehaviour
{
    private InputRightController controller_;

    ROSConnection ros;
    private string topicName = "camera_position";

    private void Start()
    {
        controller_ = GetComponent<InputRightController>();

        // start the ROS connection
        ros = ROSConnection.GetOrCreateInstance();
        ros.RegisterPublisher<PoseMsg>(topicName);
    }

    void Update()
    {
        PoseMsg msg = new PoseMsg();

        if (controller_.right_controller_.TryGetFeatureValue(CommonUsages.primary2DAxis, out Vector2 joystick_pose))
        {
            Debug.Log("Joystick Value: " + joystick_pose);
            
            // Joystick points forward
            if (Math.Abs(joystick_pose.x) <= 0.15 && joystick_pose.y > 0) {
                msg.position.x = -0.1;
                msg.position.y = 0;
                msg.position.z = 0;
            }
            // Joystick points back
            else if (Math.Abs(joystick_pose.x) <= 0.15 && joystick_pose.y < 0) {
                msg.position.x = 0.1;
                msg.position.y = 0;
                msg.position.z = 0;
            }
            // Joystick points to the right
            else if (joystick_pose.x > 0 && Math.Abs(joystick_pose.y) <= 0.15) {
                msg.position.x = 0;
                msg.position.y = 0.1;
                msg.position.z = 0;
            }
            // Joystick points to the left
            else if (joystick_pose.x < 0 && Math.Abs(joystick_pose.y) <= 0.15) {
                msg.position.x = 0;
                msg.position.y = -0.1;
                msg.position.z = 0;
            }
        
            ros.Publish(topicName, msg);    
        }
    }
}
~~~

Esto funcionaba como se esperaba salvo porque al cabo de unos pocos minutos el ordenador se saturaba y quedaba inutilizable, entonces pensé que sería por la carga computacional que le estaría llevando el correr mi aplicación de Unity + la máquina virtual con Gazebo. Mi solución en ese momento fue coger otro portátil que tenía en casa, instalarle todo lo necesario y volver a probar. Para ello tuve que aprender como conectar con otro ordenador ya que antes era todo en local. 

## Conexión con ordenador externo

El otro ordenador era un MacBook Pro de 2019 en el cual instalé VMWare Fusion y en ella un Ubuntu 20.04. El Ubuntu tenía todo lo requerido: 
- [Ros2 Foxy](https://docs.ros.org/en/foxy/Installation/Ubuntu-Install-Debians.html)
- El paquete ros-foxy-gazebo-ros-pkgs
- Un workspace con su /src dentro del cual estarían:
  - [ROS-TCP-Endpoint: rama main-ros2](https://github.com/Unity-Technologies/ROS-TCP-Endpoint) [cuando lo clonas estarás en main, asegúrate de hacer git checkout main-ros2]
  - [Robotics-demo y Robotics-msgs](https://github.com/Unity-Technologies/Unity-Robotics-Hub/tree/main/tutorials/ros_unity_integration/ros2_packages) [Para bajarlos copiar la url de cada uno y bajarlos con [DownGit](https://yehonal.github.io/DownGit/#/home)].  En realidad estos paquetes no son necesarios como tal para el funcionamiento del proyecto, es solo para tener los ejemplos de ROS en Unity.
  - Este repositorio

En la raíz del workspace se hace: `colcon build --symlink-install`
Hay que editar el fichero .bashrc tal que quede algo así:  
![](https://github.com/patricia241/TFG/blob/main/wiki_images/bashrc.png?raw=true)

Se cambia el adaptador de red de la máquina virtual:  
![](https://github.com/patricia241/TFG/blob/main/wiki_images/ezgif-4-a204aff85b.gif?raw=true) 

Se consulta la ip en la máquina virtual:  
![](https://github.com/patricia241/TFG/blob/main/wiki_images/ip-address.png?raw=true)  

Exportamos la variable de entorno IGN_IP con nuestra IP como valor (para más información sobre esta variable ver este [enlace](https://gazebosim.org/api/transport/9.0/envvars.html)).
![](https://github.com/patricia241/TFG/blob/main/wiki_images/gazebo_launch.png?raw=true)  

Lanzamos el ROS-TCP-Endpoint indicando nuestra IP:  
![](https://github.com/patricia241/TFG/blob/main/wiki_images/ros_tcp_endpoint.png?raw=true)  

En el ordenador con Unity simplemente tenemos que cambiar la IP a la que nos queremos conectar, tanto en Robotics->ROS-Settings (ROS IP Address) como en el GameObject RosConnection  (ROS IP Address).

![](https://github.com/patricia241/TFG/blob/main/wiki_images/unity_setup.png?raw=true)

Al final, en este test también pasaba lo mismo que en local, el ordenador que estaba recibiendo los mensajes de Pose acababa inutilizable. Pensé que sería porque no estaba controlando la frecuencia a la que estos se mandaban y por ello el ordenador receptor acababa inutilizable. Cambié el script **JoystickInteraction.cs** para que los mensajes se mandaran con cierta frecuencia, el resultado siguió siendo el mismo.

## Nuevo ROS2 para Unity
Estuve investigando nuevos proyectos para tener ROS2 en Unity ya que el problema anterior se debía a un leak mío en el código del suscriptor de la imagen aparte de la gran cantidad de memoria que usaba el propio **ros2_tcp_connector**. Encontré el siguiente proyecto [RobotecAI/ros2_for_unity](https://github.com/RobotecAI/ros2-for-unity), un proyecto mucho más actualizado que permite realizar esto en ROS2 Humble, Ubuntu 22.04 y que promete mayor rendimiento.  
Creé un nuevo proyecto 3D en Unity y seguí los pasos de instalación del proyecto **ros2_for_unity**. Cambié mis scripts para usar la nueva API de ROS2 para Unity y arreglé mis leaks de memoria.  
Como este nuevo método de comunicación está soportado ROS2 Humble no tenía sentido seguir usando foxy ni Ubuntu 20.04, así que para que todo el proyecto esté actualizado lo he portado todo a estos sistemas. Por tanto es necesario:  
- Ros2 Humble en máquina virtual con Gazebo y Ubuntu 22.04 como sistema operativo.
- Ros2 Humble en Windows 10
- Unity 2021.3.16f1 en Windows 10 
- ros2-for-unity compilado para Ros2 Humble en Windows 10

# Reto 9: Desarrollo de interfaz Unity más inmersiva

Tras mucha investigación conseguí ver la imagen del Canvas en las Oculus sin ver la escena de Unity pero causaba mareos, el cómo conseguí esto fue con el Asset Oculus Integration y añadiendo un objeto OVRCameraRig, haciendo dos canvas y mostrando la misma imagen en ambos, luego asigné a cada canvas la cámara correspondiente (ojo izquierdo y ojo derecho). Para evitar el mareo decidí mostrar un PointCloud en Unity, ya que a pesar de intentar entender el funcionamiento de los plugins que permiten renderizar una imagen en las Oculus no llegué a tener una aproximación mejor.  
![](https://github.com/patricia241/TFG/blob/main/wiki_images/VR_display.png?raw=true)  
Esta imagen muestra el proceso que se sigue para renderizar una imagen en las Oculus.  

Para cambiar de publicar una imagen a un PointCloud2, tuve que investigar que plugin usar en mi modelo de Gazebo, además para que se pudiera ver en rviz2 tuve que añadir que se publicasen los frames de base_link y odom, ya que al no tener las transformadas rviz tiraba los mensajes, el mensaje era el siguiente:   
`discarding message because the queue is full`  
Gracias a esta respuesta de [StackOverflow](https://stackoverflow.com/questions/73487727/no-map-received-slam-toolbox) conseguí saber a qué se debía. 
![](https://github.com/patricia241/TFG/blob/main/wiki_images/camera_model.gif?raw=true) 
En este gif se puede ver la parte del sdf del modelo de mi cámara dónde añado los plugins necesarios para publicar un PointCloud y las tf de odom y base_link. Fue un trabajo duro de investigación debido a que en ROS1 existía un plugin expecífico para hacer una cámara de profundidad pero en ROS2 no es así. Al igual que saber como usar el plugin de libgazebo_ros_diff_drive para que me publicara las tfs que necesitaba en un modelo que no tiene joints, los cuales tuve que añadir para que esto funcionara. Los links que más me ayudaron en esta parte fueron:
- [turtlebot3_waffle/model.sdf](https://github.com/mlherd/ros2_turtlebot3_waffle_intel_realsense/blob/master/turtlebot3_waffle/model.sdf)
- [Setting Up Odometry](https://navigation.ros.org/setup_guides/odom/setup_odom.html)  

El link que más me confundió hasta que averigué que eso solo era en ROS1 fue el de la propia página de [Gazebo](https://classic.gazebosim.org/tutorials?tut=ros_gzplugins#AddingaSensorPlugin) y [gazebo_ros_pkgs](https://github.com/ros-simulation/gazebo_ros_pkgs/blob/foxy/SENSORS.md).  

Una vez hecho la parte del modelo de la cámara toca visualizar el PointCloud en Unity. Tocaba investigar cómo se podía hacer esto. Primero, me creé un nuevo script **PointCloudSubscriber.cs**, este script contiene un suscriptor al topic del PointCloud, guardo datos que necesitaré e inicializo un array de Vector3 que contendrá las posiciones de cada punto y un array de Color que contendrá el color RGB de cada punto, estos arrays tendrán de longitud el número de puntos del PointCloud. En Unity es muy importante el dónde inicializas las variables y cómo, si se hace mal el Editor crashea. Por eso, inicializo estos arrays con la información del primer mensaje que me llega y solo una vez.  
El cómo lo visualizo en Unity es creando una malla o Mesh y rellenándolo con los datos que he separado en posiciones (Vector3[]) y color (Color[]). Los ejes de referencia que tomará Unity para dibujar la malla será un objeto de tipo Transform que se le pasará al script. El vector de posiciones rellenará el campo vertices de la malla y el vector de colores el campo colors, la topología de la malla será de puntos.
## Problemas que he ido resolviendo
- La información de las posiciones las tengo en el mensaje con bytes y necesito floats. La solución, usar BitConverter.ToSingle() al cual le pasas el array de bytes (campo data del mensaje) y el offset de comienzo a partir del cual cogerá 4 bytes y los convertirá a float.
- El tipo Color acepta colores RGB que van de 0 a 1. Los colores del mensaje van de 0 a 255. La solución es dividir entre 255 cada canal de color y tener mucho cuidado con los tipos (asegurarse de que el resultado es un float).  
- El PointCloud salía invertido en X en Unity. La solución es multiplicar por -1 las componentes X antes de guardarlo en el array de posiciones.
 
[![Watch the video](https://github.com/patricia241/TFG/blob/main/wiki_images/pcl-unity.png?raw=true)](https://youtu.be/2wA4Wl_aWys)  
En este vídeo se muestra el avance hasta este momento y cómo ya se ha portado todo a ros2-for-unity, ros2 Humble y Ubuntu 22.04.

# Reto 10: Mejorar Camera Plugin para que se mueva en sus ejes

Este reto consiste en que si por el topic **/camera_position** le llega (1, 0, 0) avance 1 metro en el eje x de la cámara, sin tener por qué estar la misma con la misma orientación de los ejes del mundo o lo que es lo mismo Quaternion(0, 0, 0, 1). Para ello, a todos se nos viene a la mente hacer un cambio de base, ya que la posición que le mandamos es en coordenadas locales a la cámara y para poder setearlo hay que pasarlo a coordenadas del mundo (globales).  
He comenzado experimentando con Gazebo mandándole a través del topic diferentes orientaciones, para comprobar si esas rotaciones que hace Gazebo son intrínsecas o extrínsecas.  

[EXPLICAR AMBOS TIPOS DE ROTACIÓN]  

Finalmente, el resultado fue que las rotaciones eran extrínsecas. Tras este experimento tocaba sacar la matriz de cambio de base, para ello me he basado en la explicación de esta [url](https://www.geogebra.org/m/z5d7n5n4#material/sc58va4n). Cómo se puede ver en esta página la matriz de cambio de base coincide con las coordenadas locales de los extremos de los vectores que definen el sistema de coordenadas (de la cámara en mi caso).  Para obtener los extremos de cada vector que definirá el sistema de referencias he tomado 3 puntos: 
- A = (1, 0, 0)
- B = (0, 1, 0)
- C = (0, 0, 1)

O también llamada base canónica. A cada uno de estos puntos le he aplicado la matriz de rotación extrínseca (Rot = Rot_z * Rot_y * Rot_x) y lo he trasladado a las coordenadas actuales de la cámara, o lo que es lo mismo, el origen del sistema de referencias de mi objeto. Con esto, obtengo los 3 extremos de mi sistema de referencias local y ya puedo construir mi matriz de cambio de base.  

[![Watch the video](https://github.com/patricia241/TFG/blob/main/wiki_images/video_sistema_ref.png?raw=true)](https://youtu.be/zQ0mQvm4HnQ)  

Por si sirve de ayuda he dejado el la carpeta /GeogebraFiles el archivo de Geogebra que se ve en el vídeo.

El siguiente paso será simplemente multiplicar el punto que obtengo del mensaje por la matriz calculada.