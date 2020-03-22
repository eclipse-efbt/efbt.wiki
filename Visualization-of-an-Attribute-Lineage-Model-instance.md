# Visualization of an Attribute Lineage Model instance


This section of the wiki shows how to navigate the lineage models which have been precalculated for the example model. 
Another section will show how to re-create these attribute lineage models for the example model, or create them for other models.

This section also describes what the Attribute Lineage Models are and how they can be used.

## Opening the pre-calculated Attribute Lineage Model instance

Steps:

If you have not done so already then build, and run ,  the application as described in the Wiki article called "Building the Application"

If you are creating the environment from scratch, and have previously created one, remember to make sure that you point to the new oomph setup files, not out-of-date ones.

AttributeLineageModels are always created from other artefacts using a platform call.

In the application that you run (this should be the newly started eclipse window) ,  go to the file which contains the model instance related to the platform call, this is called getAttributeLineage1.platform_call. This file represents an instance of a PlatformCall model, and the result of that call which is an instance of an AttributeLineageModel

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/AA_ALM.PNG)

Since we have enabled a modelling nature for the org.eclipse.efbt.regmodules.example project we can drill down a bit into the model instance as a tree structure under the file, and look at the properties of model instance elements in the bottom right properties panel. So lets drilldown a bit further to look at the Get Attribute Lineage Model Platform Call.

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/AA_PlatformCall.PNG)

We can see that the platform call is creating an attribute lineage model for the example_release which we looked at before when we first run the application.

This platform call has already been run, and the results is stored beneath it as Attribute Lineage Model ALM1 so drilldown one step further

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/AA_ALM_Node.PNG)

Right click on “Attribute Lineage Model ALM1” an choose new representation -> new Attribute Lineage Model, then click OK

You should see a visualization of the Attribute Lineage Model like this:

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/AA_ALM_Vis.PNG)

Make sure you turn on the visual layers for col2col an cube2col, by clicking in a white area of the diagram and ensuring that the layers are chosen by clicking on the layers checkbox circled in the pic above.

Visualizations show part of a full model instance, from a particular point of view
Note that all visualizations are showing a part of the model from a particular point of view.

The complete model can be navigated in the left panel by users who are familiar with the entire model, but this should never be necessary, we focus on a neat visual experience just showing the parts of the model that we need according to what point of view we are interested in for a task. We allow the user to navigate between different visualizations to get deeper insight into parts of the model.

Note that clicking the 2-way arrow at the top right will check whatever element is clicked on in the visualization ,and highlight this element the left panel which contains the full model. We don’t recommend this particularly, but it can be useful for developers of visualizations.
![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/AA_2Way_arrow.PNG)

## Understanding the Attribute Lineage Model

For each cube that we saw on the example_release :

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/AA_example_release.PNG)

The Attribute Lineage Model visualization has  a red “Cube Transformation Logic” for the each Transformation in red, and a yellow “BaseRowStructure” for the input layer cubes in yellow, and a green “Cube Transformation Logic” for each report cell in green.

The “BaseRowStructure” in yellow just shows the columns of cubes that are in the input layer cubes. We can see the variable names for the columns such as “Entity LEI”, note that if we hover over a column we will see a tooltip with the variable ID such as “ECB2_ENTITY_LEI” which is a more technical identifier.

We note that at some point we will choose some input data (like actual loans and counterparties) and  ‘Execute’ the Attribute Lineage Model to create a Data Lineage Model. This Data Lineage model will have a series of datasets (again one for each cube) which contain actual data.

The “Cube Transformation Logic” is describing how, at the time of execution, the dataset for a cube will be created from the data sets for the source cubes. The sources of a Cube Transformation Logic are pointed to by grey arrows in the Attribute Lineage Model.

The “Cube Transformation Logic”  contains 2 things, first it contains a “Row Creation Approach” which describes if rows are taken from a source cube by grouping, or joining, or filtering, or just with a one to one relationship. 

We can imagine that for each cube, at the time of execution, a dataset with a set of rows will be created using the particular “row creation approach”, and that each row created will know clearly what its associated source rows were. So for example if the Row Creation Approach was grouping by currency, then the dataset to be associated with the cube will have one row per currency, and the ‘USD’ row in the cube will know that its is associated with each row in the source dataset that had a currency of USD. It is best to consider these created rows initially as blank rows with just an ID.

 The second thing that the “Cube Transformation Logic”   contains is a set of Column functions which say what functions are to be applied to the source rows of a cubes created row in order to calculate the values of the columns in a row, for example summing the notional amount of all rows, or if there is only one associated source row then we might multiply 2 columns of this row together. These column functions are either described by BasicFunctions (like multiplying 2 columns of a single source row together) or AggregateFunctions (like summing a single column from multiple source rows)

For users familiar with SQL this approach is VERY similar to stating that the “Cube Transformation Logic” represents a view, and that view is applied upon SQL tables (like BaseRowStructures) or other views. Also sticking with the SQL analogy BasicFunctions are like UserDefinedFunctions and AggregateFunctions are like User Defined Aggregate Functions.

## Navigating the Attribute Lineage Model

