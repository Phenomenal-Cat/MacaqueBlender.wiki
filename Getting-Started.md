## Install Blender and Python modules


### Linux
First install Blender:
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

### Blender User Preferences
The first time we run Blender we'll want to initialize some basic settings. 


