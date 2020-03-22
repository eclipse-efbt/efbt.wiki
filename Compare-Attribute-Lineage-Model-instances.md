# Comparing   Attribute Lineage Model Instances

In the folowing 2  wiki articles 
 
1.)	Visualization of an Attribute Lineage Model instance , and

2.)	Visualizing the Attribute Lineage Model Instance for just one Report Cell 

we created 2 Attribute Model instances.  These articles should be read before theis one.

In this article we compare these using the “Compare Attribute Lineage Model” platform call which has already been run in the example model.

It happens to be that in this case one Attribute Lineage Model Instance is a subset of the other in that it uses a subset of columns and cubes.

## Visualize the comparison

First let’s look at the platform call, it is described here

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/DD_PlatformCall.PNG)

We are showing that we are comparing the full AttributeLineage model called ALM1 with the AttributeLineage Model that we created for just one cell called ALM_JPY_Mkt_Value.

The result of the platfrom call is stored here:

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/DD_PlatfromCallResults.PNG)

The fact that we  see an item  “Is Subset”, means that ALM_JPY_Mkt_Value is a subset of ALM1.

The item Attribute Lineage Model ALM1 in the results  is showing the first model ALM1 and a description of which elements are part of the  Attribute Lineage Model that we created for  just one cell called ALM_JPY_Mkt_Value.  

This is shown through visualization.

Right click on Attribute Lineage Model ALM1 shown in this image

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/DD_ALM1_selection.PNG) 

and choose “new representation” -> “new AttributeLineageModel” and click OK.

This will show the full Attribute Lineage model like this :

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/DD_ALM_vis.PNG)

Click on the “filter” dropdown circled above (it looks like a funnel) and choose myFilter, this will show the subset attribute Lineage mode which is ALM_JPY_Mkt_Value.

It should look like this

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/DD_Subset_Vis.PNG)

Now toggle between Standard Mode and Visibilty mode by clicking on the icon circled in the image above (with 3  small squares) and choosing “Visibility mode”. 

This shows all the items that are in  the Attribute Lineage Model ALM_JPY_Mkt_Value and greys out the items that are in the Attribute Lineage Model instance called ALM1.

It should look like this

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/DD_Vismode.PNG)

Note that in this case the only things not greyed out are the items which have red OR YELLOW  lineage lines from the report cell TotalJPMktValue, recursively .

Note that the second Attribute Lineage Model in the platform call results is empty. This is because ALM_JPY_Mkt_Value is an EXACT  subset of ALM1. If there were some elements that where in ALM_JPY_Mkt_Value but not in ALM1 then they would be shown in this second Attribute Lineage model.

