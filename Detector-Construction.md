# Intro
As a developer in GEANT4, you must know how to manipulate geometry and create geometric shapes, as well as create elements and materials to associate those shapes by. This tutorial will guide you through the basics of Detector Construction and material construction.

It is advised to start gaining knowledge of how different GEANT4 classes and functions work. A good way to do this with `rdecay02` is to look these up online as you read code. For example, we want to know more about the class `G4Tubs` featured in `DetectorConstruction.cc` under the `src` folder and what sort of parameters it takes in. You can use your preferred search engine by entering the name of the class and you will usually find the relevant, up-to-date documentation:

![](https://i.ibb.co/gZ0T6qW/image.png)

![](https://i.ibb.co/MNNP3vp/image.png)


# How Detector Construction works in GEANT4
Before we start looking at the coding part of this tutorial, we must first understand how geometries in GEANT4 work. A detector geometry consists of three parts:
* Shape/Solid: This can range from tubes to boxes to tessellated solids. It is the geometric **shape** of the detector.
* Logical Volume: This is the volume that, with shape and material information, GEANT4 does all of its physics interactions with.
* Physical Volume: This is the placement and rotation of the detector in the environment.

All detector geometries must be placed within the confines of a larger geometry called the **Mother Volume**. This **Mother Volume** (in `rdecay02` it is named World since we are dealing with a single geometric shape) is defined the exact same way any other geometries are defined, but it is important that every single part of the detector is within the confines of this volume. Here is an illustration showing the concept:

![](https://i.ibb.co/HNN0tTt/image.png)

Given that we define a geometry's mother volume in one of the parameters of class `G4PVPlacement`, that geometry is placed and rotated with respect to the Mother Volume's local coordinate system. The origin of this local coordinate system is at the center of the Mother Volume (x=0, y=0, z=0). If the application dictates more than a single mother volume, multiple mother volumes can be placed inside a larger mother volume called **World**. The mother volumes will be placed with respect to the world volume's coordinate system, while the detector geometries inside each mother volume are placed with respect to the mother volume's local coordinate system. Here is an illustration demonstration of such a system:

![](https://i.ibb.co/WgXksnp/image.png)

# Creating geometry
The detector geometry, materials, and sensitive detector information are usually written in the two files `DetectorConstruct.cc` (source file), and `DetectorConstruction.hh` (header file). Below is a detailed example of what creating a Detector Geometry should look like for a Tube:

![](https://i.ibb.co/1MX61gg/image.png)

Several other shapes can be used in order to achieve whatever you want with your GEANT4 application. These include but are not limited to `G4Box`, `G4Tubs`, `G4Cons`, `G4Trd`, `G4Orb`, `G4Sphere`, `G4Para` (Parallelepiped), etc...
All of the previously mentioned solid classes fall within the category CSG (Constructed Solid Geometry), there are other solids that fall within other categories including Boolean solids and BREP (Boundary REPresented) solids. Another type of solid which we will be dealing with in the future uses the class `G4TessellatedSolid`. It is mainly used to import very complex geometries and assemblies, usually from CAD designs, using a GDML parser. Here is an example of what a CAD design imported into GEANT4 using a GDML parser looks like:

![](https://i.ibb.co/my9FDVk/image.png)

# Creating Materials
All geometries in GEANT4 need to be defined with a certain material. Whether that material is a chemical composition or an element, knowing how to create materials is a crucial aspect of getting the proper results from your simulations.

***

### How GEANT4 interprets values with units
In GEANT4, there are built-in classes that can translate pure mathematical values into values that the application can interpret properly. These built-in classes include `G4SystemOfUnits.hh`, `G4PhysicalConstants.hh`, and `G4UnitsTable.hh`. You can see where these functionalities are used in your `DetectorConstruction.cc` file at line 63:

![](https://i.ibb.co/R07bWxT/image.png)

You can see that we give the values for the length, radius, and thickness and then use the operator `*` and the associated unit (cm, mm). This allows GEANT4 to interpret the values correctly. If you do not provide the unit with the operator `*`, you will end up with a number that is either extremely large or extremely small, neither of which are what you want to have. [Here](https://geant4.web.cern.ch/sites/geant4.web.cern.ch/files//geant4/collaboration/working_groups/electromagnetic/gallery/units/SystemOfUnits.h.html) is a comprehensive list of the units you can use. **YOU MUST DEFINE UNITS**.

***

### Creating a material
There are a couple of ways you can define the material in your `DetectorConstruction.cc` file. The first one involves using `G4NistManager`, which allows you to directly use materials already defined by GEANT4. You can see how this was done for Cesium Iodide:

![](https://i.ibb.co/mCgPhjn/image.png)

We can find the definition of the function `FindOrBuildMaterial()` under the documentation for the class `G4NistManager`:

![](https://i.ibb.co/nn0MtCS/image.png)

You can similarly use the function `FindOrBuildElement()` to build elements.

Another way to create a material is to use the classes `G4Element` and `G4Material` (and one of its functions `AddElement()`). To create a compound, we first need to define the elements that that compound is made of. In `rdecay02` we are shown an example of how to make a simple Air compound, here called `Air20`. Air is mainly made up of Nitrogen and Oxygen, so in order to create our compound we need to first define Nitrogen and Oxygen as such:

![](https://i.ibb.co/Tt59BMd/image.png)

In order to make a compound with the now defined elements, we need to first create the material and give it its characteristics. You can think of this as creating the template and characteristics of a molecule, but not yet giving it the associated elements:

![](https://i.ibb.co/yXWxyKN/image.png)

Now what you need to do is add the elements to this compound using the function `AddElement()`. Note that the second parameter in `AddElement()` is the percentage of that element that exists in the compound. If air is composed of 70% Nitrogen and 30% Oxygen, their fraction masses should be 0.7 and 0.3 respectively. The fraction masses of ALL elements involved in a compound **MUST** add up to 1 (100%):

![](https://i.ibb.co/Qj5rdcZ/image.png)

## Example 1: creating Wood material
To reinforce our understanding of how to build materials, we are going to go over how to make wood. Follow these steps carefully and you will understand what it takes to create any compound material.

### Acquire information
First, we need to know the composition of wood. We can do that using a simple google search:

![](https://i.ibb.co/jLhVY8q/image.png)

We can immediately see that wood is made of approximately 50% Carbon (fraction mass of 0.5), 42% Oxygen (fraction mass of 0.42), 6% Hydrogen (fraction mass of 0.06), 1% Nitrogen (fraction mass of 0.01), and 1% of other elements (You can choose to add whichever elements you think you need here but they must add up to a Fraction mass of 0.01).

### Build the elements
Nitrogen and Oxygen have already been built for us, so we need to add Carbon, Hydrogen, and some of the minerals. For this demonstration, the only minerals added will be Calcium, Potassium, and Sodium. To get the relevant information about these atoms, either refer to your periodic table or look up their atomic number and molar mass on your preferred search engine. In this periodic table, the elements that are to be used have been marked with red:

![](https://i.ibb.co/RS3n9Zw/image.png)

Using information from here, we can start to fill the parameters of the `G4Element` objects:

![](https://i.ibb.co/VMP8km1/image.png)

### Create the compound
Now, let's create a `G4Material` object called `wood` and define its properties.
Through a simple google search, we can find that the density of wood substance is about 1.5 g/cm3. Then, we know that the composition of wood consists of Carbon, Oxygen, Hydrogen, Nitrogen, and in our particular case Calcium, Potassium, and Sodium, totaling 7 components, which is what goes into the second parameter. Third, we know that wood is a solid object, so we set this third parameter to be `kStateSolid`. We can assume the wood is at room temperature, which is 293 Kelvin. We can omit pressure as it is not possible to get the pressure of a solid at the moment. Here is what it should look like:

![](https://i.ibb.co/3MhMXCx/image.png)

### Add the elements to the compound
All that's left for us to do is add the atoms that make up this compound. Refer to the fractions of masses we got earlier. Once you have done everything, all the code you have now written should look something like this:


![](https://i.ibb.co/fGGbKSZ/image.png)

### Make your detector out of wood
The variable that defines your detector's material is called `fDetectorMater`. It should be location under the function `void DetectorConstruction::DefineMaterials()` or at line 94. As it stands, the material it is defined by is Germanium. You can however change this by first erasing that line of code:

![](https://i.ibb.co/xfPLdjq/image.png)

Then, what you want to do is go under where you defined your wood material and include the line `fDetectorMater = wood;`

![](https://i.ibb.co/ymz6P0r/image.png)

Save the changes you made on your `DetectorConstruction.cc` file by either pressing `Crtl+S` or clicking on the Save button. Now open up a terminal and switch directories to your build folder. As always, you need to enter the command `make` in your terminal each time you make changes to your `rdecay02` project. Now, launch rdecay02 by typing it on the terminal. After that, initialize your application by either doing `/run/initialize` or `/control/execute vis.mac`. Once you have done this, find the output lines that specify the Length, Radius, Thickness, and material of the geometry. You should be able to see now that the material that the Detector is made out of is `wood`. You can also see the characteristics of wood below, as well as the information of the elements that make it up. 

![](https://i.ibb.co/PYdkHkb/image.png)

![](https://i.ibb.co/44s48Bd/image.png)

Now you should be proficient enough to make your own materials and geometries and define them properly.

## Example 2: Creating new Geometries

The easiest way to create new geometries is copy/paste code already written and alter it to fit what you need. A few things to keep in mind when creating a new component:
1. Shape of the component (G4Box, G4Tubs...)
2. Logical Volume
3. Physical Placement
4. Material

Always keep in mind what variables are already defined and what variables you need to define in the header files.

### Copy paste the geometry definition from a defined geometry

This is under the function `G4VPhysicalVolume* DetectorConstruction::ConstructVolumes()`

![](https://i.ibb.co/V06znLf/image.png)

### Change the variable names

![](https://i.ibb.co/ns9jCHf/image.png)

### Determine the correct geometry (Inner radius, outer radius, half-length)

![](https://i.ibb.co/tXBXNFk/image.png)

![](https://i.ibb.co/Jxd4HjL/image.png)

### Define the new variables that you added in the header `DetectorConstruction.hh`
In the previous illustration, we have added new variables that were not defined, such as `fShieldThickness`, `fShieldLength`, `fShieldMater`, and `fLogicShield`. These need to be defined on the header file `DetectorConstruction.hh`. Just as previously, copy paste a section and change the variable names:

![](https://i.ibb.co/r2RjcqY/image.png)

### Initialize variables in your source file `DetectorConstruction.cc`
After defining the variables in the header `DetectorConstruction.hh`, you now need to initialize those variables and assign a value to them. For the dimensions of the shield, this is done under the constructor function `DetectorConstruction::DetectorConstruction()`. Same as always, copy-paste what is already there and tweak the variable names and the values assigned to them as you see fit:

![](https://i.ibb.co/0DBw9TJ/image.png)

You will also need to assign a material to `fShieldMater` under the function `void DetectorConstruction::DefineMaterials()`. In the illustration below, I used the G4Material `wood` that was defined in Example 1 and assign it to `fShieldMater`:

![](https://i.ibb.co/y40S1pz/image.png)

### IMPORTANT: Update the dimensions of the World to fit the new Shield

As previously explained in this tutorial, all parts of the detector MUST be inside the mother volume (Our mother volume here is called World). As such, the dimensions of the World now have to be tweaked to accommodate for the newly added geometric part. In this rdecay02 project, you will notice that the dimensions of the World have been defined both under the constructor function `DetectorConstruction::DetectorConstruction()`, and the function `G4VPhysicalVolume* DetectorConstruction::ConstructVolumes()`. **Make sure that you have the exact same values on both!**

![](https://i.ibb.co/cDmYd06/image.png)

![](https://i.ibb.co/k5cR9mz/image.png)

### Geometry Checklist
1. The shape (G4Box, G4Tubs etc...), logical volume (G4LogicalVolume*), and physical placement (G4PVPlacement) are defined.
2. The dimensions of the shape are correctly identified.
3. The new variables `fLogicShield`, `fShieldLength`, `fShieldThickness`, `fShieldMater` are defined in the Header file `DetectorConstruction.hh`.
4. These newly defined variables are initialized and given a value.
5. The material is initialized and given a value (`wood` in this example).
6. The dimensions of the World allow the Shield and the rest of the detector to fit **inside** of it. Both locations where the world is defined have the exact same values.
7. No errors when compiling.
8. No errors when running the application.
9. New geometry shows up when using visualization.

### Recommended: printing values of new components in the terminal

In the illustration below you will see our very familiar detector geometries (Target length, radius, and material, Detector length, thickness, and material):

![](https://i.ibb.co/sjb7fbC/image.png)

However, this does not show us any information about the dimensions or material of the newly added Shield. In order to do this, we need to go back in our `DetectorConstruction.cc` file and locate the function `void DetectorConstruction::PrintParameters()`. This is where the printing of parameters occurs using a few `G4cout` print statements.

![](https://i.ibb.co/8jDFnRh/image.png)

All you need to do is copy-paste accordingly:

![](https://i.ibb.co/nbGNCVj/image.png)

Don't forget to re-compile your edited files using the command `make` in your terminal.

Now the desired information should show up for us:

![](https://i.ibb.co/C6NSVYr/image.png)