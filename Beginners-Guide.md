# Before You Begin
**Keep it simple.** Focus on learning what WelSim is and how to make _one_ simulation model. Once you do that, move on to doing more. It's easier to start simple than to do too much and get confused about what went wrong.

# The Basics of WelSim to Get You Started

### WelSim - Short Version

WelSim is a fast, affordable, and secure finite element analysis software application that helps engineers and researchers conduct simulation studies and prototype virtual products. 

### WelSim- Long Version

WelSim was born out of a vision to create a general-purpose simulation utility that could successfully enable a wide range of engineering and science communities to conduct simulation studies with more confidence and less cost. WelSim comes with an all-in-one user interface and self-integrated features including pre-processing, solver, and post-processing modules. It is a long-term support product that aims to accurately model engineering problems using finite element and other advanced numerical methods. By taking advantage of modern algorithms and software architecture, WelSim demonstrates excellent computational performance and user experience. WelSim also has many improvements to usability and scalability, and aims to be a simple, secure, and powerful engineering simulation tool. 

The WelSim software is made up of several parts called processors. Each processor does different things. The processors important to beginners are:
* pre-processor - This prepares your material data, geometries, and meshes.
* solver- The solver computes the large-scale matrix systems derived from the partial differential equations.
* post-processor - The post-processor presents the simulation results in multiple ways. If you confirm and verify the results, you obtain solutions.

