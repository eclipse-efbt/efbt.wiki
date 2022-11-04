# Introduction

We describe here the standard of RPMN and its approach to describing regulatory models, and regulatory transformations .

RPMN allows well tested practices and technologies to be applied to this problem. RPMN is intended to work well with the BIRD project, but can be used for other regulatory projects and other datamodels. 

The Eclipse Free BIRD Tools project defines this specification, and it also provides a reference implementation of the standard with tool support and an example describing a complex prudential regulation (FRTB SBA, part of the EBA Corep market risk regulation)

In describing the standard, we use some screenshots from the reference implementation and FRTB example to help describe the concepts.
RPMN  provides:

•	A clear link between regulatory  logic (transformations) and data models.

•	The ability to use any modern Object Oriented language (such as Python, Java, C sharp, C++,  Scala)  for executable transformations and all its mature runtimes, language and debug support. Executable transformations are optional if we prefer to stick to more business friendly, language independent, specifications of transformations. There is a clear link between any executable transformation and its business-friendly specification

•	The ability to use a range of existing libraries (e.g.  Eclipse Modelling Framework or Python’s Django) to support the generation of persistence, UI form generation , object relational mapping, web based API’s in order to auto-generate useful working proto-types from the RPMN artefacts which  can generate required report data.

•	The ability to have full attribute lineage pre-execution.

•	The ability to have full data lineage post-execution through an object instance tree created by the execution of functions.

•	The ability to specify lineage and specify behaviour independent of execution language (commonly described as specification and function documentation in software projects).

•	The ability to create example input and expected results for well-defined test scenarios, as a means of specifying very detailed behaviour without choosing a programming language for execution…following the practices of test-driven development.

•	Great compatibility with current approach and architecture of BIRD project, such as LDM , IL , derivation and generation transformations, and business-friendly logical transformations.

•	Collaborative development between subject matter experts, to produce human and machine readable artefacts usable by frameworks for generating working prototypes which are extendable (collaboratively ) by technical programmers.

•	Reuse of existing standards and frameworks wherever possible. We have no need to re-invent the wheel here, the problem is in no way new, we generally can wire up slightly adapted, well tested, well understood, well documented existing wheels to achieve the result and we should do this rather than try to create something from scratch for a well-known problem that just needs an open, non-proprietary, standard to allow collaboration.

# RPMN Artefacts and representations

RPMN describes these 5 artifacts of regulatory processing:

•	Data Model 		– the meta data describing things like derivatives and loans

•	Workflow		 – the order and composition of processing regulatory logic

•	Report Generation 	- the creation of required report structures 

•	Business Requirements/Regulations – regulatory rules, or extra documentation

•	Tests 			– example inputs and expected results of processing

For each of these artefacts RPMN describes them, and the links between them, with these 3 interchangeable formats

•	Simple text formats, suitable for business users and version-control friendly.

•	Visual representations, suitable for business users.

•	An object tree which is in line with a particular UML class diagram (used by technical users and tool developers as a standard means to interact with the artefacts in an object-oriented language).

So, for any stored RPMN text file we can represent this as a visualisation or an object tree also, it is always possible to translate between these 3 formats.

## Simple Text Formats

### Modules
Note that when we write text files we always use the .rpmn extension.

Each .rpmn file will describe a ‘module’ and that module will be of a module type which relates to one of the 5 artefact types. The first word of the file specifies which kind of module it is. Each module is given a name…it is likely to match the file name with the .rpmn extension removed. The second word in the file gives the module name. For example all data model modules start with the word  package, here we show a data model module called bird. 

![module_name](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/module_name.PNG)

We may want to split the modules related to one artefact type (e.g. data models) into multiple files…that is encouraged and helps limit the impact when changing a file. 

We can have dependencies between modules, for example a module for workflow artefacts might reference an item in a data model module. We note that in this case we will record the dependency in the first few lines as annotation “dependency” dependent module name

For example below we show here on the right a workflow module called frtb_workflow_module (which starts with the word WorkflowModule) we note that it has a dependency on  the bird data model module and links to an item within it called GIRR_risk_factor
 
![module_link](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/module_links.PNG)

By recording these dependencies, we can really simplify change  management, we know if we change a file (e.g. delete part of it) it can only have an impact of files that record it as a dependency.

