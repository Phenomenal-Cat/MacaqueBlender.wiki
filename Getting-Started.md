## Install Blender and Python modules

### Windows
First, install Blender for your operating system by downloading the appropriate binary from the website: https://www.blender.org/download/

---
### OS X
First, install Blender using HomeBrew:
```
brew tap homebrew/science && brew install python numpy scipy
```

---
### Linux
- First install Blender:
```
sudo apt-get install blender
```
Blender ships with its own Python version. We therefore need to add any Python modules we want to use to Blender's Python directory. First, we will install pip (the alternative Python package installer) and then use it to install [Numpy](http://www.numpy.org/) and [Scipy](https://scipy.org/) modules to the system Python directory:
```
sudo apt-get install python-pip
sudo pip install numpy scipy
```
Now we'll copy the installed Numpy and Scipy modules from the system's Python directory to Blender's Python directory:
```
cp /home/lab/
```
---
## Blender User Preferences
The first time we run Blender we'll want to initialize some basic settings. Click on 'File' > 'User Preferences' to open the user preferences panel. Click on the tabs at the top to navigate different settings as follows:
- 'Interface' tab: here you can adjust the scaling of the display to suit your monitor resolution
- 'Input' tab: if you're using an Apple Magic Mouse then it's useful to check the 'Emulate 3 Button Mouse' option
- 'System' tab: here we select the 'Cycles Compute Device' i.e. which processor(s) will perform raytracing calculations for rendering using the Cycles engine. If your graphics cards support CUDA then this option should appear here and you should be able to select one or more of your GPUs. Otherwise, you may need to update your graphics drivers.

---
## Initializing the viewing geometry

The macaque avatar is modeled based on the CT scan of a real Rhesus macaque, and is therefore to real-world scale (the Blend file is set to use metric units by default). In order for the avatar and other objects to appear geometrically correct when displayed to a subject, you will need to update [InitBlendScene.py](https://github.com/MonkeyGone2Heaven/MacaqueBlender/blob/master/InitBlendScene.py) to reflect the geometry of your display setup.


