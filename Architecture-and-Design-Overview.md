# ! currently under review as code has changed to have more component focus

# Eclipse Free BIRD Tools design
At a high level we can say that the Eclipse Free BIRD Tools follows the Model View Controller Architecture. https://en.wikipedia.org/wiki/Model%E2%80%93view%E2%80%93controller

•  The model is responsible for managing the data of the application. It receives user input from the controller. 

•  The view means presentation of the model in a particular format. 

•  The controller responds to the user input and performs interactions on the data model objects.

We can visualize the architecture like this:
![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/architecture.PNG)

Our persisted model is stored as a set of XML files which follow a specific set of XML Shema Definitions (XSD’s) and can be serialized/deserialized into in-memory Java objects using the Eclipse Modelling Framework. 

The model is described in more detail in the model section of this document. Note that part of our model is imported from the BIRD MS Access Database, other parts of the model are created by the Controller Utility Classes in response to user requests to create or run Attribute Lineage Models. 

The import from the BIRD Access DB is done by the java class org.eclipse.efbt.importer.birdaccessdb.BIRDImporter.


## View: Read only visualizations

The Visualization View uses  queries on the Model to receive relevant  information from the model and visualizes the model according to what the user wishes to see, this is like looking at the model from different viewpoints (e.g. high level view , detailed view, technical focussed, business user focussed etc) . 


The visualizations view uses the Eclipse Sirius plugin for The Eclipse Rich Client Platform ( https://www.eclipse.org/sirius/ ) An example of a Sirius visualization is this one , they describe the results of the query (which will be a set of Objects) in a useful way, clicking on an element of the visualization will usually display some properties/attributes of the object which that visual element is related to.

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/simpleLineageView.PNG)

 
The queries are often described in a language called Acceleo Query Language ( https://www.eclipse.org/acceleo/documentation/ )   (which is a user friendly implementation of the OMG standard ‘Object Constraints Language’ optimised for use with Eclipse Modelling Framework ) which is very  good for querying objects. 

Also, some more complex queries on the model are done programmatically by Java utility classes stored in a package called org.eclipse.efbt.model.util. 

Note that the configuration of Sirius to describe how query results are visualized, and what some some of the queries are, is stored in a declarative way in the  file description/efbt.odesign  in the org.eclipse.efbt.model.design project. The same project has the file src/Services.java, which acts as a bridge to call the more complex queries described in the the utility classes.


The utility classes expose only a subset of its behaviour to be called (following the Façade Pattern https://en.wikipedia.org/wiki/Facade_pattern) so that it presents a clean interface. 
Issue 21, “add a webservice API”, https://github.com/eclipse/efbt/issues/21 aims to expose the querying of the model as a web service so that the behaviour is not coupled to being called from Java programs only, and to make the functionality easier to be called from web applications.

Also in a web application it may be better to navigate large models by having the user ask for sub parts of a model (e.g. show me the dependant nodes of this one) or by loading just the part of the model currently required for viewing on screen, a web application might look very different from the Eclipse Rich Client Platform application which takes the approach of being a modelling workbench with and IDE feel to it.
 
## Controller : running processes to manipulate the model
The controller is written using a command pattern (https://en.wikipedia.org/wiki/Command_pattern) , we create an object of class ‘Platform Call’, we call the function executeCall(PlatformCall call) in a  class called PlatformCalls in the package org.eclipse.efbt.model.platformcalls .

 This function delegates to other Java classes in the package called org.eclipse.efbt.model.util .
We plan to expose the controller as a webservice also so that the behaviour is not coupled to being called from Java programs only, and to make the functionality easier to be called from web applications.

The main activities of the controller are currently to:

1)	Create an Attribute Lineage Model from the Bird Artefacts (like the VTL transformations, and mappings)

2)	Run the code generator which reads the Attribute Lineage Model and some input data (like loans and counterparties) and produces a program in an executable language (currently Scala) 

a)	The code generator uses and Xtend Template ( https://www.eclipse.org/xtend/documentation/203_xtend_expressions.html#templates ), which is in the org.eclipse.efbt.generator.scala project, org.eclipse.efbt.generator.scala.templates.JavaBeanTemplet.xtend

b)	Note that the input data, like a specific  5% loan and a AAA counterparty, is used to generate code also, so we actually create a Scala class which represents that input data. This is fine for test data which may include 10 transactions, but does not scale well to millions of positions in a production environment. Issue 22 “Load Input Data from an External Source”( https://github.com/eclipse/efbt/issues/22 ) addresses this to move to a way of getting data from an external source, perhaps from a relational database or more common input format.

3)	Run the generated code , which creates a data lineage model with the results and all the data lineage information about the results.

## Direct View and  Manipulation of the Model : View+Controller
As we are using the Eclipse Modelling Framework, we can directly manipulate the model with the Eclipse UI for Model editing. 