### Data models
We note that the text of data model modules is always valid Eclipse  Xcore (https://wiki.eclipse.org/Xcore)  syntax (the grammar definition is a subset of XCore)…this enables us to use the excellent Eclipse Edapt tool (https://www.eclipse.org/edapt/) for forward engineering of data models, as forward engineering  is a large part  of the BIRD project currently without an open solution.  The following 3 short videos demonstrate the power and flexibility of Edapt for forward engineering:

forward engineering edapt1 - https://youtu.be/KF3N8YcF6ow

forward engineering edapt2 - https://youtu.be/gpW2-ub6wW4

Automatic data migrations of LDM data matching the FE structural migrations - https://youtu.be/ex-1285CcuU
Workflow

We note that the current text format for workflow modules could be made more user friendly. Since we only use a small part of BPMN we are checking if we could use the simpler text format of mermaid workflow diagrams (https://mermaid-js.github.io/mermaid/#/./flowchart?id=flowcharts-basic-syntax ) .. this work is address in issue 954- https://github.com/eclipse/efbt/issues/954

### Tests

Tests link derivation or generation transformation rules to csv files which provide input data and expected results. They can also be specialised by scenarios here is an example:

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
Similar to BPMN, RPMN comes with a number of standard visualisations of its artefacts to quickly communicate information, 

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

 We don’t currently have a visualisation for tests, we like to store these as CSV files. Maybe a grid representation would be nice but with CSV fles being ubiquitous a visual representation may not be required.

### Generation rules

These are in Psuedo-SQL, text is fine for displaying these

### Requirements
 We don’t have an official visualisation for these, but they are suitable for display in a tree structure of sections and subsections.

### Lineage

 Although it is not one of the primary artefacts, we enforce lineage within RPMN derivation transformations and have a number of ways to visualise it conceptually…for now we do not make these visualisations a mandatory part of the specification but we describe them in the lineage section of this document.

## Object instance Trees matching UML

### The models
RPMN also comes with a technical information model which makes it easy to interact with for technical tool developers.

The technical information model that is used to represent the object trees is stored as 6 UML diagrams described here : https://github.com/eclipse/efbt/tree/develop/openregspecs/model/core_model/images each in both .png and .svg image formats…there is one for each part of the regulatory artefacts

1.)	Data Model	 			- xcore.png

2.)	Workflow		 		- bpmn-lite.png

3.)	Report Generation  			- sql-lite.png

4.)	Business Requirements/Regulations 	-requirements-text.png

5.)	Tests 					-testing.png

And then one small UML diagram for splitting information into separate modules to contain related info in one place -module.png

Most of these models are based on existing well used standards, however we remove lots from those standards that we don’t need for this task, and we make sure that we can link between the artefacts. For example, the SQL_Lite UML model, in its “where clause” will link an item of class XAttribute from the data model (xcore) UML as shown below marked with a red X. 

![sqllite](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/sql_lite%20class%20diagram.png)

The Xcore class diagram is based on a cutdown version of  Eclipse XCore which acts as a way to define the very basics of classes relationships and attributes in UML. Xcore has a published UML diagram behind it which we stripped down only to what is essential for RPMN..for example we removed its link to XTend which is an executable expression language….XCore text files can be visualised as UML class diagrams.

BPMN-Lite is based on a cutdown version of OMG’s BPMN standard which acts as a way to define how tasks should be grouped to improve understanding, and in what order they should run .  From the UML definition described in the  BPMN  OMG specification we stripped down (massively) only to what is essential for RPMN; for example RPMN has just 3 types of task, and allows them to be grouped in sub-processes, and order is defined by either an including or parallel gateway.

SQL-lite is a very cut down simplification of SQL

We also combine all these models into one model file stored in the Ecore format at 
https://github.com/eclipse/efbt/blob/develop/openregspecs/model/model/open_reg_specs.ecore

For historical reasons the file is, for now, called open_reg_specs (since RPMN is a way to create open specifications for regulatory artefacts)

We note that Ecore is a software-language-independent standard for model driven engineering which acts as the reference implementation for OMG’s EMOF (essential Meta-Object-Facility) standard. EMOF is a cutdown version of CMOF (Comprehensive Meta-Object-Facility). CMOF is the standard used to describe both UML and BPMN in OMG specifications. As a note, Eclipse Xcore  is a human readable text focussed version of Ecore , which can easily be converted to and from the ECore format.

There are a number of useful open-source tools built around the Ecore standard. For example frameworks   which will generate Java or Python classes representing the classes in Ecore files (Eclipse Modelling Framework and PyEcore frameworks)

Using the Eclipse Free BIRD Tools reference implementation  we can visualise the object tree associated with the RPMN text files if we want to, this is a nice addition but not essential for business users. The main purpose of the object tree is to allow a consistent way for technical users and technical software to interact with the artefacts, effectively standardising the machine-readable aspect of the standard. Enabling the creation of good tools for RPMN means we must have a good means for technical users to easily interact with the artefacts.

We show here an example of the object tree for the workflow module frtb_workflow_module. We can see that we navigated down the tree of composed objects on the left to find an object called GIRR_Risk_Factor of class UserTask. We then look at the attribute values of that class in the properties view at the bottom right. We note that one on the attributes is actually a reference to another object from the bird data model module (an object also called GIRR_Risk_Factor but of class XClass). We highlight these links is the following image, you can match the red crosses and the blue crosses:

