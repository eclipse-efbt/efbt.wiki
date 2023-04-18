# Introduction

We describe here the standard of XCoreL and its approach to describing regulatory models, and regulatory transformations .

XCoreL is an extension of the existing [Eclipse XCore](https://wiki.eclipse.org/Xcore) standard, which is a human (and computer) readable version of Ecore.<br><br>
						

XCoreL allows well tested practices and technologies to be applied to this problem. XCoreL is intended to work well with the BIRD project, but can be used for other regulatory projects and other datamodels. 

The Eclipse Free BIRD Tools project defines this specification, and it also provides a reference implementation of the standard with tool support and an example describing a complex prudential regulation (FRTB SBA, part of the EBA Corep market risk regulation)

In describing the standard, we use some screenshots from the reference implementation and FRTB example to help describe the concepts.
XCoreL provides:

•	A clear link between high level regulatory  logic (logical transformations) and data models.


•	The ability to create example input and expected results for well-defined test scenarios, as a means of specifying very detailed behavior without choosing a programming language for execution…following the practices of test-driven development.

•	Great compatibility with current approach and architecture of BIRD project, such as LDM , IL , generation transformations, and business-friendly logical transformations.

•	Collaborative development between subject matter experts, to produce human and machine readable artifacts usable by frameworks for generating working prototypes which are extendable  by technical programmers.

•	Reuse of existing standards and frameworks wherever possible. We have no need to re-invent the wheel here, the problem is not new, we generally can wire up slightly adapted, well tested, well understood, well documented existing wheels to achieve the result and we should do this rather than try to create something from scratch for a well-known problem that just needs an open, non-proprietary, standard to allow collaboration.

# XCoreL Artefacts and representations

XCoreL describes these 5 artifacts of regulatory processing:

•	Data Model 		– the meta data describing things like derivatives and loans

•	Workflow		 – the order and composition of processing regulatory logic

•	Report Generation 	- the creation of required report structures 

•	Business Requirements/Regulations – regulatory rules, or extra documentation

•	Tests 			– example inputs and expected results of processing

For each of these artifacts XCoreL describes them, and the links between them, with these 3 interchangeable formats

•	Simple text formats, suitable for business users and version-control friendly.

•	Visual representations, suitable for business users.

•	An object tree which is in line with a particular UML class diagram (used by technical users and tool developers as a standard means to interact with the artifacts in an object-oriented language).

So, for any stored XCoreL text file we can represent this as a visualisation or an object tree also, it is always possible to translate between these 3 formats.

## Simple Text Formats

### Modules
Note that when we write text files we always use the .xcorel extension.

Each .xcorel file will describe a ‘module’ and that module will be of a module type which relates to one of the 5 artefact types. The first word of the file specifies which kind of module it is. Each module is given a name…it is likely to match the file name with the .rpmn extension removed. The second word in the file gives the module name. For example all data model modules start with the word  package, here we show a data model module called bird. 

![module_name](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/module_name.PNG)

We may want to split the modules related to one artifact type (e.g. data models) into multiple files…that is encouraged and helps limit the impact when changing a file. 

We can have dependencies between modules, for example a module for workflow artifacts might reference an item in a data model module. We note that in this case we will record the dependency in the first few lines as annotation “dependency” dependent module name

For example below we show here on the right a workflow module called frtb_workflow_module (which starts with the word WorkflowModule) we note that it has a dependency on  the bird data model module and links to an item within it called GIRR_risk_factor
 
![module_link](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/module_links.PNG)

By recording these dependencies, we can really simplify change  management, we know if we change a file (e.g. delete part of it) it can only have an impact of files that record it as a dependency.

### Data models
We note that the text of data model modules is always valid Eclipse  Xcore (https://wiki.eclipse.org/Xcore)  syntax (the grammar definition for datmodels is a subset of XCore)…

Workflow

We note that the current text format for workflow modules could be made more user friendly. Since we only use a small part of BPMN we are checking if we could use the simpler text format of mermaid workflow diagrams (https://mermaid-js.github.io/mermaid/#/./flowchart?id=flowcharts-basic-syntax ) .. this work is address in issue 954- https://github.com/eclipse/efbt/issues/954

### Tests

Tests link derivation or generation transformation rules to xmi files (as XMI is the default storage format for Ecore models) which provide input data and csv files showing expected results. They can also be specialised by scenarios here is an example:

![test text example](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/test_text_example.PNG)
 
### Generation rules

Generation transformation rules are written in Psuedo-SQL which define the fields that can be used to populate output layers. Output layers are the starting point for report delivery. We consider they can be made up of the union of many layers. The generation rules are not intended to be executable directly, but instead they allow business users to provide an outline specification, backed up by tests for more technical users to work with. 

Technical users may create a set of derived entities and derivation transformations to match that generation rule, and therefore get full lineage capabilities which come with the derivation transformations. The derived entities and derivation transformation rules associated with one generation rule can be kept separate in a module(s) named after the generation rule.

Here is an example which links from source and derived entities to the output later for FRTB C091 COREP template (the output layer for EBA templates is informed by EBA’s published DPM model and annotated template for the report….C091 FRTB SBA report in this case)

![view module](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/viewModule.PNG)
 

### Requirements
We store a hierarchy of text, and give a name to each level in the hierarchy which suits the regulation (on a regulation by regulation basis) for example CRR regulation likes to be split into titles/chapters/sections/subsections / articles/ numeric paragraphs /roman numeral paragraphs. We allow for images and links between regulations also. Here is an example:

![requirements](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/requirements.PNG)

## Visual representations
Similar to BPMN, XCoreL comes with a number of standard visualisations of its artefacts to quickly communicate information, 

### Data model 
The data model is visualised as a UML class diagram, note that the items in green here relate to enumerations/domains and the yellow items related to classes/entities

![datamodel](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/bird%20class%20diagram.png)
 
### Workflow:

Workflow is visualised as per the OMG BPMN standard, but with just a small subset of items which are:

User Task :  used to represent reading in data for an entity

Service task : used to represent deriving a derived value

Script task: to describe generating a report from all the read and derived values.

Inclusive Gateway: a list of tasks or subprocesses that need to be done in sequential order

Parallel Gateway: a list of tasks or subprocesses that can be done in any order or in parallel

Sub process: a grouping of other tasks and sub processes: sub processes are excellent for encapsulating larger processes into easy to understand named pieces, so for the complex derivation processes of COREP  they really help to document the processing in a way useful way for developers and users, they also provide a net way to navigate the processing.

We show an example below:

![workflow](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/frtb_cutdonwn_workflow.png)

### Tests

 We don’t currently have a visualisation for tests, we like to store the input data of these for XMI  files. XMI files for storing Ecore objects have existing visual tools with type validation and dropdowns of enumerated types.

### Generation rules

These are in Psuedo-SQL, text is fine for displaying these

### Requirements
 We don’t have an official visualisation for these, but they are suitable for display in a tree structure of sections and subsections.


## Object instance Trees matching UML

### The models
XCoreL also comes with a technical information model which makes it easy to interact with for technical tool developers.

The technical information model that is used to represent the object trees is stored as 6 UML diagrams described here : https://github.com/eclipse/efbt/tree/develop/openregspecs/model/core_model/images each in both .png and .svg image formats…there is one for each part of the regulatory artefacts

1.)	Data Model	 			- xcore.png

2.)	Workflow		 		- bpmn-lite.png

3.)	Report Generation  			- sql-lite.png

