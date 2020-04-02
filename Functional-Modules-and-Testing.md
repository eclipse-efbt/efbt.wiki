# Functional Modules and Testing

## Introduction
Functional Modules provide a way to describe the functional composition of a set of regulatory calculations, this is a useful way for domain experts in financial regulations to visualize sets of regulatory calculations.

We show a visualization of example functional modules in the Eclipse Free BIRD Project below

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/FF_exampleProcessing.PNG)

And also  fuller example from the FRTB_in_VTL open source project ( at https://github.com/BirdSoftwareSolutions/FRTB_in_VTL ) 

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/FF_FRTB_vis.png)

## Functional modules and sub-functional modules

The functional modules can have sub-modules, which in turn can have sub-modules.
With our model of Functional Modules we can link modules to the appropriate regulatory text chapter, sections, articles sub articles etc.

If you build and run the application as described in the “Building the Application” wiki then you can open the visualization of the functional modules by navigating to “Serial Functional Module example processing”, right-clicking and choosing new representation -> new Functional Module, and clicking ok.

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/FF_exampleProcessing.PNG)

If you right click on the processExampledata functional module in the visualization, and choose new TransformationTagsAndRequirements, then you should see the tag “ProcessExampleDatTag, which has tagged the functional module with a set of Requirements seen in Blue.

If you click on one of the blue requirements you are taken to the tree view of the Requirements in the left panel (note that you must have the 2 way arrow selected in the top of the model explorer panel for this to work) where you can navigate further into sub sections and sub articles. You can see the regulatory text of the tree node in the bottom right panel.

Generally we try not to use the left panel as a UI tool, so we will look to replace this behaviour but it works well for now.

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/FF_requiremntsVis.PNG)

## Leaf Modules

Leaf Modules (Modules which don’t have submodules)  represent 3 types of processing

1.)	The reading in of data (which we visualize as yellow boxes)

2.)	The running of calculations (which we visualize as red boxes)

3.)	The populating of report cells. (which we visualize as green boxes)

Note that they do not contain the executable code for calculations or the field names of input data or the names of report cells, but we do have a mechanism to link them to technical modules.

## Functional Module Sets

A functional module which has sub-modules is called a FunctionalModuleSet.

These can be of 3 types

1.) Serial, where we consider that the sub modules have an order, and that any logic represented by the modules must be run in this order. We visualize these as blue boxes and link the sub modules with an arrow to show the order of submodules which we layout horizontally.

2.) Parallel, where we consider that there is no dependency between the modules. And so the modules could be run in any order. We visualize these as brown boxes and layout the submodules vertically. For example, for FRTB the processing of EquitySBA and Interest Rate SBA are not dependent upon each other.

3.) ScenarioSetFuntionalModule where we consider that we may only need to run the logic from one or some of the subModules, depending upon what scenario is being considered. We visualize these as purple boxes and tag the contained modules with a white oval shape containing the name of the scenario it relates to.


## Functional Scenarios

A module can have a set of scenarios associated with it. And the scenarios can be linked to specific parts of regulatory text. We can right click on the visualization of any scenario (which is always a white Ovel) and choose new-> SceanioTagsAndRequirements to see any tags which link this sceanrio to sections of regulatory text .

Functional scenarios are considered to be of 2 types, the first will affect the calculations within a module, the second will affect which modules are considered as executed within a ScenarioSetFunctionalModule.

## Linking Functional Modules to Technical Modules

We can link the functional modules to technical implementation models using the domainModelMapping model, this is not strictly required, but it can help to enforce a technical implementation which matches the structure of the functional modules, which makes the design much easier to follow and evolve in line with functional modules and scenarios. 

We can traverse from functional modules to technical modules by right clicking on a processing leaf module in red, and choosing “new transformationsDataSetTransformations” this will show you a technical module representing the data set transformations, you can then right click on that technical module and choose “new createSQLViewModuleRep” to see more details of the technical datset transformations as below

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/FF_datset_transformations_for_fm.PNG)

## Linking Scenarios for Functional Modules to Tests

Our Testing Model allows us to reference scenarios from the functional modules in our tests. 

The domainModelMapping (mapping from functional to technical concepts) also allows us to link scenarios to CodeConditions, this can allow us to use the functional scenario to inform our test cases and what input data is required for each test case, and can help us have greater confidence in our level of coverage.

## Linking Functional Modules to Technical modules AND Linking Scenarios for Functional Modules to Tests

If we link from functional modules to technical modules then we can have very good alignment of our tests also to functional requirements, allowing a test-driven approach to development, while building up a regression test suite with very good , clear, coverage.

 Imagine if our regulation simply had  4 LeafFunctionalModules which must run in serial, e.g. one that represents reading  in data, 2 which represent calculations, and one which represents the  population of some report cells. In this example we can create an end to end  test where we choose one scenario from each processing module, and one  or more report cells,  and this gives a very clear description of what we are testing. If we have chosen a subset of report cells, then our attribute lineage capabilities allow us to determine the smallest set of input columns we need, a task that is a real headache to do without lineage tools. If we have linked CodeConditions  to the scenarios, then this may help us determine an even smaller subset of input fields, and potentially some of their default values in test data. As all of these things are stored as a model instance, it is possible to determine when the test has become out of date according to the processing or input layer data structures.
Because we use the minimum set of input fields for a test, it will take longer for our test to become out of date.










