The camera in Parallax2 is attached to a camera rig, and the camera rig is what has all of the scripts attached to it. The rig has three separate scripts attached: **Camera Controller**, **Dolly Zoom**, and **Ease to Target**. 

# Camera Controller
This class gives us singleton access to the main camera. the following lines allow us to access the functionality built into this class. 
* `CameraController.main`: This gives us access to the controller.
* `CameraController.main.dolly`: This gives us access to the **Dolly Zoom** class
* `CameraController.main.chase`: This gives us access to the **Ease to Target** class

**Tech Notes:**
The main **Camera Controller** class checks to see if `main` has been assigned ie. If there is another camera. If main is null (there is no other camera), the class set's `main` it will check for **Dolly Zoom** and **Ease to Target** components, assign those to variables, and then create a camera. If there is already a camera in the scene, it destroys the camera and replaces it with the one it creates. 

# Dolly Zoom
The **Dolly Zoom** class allows the us to zoom the camera in and out and adjust the FOV. It has easing built in. The dolly zoom contains the following properties that can be accessed to this class to create camera moment effects.  
* `cam`: The camera that is being adjusted 
* `distance`: adjusts the camera's distance from the target
* `fieldOfView`: adjusts the camera's feild of view
* `dollySpeed`: a multiplier applied to deltaTime. It adjusts the ease speed.  

# Ease to Target
The **Ease to Target** class eases to a specific target. The following properties are accessible from this class.
* `snapDurringEdit`: This snaps the camera to the target in editor. It runs in OnValidate, so this variable must be reset every time the player is moved. This feature only accounts for target position. 
* `target`: The target that the camera lerps toward. This is typically wired to the player in editor
* `moveEasing`: a multiplier applied to deltaTime. It adjusts the ease speed. 

**Tech Notes:**
This class will cause the camera to trail slightly slight behind the player. This helps communicate that movement is taking place. It does this by Lerping between the camera rig position and the target position every frame. 