4.)	Business Requirements/Regulations 	-requirements-text.png

5.)	Tests 					-testing.png

And then one small UML diagram for splitting information into separate modules to contain related info in one place -module.png

Most of these models are based on existing well used standards, however we remove lots from those standards that we don’t need for this task, and we make sure that we can link between the artefacts. For example, the SQL_Lite UML model, in its “where clause” will link an item of class XAttribute from the data model (xcore) UML as shown below marked with a red X. 

![sqllite](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/sql_lite%20class%20diagram.png)

The Xcore class diagram is based on a cutdown version of  Eclipse XCore which acts as a way to define the very basics of classes relationships and attributes in UML. Xcore has a published UML diagram behind it which we stripped down only to what is essential for XCoreL ..for example we removed its link to XTend which is an executable expression language….XCore text files can be visualised as UML class diagrams.

BPMN-Lite is based on a cutdown version of OMG’s BPMN standard which acts as a way to define how tasks should be grouped to improve understanding, and in what order they should run .  From the UML definition described in the  BPMN  OMG specification we stripped down (massively) only to what is essential for XCoreL ; for example XCoreL has just 3 types of task, and allows them to be grouped in sub-processes, and order is defined by either an including or parallel gateway.

SQL-lite is a very cut down simplification of SQL

We also combine all these models into one model file stored in the Ecore format at 
https://github.com/eclipse/efbt/blob/develop/openregspecs/model/model/open_reg_specs.ecore

