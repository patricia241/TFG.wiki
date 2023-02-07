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

Para ello hice mi propio plugin al cual llamé **CameraPlugin**, como era la primera vez que realizaba un plugin, en este caso un ModelPlugin me documenté y fijé de varios ejemplos, aquí dejo los enlaces:  
- [Tello Robot (plugin)](https://github.com/TIERS/tello-ros2-gazebo/tree/master/tello_ros/tello_gazebo/src)  
- [Gazebo Link Class Reference](https://osrf-distributions.s3.amazonaws.com/gazebo/api/dev/classgazebo_1_1physics_1_1Link.html#a4328b63aebe97e678e12effa1101cd77)  
- [Ignition Math Library](https://osrf-distributions.s3.amazonaws.com/ign-math/api/1.0.0/classignition_1_1math_1_1Vector3.html)  
- [Gazebo Tutorial: Model Plugin](https://classic.gazebosim.org/tutorials?tut=plugins_model&cat=write_plugin)

