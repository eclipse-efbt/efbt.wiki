# A process focussed description of what happens to run a VTL program on Input data

Here is an overview of the processing required to run a VTL program on Input data, below we will go into more detail about each stage.

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/process_focus.PNG)

## Importer
Import information from BIRD Access DB regarding Transformations, Mappings, Cubes, Domains, Members, Variables etc. into the model, stores them as XML.

Code location : org.eclipse.efbt.importer.birdaccessdb + org.eclipse.efbt.importer
VTL Parser + Lineage Model Creator

The VTL Parser is an Antlr (https://www.antlr.org/) based Parer which allows us to access the Abstract Syntax Tree (AST) of Transformations written in VTL. 

The AST is a set of nodes in a tree structure which are easier for programs to work with than lines of text.  From the AST we create the Attribute Lineage Model. 

Note that the Attribute Lineage model follows a particular ‘model of computation’ which gives us excellent lineage abilities and flexibility, and simplifies fast parallel processing of the calculations. We are in affect translating a VTL program precisely into this compatible model of computation, which will produce the required results and intermediate results of a VTL program.

Code location: org.eclipse.efbt.parser.vtl + org.eclipse.efbt.model.platformcalls.PlatformCall + org.eclipse.efbt.model.util

## Code Generator
From the Attribute lineage model + Input data (such as loans and counterparties) we create a set of Scala files which we typically store in org.eclipse.efbt.scala_output which also contains 3 very short Scala files which act as bases classes.

Code location: org.eclipse.efbt.generator.scala + org.eclipse.efbt.model.util org.eclipse.efbt.model.platformcalls.PlatformCall 

## Code Execution
We execute the code which creates an instance of a Data Lineage Model. 

The data lineage model contains the results of running executing the Attribute Lineage model, and all intermediate results, and even source data. 

It also contains all the lineage information , in a way that the data lineage can be viewed in a way completely familiar to any beginner user of Excel as cells in tables and formula that use other cells as input.

Note that here we are allowing users to look at the calculated results using the model of computation familiar to Excel users.

Currently the Data Lineage model is stored as XML, an in-memory representation as EObjects is created by deserializing the model form XML to Java Objects.

In the UI we show the whole model which is fine for test cases with a small number of transactions. For a million transactions it will not be possible to display this on screen, so a method of ‘traversing’ the lineage model would  be needed, so that we can drill down through the lineage in controlled steps so that we are not overwhelmed with information on screen. 

We can also consider if EObjects and XML are the most efficient method of storing this result, maybe we don’t need to persist this result to file at all and just an in-memory representation would be suffice, this would speed up processing by avoiding input/output to file. 

Since we are following a computational model with a completely functional style, we could consider a lazy evaluation approach also. 

Code location: org.eclipse.efbt.scala_output


The Lineage Models + Models of Computation.