![module_tree](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/module_tree.PNG)
 
We can also see that this object called GIRR_Risk_Factor of class XClass exists in the object instance tree associated with the data model module file:

![girr risk factor](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/XCore_GRIIR_RiskFactor.PNG)
 
The object instance trees are used in the Eclipse Free BIRD tools reference implementation to greatly facilitate code generation of other object-oriented languages, to create visual representations, and to support upload from other formats such as SQLDeveloper which is heavily used in the BIRD project.

The link between text files and object trees following the UML model
The grammar of all text formats for all artefacts are stored in an .xtext file.
Eclipse Xtext is similar in style to EBNF description of grammars.

Xtext files not only describe the grammar but also describe how a text sentence in the grammar is converted into an Abstract Syntax Tree (AST) where the AST is described as an object instance tree where the objects specifically are instances of the UML classes describing the artefacts (Xcore datamodel ,BPMN-lite etc)

The XText file for RPMN  lives at https://github.com/eclipse/efbt/blob/develop/openregspecs/dsl/org.eclipse.efbt.openregspecs.dsl.parent/org.eclipse.efbt.openregspecs.dsl/src/org/eclipse/efbt/openregspecs/dsl/OpenRegSpecs.xtext
Here we see one section which shows how a grammar rule links items of text to attributes of the UML model:

https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/select.PNG
 
The Xtext file refers to the data model via the open_reg_specs.ecore file…amazingly just these 2 quite short files together are enough to autogenerate most  of the Eclipse Free BIRD Tools reference implementation of RPMN including its smart navigable text editors, code generators and visualisations.

The format of XText files is described here https://www.eclipse.org/Xtext/documentation/301_grammarlanguage.html
Eclipse Xtext does come with a set of open source tools (written in Java), but we use it in the specification to show how a grammar is linked to a UML diagram which can contain items of the AST.

