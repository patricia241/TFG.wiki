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