WelSim also provides several independent engineering apps: [MatEditor](https://welsim.com/mateditor), [CurveFitter](https://welsim.com/curvefitter), [BeamSection](https://welsim.com/beamsection), and [UnitConverter](https://welsim.com/unitconverter).

## What to do as a beginner

For now, focus on installing the WelSim software, setting it up properly, and learn how to run simulations. There are two main things to get working:

* Making sure you have geometry files in STEP format and setting up desired units.
* Starting import simple geometries, meshing, and imposing boundary conditions.

The simplest way to start with WelSim is to [install the WelSim software](https://welsim.com/download) on the operating system of your choice and run the GUI (Graphical User Interface). The Windows and Linux versions need to be opened from the desktop shortcut or Applications directory. Once the application is opened, you can start a new project or resume an archived project. Depending on your hardware setup and model size, loading geometries or archived projects can take seconds to hours. Generally, opening a common-size model takes less than one minute. 

### The Basics of Modeling

Modeling just means you have analysis goals and have modeling geometries to see if a design meets the engineering requirement or performance expectation. 

Once WelSim is installed, users will use the WelSim application to create models. It is quick and easy to set up models such as defining materials, prepare geometries, impose boundary conditions, etc. The meshing and solving could be computationally expensive, depending on your hardware it can take minutes to hours to create meshes and solve a model. 

> WelSim does not support CLI (Command-line Interface) yet.

## Evaluating Results 

Once you have completed modeling and are evaluating results, you will use multiple built-in methods that WelSim provides to verify the simulation. For example, view the contour on the geometries, maximum and minimum results on the domain, etc.


## How to Get Help
* Read over the documents in [this Wiki](https://github.com/WelSimLLC/welsim-apps/wiki) and in [docs.welsim.com](https://docs.welsim.com) first. Most of the information you need is here already.
* Send an email to info@welsim.com to get supports.
* Submit an issue here on Github

## The GUI - Graphical User Interface

WelSim enables you to investigate design alternatives efficiently. You can modify any aspect of analysis or vary parameters, then update the project to the see results of the change in the modeling. A typical modeling process is composed of defining the model, and boundary conditions applied to it, computing for the simulation's response to the conditions, then evaluating the solutions with a variety of tools.

The WelSim has a tree structure that consists of “objects” that enable you to define simulation conditions. By clicking the objects, you activate the associated properties in the property window, and you can use the corresponding command and tools to conduct the simulation study. The following sections describe in detail to use of the WelSim to set up and implement simulation studies.

The functional components of the graphical user interface include the following as listed in Table below.

| Window Component |  Component	|
| Main Menus | This menu includes all application-level actions such as File and About |
| Standard Toolbar | This toolbar contains commonly used actions such as Mesh and Solve |
| Graphics Toolbar | This toolbar contains graphics related actions such as Zoom and Selection |
| Project Explorer (Tree) Window | This window contains a list of simulation objects that represents the modeling settings. Since it contains the branches and trunk, this window is also called a tree outline. The context menu for each object could vary. The object can be renamed, deleted, duplicated, copied, and pasted |
| Properties Window | This window displays the properties of each object in the tree list. The user can view or edit the property values |
| Graphics View | This window shows and manipulates the visual content of the simulation entities. This window can display: 3D geometry, mesh, annotation, coordinate system symbol, spreadsheet, etc |
| Output Window | This window displays the messages from the system or solvers |
| Tabular Data Window | This window lists the data that is input from the user or output from the solvers. The listed data is always consistent with the curves in the Chart window |
| Chart Window | This window plots the graphics that is input from the user or output from the solvers. The curves are always consistent with the table data in the Tabular Data window |
| Context Menu | This menu shows up as the user right-mouse-button clicks on objects, graphics, toolbars, etc. Different entities may show different contexts |
| Status Bar | This widget shows the message and status on the bottom area of the application interface |

## Main windows in the GUI

Besides the menu and toolbar widgets of the user interface, some other widgets are available. Those windows appear by default or when specific options are activated. The availability of those windows is controlled by the VIEW > Windows menu. This section discusses the following windows:

* Project Explorer (Tree list)
* Properties View
* Graphics Window
* Output Window
* Tabular Data Window
* Chart Window
* Spreadsheet Window

As the user selects a tree object in the Project Explorer window, all attributes for the selected object in Properties View, Tabular Data, and Chart Window are displayed or updated. The Properties window contains two tabs, and the Data tab shows the attributes about the object data, the Display tab lists the specifications of the graphics. The Graphics window shows the three-dimensional geometry model, depending on the tree object selection, shows information about the object details, highlighted areas, and annotations. The Output window displays the messages from the system or solvers. The Spreadsheet window shows the worksheet data for specific tree objects.

### Project explorer

The object Tree list represents the logical steps of the conducted simulation study. All branches relate to the parenting object. For instance, a key object called Study contains Study Settings and boundary condition objects. The user can right-click on an object to activate a context menu that relates to the clicked object. The objects can be copied, pasted, duplicated, and renamed.

### Properties view

The Properties View is located in the bottom left corner of the main user interface by default, and the user can change the location by dragging the window pane. This view window provides the user with details and information that relate to the selected object in the Project Explorer. Some properties are read-only that cannot be changed by the users, and some properties allow users to input values.

### Graphics window

The Graphics window displays the geometry, annotation, mesh, result, etc. The components in the graphics window could be:

* 3D Graphics
* A scale rule
* A legend and a contour controller (for result display)
* 2D Annotations (for boundary conditions, result display)
* 3D Annotations (for boundary conditions)
* Global coordinate system symbol
* Graphical toolbar
* Multi-purpose tabs
* WELSIM logo and version number

### Tabular data window

The Tabular Data window is designed to better review the input and output data. When you select the following objects in the tree window, both Tabular Data and Chart windows display data on the interface.

* Boundary conditions
* Body conditions
* Results
* Probe Results

### Chart window

The Chart window displays the curves for the selected tree object. The curves are consistent with the data in the Tabular Data window. 

### Spreadsheet window

The spreadsheet window provides object data in the form of tables, charts, or text to you. This widget usually contains the summarized data for a collection of properties.

### Output window

The output window prompts you with feedback concerning the results of your actions in using WelSim. In the current version, the output window mainly displays the message from the solvers.

# Using the GUI

Using WELSIM is straightforward. Here are the major steps:

1. Create a FEM project. As you click the “New FEM project” button on the toolbar or menu, a new FEM project and associated child objects are created in the tree window.
* A material project is created simultaneously with the FEM project if no material project is presented.
* You can create multiple FEM projects.
* If multiple FEM projects are presented, you can activate (set current) one by double-clicking on the project node. The activated project shows in bold font.
2. Define materials. You can create a new material object by pressing the “Add material” button. Double-clicking the material object, you can edit material properties.
*  All materials are defined in the material project.
*  Only one single material project is presented in the solution tree.
3. Import or create geometries. You have two methods to prepare geometries: 1) create simple 3D geometries from the predefined shapes, such as box and cylinder shapes; 2) import CAD files.
*  Imported geometries support STEP and IGES formats.
*  You can adjust the size of the imported geometries by setting the Scale property.
4. Mesh. Clicking the “Generate mesh” button, you mesh the entire domain with tetrahedron elements automatically.

*  Both Tet10 (default) and Tet4 elements are supported. You can switch between them by changing the Quadratic property.
*  You can adjust mesh density by changing "Maximum Size" and "Mesh Density" properties.
*  Set the "Mesh Density" property to "User Defined", additional properties "Growth Rate", "Segments per Edge", and "Segments per Radius" show up, those properties allow you to manually change the mesh Density.
5. Define analysis conditions. You can define the simulation details by changing the properties of "FEM Project", "Study", and "Study Settings" tree nodes.
6. Impose boundary conditions. You can insert multiple boundary condition objects, define properties of boundary conditions.
*  In the geometry scoping property, you can select surface or edge. Pressing Ctrl or Shift key to multi-select entities.
*  Annotation shows up at the top left of the graphics window when the boundary condition selection is valid.
*  Chart and Tabular View windows shall update accordingly as you change the boundary condition details.
7. Solve. Clicking the “Compute” button, you solve the current FEM project.
8. Display results. After solving the model, you can insert and evaluate result objects.
9. Analysis completed. You can save the projects.

> More details about GUI can be found at [docs.welsim.com](https://docs.welsim.com/welsim/users/gui/)

# Glossary

`Proof`: It is found inside the PLOT. Millions of "excel blocks" with formulas called proofs of space.
The Chia software is designed to work on a lottery system. A key element to winning the lottery of earning coins is that the more plots you have, the more proofs you have, and therefore the higher chances of winning. Someone with 1% of all the plotted space, will win about 1% of all the blocks. There are about 4608 blocks per day, each with 2 chia, so 9216 chia are created per day.

The Chia farming software gets a challenge, lets say 2021. It’s going to look through lookup tables on the front of the plots. Find the closest to 2021 and this is where the time comes into play-- That proof (excel block hash) has a certain quality, and only proofs that are of a certain quality or better are eligible for winning.

What makes Chia different from proof of work blockchains— is the consensus algorithm called proof of space and proof of time. Basically as after the farmer creates a proof of space and a block, other computers called timelords add proofs of time to the block, which is a cryptographic proof that says that a certain amount of time (like 30 seconds) has passed. So instead of the whole world mining at the same time, only a few computers are "mining" for each proof of space that won. Since these are all cryptographic proofs, they cannot be forged or broken, making the consensus extremely secure.

In Chia, the only electricity required is the electricity to create the plots, and to run the hard drives, which is on the order of 10 watts to power, plus CPU power required to run a full node (which is very light). In comparison Blockchains like Bitcoin and Ethereum rely on huge farms of GPUs ( 300W each GPU), or ASICs (hundreds or thousands of watts per machine) to secure the blockchain. You can think of proof of work, as millions of computers "making" lottery tickets by using electricity, but each ticket can only be used once. Chia will use vastly less electricity as each plot will last over 5 years, and the only electricity required is the initial setup (plotting) and 10W for farming a drive.


Everyone is very helpful to answer questions. The group does ask for questions to be in the selected chat room. Beginner questions in Beginner etc.

