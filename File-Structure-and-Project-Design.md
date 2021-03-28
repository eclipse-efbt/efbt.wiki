# File Structure and Project design

The Eclipse Free BIRD Tools project has a specific file layout which reflects its design.

In our dev environment we group the files into working sets which gives a better summary of the design. Each working set includes the component and main plugin functionality in its name. Here are the working sets:

![working sets](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/setup_dev_env/working_sets.PNG)

## The components
We can consider that Eclipse Free BIRD Tools has 3 main components

### 1.)	CoCaLiMo (Collaborative Calculation Lineage Model)

This is a set of UML class diagram models and the core of the application. The UML models are represented as .ecore files. The UML models have attributes and association but no operations/methods, that is to say they do not contain any behaviour. This component also contains some common queries and visualizations for instances of these models.

### 2.)	CoCaSon (Collaborative Calculation Simple Object Notation)

CoCaSon is a textual means of storing instances of the UML models. This component is the description of the CoCaSon DSL described using the Eclipe XText framework. We use the word instance here to mean an object of a class. So for example If we hade a UML class called Car, then ‘Neil’s 15 year old red Nissan Almera’ would be an example of an instance. CoCaSon is 99% similar to the popular  JSON notation. As it is aware of the UML models then we can provide editors that give auto-completion, navigation and comparison of the text files, although we prefer the user to interact with the visual UI representations of the instances.

### 3.)	Controller

The controller component stores any behaviour, such as translation of models or import from the BIRD access database.


## The plugins functionalities

In each component we have some plugins which do the work.

The plugins relate to 5 types of functionalities, this functionality will always be included in the plugin name. These functionalities are:

### 1.)	Core behavoior

### 2.)	SMCubes

SMCubes is the methodology use for representing meta data in the BIRD project

### 3.)	SMCubes with Lineage

Tracking the lineage between different bird artefacts such as their cubes

### 4.)	TRL

TRL is a visual representation of transformation rules, it can be used to generate VTL code or other transformation languages such as SQL.

### 5.)	LDM

LDM is the BIRD Logical Data Model, we have a number of tools to work with the BIRD LDM

## The plugins types

The plugins relate to 4 different types, this type will always be included in the plugin name. These types are

### 1.)	Model

Definitions of the Model as an ecore file

### 2.)	ModelQuery

Common queries on instances of the model

### 3.)	UI

UI visual representation of the model, currently using the Eclipse Sirius visualization engine.

### 4.)	Component

Behaviour such as importin model instances or translating model instances.

## Release Engineering Working Set

He have a number of plugins which are less focussed on the description of Eclipse Free BIRD Tools, and more focussed on how to release it and record its dependencies.  These are all put in the releng working set. They are likely to change with more structural changes to the project.

## Examples Working Set

We have some example projects containing CoCaSon files, these are all put in the examples working set.

## SMCubes Dependencies Working set

The set of plugins that create an eclipse plugin wrapper around the Maven  Jackcess module for accessing the BIRD MSAccess DB are all put into the SMCubes Dependencies Working set.

## Dev_IDE Working Set

The Oomph descrition of the pre configured Eclipse IDE environment to simplify development of the Eclipse Free BIRD Tools project is put in the Dev_ide Working Set

## Installation working set
When the project is built with Maven, the resulting archived update site is stored here. This archive can be installed into a fresh eclipse platform if desired, this is the artefact that is stored in the eclipe efbt download site also.







