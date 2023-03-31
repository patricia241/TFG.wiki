# Reto 11: Que la cámara de Gazebo se mueva en función de la posición del Headset

Esto pensé que iba a ser tan fácil como tomar la característica devicePosition, parecido a lo que hice para el joystick y directamente setear esos valores a la cámara del Gazebo, pero no ha sido así. Si vamos a la API de [UnityEngine.XR](https://docs.unity3d.com/ScriptReference/XR.CommonUsages.html) y vemos la información respecto a lo que devuelve devicePosition es bastante excasa, básicamente te dice que devuelve la posición del dispositivo, pero mi pregunta era ¿respecto a que sistema de referencias?, en ningún sitio he obtenido respuesta a esta pregunta, lo que me llevó a la experimentación. Debido a las posiciones tan pequeñas empecé a suponer si serían coordenadas locales pero la z también era muy pequeña aunque me levantase, lo que me llevó a la siguiente [página](https://docs.unity3d.com/2018.3/Documentation/ScriptReference/XR.TrackingOriginMode.html) y pensé: "Parece que lo hace respecto a la posición inicial del dispositivo, pero eso varía y realmente no tengo información de dónde ni cómo comienza". He visto que hay prefabs en los que la cámara de Unity se mueve en función de la posición del Headset así que en principio voy a seguir averiguando cómo lo hacen.  
Tras una semana de investigación he decidido añadir un nuevo objeto a la escena llamado XROrigin, esto se añade pulsando botón derecho del ratón en Hierarchy, XR->XROrigin. Este objeto añade una cámara la cuál toma como referencia, para evitar que la cámara Unity se mueva con el headset desactivo Tracked Pose Driver. Este objeto se usa para convertir las coordenadas que nos da el dispositivo a coordenadas de Unity, para saber más sobre este objeto leer esta [url](https://docs.unity3d.com/Packages/com.unity.xr.arfoundation@5.1/manual/features/device-tracking.html). Ahora ya tengo un sistema de referencias del cuál guiarme, la forma más sencilla de mandar a mi cámara de Gazebo las coordenada correctas es añadiendo el script Tracked Pose Driver al objeto donde tengo mi script de HeadsetPublisher y desde mi script obtener la coordenada actual mi objeto.  
Los cambios principales en mi escena de Unity se pueden ver en las siguientes imagenes:
![XROrigin sin trackeo](https://github.com/patricia241/TFG/blob/main/wiki_images/xrorigin_scene1.png?raw=true)  
![HeadsetPub con trackeo](https://github.com/patricia241/TFG/blob/main/wiki_images/xrorigin_scene2.png?raw=true)  

En la siguiente imagen muestro cómo relleno el mensaje ROS que recibirá el plugin de Gazebo:  
![](https://github.com/patricia241/TFG/blob/main/wiki_images/fill_headset_pose_msg.png?raw=true)  

Se puede ver cómo accedo a la posición del Game Object en el que está este script con ´transform.transform.position´. Alguien podría preguntarse por qué a la x del mensaje no le seteo la x de Unity, ni a la y ni a la z, pues es tan sencillo cómo que los sistemas de referencias son diferentes.  

![](https://github.com/patricia241/TFG/blob/main/wiki_images/sr_unity_gazebo.png?raw=true)  

Las orientaciones las cojo directamente del headset por lo que los cambios de ejes y sentidos los he puesto según he ido probando.

# Reto 12: Hacer un menu para seleccionar entre el modo inmersivo en Gazebo y el de teleoperación

El modo inmersivo en Gazebo sigue en desarrollo de mejora pero por el momento para aprender más sobre Unity y el desarrollo de videojuegos me he propuesto el reto de hacer un menu en el que se pueda seleccionar entre el modo inmersivo (escena 1) y el futuro escenario de teleoperación (escena 2). El escenario menu contará de un panel con dos posibles botones que nos llevarán a un escenario u otro. Para aprender más sobre este mundo, pretendo hacer un modelo de un robot en blender con animación para introducirlo en mi menú y que salude.  
Para la primera aproximación lo que he hecho es crear dos escenas más (MainMenu y TeleoperationInterface), para crearlas entro en la carpeta Assets/Scenes, click derecho Create->Scene.

![](https://github.com/patricia241/TFG/blob/main/wiki_images/new_scene.png?raw=true)

Para cambiar el fondo de la escena:

![](https://github.com/patricia241/TFG/blob/main/wiki_images/change_backgorund_scene1.png?raw=true)  
![](https://github.com/patricia241/TFG/blob/main/wiki_images/change_backgorund_scene2.png?raw=true)  

Dentro de la nueva escena **MainMenu** añado varios objetos con Hierarchy y botón derecho: XR->XROrigin(Action Based), XR->UICanvas. Dentro de XROrigin añado dos Ray Interactor (derecho e izquierdo). Dentro del objeto UICanvas incluyo un Panel, texto y dos botones. 

[![Watch the video](https://github.com/patricia241/TFG/blob/main/wiki_images/tutorial_menu.png?raw=true)](https://youtu.be/25Z-_zo5AeE) 

El resultado ha sido:

[![Watch the video](https://github.com/patricia241/TFG/blob/main/wiki_images/menu1_demo_video.png?raw=true)](https://youtu.be/yTC2L08b254)  

## Mejorando el apartado visual del menú
Para comenzar a personalizar el menú he cambiado el fondo de la escena, para ello he creado una carpeta Material en Assets (botón derecho -> Create -> Folder) y dentro he creado un nuevo material (botón derecho -> Create -> Material), el shader usado para este material es Unlit/Texture y en el apartado Texture suelto mi imagen.

![](https://github.com/patricia241/TFG/blob/main/wiki_images/set_backgroud_material.png?raw=true)

Este fondo ha sido generado en base a un prompt por una IA y no tiene copyright.

Para establecer el nuevo fondo Window -> Rendering -> Lightning -> Environment y soltar el material en Skybox Material.  
Posteriormente, he hecho un suelo. En la ventana Hierarchy, botón derecho -> 3D Object -> Plane, lo escalo con la herramienta correspondiente. Luego, creo un nuevo material siguiendo los pasos anteriores con el shader UniversalRenderPipeline/Lit y seteo el color negro. Este shader no viene, hay que instalar en Window -> Package Manager el paquete Universal RP, esto ha sido necesario para hacer el efecto de luces neon que explicaré más adelante.  

Los botones ahora tienen un tipo de letra diferente, más acorde con el concepto futurista que se desea trasmitir. Están rodeados por un neón para resaltar la opción seleccionada, que se ilumina más al apuntarla.  
¿Cómo lo hice?  
Me descargué dos tipografías diferentes de esta [web](https://www.dafont.com/es/). Arrastro el fichero descargado (.otf) en una nueva carpeta llamada "Fonts" dentro de Assets. Una vez que tenemos esto, pulsamos botón derecho en la tipografía que acabamos de arrastrar. 

El siguiente paso:  
![](https://github.com/patricia241/TFG/blob/8d837459ffea19f3b76f9a535fefcee9f36b7ef3/wiki_images/creating_new_typografy.png)  
Ahora, vemos que han aparecido tipográfias de Text Mesh Pro (en azul). Si no aparece la opción, puede que no tenga instalado Text Mesh Pro.  

Los botones son trasparentes (alpha = 0). Así tengo configurado el texto de los botones:  
  
![](https://github.com/patricia241/TFG/blob/26ca2cb9bc95f3bf4147862546fb59272b1a262b/wiki_images/button_text_settings.png)  

En cuanto al neón, está compuesto por 2 cubos de muy poco grosor y los he metido dentro del canvas. Para hacer el efecto neón me he descargado "URP" desde el gestor de paquetes de Unity.  

Ahora necesitamos cambiar la forma en la que se renderiza la escena para poder hacer que un material emita luz.  
![](https://github.com/patricia241/TFG/blob/058fb7ca78076dc8f604cd6a2bcd8c7e638057ca/wiki_images/global_volume.png)  
Para cambiar la intensidad de dicha luz, hay que añadir un componente "Bloom" al objeto de Global Volume. Para hacer este efecto me he basado en estos dos tutoriales de youtube:
- [Make 3D Glow/Neon Effect](https://www.youtube.com/watch?v=V9wUDi-FmaA&ab_channel=AnupPrasad)
- [Cómo hacer luces neon en Unity 3D](https://www.youtube.com/watch?v=VowZTlXh2tM&ab_channel=Rhomita)

Como bien explican en los tutoriales, el siguiente paso fue crear un nuevo material con Shader Universal Render Pipeline/Lit y activar la emission, además para que solo emitan luz neon los bordes del cubo y no todo él añado una imagen en blanco y negro como mapa de emission, la parte blanca es la que tomará el color neon, con este mapa se pueden conseguir diferentes efectos, en mi caso elegí bordes redondeados.  

![](https://github.com/patricia241/TFG/blob/main/wiki_images/neon_material.png?raw=true)

El emission map usado lo creé en Paint:

![Emission map](https://github.com/patricia241/TFG/blob/main/wiki_images/neon_redondeado.png?raw=true)

Esta imagen se puede encontrar en este repo en la carpeta wiki_images, con nombre **neon_redondeado**.  

### Subir la intensidad de la luz neon del cubo que envuelve el botón señalado  

Para este paso creé un nuevo script "ChangeIntensity.cs":  
```c#
using UnityEngine;
using UnityEngine.EventSystems;

public class ChangeIntensity : MonoBehaviour
{
    public float newEmissionIntensity;
    private Material myMaterial;
    private Color initColor;

    void Start()
    {
        myMaterial = GetComponent<Renderer>().material;
        initColor = myMaterial.GetColor("_EmissionColor");
    }

    public void ChangeEmissionIntensity()
    {
        Color finalColor = initColor * Mathf.LinearToGammaSpace(newEmissionIntensity);
        myMaterial.SetColor("_EmissionColor", finalColor);

        Debug.Log("Cambiando Intensidad a " + finalColor);
    }

    public void ResetEmissionIntensity()
    {
        myMaterial.SetColor("_EmissionColor", initColor);
        Debug.Log("Reseteando Intensidad a " + initColor);
    }
}
```

Este script toma el material del GameObject al que se añade como componente y se guarda el color inicial de emission en la función start que tan solo se ejcuta una vez. Luego, contiene dos funciones:
- ChangeEmissionIntensity() se encarga de aumentar la intensidad del emission color en función del parámetro newEmissionIntensity seteado por el desarrollador.  
- ResetEmissionIntensity() toma el valor inicial de emission color y lo setea. Esto permitirá que cuando el rayo esté sobre el botón se aumente la intensidad y cuando deje de estarlo vuelva a setear su intensidad inicial.  

Por tanto, añado como componente a cada cubo este script y seteo intensidad 10, ya que de primeras en el material ya tenía intensidad 9.1. Luego, añadiré el componente EventTrigger a cada botón para llamar a una función u otra de un cubo u otro en función de si estoy sobre el botón o no.

![](https://github.com/patricia241/TFG/blob/main/wiki_images/add_change_intensity_script2cubes.png?raw=true)  

![](https://github.com/patricia241/TFG/blob/main/wiki_images/eventrigger_setting.png?raw=true)  

### Añadiendo logos 3D identificadores de cada modo  

He creado en Fusion360 dos modelos 3D que representan el modo inmersivo (Logo de Gazebo con unas gafas VR dentro) y el modo de teleoperación (Joystick). Los he exprtado en formato **.fbx** que es el aceptado por Unity, los arrastro a la carpeta Assets de Unity y tan solo con arrastrarlo al mundo o a la ventana Hierarchy ya soy capaz de ver mi modelo. Lo oriento debidamente y hago un nuevo script para que roten.  

**RotateObject.cs**
```c#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class RotateObject : MonoBehaviour
{
    // Update is called once per frame
    void Update()
    {
        transform.Rotate(new Vector3(0f, 30f, 0f) * Time.deltaTime, Space.World); 
    }
}

```

Este código simplemente rota el objeto 30 grados en el eje y respecto el mundo al que se le añade como componente, multiplico por Time.deltaTime para que la velocidad de giro sea la misma ya se ejecute en un ordenador u otro. Por tanto, añado este script como componente a ambos objetos 3D.  

## Resultado Final del Menu  

[![!VIDEO](https://github.com/patricia241/TFG/blob/main/wiki_images/video_final_menu.png?raw=true)](https://youtube.com/shorts/3Di61FkB730?feature=share) 

# Reto 12: Mejorar el modo inmersivo  

Para mejorar este modo he decidido intentar cambiar la malla de puntos, detrás de la cuál se puede ver el mundo y baja bastante la sensación de inmersividad, además me gustaría optimizar la nube de puntos que envío por ROS2 para que no tenga tanto lag y las actualizaciones al moverme sean en tiempo real.  

## Pasar de Point Mesh a Triangle Mesh en Unity  

Las mallas en Unity se componen principalmente de vertices, triangles/indices y colors.  
* vertices: son las posiciones de los puntos que componen la malla, es un array de Vector3.  
* triangles: son los indices que le van a indicar los vertices que tiene que unir y el orden. En el caso de las mallas de triángulos la unión se debe hacer en sentido horario.  
* colors: es un array de tipo **Color** que indica el color de cada vertice.  

![](https://github.com/patricia241/TFG/blob/main/wiki_images/triangle-mesh-explain.gif?raw=true)

También es importante tener conocimiento de los componentes necesarios para visualizar una malla/Mesh en Unity:  
* Mesh Filter: toma un Mesh como parámetro, guarda la forma (form) de cómo se va a mostrar en la escena.
* Mesh Renderer: toma la geometría descrita por Mesh Filter y la renderiza en la posición descrita por el componente Transform (TF) del objeto.  

En primer lugar para tener una primera toma de contacto con las mallas de triángulos he decidido hacer un script sencillo que me dibuje un cuadrado de un color a partir de dos triángulos. El script es el siguiente:  
### TriangleMesh.cs
```c#
using UnityEngine;

public class TriangleMesh : MonoBehaviour
{
    void Start()
    {
        Vector3[] vertices = new Vector3[4];
        Color[] colors = new Color[4];
        int[] triangles = new int[6];

        vertices[0] = new Vector3(0, 1, 0);
        vertices[1] = new Vector3(1, 1, 0);
        vertices[2] = new Vector3(0, 0, 0);
        vertices[3] = new Vector3(1, 0, 0);

        colors[0] = Color.red;
        colors[1] = Color.red;
        colors[2] = Color.red;
        colors[3] = Color.blue;

        triangles[0] = 0;
        triangles[1] = 1;
        triangles[2] = 2;
        triangles[3] = 2;
        triangles[4] = 1;
        triangles[5] = 3;

        Mesh  mesh = new Mesh();

        mesh.vertices = vertices;
        mesh.colors = colors;
        mesh.triangles = triangles; 

        GameObject gameObject = new GameObject("Mesh", typeof(MeshFilter), typeof(MeshRenderer));
        gameObject.transform.localScale = new Vector3(30, 30, 1);

        gameObject.GetComponent<MeshFilter>().mesh = mesh;
        gameObject.GetComponent<MeshRenderer>().material = new Material(Shader.Find("Custom/VertexColorBlend"));
    }
}
```  

El Shader que he aplicado también lo he creado yo, se trata de un shader de vértices que utiliza la estructura appdata para definir los datos de entrada del vértice, que incluyen la posición del vértice y su color. La estructura v2f se utiliza para definir los datos de salida del vértice, que incluyen la posición del vértice transformada y el color del vértice.

En la función vert, se transforma la posición del vértice a través de la matriz de transformación de objeto a clip y se guarda el color del vértice en la estructura de salida.

En la función frag, se multiplica el color del vértice por 0.5 antes de devolver el color final. Esto hace que se mezclen los colores de los vértices, para cambiar la mezcla habría que jugar con la constante por la que multiplico.  

### Custom/VertexColorBlend.shader  
```c#
Shader "Custom/VertexColorBlend" {
    SubShader{
        Tags { "Queue" = "Transparent" "RenderType" = "Transparent" }
        Pass {
            CGPROGRAM
            #pragma vertex vert
            #pragma fragment frag
            #include "UnityCG.cginc"

            struct appdata {
                float4 vertex : POSITION;
                float4 color : COLOR;
            };

            struct v2f {
                float4 pos : SV_POSITION;
                float4 color : COLOR;
            };

            v2f vert(appdata v) {
                v2f o;
                o.pos = UnityObjectToClipPos(v.vertex);
                o.color = v.color;
                return o;
            }

            fixed4 frag(v2f i) : SV_Target {
                return i.color * 0.5; // multiplicar el color del vértice por 0.5 para la mezcla
            }
            ENDCG
        }
    }
}
```  

El resultado obtenido fue el siguiente:  

![](https://github.com/patricia241/TFG/blob/main/wiki_images/triangle_mesh_prueba1.png?raw=true)  

Hasta ahora el principal problema que encuentro es, ¿Cómo encuentro el orden de los triangles para unir correctamente los vértices? El actual PointCloud que publico es de una cámara **intel_realsense_r200**, la cuál ni si quiera sé si me está dando los puntos en orden. Por tanto, he probado a pintar los primeros puntos en rojo para ver si estaba ordenado, efectivamente lo estaba. He hecho una prueba de crear una malla de triangulos a partir de unos puntos cualquiera para ver si era capaz de dibujar una malla de esas características, el script creado se llama **MeshCreator.cs** y se encuentra en la carpeta UnityScripts de este repositorio. El resultado fue el siguiente:  

![](https://github.com/patricia241/TFG/blob/main/wiki_images/triangle-mesh-prueba.gif?raw=true)

Esta idea fue abandonada en este momento ya que el resultado que obtendría de esta manera sería el de una sábana sobre objetos y no es el efecto que deseamos, la intención era dar la sensación de estar dentro de Gazebo pero llegados a este punto hemos visto que de este modo no llegaríamos al objetivo y le vamos a dar una vuelta de tuerca.  

Voy a duplicar el mundo de Gazebo en Unity, es decir mi simulador real será Unity pero publicará la posición del headset y toda la información necesaria para que quien quiera trabajar con Gazebo pueda hacerlo y luego pueda cargarlo todo en Unity y verlo en VR. Para ello, el primer paso encontrar un importador de urdf para que el usuario pueda importar su robot fácilmente, tal y como lo haría en Gazebo y luego un importador de .world o diseñar una manera de poder importar en Unity el mismo mundo que tenemos en Gazebo de manera sencilla.

# Reto 13: Buscar y añadir un paquete que permita importar URDF en Unity  

En primer lugar, me he instalado el paquete [URDF-Importer](https://github.com/Unity-Technologies/URDF-Importer) en Unity siuiendo los pasos indicados en su README.md.  
Después, he cogido el repositorio del robot [TiaGo](https://github.com/pal-robotics/tiago_robot) y me he descargado la carpeta tiago_description en Assets/URDF. Seguidamente, dentro de tiago_description/robots tenemos el modelo del robot, pero es un .urdf.xacro, para poder usar el paquete de Unity primero hay que pasar de xacro a urdf.  
Me he instalado el paquete xacro en Windows, cómo lo he hecho:  
1. En C:\dev he creado una carpeta ws\src y dentro me he clonado [xacro_pkg](https://github.com/ros/xacro/tree/ros2/).  
2. Asegurarse que el paquete xacro está en la rama ros2, de lo contrario, acceder a la carpeta xacro y hacer `git checkout ros2`.
3. El siguiente paso es compilar, para ello, es necesario abrir una PowerShell de Visual Studio con permisos de administrador:  
    * Escribir `C:\dev\ros2_humble\setup.ps1` que es la ruta donde tengo instalado ros2 humble, setup.ps1 activa el entorno ros2.  
    * `cd C:\dev\ws` y ejecutar seguidamente `colcon build --symlink-install`.  
    * Tras la compilación se debe haber generado un ´setup.ps1´ en la carpeta ´C:\dev\ws\install´. Para usar este paquete con ros2 será necesario ejecutar ´C:\dev\ws\install\setup.ps1´.  

Para pasar de ´.xacro´ a ´.urdf´ ejecutar: `ros2 run xacro xacro PATH_XACRO > PATH_URDF_DESTINO`, en mi caso me da el siguiente error:  

![](https://github.com/patricia241/TFG/blob/main/wiki_images/error_xacro.png?raw=true)  

He descubierto que en Windows ros2 busca los paquetes Python en las rutas especificadas en la variable de entorno PYTHONPATH, para consultar el contenido de esta variable:  
1. Abrir una terminal CMD.
2. Ejecutar `C:\dev\ros2_humble\setup.bat`
3. `echo %PYTHONPATH%` 

En mi caso, dicha variable contenía ´C:\ci\ws\install\lib\python3.8\dist-packages;c:\dev\ros2_humble\Lib\site-packages´, la primera ruta no existe en mi sistema, así que la solución que encontré fue coger el paquete yaml instalado con pip en ´C:\Python38\Lib\site-packages´ y moverlo a ´C:\dev\ros2_humble\Lib\site-packages´. De esta manera, al ejecutar el comando `ros2 run xacro xacro C:\Users\patyc\GazeboNavigator_v2\Assets\URDF\tiago_description\robots\tiago.urdf.xacro > C:\Users\patyc\GazeboNavigator_v2\Assets\URDF\tiago.urdf` dejaba de dar el error anterior, pero ahora me daba el error:  

package not found: "package 'tiago_description_calibration' not found, searching: ['C:\\\\dev\\\\ws\\\\install\\\\xacro', 'C:\\\\dev\\\\ros2_humble', 'c:\\\\dev\\\\ros2_humble']"´  

Esto puede ser debido a que cuando me descargué solo la carpeta tiago_decription no fuera la de la rama ros2, así que, me he clonado el repositorio 
[TiaGo](https://github.com/pal-robotics/tiago_robot) y he seguido los siguientes pasos:  
1. `cd C:\dev\ws\src` 
2. `git clone https://github.com/pal-robotics/tiago_robot`  
3. `cd tiago_robot`  
4. `git checkout humble-devel`  
5. `cd ..\..`  
6. `colcon build --symlink-install`  

Siempre que se compile un paquete de ros2 en Windows hacerlo en una Terminal de VisualStudio y con permisos de administrador.  
Tras varios errores al ejecutar `ros2 run xacro xacro C:\dev\ws\src\tiago_robot\tiago_description\robots\tiago.urdf.xacro > C:\Users\patyc\GazeboNavigator_v2\Assets\URDF\tiago.urdf` por dependencias de otros paquetes de pal_robotics, he seguido los pasos anteriores para los siguientes paquetes:  
* [pmb2_robot](https://github.com/pal-robotics/pmb2_robot/tree/humble-devel)  
* [hey5_description](https://github.com/pal-robotics/hey5_description)  

En una nueva terminal de Visual Studio he ejecutado:  
1. `C:\dev\ros2_humble\setup.ps1`
2. `C:\dev\ws\install\setup.ps1`  
3. `ros2 run xacro xacro C:\dev\ws\src\tiago_robot\tiago_description\robots\tiago.urdf.xacro > C:\Users\patyc\GazeboNavigator_v2\Assets\URDF\tiago.urdf`  

Con esto, ya he conseguido tener mi tiago.urdf en mi proyecto de Unity. Para que Unity pueda encontrar todas las mallas necesarias, hay que copiar todas las carpetas ***_description** en Assets\URDF de Unity. Luego, click derecho sobre el tiago.urdf y sigo los siguientes pasos:  

![](https://github.com/patricia241/TFG/blob/main/wiki_images/urdf-import_Unity.png?raw=true)  

![](https://github.com/patricia241/TFG/blob/main/wiki_images/urdf-import_Unity2.png?raw=true)  

Veremos como se crean en la carpeta URDF dos nuevas carpetas, meshes y Materials. En el caso de TiaGo salta un error del URDF-Importer en referencia a que tiene más de 64 articulaciones, pero aún así se carga sin problema, de momento voy a omitir dicho error.  

![](https://github.com/patricia241/TFG/blob/main/wiki_images/tiago_on_unity.gif?raw=true)  

El error que había dicho que iba a omitir, no se puede omitir ya que no deja ejecutar, la solución podría ser o importar el robot por un lado y el brazo por otro y que sean 2 objetos Unity distintos y luego establecer la relación, o lo que hice que fue coger el .xacro del robot y poner que lo cargara sin brazos ya que no lo necesito. Con esto se solucionó este error.  
Otro error que me surgió, es al darle al play un out of bounds de un array del script Controller.cs del paquete URDF-Importer, para solucionarlo cambié la forma de importarlo en Mesh Decomposer de VHACD a Unity.  
Ahora tengo otro problema más, al darle al play el robot cae. Esto lo he arreglado añadiendo un GameObject Plane que actúa como suelo, ya que mi robot se caía por causa de la gravedad y no había nada que lo detuviera.

# Reto 14: Mover por topics el robot importado en Unity  

Basándome en la pag.26 del TFG [Interfaz Inmersiva de realidad virtual para teleoperación](https://rua.ua.es/dspace/bitstream/10045/116749/1/Interfaz_inmersiva_de_realidad_virtual_para_la_teleope_Tovar_Martinez_Manuel.pdf), me he puesto a indagar en el proyecto [ROS#](https://github.com/siemens/ros-sharp), el cuál es bastante antiguo y no soporta ROS2, pero tiene unos scripts que sustituyen a lo que serían los plugin de Gazebo. Dentro del proyecto ROS# en el siguiente [path](https://github.com/siemens/ros-sharp/tree/master/com.siemens.ros-sharp/Assets/RosSharp/Scripts/RosBridgeClient/RosCommuncation) se encuentran dichos scripts, mi intención es seguir usando el proyecto ros-for-unity para la parte de ros, por lo que voy a coger los scripts necesarios de ROS# y los voy a reescribir para que funcionen con ros-for-unity.  
Tras muchos días de entender código de otros proyectos como [ROS#](https://github.com/siemens/ros-sharp), [ZeroSimROSUnity](https://github.com/fsstudio-team/ZeroSimROSUnity) y [Unity Robotics Hub](https://github.com/Unity-Technologies/Unity-Robotics-Hub) entre los principales. Intenté implementar mi propio plugin en Unity sin éxito, subiré los scripts fallidos dentro de UnityScripts/ScriptsFallidos.  
Algunas personas dirán, "Por qué se pone a reinventar la rueda si ya hay proyectos que han hecho lo que quiere", pues bien los proyectos que he encontrado tienen los siguientes problemas:  
- ROS#: Solo funciona para ROS1, ahora mismo no hay nadie manteniendo este código ni actualizándolo
- Unity Robotics Hub: No explica con claridad cómo implementar tus propios controladores, la parte de ROS es una conexión TCP con una API mucho menos intuitiva que la de ros2-for-unity que es igual que el ROS2 auténtico. Poca documentación sobre el soporte a ROS2 y sobre qué distros.  
- ZeroSimROSUnity: No funciona con el actual editor de Unity. 

Finalmente, he conseguido este reto gracias al [video](https://www.youtube.com/watch?v=QbLOtGbX1ro&ab_channel=hrithikverma) que me ha hecho descubrir el [AGVController](https://github.com/Unity-Technologies/Robotics-Nav2-SLAM-Example/blob/main/Nav2SLAMExampleProject/Assets/Scripts/AGVController.cs) del proyecto Robotics-Nav2-SLAM-Example. Lo que he hecho es copiarme dicho script y adaptarlo al ros para Unity que yo uso. Además, me dio un error de que el autor original obtenía el tiempo en el callback, cosa que Unity no permite, he borrado esa parte porque no me parecía muy importante.

[![!VIDEO](https://github.com/patricia241/TFG/blob/main/wiki_images/diff_drive_video.png?raw=true)](https://youtu.be/RXvf83JJhfk)  

Como era de esperar, la parte que borré de obtener el timestamp del último mensaje recibido y comprobar si había pasado más tiempo que la frecuencia de ROS para poner las velocidades a 0, sí que era importante, ya que sin esta parte aunque soltaras la tecla de avanzar y por tanto, no publicaras nada en /cmd_vel, el robot seguía moviéndose con lo que había obtenido en el último mensaje. Es por ello, que investigué más sobre el error "get_time can only be called from the main thread" de Unity. Llegué al siguiente [foro](https://answers.unity.com/questions/250387/get-time-can-only-be-called-from-the-main-thread.html) que me dio la respuesta a mi problema. Gracias a eso y la API de [Microsoft](https://learn.microsoft.com/es-es/dotnet/api/system.datetime.ticks?view=net-7.0) reescribí el script y solucioné el problema.