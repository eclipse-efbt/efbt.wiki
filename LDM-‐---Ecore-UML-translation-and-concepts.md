# LDM -> Ecore/UML translation and concepts

# Flat Class

One class per entity in the LDM , such as Other Loan, Instrument or Deposit.
Flat classes have simple attributes, and any relationships they might be involved in are described as technical foreign or primary keys.
A Flat Class can be always be related to a flat relational table


# Flat Object

An object instance of a flat class with values per attribute, it should always be possible to store this as a row in relational table


# An Entity Class

One per LDM entity, this class represents links as containment(composite) or non-containment (non-composite) references ( associations) in Ecore (UML). It represents attributes as attributes in Ecore (UML). 

# Discriminator Class

We also have Discriminator Class for each Arc. This is an abstract class with no attributes, and is the superclass of each Entity Class in the Arc. 
Disjoint subtyping is modelled as a composite association from class for the ‘supertype’ entity to the discriminator class for the Arc.

# Leaf Entity Class

This has no owned composite classes

# Root Entity Class

Is not owned by anything, usually the roots of the LDM such as Instrument or Party.

# Entity Object

An EObject representing an instance of an  Entity Class, if it is for a Leaf Entity Class it will have simple attributes, if its for a non-Leaf Entity Object it will have contained Entity object via the use of a Discriminator class, which may  have other contained objects and so on. Note that we do not have Discriminator objects because Discriminator classes are abstract. 

# Entity Object Creation

It should be possible to make the Entity objects, and their relationships including containment relationships from a set of Flat Objects, this involves the identification of keys to create Ecore references (associations)

# Entity Object Traversal

One purpose of traversal is see the member attributes used in an Object. If we look at the members of an Entity Object, and we see that one of them is a containment relationship to a Discriminator Class, then for that object a choice will have been made as to which subclass to use for the contained object.

For example an object instance of the class  ‘loan excluding reverse repo agreements’ , will have a containment relationship to ‘own’ an object instance of the Discriminator Class ‘Loan Type’ (representing the loan type arc in SQLDeveloper) if the owned object (which will be subtype of Loan Type) is a Deposit for example (one of the allowed subclasses)..then we continue to traverse the Deposit object..we say that in this object the discriminator choice for loan type was Deposit.

# Discriminator Choice

For each Discriminator Class, each Entity Subclass is considered a Choice.

# Discriminator set for an Entity Class

For an entity class we can traverse all composition relationships, and list the discriminators we find. Note that when we come across a discriminator class, we should then traverse each subclass in turn to make a set of possible discriminators

# Discriminator Choice Set

For any Entity Class, if we made all possible objects for that class, we would see that there are only a finite set of combinations of allowed discriminator choices, we cal this the Discriminator Choice Set for the Entity Class

# Entity Object List

If we have a List of Entity Objects of the same entity class, and that entity class is not a leaf entity class, then these can have a range of structures based on the discriminator choices made in each Entity Object

# Entity Object list Filtered by Discriminator choices

We can filter a list of Entity Objects by specifying some Discriminator choices, and picking out just the objects where that choice was made