We note that the related project TextX ( http://textx.github.io/textX/3.0/ ) has a set of open source  tools (written in Python) which do a similar job.

Given the open-ness and long-standing adoption of the XText standard we consider it to be a good means of to describe the link between UML diagrams which can contain items of the AST and the textual grammar.

Practically, we also have already excellent tools available in Java and Python.

We could argue that the use of XText gives some advantage to RPMN language support tools written in Java or Python as they have useful open source  tools already built around the XText standard. But it is possible to write these in different languages also .

We note that for both Java and Python tools using Xtext we have great examples of code generation from the AST produced by the grammar…and we use this in practice to convert from our basic Xcore-lite  data model  into other languages (like Java, Python, C-Sharp, Scala, XBase)…so even Java or Python RPMN Tools can be used to create runtimes in C-sharp, Scala, etc.

# Lineage model
RPMN has an unrivalled lineage model, which has been a design goal from its very inception and never compromised on. It is based on only the basic concepts of the object-oriented paradigm, and the concept of derived versus non derived objects, and the concept of lists of objects.

## What is Object Oriented Paradigm
In the object-oriented paradigm, we define classes and attributes and operations. The operations are limited in terms of what inputs they can use in their executable logic….they can only use the attributes defined in class, and any parameters passed to the operation. 

Attributes in classes might be numbers or strings or dates or a member of an enumerated list.

Classes might have a composition of (contain) 1 or more objects of another class (contained objects can only exist within a containing object)
Also attributes might be associated with (refer to) 1 or more object which is an instance of  another class . 

We can create instances of the classes (called objects) which have real values for the attributes…the classes themselves just act as cookie cutters for the objects.

Eclipse Free BIRD tools contains a very generic simplified object-oriented language (a subset of Eclipse Xcore), which is not executable and only covers the very basics of classes, attributes, and relationships, and enables easy code generation of other languages like Java or Python. The basics of XCore are described here https://wiki.eclipse.org/Xcore

## Derived and Non-Derived Entities

In RPMN we split our entities into derived and non-derived entities.

Derived entities contain attributes which are derived from attributes of other entities via operations.

The names of entities which are derived entities, end in the text “_derived”.

For each derived entity we will have a relationship to the objects it was derived from (which would be instances of another class). This might be a 1 to one relationship for simpler regulation like FinRep (e.g party-> party_derived), but could also be 1toN or Nto1 for things like netting or splitting or matching which occur a lot in the CoRep regulation.

Visually we might choose to show derived entities in red and non-derived in yellow with a grey line between a derived entity and the entity it was derived from. 

We may want to add the attributes underneath in yellow boxes, note that for the derived entity we do not show here the relationship attributes (as these are reflected by the grey arrows) but in the non-derived entities we do show the relationship attributes (like The Risk Factor in this example, which provides a link between the Delta_sensitivity entity and the GIRR_risk_factor entity).

Note that in the attribute names, in the yellow boxes we replace underscores in the names of attributes with spaces, this makes the display much more readable. The actual attributes are not allowed to have spaces in their names, as described in the “naming conventions and restrictions” section of this document

There is an interesting case where we might want to choose to reflect visually some relationship attributes as attributes in the derived entity , this is a special (optional) approach to processing which is described in a separate section of this specification called “referenced Objects as calculated  attributes”

Note that it is possible in multi-step regulations like CoRep that we will have derived entities derived from derived entities so that we can keep full track of lineage.

![lineage grey](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/linege_grey.PNG)
 
For each attribute of a derived entity we add an operation, with no parameters, for calculating it, we use the same name as the attribute but with the additional text “_default”…we will show later in the “scenarios” section of this document that there might be multiple scenarios for creating one attribute, and we will show how we deal with that later…for now we focus on this default scenario. Optionally this can be filled in in the text representation for executable transformations and follows the basic rules of OO paradigm to determine what other attributes it can use. The operation can use any other attributes from the same derived entity, or attributes from the related objects. The logic is written as a string in quote marks and can be in any OO language, we will see later that it is quite easy to generate working code in that language.

Note that we can use language specific editors to write and check that executable code.

In the following example we have the operations which only ever refer to the attributes of the class or to attributes of the associated object called theRiskFactor or the associated N objects called theDeltaSensitivities.
 
![code example](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/code_example.PNG)

We note here that the operations are designed to calculate the attribute with the same name. 
Visually we might choose to show a red line between derived attribute and the source attributes used in the function like so:

![lineage red](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/lineage_red.PNG)
 
This is showing attribute lineage, we note that we are showing also the entity which the attribute belongs to which is an important part of the lineage which is not captured if we model operations in isolation from  where their parameters come from (such as standalone BIRD VTL operations, outside of the context from where they are called, or SMCubes Variables to SMCubes variables regardless of their cube in BIRD). Transitive lineage also gives true lineage of derived fields calculated from derived fields (by “following the red lines”) as described in the transitive lineage section of this document.

We can also note that there is an order required in calculating derived attributes, e.g. we cannot calculate Weighted_GIRR_delta_sensitivity until we have calculated GIRR_delta_risk_weight. This order is specified in the service tasks of the workflow modules, since each service task relates to the derivation of one of these attributes (see workflow example above from the visualisation section)

We note that all operations are side-effect free and immutable, i.e.   they do not set any variables other than the one they are assigned to set (and they only set it once per object, and nothing else sets/amends that variable) and they do not use any other variables outside of the limited scope that they are allowed to use.

## Entity Lists

For each entity, we have a second entity that contains a list of those entities and has the same name as the entity except that the name is appended with “_BaseTable”  or “_DerivedTable” (depending on whether it is a derived entity or not)

For a “DerivedTable” it will have an association to one or more other entity list which is used to create that list…in the basic case we have 1 to 1 relationship and we create one derived entity for an associated  non -derived entity (e.g. Party and Party_derived in the BIRD data model). But we have other cases like netting/matching/splitting where we have Nto1, or 1 toN relationships, potentially to more than one other entity list. By convention we start the name of those associations with source lists with the word “source_”

We also have an operation for creating the list of derived entities from the source lists of entities. This is often a simple case of creating one item in the list for each item in a single source list. It can be more complex though such as here in the FRTB example where we filter and net things:

![table creation](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/table_creation.PNG)
 
Note that it clearly makes sense that this operation to create the list of derived entities, from other list(s) should be run before the derived attributes are set on the newly created objects. As a convention, in our workflow, the running of this operation is depicted by a service task that created the id of the derived entity.  

We can show the lineage from this operation by putting green lines between the entity and the attributes that were used from items in the list like this:

![linege green](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/lineage_green.PNG)
 
 So, for example if we were netting a set of trades by currency, then our function to create the new objects would need to look at the currency field of each object in the source list. We can then say really that any attribute in the new object is based not only on the attributes from their operations (reflected by red lines) but also from the green  lines as the object never could have been created in the first place without that field (currency in this example)

Note that this operation should actually set the attribute which represents the id when it creates the object.

The other extremely important thing done by this operation is that it sets the association between the newly created derived object and the existing objects from the source list(s) that can be used in the calculation of the other derived attributes of the object….this is what gives us excellent attribute AND data lineage as we are building up a relationship between the objects used to create new objects with a knowledge of which fields were used. When we have actually run the calculation we can show the list of  objects visually as tables, and show these relations between objects as lines as follows (we are here linking objects to objects, visually we are putting a line to the id field of the linked objects) because of the similarities to Excel we like to call this Row lineage, we are showing where which rows in source tables were used in the creation of rows in a target table:

![row lineage](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/row_lineage.PNG)
 
Since we know that the calculation of attributes is from specific attributes of these source instances/rows we can show that lineage also, we could show for all cells  which would be quite a busy diagram so we  show just 2  cells here. 
 
![cell lineage](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/cell_lineage.PNG)

There are probably  better ways to show this information (such a visualisation would get pretty busy for a lot of data). We note that the cells used to derive a cell, are always in the rows that are used to derive the row associated with the attribute/cell. 

We note that we like to call this lineage “Cell lineage” as it is very similar to the concept of excel formula (since we know the formula for creating the row from the operation that is calculating the attribute)

Note that we like to call row and cell lineage “Data lineage” as opposed to “Attribute Lineage” since it is a post-execution concepts. Attribute and Data lineage are related as we see in this 20 second  visualisation https://www.youtube.com/watch?v=YVgpGv_PK4U

For completeness, we do allow the setting of other attributes in the created object at the point where we are creating the object instances. For example, if we are creating more than one item from each source item (like cashflows from a security, or creating notional positions from derivatives for CoRep’s market risk regulation) we might want to populate an attribute called index at this time. Order is something that might be set like this also (like ordering size of exposures to get the top 10 large exposures for COREPs large exposure report).… we note that to calculate order we needed to have the full set of items from the source list, so it is only really possible to do that at the point of instance creation.

Visually such attributes can be coloured in red since they are not following the same lineage rules as the other attributes… 

![order example](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/order_exmple.PNG)
 
we note that to calculate order we needed to have the full set of items from the source list.

## Transitive and divisible lineage

### Transitive attribute lineage  

Note that it is very common in CoRep to have multiple steps of processing required in order to populate a template. This occurs in FRTB but we have only showed the first step in our example for now. Multiple steps can be shown as derived entities which have as their source other derived entities. Typically in industry solutions it is hard to show the lineage for these CoRep calculations , however the lineage properties  of RPMN make it easy. For any attribute in a derived entity, we can say that the it is dependent on the attributes of its source entity that are pointed to by red lines, and also those pointed to from the associated  derived entity by green lines. If the source entity(s) are themselves derived entities, then we can recursively apply that process to find out what non-derived attributes the attribute is based upon.

### Divisible Attribute lineage

Since we know the operations associated with red lines and green lines, we can create a cutdown version of processing for just one attribute (or even multiple attributes). We noted previously that for a generation rule for one report we can represent this as a set of derivation translations (which are the operations). So, from this we could consider for one report, or even one cell in a report, what is the subset of non-derived fields required, and the subset of logic required. This is extremely powerful for several reasons. 

First, divisible attribute lineage helps us to understand or debug logic for a report or report cell by throwing away hundreds of items and operations that are not needed for that task so we can see the wood for the trees.. Divisible data lineage also provides a neat way to focus on just the calculations and intermediate calculated values that were used in the calculation of a report or report cell.

Second, we can take an incremental approach to data mapping from a banks data to the regulatory data model. So at first a bank can map just the data required for report 1 by using lineage to  get the subset of fields required for report 1. This can be checked and reviewed before mapping further fields. A common finding when banks try to map all required data as a “big bang” exercise is that they try to map everything before running the logic, and then on the first run of the logic  almost everything falls over or gives mostly unexpected/empty results, and then a lengthy and expensive debug process follows for the next 6 months.

Thirdly, it is important to note that not all banks report all regulations and all approaches for each regulation, and that they may even use different systems for some regulations if they are confident in existing systems. So a bank might report COREP but use the maturity ladder approach for market risk and not FRTB for market risk. Or they might use an internal model for all of market risk, or they might have a small trading book and therefore have a waiver so they don’t need to report market risk, or they might have spent so much time invested in an existing product from COREP market risk that they decide to do that part of COREP with a separate system.

Since we have transitive and divisible attribute lineage, we can find the subset of fields required for a bank’s subset of reporting requirements…there is no point in a bank providing all the fields required for FRTB SBA to a data model if they don’t need to report FRTB SBA.
For anyone involved in regulatory reporting it is a life spend mostly determining what is the long line of processing to determine how a number should or did get into a box..if we can just show the lines that saves a lot of time and effort.

We highlight this with an old example from an earlier revision of RPMN. Here green lines where described as yellow dotted lines, and green entities were final outputs required for reports, and I this example we put the non-derived entities at the top of the diagram not the bottom. We see in this example that we greyed-out anything not required via transitive lineage for one of the report cells to show the concept of divisible attribute lineage.

![divisiable](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/DD_Vismode.PNG)

# Code generation

We noted before that by using XCore as the skeleton for object-oriented classes we can put code as text strings in any OO language to describe the operations… in the Eclipse Free BIRD Tools reference implementation we use a language called XTend  (https://www.eclipse.org/xtend/index.html) which actually works well with XCore syntax for classes. 

Since we have the object instance tree for the AST of the XCore text it is surprisingly easy to traverse this to make code in the object-oriented language of your choice. A common way to do this is with a templating language. 

The out of the box java tools that come with Eclipse XText provide a hook for doing this code generation process and promote the use of Eclipse XTend templates https://www.eclipse.org/xtend/documentation/203_xtend_expressions.html#templates 
and we do this in the reference implementation in the following file : https://github.com/eclipse/efbt/blob/develop/openregspecs/dsl/org.eclipse.efbt.openregspecs.dsl.parent/org.eclipse.efbt.openregspecs.dsl/src/org/eclipse/efbt/openregspecs/dsl/generator/OpenRegSpecsGenerator.xtend

In this generation we need to 2 things

1.)	Traverse the object instance tree of the data model modules to create the class files in the target language (e.g. Python or Java or Xtend)

2.)	Traverse the object instance tree of the workflow modules, to run the operations of the class files in the correct order…note that the 
operations take no parameters, and they are used to set the attributes with the same name as the operations.

