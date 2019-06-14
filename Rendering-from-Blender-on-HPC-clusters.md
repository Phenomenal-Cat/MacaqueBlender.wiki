
Rendering CGI is computationally expensive. In order to complete render jobs in a reasonable time frame, the ideal solution is to upload jobs to a dedicated commercial render farm that will distribute the job amongst many GPU nodes that are optimized for this purpose. Most research laboratories do not have a Hollywood studio budget dedicated to stimulus rendering, but many institutions do have high performance computing (HPC) clusters with plenty of CPU nodes, intended for research computations. Since access to these resources is usually heavily subsidized, institutional HPCs represent the most efficient method for researchers to complete substantial (high resolution, multi-frame) render jobs.

---
### NIH Biowulf cluster
At NIH, the [Biowulf](https://hpc.nih.gov/) cluster offers researchers access to over 90,000 processors. Information on applying for a Biowulf account and [accessing](https://hpc.nih.gov/docs/connect.html) the cluster from the NIH network is provided online. A Singularity container for Blender has been created by Biowulf staff based on instructions provided by [Sylabs](https://www.sylabs.io/2018/09/new-containers-apache-mariadb-blender/). Once you are logged into Biowulf, a [Blender container](https://hpc.nih.gov/apps/blender.html) can be loaded using:
```
module load blender
```
A batch job can then be submitted for each frame that needs to be rendered. For example, in order to render frame 1 of the Blender file 'MyBlendFile.blend' as a .png image saved to '//My/Output/Filename_frame0001.png', type:
```
blender -t 32 -noaudio --background MyBlendFile.blend --render-output //My/Output/Filename_frame --render-format PNG --render-frame 1
```
This render will run using whatever parameters have been saved in the .blend file, so the desired settings should be saved to the file first, either via the Blender GUI or by running a Python script from the command line. For example:
```
blender -b MyBlendFile.blend -P /path/to/script.py -a
```
It is advisable to have the .blend file set to not overwrite existing renders and to create empty placeholder files while rendering each frame. This way, if you need to resubmit a partially completed render job, Blender will only render the frames that have not already been completed.

<br><img src="https://user-images.githubusercontent.com/7523776/59511999-be89b080-8e85-11e9-9f78-d89a990e66a0.png" alt="Blender output panel" width=500>

To submit multiple batch jobs as a swarm, we can use a script to print the appropriate batch job commands to a .swarm text file and then submit the swarm job to Biowulf with the command:
```
swarm -f MySwarmFile.swarm -g 128 -t --module blender
```
To make this sequence of steps easier, we can adapt the sample Matlab script `GenerateBlenderSwarm.m` from this repository. Copy the script to your Helix directory so that it can be accessed from Biowulf, and then launch an interactive Matlab session from Biowulf with:
```
sinteractive
module load matlab
matlab
```
After submitting a swarm job, you can check it's progress in the queue using:
```sjobs``` 
from the command line. You can cancel a submitted job using:
`scancel JobID`, where JobID is the job ID number listed after running `sjobs`. Jobs will time-out after 


---
### Princeton Tiger cluster
Princeton University's largest HPC is [Tiger](https://researchcomputing.princeton.edu/systems-and-services/available-systems/tiger). 