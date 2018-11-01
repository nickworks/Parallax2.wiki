# Rules For Editing
Welcome to the Technical Guide to level Editing 

## Basic Layer Setup
In order to create a functional layer on your level there are a number of steps that must be taken
### Step 1: Create the Parent
* Create an Empty Game Object in the editor.
* Tag this object with the "Layer Root" tag, and give it a name.
* As of 11/1/18 the standard naming convention is "layer ([index])." For example "Layer (0)" 

### Step 2: Add the Code
* Add the _LayerFixed_ script component to the new layer root. 
* The index value should match the index specified in the name. 
* There are a number of features present on the layer fixed script that should make your editing job easier.     

### Step 3: Add Geometry
* Most collidable geometry should function on the layer as a platform or obstacle. 
* The geometry should be parented to the layer root and have a value of zero on it's local z axis. If this is not the case the player will not properly align with the layer. 
* Geometry should be larger than the player to prevent any collision errors.


## Limiting Player Movement
To prevent the player from swapping to layers that do not exist we have a "blocking volume" prefab available. 
* This volume is visible in editor but not in game. 
* If on the outermost layer, this volume can be parented in front or behind the traversable geometry to block player movement. 
* Alternatively, there is a Layer Fixed component present on the prefab that can be enabled. 


## Death, Damage and Checkpoints




