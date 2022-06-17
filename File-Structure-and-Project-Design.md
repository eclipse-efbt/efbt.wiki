# File Structure and Project design

This page is slightly out of date, and will be updated shortly.

The Eclipse Free BIRD Tools project has a specific file layout which reflects its design.

In our dev environment we group the files into working sets which gives a better summary of the design. Each working set includes the component and main plugin functionality in its name. Here are the working sets:

![working sets](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/setup_dev_env/working_sets.PNG)

## The components
We can consider that Eclipse Free BIRD Tools has 6 main components

### 1.)	OpenRegSpecs Model

This is a set of UML class diagram models and the core of the application. The UML models are represented as .ecore files. The UML models have attributes and association but no operations/methods, that is to say they do not contain any behaviour. We also store hee UML images and Generted documentation

### 2.)	OpenRegSpecs Java Model

This is a set Java Classes Generaed from the model 

### 3.)	OpenRegSpecs Python Model

This is a set Python Classes Generaed from the model 

### 4.)	Controller

The controller component stores any behaviour, such as translation of models or import from the BIRD access database.

### 5.)	Java UI and Query

This is a set of java classes for visualizing and querying the java model


### 6.)	openRegSpecs DSL

This is a set of java classes generated using XText from the model to create a DSL reflecting the model. Any text written in this DSL is parsed into an Abstract Syntax Tree which has its nodes stored as instances of classes in the model.

## The plugins functionalities

In each component we have some plugins which do the work.

The plugins relate to 5 types of functionalities, this functionality will always be included in the plugin name. These functionalities are:

### 1.)	Core behavoior

### 2.)	SMCubes

SMCubes is the methodology use for representing meta data in the BIRD project

### 3.)	LDM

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

We have some example projects containing model instance files, these are all put in the examples working set.

## SMCubes Dependencies Working set

The set of plugins that create an eclipse plugin wrapper around the Maven  Jackcess module for accessing the BIRD MSAccess DB are all put into the SMCubes Dependencies Working set.

## Dev_IDE Working Set

The Oomph description of the pre configured Eclipse IDE environment to simplify development of the Eclipse Free BIRD Tools project is put in the Dev_ide Working Set

## Installation Working Set
When the project is built with Maven, the resulting archived update site is stored here. This archive can be installed into a fresh eclipse platform if desired, this is the artefact that is stored in the eclipe efbt download site also.







