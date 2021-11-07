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

[![IMAGE ALT TEXT HERE](https://i.ibb.co/tbDhygr/image.png)](https://drive.google.com/file/d/1WRPBCGzlNf87dIHzRPIo0rBnM7bSOx_P/view?usp=sharing)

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

Now, right-click on your geometry, go `Special>Auxiliary Edges>On`

 ![](https://i.ibb.co/Ld15XfX/image.png)

Your geometry should look something like this:

![](https://i.ibb.co/sygVQGF/image.png)

## Reading relevant information
It is crucially important to know that your GEANT4 application is running correctly and doesn't have any flaws. A good way to do this is to have lines in your code that output certain variables which you can then confirm whether or not they are what you expected to see. If you look at your GEANT4 Terminal or your actual Terminal, you can find the information about your detector somewhere around the top (In your terminal you can click on `Search` in the toolbar and enter `Target`:

![](https://i.ibb.co/zVVS5Tt/image.png)

What do we see here? First, we see that the Target has a length of 1 cm, a radius of 5 mm, and is made of Cesium Iodide (G4_CESIUM_IODIDE is the name that GEANT4 identifies it with). Then we can see that the Detector has a length of 5 cm, a thickness of 2 cm, and is made of Germanium. Below, we can see the specifications of the materials used. For example, the density of Cesium Iodide here is 4.510 g/cm3, and its temperature is 293.15K. Having this sort of information displayed is important to check whether or not your application has the expected values. Error-ridden values can yield very misleading results.

## Getting familiar with the commands
In GEANT4, there are a set of commands that you can use before and after you initialized your run that accomplishes a variety of tasks. These commands can be seen in the box to the left under `Help`

![](https://i.ibb.co/R2fZGDq/image.png)

You can expand any of these sets of commands and see their descriptions as well as guidance for how they are to be used. For example, after initializing your application, the set under `/gun` contains commands that control the characteristics of the particle you want to use. Such commands manipulate what type of particle you want to use (use the command `/run/particle/dumpList` to see a list of available particles), its position and direction, its momentum, its time, as well as its energy. If you were to charge nothing using these commands, a default particle would be used called Geantino (Not a real particle, only used to debug issues in GEANT4 applications).

![](https://i.ibb.co/hLvj1wR/image.png)

## First simulation
Now that you know what commands are, go to your rdecay02-Build folder and locate a file called `debug.mac`. Once you open that file, you will be able to see a set of commands that are exactly the same as those we mentioned earlier. These files that have the extension `.mac` are called Macro files, and they are particularly useful in automating the process of entering commands, as mentioned earlier. Every time you want to simulate something, you can use the command `/control/execute name_of_macro.mac` and it will automatically read all of the commands inside, instead of having to manually enter them.

![](https://i.ibb.co/ts7hDpg/image.png)

In your GEANT4 application, enter the command `/control/execute debug.mac`

![](https://i.ibb.co/QHHqK9R/image.png)

You should be able to see a bunch of tracks with different colors coming from the center of your geometry:

![](https://i.ibb.co/NytGZvK/image.png)

Go back to the file `debug.mac`. The following picture details exactly what the commands do:

![](https://i.ibb.co/1m9VT1S/image.png)

The last line `/run/beamOn 1` is the one where we finally simulate the run. A lot of GEANT4 applications that require really accurate data run their beams on for upwards to hundreds of millions or even billions of events, and this is the principle of what is called a **Monte-Carlo simulation**. By pressing the green play button at the top of your GEANT4 application (which essentially is the command `/run/beamOn 1`), you can see that each time you get different tracks.

![](https://i.ibb.co/JtzRZmp/image.png)

You can also zoom in more to see shorter tracks. Keep in mind that colors in visualization are indicative of the charge of the particle. For the project `rdecay02` in particular, gammas (photons) are green, neutrons are yellow, negative particles (e-, ...) are red, positive particles (e+, ions, ...) are blue, and neutral particles (pi0, ...) are grey.

![](https://i.ibb.co/TB2dPZv/image.png)