We show here the 24 lines of code that was required for step 1 in the reference implementation to show that it is not too tricky:
 
![code gen](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/code_genaration.PNG)

A 20-minute demo showing the execution of the executable FRTB transformations is available at https://youtu.be/DtlwacMIaSM

Note that instead of generating straight Java or Python, we prefer to generate structures that are understood by frameworks, whereby the frameworks can autogenerate lots of stuff for us like user interface forms, data validations, automatic persistence, and others. In the case of Django this is done by creating annotated Python classes with a particular set of annotations. For Eclipse Modelling Framework this is done by creating XCore with the Xtend extensions, which in turn autogenerates persistence, visualisation and data validation components in Java compatible with the Eclipse Modelling Framework (and its many extensions)

# Scenarios and Tests
When we derive a derived attribute, we can consider that there might be a few different scenarios for how it is derived according to certain circumstances or edge cases. In RPMN we allow these scenarios to be defined so as to make the description of requirements easier, and to give the tests a cleaner definition of coverage, and to simplify lineage in the case where we are interested in a particular subset of possible scenarios.

## Scenarios in workflow

In our workflow module we note the scenarios that can be associated with the derivation of an attribute. Here is an example from FRTB where we have a scenario called “default” used where the GIRR Risk Factor is not of type “Inflation”, and a second scenario called “inflation” where the GIRR Risk Factor is of type “Inflation” (in this case we are going to default the tenor to zero)

