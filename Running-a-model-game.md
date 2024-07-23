# Preamble

In what follows, we assume that the user has a GAMA model adapted to VR and a Unity project with at least one scene containing the prefabs needed to connect to GAMA. See the [tutorial](https://github.com/project-SIMPLE/documentation/wiki/Tutorial-%E2%80%90-From-GAMA-model-to-Virtual-Universe-%E2%80%90-case-of-a-traffic-model) for more information on designing this GAMA model and the Unity project.

# General information
The model can be launched in different ways: from a headset/directly from unity in play mode - with/without middleware. The middleware makes it possible to better manage the connections between GAMA and Unity and is mandatory in the context of a multi-player game. It is thus recommended to use it.

We will see in the following two ways to launch the game with the middleware: from Unity in play mode; from a VR headset. In all cases it will be necessary to run the middleware, connect GAMA to it, and launch the simulation from GAMA before, i.e. start the Unity experiment of the GAMA model.

The middleware can be downloaded [here](https://github.com/project-SIMPLE/GamaServerMiddleware/archive/refs/heads/main.zip). All the information about the running of the middleware can be found in the [middleware wiki](https://github.com/project-SIMPLE/GamaServerMiddleware). 

# Running the model/game

## From Unity
To run the model/game from Unity, follow the following steps:
1. Run the middleware
  - If you're using **Windows**: run ``start.bat``, located in the project root directory.
  - If you're using **MacOS** or **Linux**: run ``start.sh``, located in the project root directory.

<img src="https://github.com/project-SIMPLE/simple.template.unity/blob/2024-06/ReadmeRes/Terminal - running the middleware.png?raw=true" alt="Terminal - running the middleware" width="800"/>

The middleware will open a new page ([http://localhost:8000](http://localhost:8000)) on your default web browser. if this page does not appear, just reload the page. 

You should then get this page:
<img src="https://github.com/project-SIMPLE/simple.template.unity/blob/2024-06/ReadmeRes/Middleware - start.png?raw=true" alt="Middleware - start" width="1200"/>

**2. Run GAMA**

This step can be done before step 1. In this case, the middleware is connected directly to GAMA and you can proceed to step 4.

**3. Connect GAMA to the middleware**

On the middleware web page, click on "Try Connection". GAMA should after be connected (appearing in green).
<img src="https://github.com/project-SIMPLE/simple.template.unity/blob/2024-06/ReadmeRes/Middleware - GAMA connected.png?raw=true" alt="Middleware - GAMA connected" width="1200"/>

**4. Launch the experiment**

In GAMA, runs the experiment integrating the connection with Unity. As an example, we will run the experiment "vr_xp" of the model provided with GAMA's Unity plugin: "Plugin models/LinkToUnity/Models/Code Examples/Send Static data.gaml"

<img src="https://github.com/project-SIMPLE/simple.template.unity/blob/2024-06/ReadmeRes/GAMA - run xp.png?raw=true" alt="GAMA - run xp" width="1200"/>

On the middleware web page, you should be able to see the status of the experiment in orange ("simulation paused")
<img src="https://github.com/project-SIMPLE/simple.template.unity/blob/2024-06/ReadmeRes/Middleware - xp ok.png?raw=true" alt="Middleware - xp ok" width="1200"/>

** 5. Push on the Unity Play button **

Open the Scene that you want to run (it has to contain a Connection Manager and a Game manager). For example, in linked to the model "Send Static data.gaml" we will open in the "UnityVRTemplate" the Scene "Scenes/Code Examples/Receive Static Data". Then, clicks on the Play button.
 
<img src="https://github.com/project-SIMPLE/simple.template.unity/blob/2024-06/ReadmeRes/Unity - Play.png?raw=true" alt="Unity - Play" width="1200"/>


** 6. Add the player **

On the middleware web page, you should see the player trying to connect to the middleware in orange. Click the Add button to add it.

<img src="https://github.com/project-SIMPLE/simple.template.unity/blob/2024-06/ReadmeRes/Middleware - player.png?raw=true" alt="Middleware - player" width="1200"/>

The middleware should turn green and you will see the geometry sent by GAMA in Unity.

<img src="https://github.com/project-SIMPLE/simple.template.unity/blob/2024-06/ReadmeRes/Middleware - ok.png?raw=true" alt="Middleware - ok" width="1200"/>

<img src="https://github.com/project-SIMPLE/simple.template.unity/blob/2024-06/ReadmeRes/Resultat - Unity.png?raw=true" alt="Result - Unity" width="1200"/>

## From a headset 
Connecting a headset to GAMA is the same as running Unity with GAMA. The only difference is the need to set the correct IP and build and export the application on the headset.

Go to "Managers/Connection Manager" from the Scene and in the "Default IP" field, set the IP of the PC running GAMA (to replace "localhost"). Note that the headset and the PC must use the same WiFi network to work. 


In the File Menu, choose "Build Settings...". 

<img src="https://github.com/project-SIMPLE/simple.template.unity/blob/2024-06/ReadmeRes/Build-setting_menu.png?raw=true" alt="Build-setting_menu" width="800"/>

In this panel, select "Android" then click on "Switch platform". In the "Scene in Build" panel, select the Scenes that you want to export on the headset. For example, the Scene "Scene/Code Examples/Receive Static Data". If the Scene is not available, open the scene in Unity, then click on "Add Open Scene" in the "Build Settings..." panel. 

Then click on "Build and Run". You will need to select a file for the application. If your headset is not connected, a pop-up will appear. You will need to connect your headset and click on "Retry". To connect the headset, simply plug your headset to the computer using a USB-C cable and accept any authorization that appears. Note that the headset must be in "[Developer Mode](https://knowledge.vr-expert.com/kb/how-to-activate-developer-mode-on-the-meta-quest-3/)" to export the application to it. 

<img src="https://github.com/project-SIMPLE/simple.template.unity/blob/2024-06/ReadmeRes/Build-setting.png?raw=true" alt="Build-setting" width="600"/>

Once the application is exported, it should start right on the headset if you have already set up a boundary. If you don't see the application running, just click on the "Meta" button on the right controller, quit the application, and run it again. To run the application, in the application panel of the headset, select applications from "Unknown source" and you should be able to find your application.