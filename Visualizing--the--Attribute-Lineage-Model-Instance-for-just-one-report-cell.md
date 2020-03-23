# Visualizing  the  Attribute Lineage Model instance for just one report cell

This Section of the wiki shows how to navigate the Attribute Lineage Model generated for just one report cell, this  has been precalculated for the example model. 

Another section will show how to re-create these Attribute Lineage Models for just one report cell on the example model, or create them for other models.

## Opening the pre-calculated Attribute Lineage Model instance

Steps:

You may want to first run through the “Visualization of an Attribute Lineage Model instance” article of the wiki, since it is beneficial to understand the Attribute Lineage Model instances before the Attribute Lineage Model instance for just one report cell.

If you have not done so already then build, and run ,  the application as described in the Wiki section Building the Application.

If you are creating the environment from scratch, and have previously created one, remember to make sure that you point to the new oomph setup files, not out-of-date ones.

In the application that you run (this should be the newly started eclipse window) ,  go to the file which contains the model instance related to the platform call, this is called getAttributeLineageForJustOneCell.platform_call. This file represents an instance of a PlatformCall model, and the result of that call which is an instance of an AttributeLineageModel

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/CC_ALMOC_File.PNG)

Since we have enabled a modelling nature for the org.eclipse.efbt.regmodules.example project we can drill down a bit into the model instance as a tree structure under the file, and look at the properties of model instance elements in the bottom right properties panel. 

So let’s drilldown a bit further to look at the Get Attribute Lineage Model Platform Call.

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/CC_PlatformCall.PNG)

We can see that the platform call is creating an Attribute Lineage Model for the example_release which we looked at before when we first run the application, and specifying a single report cell called totalJPYMktValue 
This platform call has already been run, and the results is stored beneath it as Attribute Lineage Model ALM_JPY_MktValue

so drilldown one step further

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/CC_ALM_Node.PNG)

Right click on “Attribute Lineage Model ALM_JPY_Mkt_Vale” and choose new representation -> new Attribute Lineage Model, then click OK.

You should see a visualization of the Attribute Lineage Model like this:

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/CC_ALM_Vis.PNG)	

Make sure you turn on the visual layers for col2col an cube2col, by clicking in a white area of the diagram and ensuring that the layers are chosen by clicking on the layers checkbox circled in the pic above.

You will see that this is smaller than the AttributeLineageModel created for all 3 example report cell. It is very interesting to compare the differences and we show how to do this visually in the Wiki Article “Comparing Attribute Lineage Model instances”

Also we can note that actually some columns from the input layer that were required for the full Attribute Lineage Model are not required in the Attribute Lineage Model for just this one report cell.

This means that we can create a Data Lineage Model by providing just the smaller subset of Input columns. We show this is a short wiki article “Visualizing Data Lineage Model instances for Just One cell”




 



