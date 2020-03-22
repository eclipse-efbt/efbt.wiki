# Visualizing the Data Lineage Model for just one report cell

We saw in the Wiki Article called “Visualizing the Attribute Lineage Model Instance for just one Report Cell” how we have created an Attribute Lineage Model instance showing the lineage for just one report cell.

We noted there that, in comparison to the full Attribute Lineage Model for all report cells, we have less columns to populate in the input layer cubes.

We described  in the wiki article called “Visualizing of a Data Lineage Model Instance “ that we could supply input data and visualize the lineage of how results are calculated.

We show here briefly that we can use the smaller Attribute Lineage Model described in the wiki article “Visualizing the Attribute Lineage Model Instance for just one Report Cell”  and link this to a smaller subset of input data (which just has the input cubes and columns that we need for the smaller input layer requirements) and so have  leaner data lineage model which does not include the data or calculations which are not required for the report cell that we are interested in.

 Particularly it is very useful to know the small subset of cubes and columns that are required in the input layer when we are focussed on just one report cell (or a small group of report cells)

We note that if we are interested in degugging , writing tests for, or doing system interfacing for just one report cell (or a small set of report cells) then  being able to deal with a much smaller set of cubes, columns, and calculations  can make us much more focussed on our task without the distraction of calculations/columns, and cubes which are not needed for that task.

We can look at the platform call to execute the model we reviewed in the wiki article “Visualizing the Attribute Lineage Model Instance for just one Report Cell” here:

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/EE_ExecutePlatfromCall.PNG)

Note that is uses the Attribute Lineage Model called ALM_JPY_MktValue, which is the Attribute Lineage Model instance created just for one report cell. 

Note also that it uses Input Data called loans_data_for _JPY_Mkt_Value, which only provides the subset of data required (i.e. it does not provide notional value for loans as this is not required for the report cell JPYMktValue)
The result of executing the  Attribute Lineage Model we reviewed in the wiki article “Visualizing the Attribute Lineage Model Instance for just one Report Cell” is available here:

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/EE_DLM_Node.PNG)

If we visualize this by right clicking on “Data Lineage Model” and choosing “new representation-> new DataLineage Model” then you should see a Data Lineage Model like this

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/EE_DLM_Vis.PNG)

which is much leaner than the Data Lineage Model for the  entire example model with 3 report cells.
When the Full model is for thousands of report cells, this is VERY useful to be able to look at the lineage model for 1 report cell.


