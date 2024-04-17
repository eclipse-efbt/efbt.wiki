# Getting started as a contributor

# Introduction
Welcome, we aim here to give a good guide to getting started as a developer on Eclipse Free BIRD Tools. 

# Feedback
Feedback is always welcome! please post questions or feedback on the forum for Eclipse Free BIRD Tools at https://www.eclipse.org/forums/index.php/f/518/

# Languages and Frameworks
Eclipse Free BIRD Tool is written in 2 parts, a Java part and a Python part.

Depending upon what you would like to do with Eclipse Free BIRD Tools you might use only the Python part or the Java part or both.

The Python part does all the translation from the official BIRD artefacts into the  [RegDNA](https://eclipse.dev/efbt/regdna.html) model and then the RegDNA language. The Python code makes heavy use of the open source [PyEcore](https://pyecore.readthedocs.io/en/latest/) library  to convert from the  [SMCubes Information Model](https://www.ecb.europa.eu/stats/ecb_statistics/co-operation_and_standards/html/smcube_model.en.html) representation of BIRD artefacts into the RegDNA representation . Extracts from the official ECB BIRD website follow the SMCubes information model.

The Java part provides a domain specific language for RegDNA using the open source [XText](https://eclipse.dev/Xtext/index.html ) technology, and provides an Xtext Generator (written with [Xtend templates](https://eclipse.dev/Xtext/xtend/documentation/203_xtend_expressions.html#templates) ) which converts RegDNA to [Xcore](https://wiki.eclipse.org/Xcore) (and in future will convert to [Python Django](https://www.djangoproject.com/) and other frameworks). 

XText makes heavy use of the java implementation of Ecore from the [Eclipse Modelling Framework ](https://eclipse.dev/modeling/emf/) and defines RegDNA also as an  Ecore model…the  same Ecore model for RegDNA is used in the Python part via PyEcore. 

In summary Xtext allows us to easily translate to and from RegDNA as a language, into RegDNA as an instance of an Ecore model in Java (which is representing the AST of the language) and then to easily translate from the AST to other useful frameworks using Xtext’s Xtend templates

# Ecore
Ecore is standard for model driven engineering , which is similar to UML class diagrams but with some extra features to assist on dealing with objects as well as classes. It is based on an open standard from OMG (EMOF) and has lots of tools in Java (such as the Eclipse modelling framework) and also tools in Python (PYecore) and other technologies like Javascript. It is very stable and mature and used in the basis on many software projects and standards including swift iso 20022 messages ubiquitous in the financial industry. Ecore models files can be stored in a standardised XML format called XMI or in a more readable version called [Xcore](https://wiki.eclipse.org/Xcore) .

It is a bit mind blowing, but Ecore can be described in Ecore, here is a wonderful [summary](https://media.licdn.com/dms/document/media/C4E1FAQEXjTjBHn6new/feedshare-document-pdf-analyzed/0/1675950528287?e=1713398400&v=beta&t=dJ14aF735nQhfvsKfLkUcGB57I417QQwpJIeBXx26Qs) by Obeo of the Ecore metamodel, described using free Ecore tooling.

The part of RegDNA language that describes data models is just a slightly cut-down version of Xcore, the part of the  model of RegDNA which deals with data models as just a cut down version of the Ecore meta model removing anything not needed (it is called EcoreLite)


# Development Tools

For Python we recommend VSCode or github codespaces (which is effectively VSCode running in the web browser and using the cloud), but you can use any Python development tooling . you will need to install a few prerequisites via

pip install pyecore, 

pip install unidecode, and

pip install pyecoregen.

For Java developement we recommend the Eclipse IDE. Eclipse Free BIRD Tools aims to ease the generation of many types of application, but as a first example we create a plugin for the Eclipse IDE. So for this reason Java development is easiest done in the Eclipse IDE. Also we make use of Eclipse technologies such as Ecore and Xtext which have good tool support in the Eclipse IDE.

This wiki https://github.com/eclipse/efbt/wiki/Setting-up-a-development-and-debug-environment  shows how to easily install the Eclispe IDE preconfigured with all the setup needed for development on Eclipse FreeBIRD Tools

# Using ecore
[TODO  -ETA 15/04/2024 ] -document the process to create and edit ecore files and generate Python or Java code from them]
Creating and editing ecore files in Eclipse
Creating and editing ecore files in VSCode
Generating Java files from Ecore files
Generating Python files form Ecore

# Using Xtext
[TODO  -ETA 15/04/2024 ] -document the process to change the .xtext grammar definition and rebuild]

# Writing generators with Xtend templates
Generators are described  [here](https://github.com/eclipse/efbt/wiki/RegPot-Generators)

This project provides one example generator which creates Xcore code for use in an Eclipse Desktop IDE, it is described 
[here](https://github.com/eclipse/efbt/wiki/EclipseIDE-Regpot-Generator)

# Source control
See the wiki page here [wiki page here](https://github.com/eclipse/efbt/wiki/Contribution-Guide)

# File Structure
se an overview of the file structure [here](https://github.com/eclipse/efbt/wiki/File-Structure-and-Project-Design)

We will improve it slightly for Python and give a more detailed breakdown.

# Build
For the Java build we use Maven as described [here]( https://github.com/eclipse/efbt/wiki/Building-the-application)

[TODO document more clearly by 15th April 2024] 

‘build clean’ vs build automatically in Eclipse IDE

What is Tycho?

# Eclipse Plugin developement
The Java part is based on Eclipse Plugins, these might take some time to understand if you need to make a new part of a plugin, we will provide some links here, and advice on what you need to know and what you don’t need to know unless you are doing very specific tasks.

# Version dependencies
The Eclipse IDE gets an upgrade every 3 months, with a compatible version of Ecore and Xtext and MWE2 (which is used to automate some Ecore and Xtext tasks)

The latest version of Xtext has latest dependencies on Tycho and Junit.

We so we do an update process every 3 months to make sure we are in line with the latest versions of these. [TODO - We will describe that in more detail here]

# Running the Python scripts
The python code creates a set of useful scripts that can be run, there is no visual aspect to it.

Documentation on how to run the scripts is available [here](https://github.com/eclipse/efbt/wiki/Running-the-scripts )

# Using the generated Eclipse Plugin
This [video](https://youtu.be/IDpBuz25ZN4) shows a very high level overview of using the application, it also includes an advanced visual representation which is an add-on and not part of the open source platform, we will document the process in more detail below soon

Documentation in progress
[TODO below]
# Navigation and Code complete

# Creating Test data

# Creating the executable transformations from RegDNA’s logical transformations

see [Creating-the-executable-transformations-from-RegDNA-logical-transformations](https://github.com/eclipse/efbt/wiki/Creating-the-executable-transformations-from-RegDNA-logical-transformations)

# Executing the transformations

https://github.com/eclipse/efbt/wiki/Running-Transformations
