## Initializing the viewing geometry

Open the Blender file 'MacaqueAvatar.blend'. This blender scene initially contains a single instance of the rigged macaque avatar, positioned at the origin of the scene (Cartesian coordinate 0,0,0). Since the avatar is modeled based on the CT scan of a real Rhesus macaque, it is to real-world scale (the Blend file is set to use metric units by default). In order for the avatar and other objects to appear geometrically correct when displayed to a subject, you will need to update [InitBlendScene.py](https://github.com/MonkeyGone2Heaven/MacaqueBlender/blob/master/InitBlendScene.py) to reflect the geometry of your display setup. You should call `InitBlendScene.py` at the start of your custom stimulus generation scripts as follows:
```
import InitBlendScene
InitBlendScene(SetupGeometry, StereoFormat, ViewingDistance)
```

