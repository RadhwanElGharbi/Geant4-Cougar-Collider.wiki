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