This can be useful if we want to know and amend our model precisely, but provides a very low level technical  view of our model as opposed to neat abstractions according to a particular view point, and changes are also at a low level opposed to  changing the model as per a particular controlled use case. 

The implementation of the direct manipulation is quite tightly coupled to the Eclipse RCP platform. It uses a set of code generated form the Ecore models and stored in a package know as EMF.Edit. There are many examples of getting the equivalent to work in a web framework, such as JSON forms and a number of initiatives in EMF.cloud project and EMF Rest. 

These can be looked at if this behaviour is required, however it is better if it is just not used. Currently the “Direct View and Manipulation” approach  is used for providing example data on which to run VTL programs (like a specific  5% loan and a AAA counterparty), however this functionality is planned to be removed as part of Issue 22 “Load Input Data from an External Source”( https://github.com/eclipse/efbt/issues/22 ) .

Since we want Eclipse Free BIRD Tools to easily integrate with web front ends we are ensuring that this direct manipulation of the model is not required to run the functionality of the application.

An example of direct manipulation of an attribute of a model instance (value = 5000)  is shown here, it uses the concept of property editing which is quite common in many applications:
![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/direct_manipulation.PNG)
 


## The Model
Since the model makes use of the Eclipse Modelling Framework (https://www.eclipse.org/modeling/emf/) , it is very useful to have an overview of this framework and its terminology to understand the model used in Eclipse Free BIRD Tools.

We don’t use very complex features of this framework, the most important thing to understand is what we call a model, and what we call a model instance, and how we store and represent models and model instances. Note that some people use the terms metamodel, or M2 model, but we will stick to model and model instance for consistency.

## What is a model
A model is an abstract description of something. It can be expressed in UML Class Diagrams, so for example we have from the Eclipse Free BIRD Tools diagrams the core model, 

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/core_class_diagram.png)

which says, amongst other things , that a VARIABLE is associated with one  domain, and that a MEMBER is associated with one DOMAIN. 

This particular model is representative of  the SMCubes Information model used in BIRD and described at https://www.ecb.europa.eu/stats/ecb_statistics/co-operation_and_standards/smcube/html/index.en.html.

Note that the Classes in the model have associations with other classes and that classes have attributes.

Classes could have methods/functions /operations associated with them, but we never add these in Free BIRD Tools because we don’t want to mix behaviour into our model.

## What is an Ecore Model

Ecore is a reference implementation of Essential Meta Object Facility which is an Object Management Group (OMG) standard for model-driven engineering.
Basically it is way of defining the classes and their associations and attributes, we build an Ecore model (which has EClasses) like this in the Eclipse Modelling Framework tooling for Eclipse.

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/ecoreExample.PNG)
 

The Ecore file itself is stored as an XML file following a particular structure.

From the Ecore file we can generate a Java class for each EClass, so we can have Java classes like VARIABLE and DOMAIN. We can then create Objects which represent instances of the class (e.g. a VARIABLE with name attribute set to “CountryOfResidence” with an associated Domain Object with a name attribute set to  “Countries”) . 

Also we can generate an XSD File from an Ecore file which describes an XML schema for storing instances of the classes. The XSD associated with the Core Model looks like this :

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/xsd.PNG)

 

So we can see that the same model can be described in interchangeable ways using UML, Ecore, Java Classes or XSD as represented below:

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/ecorUMLJava.PNG)
 
It is important to note that an association of a class to another class could be described as ‘reference’ or ‘containment reference’ in Ecore. In UML this is equivalent to saying association or composition. 

## What is a model instance
A model instance is a concrete instance of some classes (e.g. a VARIABLE with the name attribute set to ‘CountryOfResidence’ with an associated Domain Object with a name attribute set to ‘Countries’) .

 Within the Eclipse Modelling Framework these can be created and manipulated in memory using the Java classes generated from the Ecore description , the classes will be named like  VARIABLE and DOMAIN, all of these classes are subclasses of a class called EObject. 

The Eclipse Modelling Framework provides a serialization mechanism so that we can store these in-memory instances in a persistent way. 

The framework is flexible so you could write your own serialization layer, but the most commonly used serialization method is to store instances as XML. 

The framework has 2 out of the box XML serialization mechanisms, one is called XMI which we don’t use, the other is just called XML , and it serializes model instances into XML files which follow the schema of the XSD files generated from the Ecore model (e.g. the core.xsd XML Shema Definition pictured above). 

The XML serialization mechanism is used since XSD and technologies to manipulate XML files that follow XSD’s is more common than XMI. 

Because the XSD files contains all the same information about classes that was stored in the  ECore model, it would be possible to use our models without using Java, Ecore, and the Eclipse Modelling Framework at all…however it does make our job easier.

