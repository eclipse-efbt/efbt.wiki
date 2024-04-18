# Introduction
We describe in this document how to run transformations to create either a populated [Output Layer](https://github.com/eclipse/efbt/wiki/RegDNA-Specification-%E2%80%93-an-open-standard-for-Regulatory-Models-and-Transformations#output-layers)  or a populated [report cell](https://github.com/eclipse/efbt/wiki/RegDNA-Specification-%E2%80%93-an-open-standard-for-Regulatory-Models-and-Transformations#output-layer--report-cells).
We use the [Eclipe IDE RegPlatform](https://eclipse.dev/efbt/regplatforms.html) for this, which stores executable logic in .xcore files and uses the exectable [XCore](https://wiki.eclipse.org/Xcore) standard 

# Prerequisites
First start the Eclipse IDE RegPlatform. If you have not yet created the Eclipse IDE RegPlatform then there currently are 2 options to creating this described [here]( https://github.com/eclipse/efbt/wiki/Install-the-application-as-an-Eclipse-plugin) . The easiest option of theses is to install form the [update site](https://github.com/eclipse/efbt/wiki/Install-the-application-as-an-Eclipse-plugin#install-from-the-update-site )

You will need some transformations and input data.

Transformations run using input test data in the input layer. To create test data you can follow the instructions on this [wiki page](https://github.com/eclipse/efbt/wiki/Creating-test-data) or you can use pre-created test data and transformations in this [Github repository](https://github.com/BirdSoftwareSolutions/Finrepherence), the transformations are in the src directory and the input data is in the data_files _directory. You will need to be familiar with Git/Github in Eclipse to open this repository, if you are not familiar you can read this short [wiki page](https://github.com/eclipse/efbt/wiki/Using-Github-with-Eclipse-and-Eclipse-IDE-RegPlatform) about opening Github repositories in Eclipse. Note that the data files used as input are in XML/XMI format, running the transformations will give a parallel version of input and output data in CSV files. We will add a wiki page soon on how to create/generate your own transformations.

The transformations described using Xcore in this [Github repository](https://github.com/BirdSoftwareSolutions/Finrepherence) were generated from the transformation rules  described in RegDNA in the src directory of this [Github repository](https://github.com/regcommunity/BIRDSeed)...if you are interested in the technical details of how they were generated you can read this [wiki page](https://github.com/eclipse/efbt/wiki/Creating-the-executable-transformations-from-RegDNA-logical-transformations).

If you double  click on the XMI files you will see their structure as they should open in the ‘Sample Reflective Ecore Editor’ which is a mature component of the Eclipse Modelling Framework. e.g.

![instrument_data](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/instrument_data.png)

# Creating the empty output layer or report cell
Find the  the output layer table that you want to populate (by running transformations) from src/output_tables.xcore or the report cell table that you want to populate from report_cells.xcore . Open the relevant file by double clicking on it and you will see the color coded file, and an outline of its structure in the outline window in the bottom left of the application. 

You can search for the particular cell/table in the file by doing CTRL+F, or you might find it easier to find it in the outline in the bottom left panel, if you click on it in the outline in will put focus on the correct line in the .Xcore file.
For example F05_01_REF_OutputItem_Table or Cell_F_05_01_REF_OutputItem_row_0060_col_0060_Table
 
![choose_output_table](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/choose_output_table.png)

Right click on its name and choose 'create dynamic instance', 

![create_dynamic_instance](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/creat_dynamic_instance.png)

  Choose the location as under the same place where you have stored the input data, so or example under datafiles/finrep_example1.

![save_dynamic_instance](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/sace_dynamic_instance.png)
 
Note that if that file already existed, then you should delete it before creating the new one.

# Running the orchestrator
The orchestrator runs the process to execute the transformation rules, and produces csv files for the input files (that are easier to read and share for use  in Excel or other applications), and the populated output layer or report cells and the intermediate datasets that were required (i.e. the slices and the union of slices).
If you have already run the orchestrator, then you should delete the CSV files that were created, and the XMI files for intermediate datasets that were created.
Make sure that there are no other projects open which have the same xcore files (under src or src-gen folders)
The first time that you run the Ochestrator you need to set up a ‘run configuration’ for this. The run configuration knows what Java code to run, and the location of the output layer or report cell that you want to create.

To get the file location right Click on the XMI file for the output layer or report cell such as Cell_F_05_01_REF_OutputItem_row_0060_col_0060_Table, and choose properties, then copy the location of the file, and keep it somewhere like in notepad 
![find_file_location_props](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/dind_file_location_props.png)

![file_location](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/file_location.png)
 
To run/set up the run configuration , right click on the empty output layer or report that you create and choose run As->run configuration:

![run_as_configuration](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/run_as_configuration.png)
 
If this is the first time you run it then you need to set up the configuration , to do this you need to first  Double click on Java Application and you will see a new run configuration

![run_configuration_1](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/run_configuration_1.png)
 
Give the run configuration a name such as run_f05_outputlayer.

Make sure that the project name is set to the project with the test data and transformations (e.g. Finrepherence)
For the main class click search, and you should see org.eclipse.efbt.regpot_desktop.orchestrator.Orchestration in the list, choose this one.
Then go to the Arguments tab in the run configuration, and add the file location saved earlier e.g.

![run_configuration_file_location](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/run_configuration_file_location.png)
 
And then click Apply to save this configuration.

If you want a run configuration for another cell or output layer then you need to edit this one or create an additional one.
To run a Run configuration, click run. You will see some debug info in the console window.
Go back to the folder where the input data is stored, click on that directory and press F5 for refresh, this will show the original files, and the new XML files for intermediate datasets, and the populated data set. It will also show CSV files for all of these.
For example:

![output_files_produced](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/ouput_files_produced.png)
 
This way of running the application might seem a bit technical, it certainly exposes the technical detail of what we are doing (e.g. which Java class we are running). It is storing results in both csv and XMI. The XMI files follow the ecore standard and so can be read with Ecore libraries (e.g Pyecore in Python or Eclipse Modelling Framework in Java) and manipulated to make other formats (visual or text). For example it would be nice to have a report layout that calls the report cell calculation for each report cell and populates the report in its original layout.

You can look at the csv files, for example F_05_01_REF_OutputItem_Table_longnames.csv .

![f05_output_csv](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/f05_outpit_csv.png)
 
You can also look a the XMI files, double clicking on them will open them in the ‘Sample Reflective Ecore Editor’ and show the details in the properties view as below, this example shows the output table has 3 rows, and you can click on a row, and see its properties in the properties window:
  
![f05_output_xmi](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/f05_output_xmi.png)


Not that for any ‘row’ in the table, it shows a link to dependant rows…. The F05_01_Output_item_union_item property shows the name of the row(s) that this row  is dependant upon in a dependant dataset (there will also be an xmi file and a csv file for that dependant datasets, iether as input test data or as a generated intermediate dataset). You might ask ‘where are the columns/cells for that row which I saw in the csv file?’

A subtle thing in Eclipse Free BIRD Tools is that these columns are represented by operations.
You can look at the operations by going to window->show_view->other and choosing view ‘Operation Invocation’
 
![eclipse_show_view](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/eclipse_show_view.png)

![operation_ivocation_view](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/operation_ivocation_view.png)

Then click on a row in reflective ecore editor , and look in the operation invocation tab, you will see the ‘columns’ as a list of operations:

![operation_invocation_list](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/operation_invocation_list.png)
 
If you choose one and click invoke it will run it and show you an accurate result, but may also be very slow, and will make the ecore reflective editor show an error state.

![invocation_error](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/invocation_error.png)

  This is currently a bug we are looking at. This is not the primary desired way of looking at results, but it does help us to understand the way that the transformations are executed. 

The CSV files for intermediate datasets are actually created by calling invoke on each of these functions for each row, for each dataset and putting the value into a CSV file. Note that the code for the operation will use the dependant row that we saw as input, and it will use attributes from that dependant row if it is from an input layer, otherwise it will use operations from that row which might in turn call operations on its dependant rows.

This is a kind ‘lazy evaluation’ which uses only the smallest set of attributes that it needs to, and only when it needs to. The Orchestrator just populates enough information to link the dependant rows. When we ask for the report cell or column for  a row in the output layer, this will do the rest of the calculation.

As an interesting side note, which relates to [entity to attribute lineage](https://github.com/eclipse/efbt/wiki/RegDNA-Specification-%E2%80%93-an-open-standard-for-Regulatory-Models-and-Transformations#entity-to-attribute-lineage-for-data-set-transformations)  , sometimes it was necessary to calculate some columns temporarily in the orchestrator , just to find the dependancy links between rows. This approach helps us to create [divisible executable lineage](https://github.com/eclipse/efbt/wiki/RegDNA-Specification-%E2%80%93-an-open-standard-for-Regulatory-Models-and-Transformations#divisible-executable-lineage)