![scenario inflation](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/scenario_example_inflation2.PNG)
 
We note in the description of the scenario a data condition where this scenario should apply. And we note the required attributes for the calculation for each scenario (it happens to be the case that there are no required attributes for our inflation scenario as the desired behaviour is to default the tenor attribute to zero). Note that this means we have information about lineage without needing to define the executable code.

## Scenario Operations 
In our data model we create an operation for each scenario, the name of the operation concatenates the name of the derived attribute and the name of the scenario as shown here, optionally we can put executable code in an object oriented language of our choice as a string.:

![scenario code](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/scenario_code.PNG)
 
We also have an operation which returns  the name of the scenario that should be run. The name of the operation concatenates the name of the derived attribute and the text “_scenario”.  Optionally we can put executable code in an object-oriented language of our choice as a string to reflect the data condition. For example:

![sceanrio choice](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/scenario_choice.PNG)
 
## Visualisation of scenario lineage.

We noted previously that we may want to use red lines to show the lineage from a derived attribute to its source attributes. Technically its source attributes are the union of the required attributes for each scenario, plus any attributes that were required in order to determine which is the correct scenario. We note that these items are available in the workflow module description as required attributes, and the left had side of data-constraints. If we optionally choose to write executable code, we should only use the required attributes mentioned in the workflow description in order to keep things consistent. We note that we do not need the executable operation in order to know the lineage.

There is an interesting case where we may want to focus on one scenario, or we may know that a reporting bank never uses a particular scenario. In which case we could display lineage in this case by ignoring the required attributes that came from unused scenarios.

We also may want to use the below visual conception of lineage whereby we show the lineage of each scenario specifically. This example below is from an old slightly out of date example of RPMN. Here we are showing output layers and their attributes in light green, and their selection layers in dark green. We show derived attributes in light yellow boxes, and for each scenario of the derived attribute we show this as a dark yellow circle. We show non derived entities and their attributes in red boxes. Then we show the lineage between a selection layer and the attributes with lines, and we show the lineage between scenarios and other attributes (derived or non-derived) with lines. 
 
![full lineage](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/full_lineage1.PNG)

Conceptually we could just choose one selection layer, and a subset of scenarios, and show the lineage just for that (and usefully know the subset of non-derived fields required for that particular case)…this selection can be contained in what is called an E2E scope which is  described in the next section. We show such a selection below for one selection layer and all related scenarios by removing anything that is not pointed to. 

