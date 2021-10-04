## Read the Beginners Guide First
This is a more intermediate guide. If you have not read the [Beginners Guide](https://github.com/WelSimLLC/welsim-app/wiki/Beginners-Guide), do that first.

# Install
To install WelSim, follow [these install instructions](https://github.com/WelSimLLC/welsim-app/wiki/INSTALL) according to your operating system. This software only supports 64 bit operating systems.

All configuration data is stored in a directory structure at %APPDATA%/WELSIM/. You can find databases and logs there. 

# Activation
Activating the WELSIM application on your computer is straightforward, here are [details](https://welsim.com/activation).

# Features
### Geometry modules
* `Imported geometry formats`: STEP, IGES, STL
* `Built-in geometry generation`: Box, Cylinder, Sphere, Torus, Plane, Line
* `Boolean operations`: Union, Intersection, Cut

### Supported automatic mesh
Tet10, Tet4, Tri6, Tri3

### Solid structural analysis
*   `Types`: static, transient, and modal
*   `Materials`: isotropic elastic, hyper-elastic, plastic, visco-elastic, and creep
*   `Deformation types`: small, and finite
*   `Contact types`: bonded, frictionless, and frictional; small and finite sliding
*   `Boundary conditions`: constraints, displacement, force, pressure, velocity, acceleration
*   `Body conditions`: body force, acceleration, standard earth gravity, rotational velocity
*   `Results`: deformations, stresses, strains, velocity, acceleration
*   `Probe results`: reaction force (total, x, y, z)

### Shell analysis
*   `Types`: static structural, modal, static, and transient thermal
*   `Materials`: isotropic elastic
*   `Deformation types`: small
*   `Boundary conditions`: fixed support, fixed rotation, displacement, force, and pressure; temperature, convection, radiation, and heat flux
*   `Body conditions`: body force, acceleration, standard earth gravity, rotational velocity
*   `Results`: deformations, rotations, stresses, strains; temperature
*   `Probe results`: reaction force (total, x, y, z), reaction moment (total, x, y, z)

### Thermal analysis
*   `Types`: static, transient
*   `Boundary conditions`: temperature, convection, radiation, and heat flux
*   `Body condition`: heat flux
*   `Initial condition`: temperature
*   `Result`: temperature

### Electromagnetic analysis
*   `Type`: electrostatic, magnetostatic
*   `Boundary condition`: ground, voltage, surface charge density, magnetic flux density, surface current density
*   `Excitation`: point charge, charge density, polarization, current ring, cylindrical magnet
*   `Result`: voltage, electric field, electric displacement, magnetic potential, magnetic flux density, magnetic field, magnetization, current dnesity, surface current density, surface current potential

### Miscellaneous
*   `User-defined results`: deformation, rotation, strain, stress, reaction force, reaction moment, etc
*   `Archive file`: file with suffix "wsdb" and the associated folder (same file name)
*   `Export result formats`: VTK, Tecplot, Plain Text


# Workflow
Using WELSIM is straightforward. The following gives you the primary workflow steps in starting a finite element analysis project from scratch:

## Create a new project
Clicking New command from Toolbar or File Menu creates a new simulation project. Several default objects are automatically generated in the tree, and the Graphics window is filled with the 3D modeling interface. The following shows the behaviors of creating a new project:

* A Material Project and a FEM Project are created simultaneously. The Material Project object holds only Material objects, and the FEM Project object contains all modeling objects that allow users to customize a finite element analysis. Only one Material Project is allowed in the tree, while you can add multiple FEM Projects to conduct multiple simulation studies at one interface.
* An activated project displays the object name in Bold. You can double-click the project object to activate a FEM Project.
* Many commands on Toolbar and Menu become available as a FEM project is created.
* Each object provides a unique context menu, and you can right-click to display the context menu. For example, you can rename an object via the context menu.
* Each object provides unique options in the Properties View window, which is automatically updated as you select objects.

## Defining materials
In addition to the default Structural Steel material, you can add new materials and define the properties. A Material object represents a material database. The following gives the behaviors of material definition.
* You can create a new material object by clicking Add Material command from Toolbar or Material Menu. The Material Project many holds multiple Material objects.
* A newly created Material object requires you to specify the properties. Double-clicking or right-clicking on the material object, you open the Edit spreadsheet.
* Two methods are available for you to add material properties in the Edit spreadsheet. The Library tab provides you pre-defined material data to directly import. The Build tab lists all available properties for you to add properties one by one.

## Importing or creating geometries
You can add geometry data by importing a CAD file or creating primitive shapes using the commands from Toolbar or Geometry Menu.

* The built-in modeler allows you to create primitive shapes such as Box, Cylinder, Plate, and Line.
* The supported CAD geometry file formats are: STEP, IGES.
* The ruler in the Graphics window provides you a reference to estimate the size of geometries.
* The size of the imported geometry can be adjusted by tuning the Scale property value.

## Meshing
You can skip meshing at this moment because the system automatically meshes the domain at solving step if no mesh is generated. However, meshing at this step provides you an insight into the mesh quality and a chance to optimize the mesh. You can click the Mesh commands from the Toolbar or FEM Menu to perform the meshing operations.

* The mesh module supports Tet10, Tet4, Tri6, and Tri3 elements. The default type is the linear element, and you can change the element order by modifying the Quadratic property in the Mesh Settings object.
* For multiple body geometries, you can add a Mesh Method object to make some bodies have different mesh densities to the global mesh density, which is defined by the Mesh Settings object.
* The Toolbar and FEM Menu provide you with mesh tools, such as Clear Generated Mesh, Examine Mesh.
* The mesh density can be adjusted by tuning the properties of Mesh Settings, such as Maximum Size, Mesh Density.

## Analysis settings
You can define the analysis settings in the following order:

* Set the Physics Type and Analysis Type in the FEM Project object.
* Determine the Number of Steps, Current Step, and Current End Time properties in the Study object.
* Determine the analysis settings properties in the Study Settings object.
* Determine the solver settings properties in the Answers object.

### Imposing initial conditions
For the transient analysis, you can define initial conditions. The available initial conditions are
* Initial Temperature

### Imposing boundary conditions
The boundary and body conditions are essential for the conducted analysis. Depending on the Physics Type and Analysis Type, you can insert various condition objects into the tree via the Toolbar or Menu. The following gives the behaviors of the body and boundary conditions.

* The body and boundary condition value is Step-based.
* Multiple boundaries and body conditions can be jointly imposed on the geometry.
* In the condition scoping, you can select multiple entities by pressing Ctrl or Shift key. However, the multiple entities for one property field must be the same type of geometry.
* Graphics window displays the annotation and highlighted geometry entities if a condition object is valid.
* Tabular Data and Chart windows can show the condition values over time.

## Solve
To solve the customized model, you can click the Compute command from the Toolbar or FEM Menu. The behaviors of solving are

* You may be required to Save the project before performing a solving process. The system needs to save the input scripts and mesh data for solvers.
* The Output window displays the solver messages. The promoted message indicates the success or failure of the solving process.
* You can discontinue the solving process by clicking the Stop Interprocess button in the Output pane.

## Displaying results
Depending on the Physics Type and Analysis Type, you can insert various result objects into the tree via the Toolbar or Menu. The following gives the behaviors of the solution and results.

* To display the resulting contour, you can select the target result object, and click the Evaluate from the Toolbar or FEM Menu, or double click the object.
* You can adjust the contour format by right-clicking on the resulting legend.
* You can clear the result contour by clicking Clear Result, or Clear Calculated Solution commands from the Toolbar or FEM Menu.

## Completed
The analysis is completed. You can Save the projects to an external “wsdb” file and close the application.

`
The *.wsdb file and associated folder are the WELSIM database for project data persistence, you can open this project file later, on another computer, and on different operating systems.
`










