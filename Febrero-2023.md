# Visualizar la imagen de la cámara creada en Unity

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

# Cambiar la posición de la cámara de Gazebo en función de lo publicado en un topic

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