![lineage filtered](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/full_lineage1_filteres.PNG)

Scenarios in tests, unit tests and E2E tests.

In our tests, described in test modules, we highlight which scenario(s) we are testing in any test.

Tests of derivation transformation rules describe the inputs and expected results of a derivation transformation for an attribute (which in our workflow is defined as a ‘Service Task”). We have seen in our lineage section that we know the required attributes, and which source entities they are from. So in our tests, for each source entity we create a csv file which has the names of the entities attributes as a header. For each required field we populate some data in the csv. We call these files input files. We note that where an attribute in a derived entity has a dependency on another attribute  in the same derived entity, then we also have an input file for the derived entity with the required fields populated.

We have another csv file for the derived entity which has the names of the entities attributes as column headers. We call this the “expected results” file and it should populate values for the derived attribute that we are testing.

Each test also has a scope. We can have a UnitTest Scope or an E2EScope (End To End Scope). If we are just testing a derivation transformation rule we will choose UnitTest Scope. This will describe the scenarios that we want to include in the scope, and so therefore we can have a test that is limited to a particular scenario.

The following example shows a test for our default scenario for the tenor attribute:

![tenor test](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/test_tenor_default.PNG)
 
For generation rules we use an E2E Scope, since we are going all the way to the End of processing (to produce the output layer data required for a report)..this allows us to specify the output layer, and the particular selection layer that we are testing. Here is an example:

![e2e test 1](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/e2etest1.PNG)
 
Note that the inputs are from the entities associated with selectAttributes and where clauses  in the generation rule, so in this example it is just one entity ,i.e the Netted_delta_sensitivities_per_risk_factor_and_tenor_derived entity from the GIRR_Net_Sensitivity_Layer selection layer described in the generation rules below :

![generation layer](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/generatin_layer_for_test.PNG)
 
Note that here our source entity for the generation transformation rule is a derived entity. In some cases it is nice to show a test has the non-derived entities that were used to derive the derived entites….this is then truly start to finish and desirable by some banks who like a “test boundary” that starts with non-derived entities and ends up with end results, so that  we show end to end processing in a test boundary understood by users who probably  only ever populate the non-derived tables.

If we are to do this then this means that we will be exercising more than one derivation transformation rule, and potentially only selected scenarios for those derivation tranformations. 

To this end , E2E scope can also used for this case and can specify a list of scenarios like this:

![multiple sceanrios](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/e2e_scope_multiple_sceanrios.PNG)
  

# Optional - Referenced Objects as calculated attributes 

[To be reviewed and completed with an example, this section delves deeper into object oriented concepts, and may need to be simplified for readers not familiar with object oriented concepts.] 
  
For reference in this discussion, we show again our lineage visualisations. 

In this previous lineage diagram, we showed that our derived entity has a link to the source entities.
 
![grey lineage](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/linege_grey.PNG)

we saw previously in the data model module these links are described as “referred to” entities within an entity. 

https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/referrs_to_entities.PNG
 
In Object Oriented terminology, these (and the other attributes of the class) are called instance variables, this is because they will have a value for each “instance” (object) of the class 

Note that Delta_sensitivity and GIRR_risk_factor are both Classes/Entities and so these attributes are referencing (pointing to)  other objects of those classes .Note that [0..-1] here  means that we are pointing to a list  of Delta_sensitivity objects and [1..1] here means we are pointing to exactly one GIRR_Risk_factor object.

We showed this linkage of objects previously as  

![linege rows](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/row_lineage.PNG)

These 2 “reference” attributes were set in the code that created the List/Table object that contains the list of derived objects : in this case it was 
 
![creat table](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/table_creation.PNG)
 
Note that the other attributes of the class (shown as yellow boxes) are not references to objects but are usually of type String, Double (Numeric) , or take a value from an enumerated value (such as Currency) …we call these primitive types. 

Now we note that the 2 “referred to” instance variables can be used in the executable code of the operations used to calculate the other attributes as we see below, at which point we use the “.” Symbol (sometimes called de-referencing) to access individual attributes of these objects. We can also use .get(n) to get the nth  item in a list of objects. 

![used references](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/used_reference_entities.PNG)

We also showed visually this link between attributes of the derived entity and the items they used from objects of the referred entities. For example we see below, that since Netted_Delta_sensitivities_identifier  references theRisk_factor.risk_factor_indentifier and the DeltaSensitivities.get(0).tenor, the it has a red line pointing  to those 2 attributes in the visualisation below.

![red linege](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/lineage_red.PNG) 

