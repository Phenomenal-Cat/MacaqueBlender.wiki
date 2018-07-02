## Scene Setup

### Initializing the viewing geometry

Open the Blender file 'MacaqueAvatar.blend'. This blender scene initially contains a single instance of the rigged macaque avatar, positioned at the origin of the scene (Cartesian coordinate 0,0,0). Since the avatar is modeled based on the CT scan of a real Rhesus macaque, it is to real-world scale (the Blend file is set to use metric units by default). In order for the avatar and other objects to appear geometrically correct when displayed to a subject, you will need to update [InitBlendScene.py](https://github.com/MonkeyGone2Heaven/MacaqueBlender/blob/master/InitBlendScene.py) to reflect the geometry of your display setup. You should call `InitBlendScene.py` at the start of your custom stimulus generation scripts as follows:
```
import InitBlendScene
InitBlendScene(SetupGeometry, StereoFormat, ViewingDistance)
```

### Adding lights
Use the function [`GenerateLightArray.py`](https://github.com/MonkeyGone2Heaven/MacaqueBlender/blob/master/GenerateLightArray.py) to add one or more light sources to the scene. This function takes two input arguments:
* **LampType**: a capitalized string specifying the Blender light type. The options are: 'POINT', 'SUN', 'SPOT', 'HEMI'.
* **LampArrangement**: a string specifying the geometric arrangement of light sources. The options are: 'circle', 'hemi', 'sphere'

Other parameters of the light array:
* **FlipArray**:          numerical flag, 0 = pole is Y-axis; 1 = pole is Z-axis          
* **LampNoAzAngles**:     Number of azimuth angles
* **LampNoElAngles**:     Number of elevation angles
* **LampArrayRadius**:    Radius of array of lamps (meters)
* **LampCircleHeight**:   Lamp height (meters) for circular lamp arrangement

For example, in order to add a hemispheric array consisting of 3 rings of 8 lights forming a dome shape over the subject:
```
LampType            = 'POINT'
LampArrangement     = 'hemi'
FlipArray           = 1                     # 0 = pole is Y-axis; 1 = pole is Z-axis          
LampNoAzAngles      = 8                     # Default number of azimuth angles
LampNoElAngles      = 3                     # Default number of elevation angles
LampArrayRadius     = 1.5                   # Radius of array of lamps
LampCircleHeight    = 1                     # Lamp height (meters) for circular lamp arrangement
```

### Adding target objects
Use the function [`AddTargetObjects.py`](https://github.com/MonkeyGone2Heaven/MacaqueBlender/blob/master/AddTargetObjects.py) to add a number of spherical objects to the scene 

---
## Animating the avatar

### Manipulating body location


### Manipulating head and eye direction


### Manipulating facial expression
