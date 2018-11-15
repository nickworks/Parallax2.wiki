The camera in Parallax2 is attached to a camera rig, and the camera rig is what has all of the scripts attached to it. The rig has three separate scripts attached: _Camera Controller_, _Dolly Zoom_, and _Ease to Target_. 

The main _Camera Controller_ class checks to see if there is a camera and, if there is none, will check for a _Dolly Zoom_ and _Ease to Target_ object and assign those to variables then create a camera. If there is already a camera in the scene, it destroys the camera and replaces it with the one it creates. 

The _Dolly Zoom_ class sets up the ability to dolly in and out of the target at a specific speed, currently called dollySpeed and also sets the field of view. 

The _Ease to Target_ class does what it sounds like and eases to a specific target, set up in the editor. Set it to follow a game object, usually the player, and it will follow it, trailing behind just slightly so the player can tell movement is happening. It does this by Lerping between the position the camera is currently and where the camera wants to go. 