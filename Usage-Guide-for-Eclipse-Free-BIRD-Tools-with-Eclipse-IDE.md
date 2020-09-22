# Getting Started

Install Eclipse Free BIRD Tools into Eclipse.

## Open the example project

On the left-hand side of the Eclipse menu bar go to New->Example, and choose CoCaSon example.

This will open an example CoCaSon project.

On the right-hand side of the Eclipse Toolbar click on the "open perspective" icon, open the  "Modelling Perspective".

## Understanding the text of Cocason files

Under the example project, in the src directory there is a file called members.coca. Open this by right-clicking it and choosing "open with ESON Editor (Just DSL Text)".

This is a CoCaSon file. CoCaSon stands for Collaborative Calculation Simple Object Notation. CoCaSon is very similar to the popular JSON notation.
It is used as a text representation of objects which match the UML class diagrams of CoCaMo (Collaborative Calculation Model).

The UML class diagrams and their documentation are stored at https://www.eclipse.org/efbt/model_documentation.html, go to this webpage and check out the UML class diagram and documentation for the Core package. This package is a representation of the Core package from the ECB's SMCubes information model. Have a look particularly at the class called MEMBER, you will see it has some attributes and an association with a DOMAIN class.

Looking at the members.coca file you will see a description of a MEMBER object as 

MEMBER CCY_USD {
					code: "USD"

					description:"United States Dollar"

					member_id: "CCY_USD"

					displayName: "USD"

					domain_id: CCY
					
				}
In CoCaSon the identifier is always the special attribute called name, and this is given directly after the MEMBER keyword which indicates that we are creating an object of the MEMBER class, in this case the name is CCY_USD. We provide also the values for each of the attributes of the MEMBER class, this being code, description, member_id, and  display_name. 

For those familiar with SMCubes we note that we differ here very slightly from the SMCubes standard, where name is an attribute, not an identifier, and to compensate for this we make member_id the same as the name, and we introduce displayName to hold the name attribute from SMCubes.

We also store the reference to the domain_id, if this is not valid (i.e. if there is not a DOMAIN object with the name CCY then the editor will highlight this a validation error).

Note that the members.coca file actually represents an object of the SmcubesModel class from the smcubes_model package. This Object, in turn,  contains an object of the MemberModule class from the efbt_data_definition package, which in turn contains a list of MEMBER objects. Note that we use the work contains to mean that it has a composite relationship. We use the term "refers to" to describe an association, so, for example, our object of class MEMBER with the name (identifier) USD refers to the object of class DOMAIN with the name (identifier) CCY.

## Validating the model

In the members.coca file, try changing  "domain_id: CCY" to be "domain_id: CCY2"  and you will see this validation error recorded by underlying CCY2 in red. Hover over this and you will see some suggestions, including "Change to CCY". Also in the problems tab at the bottom of the editor, you will see a list of validation errors. Also in the model explorer you will see a cross beside the members.coca file which shows that the file has a validation error.

## Editing the model using CoCaSon

Let's add another object of the class MEMBER to the class of type MemberModule.

Click on the editor just after the closing curly brace after 


MEMBER CCY_USD {
					code: "USD"

					description:"United States Dollar"

					member_id: "CCY_USD"

					displayName: "USD"

					domain_id: CCY
					
				}

And then press return.  

Then click CTRL+SPACE and you will see a suggestion for what is valid next in the CoCaSon file, choose the suggestion "MEMBER" then type a name for the MEMBER such as CCY_EUR. then click CTRL+SPACE again and choose the open brace { .

Then click CTRL+SPACE repeatedly to be prompted for the different attributes of the member, and then a colon, and then a value. For each attribute value, you will be given an initial suggestion like "String" which you can complete with your own value. 

For reference to other objects you will be given a list of valid references, so for example for "domain_id :" you should be prompted with the options of the valid domains (i.e. ACCOUNTING_FRAMEWORK, STRING_ID, CCY, COUNTRY OR MONETARY. 

When a reference is a containment (composition) then you will be prompted to put the contained object inside curly braces, where the reference has a cardinality of more than one then you will be prompted to add them within a [] structure.


## Navigating using the text editor

If you right-click on a valid reference to another object, such as CCY in "domain_id: CCY" then you can choose "Open Declaration" which will take you to the correct point in the CoCaSon file which describes the object.

## Navigating the model visually

*This section of the Wiki  is currently under construction.



