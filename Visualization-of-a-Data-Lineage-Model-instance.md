# Visualization of a Data Lineage Model instance

This Section of the wiki shows how to navigate the Data Lineage Model instances which have been pre-calculated for the example model. 

Another section will show how to re-create these Data Lineage Model instances for the example model or create them for other models.

This section also describes what the Data Lineage Models are and how they can be used.

## Opening the pre-calculated Data  Lineage Model instance

Steps:

If you have not done so already then build, and run ,  the application as described in the Wiki article called "Building the Application"

If you are creating the environment from scratch, and have previously created one, remember to make sure that you point to the new oomph setup files, not out-of-date ones.

You may want to first run through the “Visualization of an Attribute Lineage Model instance” section of the wiki, since it is beneficial to understand the Attribute Lineage Model instances before the Data Lineage Model instances.
Data Lineage Models are always created from an Attribute Lineage Model and some Input Data.

In the application that you run (this should be the newly started eclipse window) ,  go to the file which contains the model instance related to the platform call, this is called executeAttributeLineageModel1.platform_call. This file represents an instance of a PlatformCall model,

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/BB_DLM_File.PNG)

Since we have enabled a modelling nature for the org.eclipse.efbt.regmodules.example project we can drill down a bit into the model instance as a tree structure under the file, and look at the properties of model instance elements in the bottom right properties panel.
So let’s drilldown a bit further to look at the Execute Attribute Lineage Model Platform Call.

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/BB_DLM_PlatfromCall.PNG)

We can see that the platform call is creating a Data Lineage Model for the Attribute Lineage Model that we looked at in the wiki section  “Visualization of an Attribute Lineage Model instance”  

Also we can see that it is using input data called input_loans.

We can have a look at that input data by going to the file that contains the data here:

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/BB_InutData.PNG)

If we drilldown further through this we can see that it is made of “cube data” which has multiple “row data”, which has  multiple cells. 

By clicking on the cells we can see the see the column of the row for which the data is for and the actual value. 

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/BB_Input_Data_Drilldown.PNG)]

This way of providing data is ok for tests as it  provides a generic way to provide data for multiple tables. https://github.com/eclipse/efbt/issues/22 looks at other ways to provide the input data.

The platform call has already been executed and the results are available in the file example/results/ ALM1_generated.data_lineage. Drilldown on this file to see “Data Lineage Model” as below

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/BB_DLM_Node.PNG)

Right click on “Data Lineage Model” and choose “new representation”->”new Data Lineage Model”
This should open a diagram like this:

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/BB_DLM_Vis.PNG)

This is showing a populated dataset for each BaseRowStructure in the Attribute Lineage Model, populated with the input data. Then it is showing a populated DataSet for each “Cube Transformation Logic” in the Attribute Lineage Model.

The layout is not perfect but we will show that this is representative of a standard spreadsheet, unfortunately we don’t yet have column headers for a data set in the visualization. If you hover over any cell in the dataset you will see as a ‘tooltip’ which column it represents. For each row in one dataset the values are always in the same column order.

## Visualizing the row lineage

If you click on a white part of the diagram you should see the layer checkbox which is circled in the picture above. Click it and choose Row2RowLinks.

 This shows that, as we alluded to in the “Visualization of an Attribute Lineage Model instance” section of the wiki, that each row is aware of what the source rows are from which it calculates its column data. 

Above each set of columns you will see a star shape representing the whole row, if you hover over this you will see a tooltip which shows the rowID, this rowID will be the same as the input data for supplied Input Data and will be generated for the non-input data.

Note that the combination of this star shape and the cell values makes up a row, so that we can see the row lineage a bit more easily.

Something that could be clearer is that the orange lines showing row lineage start visually  from the top of a row, and link to the bottom of source rows.

So in this example we can see the source rows of a row from the aggregateLoansAndCounterparties  data set.

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/BB_RowLineage.PNG)

In some cases it’s a bit hard to see the row lineage due to overlapping lines, the solution to this would be to move a single dataset in the visualization slightly . However there is currently a bug in the visualization framework used (Sirius) which is documented at https://bugs.eclipse.org/bugs/show_bug.cgi?id=543946 . This bug means that moving a dataset visualisation will make some lines invisible.

The grey arrows are showing which are the source datasets of a dataset.
The Orange ‘row lineage’ arrows show the source rows of a row, the source row is either a row in an input layer dataset or a derived dataset.

Note that source rows of a row are always in a source dataset of that rows dataset . 

## Visualizing cell lineage

Click on the layer checkbox again and choose Cell2Cell links, then click on white part of the diagram so that the lines are not all highlighted blue (and turn to grey dotted lines).

This shows the lineage of the cells. The cells in the input layer datasets are just the input data. But every cell in the derived datasets is a formula of other cells, we call these cells FormulaCells. Specifically, the source cells of a FormulaCell will always be in source rows of that cells row. 

We can look at the formula for each cell by right-clicking on it and choosing “new CellFormula”.

Let’s do this for the Market Value in the Aggregate loans data set:

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/BB_MarketValueCell.PNG)

this shows us a text and a visual representation of the function used 

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/BB_Mkt_ValueCell_formula.PNG)

another interesting one is trippleANotionalAmount in enriched exposure.

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/BB_TrippleACell.PNG)

The visualization looks like this

![](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.doc/images/BB_TrippleACell_formula.PNG)

The long cell identifier is showing the dataset, then a colon, then the row identifier, then a colon, then the columnID. 

The row identifiers for derived data sets are usually strange looking hexadecimal numbers as the are generated to be unique in a dataset.

Although this visualization can be improved, the actual concepts involved are exactly the same as a spreadsheets with tables of formula, which have as source cells either other cells with values, or other cells which have formula of other cells.

Note that for large input data sets of millions of trades this visualization technique will not be practical. Hovever it is quite possible to put another visualization on top of the same model, for example drilling down into source rows or cells just one step at a time to keep the screen tidy.