For historical reasons the file is, for now, called open_reg_specs (since XCoreL is a way to create open specifications for regulatory artifacts)

We note that Ecore is a software-language-independent standard for model driven engineering which acts as the reference implementation for OMG’s EMOF (essential Meta-Object-Facility) standard. EMOF is a cutdown version of CMOF (Comprehensive Meta-Object-Facility). CMOF is the standard used to describe both UML and BPMN in OMG specifications. As a note, Eclipse Xcore  is a human readable text focussed version of Ecore , which can easily be converted to and from the ECore format.

There are a number of useful open-source tools built around the Ecore standard. For example frameworks   which will generate Java or Python classes representing the classes in Ecore files (Eclipse Modelling Framework and PyEcore frameworks)

Using the Eclipse Free BIRD Tools reference implementation  we can visualise the object tree associated with the XCoreL text files if we want to, this is a nice addition but not essential for business users. The main purpose of the object tree is to allow a consistent way for technical users and technical software to interact with the artifacts, effectively standardising the machine-readable aspect of the standard. Enabling the creation of good tools for XCoreL means we must have a good means for technical users to easily interact with the artifacts.

We show here an example of the object tree for the workflow module frtb_workflow_module. We can see that we navigated down the tree of composed objects on the left to find an object called GIRR_Risk_Factor of class UserTask. We then look at the attribute values of that class in the properties view at the bottom right. We note that one on the attributes is actually a reference to another object from the bird data model module (an object also called GIRR_Risk_Factor but of class XClass). We highlight these links is the following image, you can match the red crosses and the blue crosses:

![module_tree](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/module_tree.PNG)
 
We can also see that this object called GIRR_Risk_Factor of class XClass exists in the object instance tree associated with the data model module file:

![girr risk factor](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/XCore_GRIIR_RiskFactor.PNG)
 
The object instance trees are used in the Eclipse Free BIRD tools reference implementation to greatly facilitate code generation of other object-oriented languages, to create visual representations, and to support upload from other formats such as SQLDeveloper which is heavily used in the BIRD project.

The link between text files and object trees following the UML model
The grammar of all text formats for all artifacts are stored in an .xtext file.
Eclipse Xtext is similar in style to EBNF description of grammars.

Xtext files not only describe the grammar but also describe how a text sentence in the grammar is converted into an Abstract Syntax Tree (AST) where the AST is described as an object instance tree where the objects specifically are instances of the UML classes describing the artifacts (Xcore datamodel ,BPMN-lite etc)

The XText file for XCoreL lives at https://github.com/eclipse/efbt/blob/develop/openregspecs/dsl/org.eclipse.efbt.openregspecs.dsl.parent/org.eclipse.efbt.openregspecs.dsl/src/org/eclipse/efbt/openregspecs/dsl/OpenRegSpecs.xtext
Here we see one section which shows how a grammar rule links items of text to attributes of the UML model:

