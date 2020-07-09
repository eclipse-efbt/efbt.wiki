The Logical Data Model tools section of the Eclipse Free BIRD Tools project is introducing  3 tools to the Eclipse Free BIRD Tools project.

There is tremendous benefits for BIRD in using the mature, adopted, stable, open source  Eclipse Modelling Framework to store logical data models. This framework is already used extensively in the Eclipse Free BIRD Tools project.

The Eclipse Modelling framework has many open source libraries  for Navigation, Visualization, Refactoring, Migration and Model translation. All libraries have a commercially friendly open source license and can be used and adapted freely. Commercial support for these libraries is available from multiple vendors.

The logical Data Model Tools section of the Eclipse Free BIRD tools aims to create the following 3 components:

1.)	A translator from Logical Data Models defined in Oracle SQLDeveloper into Ecore models (Ecore is the model representation used in the Eclipse Modelling Framework, based on the Object Management Groups 'EMOF' Standard for model driven engineering)

2.)	A translator from Logical Data Models in Ecore into the BIRD Access Database format which is consistent with the ECB’s SDD.

3.)	A model refactoring tool, based upon the Eclipse EDapt project,  which allows Models to be refactored (e.g from normalized to denormalized), and creates a set of VTL transformations which is aligned with the  refactoring.