### Visualizing the Row Creation Approach 
To visualize the “Row Creation Approach” that is associated with a “Cube Transformation Logic”  we right click on the top part of a  “Cube Transformation Logic”  (not an individual ColumnFunction) and pick “New->Row Creation Approachs” . 
first try this with aggregate loans

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/AA_AgregateLoans.PNG)

You should see a new tab opened

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/AA_GroupbyApproach.PNG)

This shows in the red box that the type of Row Creation Approach is a GroupByRowCreation approach. And shows that the field that it will group by is ECB2_ENTITY_LEI on the dataset of the source cube (which is loans). Not that ECB2_ENTITY_LEI is the ID of the variable with name  Entity LEI .

Let’s try the same for the aggregateLoansAndCounterparties  “Cube Transformation Logic”  which has a Join  Row Creation Approach  

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/AA_Join1.PNG)

We should see:

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/AA_JoinApproach.PNG)

Which shows it is a join approach, we can then right click on the “Where Function” circle and choose “new Where Clause function “ to visualize what the join condition is for joining rows of the source datasets at the time of execution.

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/AA_WhereFunction.PNG)

In red we see some text which describes the function, and we also see a visualization of the tree of the function.
Let us look at how report cells are calculated. 

Report Cells are considered as a cube like any other, sometimes we call them TargetCubes because no other cubes use them as a source. 

The ReportCellCubes use a RowCreationApproach of type FilterAndGroupToOneRow.

This approach follows an approach which is called Combinations in BIRD, and will be familiar to users of the Regulatory DataPointModel or XBRL. 

A cube for a report cell will have columns each with an associated variable, however  one and only one of these columns is associated with a numeric (non-enumerated) dimension (which we often call a measure or metric or observation). 

The other columns are associated with enumerated dimensions (e.g. country which can only take values from a list like GB,US,JP). 

Also for each column associated with an enumerate dimension we state which member of the list is used (e.g. country = US). 

At the time of execution we will create one row for the cube, which is created by first filtering all the rows from the source cubes dataset with the dimension conditions (such as ‘country=US’) and then summing the numeric measure (such as trippleA_notionalAmount) for all these rows to get the column value associated with the numeric measure.

 The value of the columns associated with enumerated dimensions are just set simply to the member chosen for the cell (e.g US).

Lets look at the visualization of the RowCreationApproach for the report cell. Right click on the top of the “Cube Transformation Logic”  for NotionalOfUS_AAA

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/AA_TrippleAReportCell.PNG)

As before right click and choose new-> RowCreationApproachs, and click ok,
You should see this:

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/AA_Filter_andGroupBy.PNG)

Which shows that we are group by Country-Of-Residence (note we are showing the name and not ID here). Right click on the grey FilterFunction circle and choose new->filter function and click OK. This will show:

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/AA_FilterFunction1.PNG)

This shows that we are first filtering by Country = US. Note that by applying a traditional SQL ‘group by  country’, to a set where there is ONLY one country (because we filtered the set where country = US) this will always lead to one row. Remember that we are summing the numeric measure (trippleA_notionalAmount) for all these rows to produce that numeric column in the single row.

### Visualizing the column functions
Lets now have a look at some of the column functions, first lets right click on trippleA_NotionalAmount on the enrichedExposures “Cube Transformation Logic”   , 

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/AA_Tripple_A_onExposures.PNG)

and choose new->ColumnFunction and click OK, you should see this:

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/AA_BasicFunction.PNG)

this shows us a representation of the Basic Function which will be used during execution to calculate that column on each row from the single Source Row that will be  associated with it. We know that each row in the generated dataset for this cube will each have just one single source Row associated with it because the “Row Creation Approach” associated with the “Cube Transformation Logic”    is “oneToOneRowCreationApproach”.

Now lets look at the Market Value column function on the aggregateLoans “Cube Transformation Logic”   

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/AA_Market_Value.PNG)

Again, right click and choose new->Column Function and click OK

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/AA_AggregateFunction.PNG)

this shows us a representation of the Aggregate Function used to calculate that column from the multiple source rows that is associated with it.

## Understanding the Arrows in the Attribute Lineage Model Visualisation
The grey arrows in the diagram show how cubes are related. To be precise we should say that a “Cube Transformation Logic” has sources which are either other “Cube Transformation Logics” or BaseRowStructures.

The red arrows show the source of Column functions, the source is either columns in "base row structures" or other column functions. In the case where the source of Columnfunction A is another other column function (say ColumnFunction B) we note that it is always the case that column function B will be  associated with a “Cube Transformation Logic” which is the source of the “Cube Transformation Logic” associated with ColumnFunction A. Put more loosely the red arrows always point to columns from source cubes. 

The yellow dashed arrows show the column or column functions upon which the RowCreationApproach depends upon, so for example columns that are grouped by or filtered by.

## Functional Paradigm
As an advanced technical note, if you are familiar with the functional programming paradigm, and consider that the RowCreationApproach is a function which takes a set of rows from the dataset for a  source cube and creates a set of rows for the dataset of a cube (and each created row knows about its source rows), and that column functions take a set of source rows and create a column for a created row,  you may notice that it is possible to execute such structures with no persisted state, and that this can facilitate lazy evaluation also.