https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/select.PNG
 
The Xtext file refers to the data model via the open_reg_specs.ecore file…amazingly just these 2 quite short files together are enough to autogenerate most  of the Eclipse Free BIRD Tools reference implementation of XCoreL including its smart navigable text editors, code generators and visualisations.

The format of XText files is described here https://www.eclipse.org/Xtext/documentation/301_grammarlanguage.html
Eclipse Xtext does come with a set of open source tools (written in Java), but we use it in the specification to show how a grammar is linked to a UML diagram which can contain items of the AST.

We note that the related project TextX ( http://textx.github.io/textX/3.0/ ) has a set of open source  tools (written in Python) which do a similar job.

Given the open-ness and long-standing adoption of the XText standard we consider it to be a good means of to describe the link between UML diagrams which can contain items of the AST and the textual grammar.

Practically, we also have already excellent tools available in Java and Python.

We could argue that the use of XText gives some advantage to XCoreL language support tools written in Java or Python as they have useful open source  tools already built around the XText standard. But it is possible to write these in different languages also .

We note that for both Java and Python tools using Xtext we have great examples of code generation from the AST produced by the grammar…and we use this in practice to convert from our basic Xcore-lite  data model  into other languages (like Java, Python, C-Sharp, Scala, XBase)…so even Java or Python XCoreL Tools can be used to create runtimes in C-sharp, Scala, etc.



## Derived and Non-Derived Entities

In XCoreL we split our entities into derived and non-derived entities.

Derived entities contain attributes which are derived from attributes of other entities via operations.

The names of entities which are derived entities, end in the text “_derived”.

 
For each attribute of a derived entity we add an operation, with no parameters, for calculating it.

## Entity Lists

For each entity, we have a second entity that contains a list of those entities and has the same name as the entity except that the name is appended with “_BaseTable”  or “_DerivedTable” (depending on whether it is a derived entity or not)

For a “DerivedTable” it will have an association to one or more other entity list which is used to create that list…in the basic case we have 1 to 1 relationship and we create one derived entity for an associated  non -derived entity (e.g. Party and Party_derived in the BIRD data model). But we have other cases like netting/matching/splitting where we have Nto1, or 1 toN relationships, potentially to more than one other entity list. By convention we start the name of those associations with source lists with the word “source_”

We also have an operation for creating the list of derived entities from the source lists of entities. 
 


 




 

 
# Translation to XCoreL from existing Formats
[TBC]   
Object Instance Trees again

Code independence and porting

Example , load from BIRD to XCoreL in Python

## Disjoint Subtyping 

[TBC]   
 We note in the FRTB example that we do not have Disjoint subtyping but this is currently  common pattern used in parts of the BIRD Logical DataModel . We believe we can represent this following this pattern: https://en.wikipedia.org/wiki/Composition_over_inheritance we look to address this in the translation from BIRD to XCoreL in Eclipse Free BIRD Issue 

## Combined primary keys
[TBC]   
We note in the FRTB example that we do not have combined identifiers but this is currently  common pattern used in parts of the BIRD Logical DataModel

# Naming conventions and restrictions
[TBC]   
There are a few rules to follow in text formats, most of these are common in modern languages, and relate to naming of identifiers (e.g. starts with a letter, contains no spaces), and restriction of special characters including circumflexes, graves and acutes.

# Licensing and the lineage of intellectual property rights.

[TBC]   
As a project governed by the Eclipse Foundation, with its clear IP governance procedure, users have peace of mind in using it.

Co-pilot example – bad IP lineage -no contribution license agreements

Oracle Java Example – sudden chaotic change in licensing

Oracle vs Google Example – copyrighting API’s

SCO Linux example – destruction of credibility through legal case from a major player.


