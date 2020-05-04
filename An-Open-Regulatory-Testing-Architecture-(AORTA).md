# An Open Regulatory Testing Architecture (AORTA)

Aorta is a framework designed specifically for the challenges of testing regulatory calculations, specifically it is designed for testing any calculation engine which runs the logic of the  ECB’s BIRD project. The BIRD project covers multiple European regulations, with one datamodel. Given the wide scope of the BIRD project, AORTA may well be useful also for testing many other regulatory calculation engines.

AORTA takes a model driven approach, describing all testing artefacts and their relationships in a UML class diagram (attributes and class relationships only, no functions)

The most relevant artefacts are:

•	Data structures 

•	Test definitions 

•	Input test data  

•	Expected results 

•	Regulatory references

•	Regulatory reports and cells

•	Test reviews

Alongside the model we provide a standard way to persist the instances of the model as XML matching an XSD structure which matches the UML. As XML and XSD is ubiquitous it provides a great way to distribute and share tests and allows different software engines to view/navigate/edit/analyses the testing artefacts.

We also provide a matching Ecore version of the model which allows for the generation of Java Objects matching the UML model, these objects can be created automatically from the XML matching the XSD. We provide an open source reference implementation for creating and navigating instances of the model based on stable open source model editors which are part of the Ecore based Eclipse Modelling Framework. The edited Java objects can be persisted as XML matching th3e relevant XSD.

What are the advantages of storing testing artefacts as a model?

1.	When we have change in data structure we can highlight which input test data are affected (as test data is linked to data structures).
2.	There is more opportunity to analyse tests for coverage.
3.	There is better navigation of tests (e.g. which test is related to that regulatory article).
4.	We have an organised way to record test reviews.
5.	We can create an easier way to type in test data, and have it verified against the datastructures.
6.	There is a way to annotate tests with regulatory text or requirements, this helps greatly with test review.
7.	With a  standard definition of tests, stored in XML  , we allow  different software execution engines to use one standard for test definitions, and return one standard of executed test. This separates the concerns of managing tests and running tests using a clean interface.
