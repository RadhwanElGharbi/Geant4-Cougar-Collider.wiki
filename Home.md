# Intro
The purpose of this repository is to provide a comprehensive beginners' guide for the GEANT4 Monte-Carlo simulation software. The guide will use the [rdecay02 project](https://gitlab.physik.uni-kiel.de/geant4/geant4/-/blob/master/examples/extended/radioactivedecay/rdecay02/) to teach the different elements of a GEANT4 application. This includes:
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

You should be able to see a folder with the same name as this repository in your desired destination. You can also find the `rdecay02` project folder that you will be working with throughout this project.

Choose a directory to create your build folder in. The build folder will contain all the compiled code of rdecay02 and the executable file that opens the GEANT4 application up. Use the same `cd` command to switch directories. It is advised to use the same directory to keep everything localized. To create the build folder, enter the following command:
`mkdir rdecay02-Build`

You should be able to see something like this:

![](https://i.ibb.co/BTGfGZR/image.png)

# Compiling rdecay02
In your terminal, change the directory to that of your build folder. You can determine the directory of your folder by right-clicking it and selecting “Properties”. Make sure to add the name of the build folder in case it's missing. When you hit enter, you should be able to see that you’re in the build directory.

![](https://i.ibb.co/q55d1qT/image.png)


Using CMake, you will now compile the files from the `rdecay02` folder to your `rdecay02-Build` folder. Use the following command to do so while in your build directory:
`cmake -DGeant4_DIR=$G4COMP directory_of_rdecay02_folder`

If you have followed all steps correctly so far, your terminal should look something like this:

![](https://i.ibb.co/Bzy5sTh/image.png)

At this point, CMake has placed the necessary files and instructions to compile the actual application and create the executable. What needs to happen now is to compile everything. All you need to do is enter the command `make` in your terminal and you should be able to see the following:

![](https://i.ibb.co/L5s2dTL/image.png)

If you make any changes to the files in your `rdecay02`, all you need to do is enter the command `make` and that will update the contents of the build folder.

This indicates that your application has been successfully built and the executable has been added. You can see a file inside the build folder called `rdecay02.exe`.

# Running your first GEANT4 application
After compilation, you should run your program simply by entering the executable file's name, `rdecay02`, in your terminal. Make sure you are in the build directory when doing this.

![](https://i.ibb.co/7k64mg2/image.png)

Your application will run and this window should pop up for you:

![](https://i.ibb.co/nwz9GtT/image.png)

**NOTE:** This is your rdecay02 application. Think of it like you have just launched a game on your computer. However, the game hasn’t started yet and is waiting for your input.

Going with the game analogy, what you want to do is start a new game. In here what you want to do is initialize the run. To do this, use the command `/run/initialize`. Another command you can use that achieves the same purpose but creates a visualization is `/control/execute vis.mac` with `vis.mac` being a file with a set of commands that are automatically inputted for you. Such a file is called a macro and it relieves you of the tedious task of having to run the same set of commands every time you launch a GEANT4 application.

![](https://i.ibb.co/0j0mt57/image.png)

Now, you should be able to see your detector geometry. You can use your mouse to shift your perspective around the geometry.

![](https://i.ibb.co/s9GFNQc/image.png)

To have an even clearer vision of how the detector geometry looks like, press on the `wireframe` button at the top of your application.

![](https://i.ibb.co/PM7s24z/image.png) 

Now, right-click on your geometry, go `Special>Auxiliary Edges>On` ![](https://i.ibb.co/Ld15XfX/image.png)
