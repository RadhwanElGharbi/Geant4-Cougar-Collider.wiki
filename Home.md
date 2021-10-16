# Intro
The purpose of this repository is to provide a comprehensive guide for the GEANT4 Monte-Carlo simulation software. The guide will use the rdecay02 project to teach the different elements of a GEANT4 application. This includes:
* Detector Geometry
* Elements and materials
* Run action files
* Event action files
* Stepping action files
* Physics list
* Acquisition of desired data
* Filling data in ROOT objects
* Histograms, TTrees, TBranches, NTuples
* CMake
* Creating macros to automate commands
* Creating Messenger commands

# Setup
On your virtual machine, open a terminal and switch to the directory you want to install the project in.
Use command `cd path_of_directory_here`

Once you are in the desired directory, you can clone this repository using the following command:
`git clone https://github.com/RadhwanElGharbi/Geant4-Cougar-Collider.git`

You should be able to see a folder with the same name as this repository in your desired destination. You can also find the rdecay02 project folder that you will be working with throughout this project.

Choose a directory to create your build folder in. The build folder will contain all the compiled code of rdecay02 and the executable file that opens the GEANT4 application up. Use the same `cd` command to switch directories. It is advised to use the same directory to keep everything localized. To create the build folder, enter the following command:
`mkdir rdecay02-Build`

You should be able to see something like this:

![](https://i.ibb.co/BTGfGZR/image.png)

# Compiling rdecay02
In your terminal, change the directory to that of your build folder. You can determine the directory of your folder by right-clicking it and selecting “Properties”. Make sure to add the name of the build folder in case it's missing. When you hit enter, you should be able to see that you’re in the build directory.
![](https://i.ibb.co/q55d1qT/image.png)

## VM Shared folders
Sometimes you will find it convenient to exchange files and folders between your Virtual Machine and your host Operating System.
* Open your virtual machine
* After it’s done booting, locate the VM top bar, click on Player > Manage > Virtual Machine Settings 
![](https://i.ibb.co/wW3SpPG/image.png)

* A window will pop up for you. Click on “Options” at the top, Shared Folders, and make sure it is put on “Always Enabled”
![](https://i.ibb.co/BrWxkbR/image.png)