We consider in this section a special case of processing where we allow calculated attributes (the yellow boxes) to be references to objects instead of just primitives. To enable simple lineage, we restrict this to the case where they are references to non-derived entities. 
We also allow the case where such an attribute of a class may have a type (such as Risk Factor) and the reference stored in the object could be to an object of any subclass of that type (again restricted to non-derived entities). 

This optional approach allows greater abstraction, which in some cases simplifies things, and in some cases adds more complexity.  It allows us to create concise and maintainable  translations on datamodels which  have the concept of inheritance, which can be nice or can be confusing depending on the experience of the user. The approach also takes us a bit further away from the analogy to excel that we have in row lineage and cell lineage, and also means that we need to add the concept of “class type” into our Object to CSV translation to deal with the case of one attribute containing objects of different subtypes. So that approach is optional…and It’s use will highlight the relative  pros and cons of such an approach.
We will highlight the visualisation of this with a worked example [ to be completed]
 

# Linking to regulations/requirements

At the start of our workflow modules we can describe any links between workflow  activities   and sections of  regulatory text or additional business from our requirement_ text modules.  The workflow activities are the tasks, subprocesses or scenarios.  We call each link an activityTag. For example below we describe a link from the Service task for calculating the tenor attribute  to 2 regulatory references .

![tsk tag](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/task_tag.PNG)
 
This link can followed easily in the smart text editor/navigator in the reference implementation. 


# Object to CSV transformations

To enable the running of the tests in RPMN, we need to describe how a CSV format should be used to create an object.

All objects of an entity (e.g. the DeltaSensivity entity) are contained in a single list named after the Entity (e.g. DeltaSensitivity_BaseTable). This means that we can have one csv per  lists (e.g. DeltaSensitivity_BaseTable.csv or  GIRR_RiskFactor_BaseTable.csv) , and then one row per object in the list.
So how do we represent an object as a row in the csv file?

First by convention we have column headers which match the attribute names in the entity.
It is fairly straight forward to consider how the attributes of primitive types (String, Numbers, Enumerated Values) of an object are  represented in rows of a CSV file, these are just the text representation of the value, such as 10.0, USD, “GIRR Risk Factor 1”.

This is a bit trickier for the referenced attributes, especially when they may be describing 1 to N relationships. Note that these references are always to objects that will be in another list (and so another csv file). 

We use a convention here where for 1 to 1 refences we use the unique id of the object. For example “Delta_Sensitivty4” would be used to show the relationship described by the lowest  line in this lineage diagram below…this is enough information to create an an-memory object in an object oriented language like Java or Python because we know clearly that the type of the object is a reference to a DeltaSensitivity, and we know that all DeltaSensitivity objects, are show in the file DeltaSensitivty_BaseTable.

We note that in our data model modules only one fields can be described as the ID field, for convenience it makes sense to make this the first column in our CSV files.

![rows linege](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/row_lineage.PNG)
 
We also have the case (as per above) where we might have a 1 to N relationship, such as the highest line in the above lineage diagram. Here we use the convention of listing the id’s in square brackets such as [GIRR_Risk_Factor1, GIRR_Risk_Factor2]

This  becomes a bit more complicated if we allow for the optional situation of allowing “ Referenced Objects as calculated attributes”  AND allowing an attribute to contain 1 objects of one or more subtypes of the attributes type…the complication comes from not knowing exactly which file to look up the identifier if we don’t know which subclass was used for the referenced object. Here we have a convention of prefixing the referenced Id with  “object:className:”  such as “object:DeltaSensitivity:Delta_Sensitivty4”

[TBC: Add some examples]


# Translation to RPMN from existing Formats
[TBC]   
Object Instance Trees again

Code independence and porting

Example , load from BIRD to RPMN in Python

## Disjoint Subtyping 

[TBC]   
 We note in the FRTB example that we do not have Disjoint subtyping but this is currently  common pattern used in parts of the BIRD Logical DataModel . We believe we can represent this following this pattern: https://en.wikipedia.org/wiki/Composition_over_inheritance we look to address this in the translation from BIRD to RPMN in Eclipse Free BIRD Issue 

## Combined primary keys
[TBC]   
We note in the FRTB example that we do not have combined identifiers but this is currently  common pattern used in parts of the BIRD Logical DataModel

# Naming conventions and restrictions
[TBC]   
There are a few rules to follow in text formats, most of these are common in modern languages, and relate to naming of identifiers (e.g. starts with a letter, contains no spaces), and restriction of special characters including circumflexes, graves and acutes.

# Licencing and the lineage of intellectual property rights.

[TBC]   
As a project governed by the Eclipse Foundation, with its clear IP governance procedure, users have peace of mind in using it.

Co-pilot example – bad IP lineage -no contribution license agreements

Oracle Java Example – sudden chaotic change in licensing

Oracle vs Google Example – copyrighting API’s

SCO Linux example – destruction of credibility through legal case from a major player.


