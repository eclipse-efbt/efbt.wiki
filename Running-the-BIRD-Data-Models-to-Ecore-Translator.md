# Running the BIRD Data Models to Ecore Translator

Eclipse free BIRD Tools provides a configurable tools which takes files representing the BIRD datamodel, published by the ECB, and converts them into  a data model in the open Ecore standard.

BIRD currently publishes the input layer and logical data model in a format specific to the free (but not open source) SQLDeveloper data modelling tool. BIRD publishes the output layers currently as MSAccess databases (although this may change to a web based API in the near future)
Ecore models can be stored as XMI or as JSON or as human readable XCore or human readable Ecore4Reg format.

So the process has 2 steps

1.)	Get the files for translation, and put them in one directory

2.)	Run the translation tool

## Get the files for translation
We can get the SQLDeveloper and MSAcess files at at the BIRD Content page  https://www.ecb.europa.eu/stats/ecb_statistics/co-operation_and_standards/reporting/html/bird_content.en.html  . We have tested this with the BIRD 6.1 files for input layers in  SQLdeveloper and the MSAccess 5.0 output layers …we prefer 5.0 over 5.02 as it contains Finrep output layers.

From SQLDeveloper and MSAccess we need to export CSV files, and ensure that they are in UTF-8 file format.

### Steps for Exporting SQLDeveloper files.

Unzip the SQLDeveloper files.

Download and start the Oracle SQLdeveloper tool.

Open the datamodel by choosing file->data modeler->open and choose the dmd file from the unzipped content.

To export choose file->data modeler-export->CSV.

You can then choose which model you want to export. This could be LDM or a relational Input Layer, for input layer you can choose enriched or not, or with full names or not. You can choose one (for now we choose enriched input layer with full names). If you are choosing an input layer we find that enriched with full names is a good choice.
Note that some of these files exported are more relevant for the relational  input layer (such as DM_tables.csv and DM_Columns.csv) and may be empty if you are exporting the LDM.

Not all the files are needed for the translation to Ecore, the subset we use is as follows:

DM_Domains.csv

DM_Domain_AVT.csv

DM_Logical_To_Native.csv

Plus for input layers :

DM_Tables.csv

DM_Columns.csv

DM_Constr_Index_Columns.csv

DM_ForeignKeys.csv

And for logical datamodel:

DM_Entities.csv

DM_Attributes.csv

DM_Relations.csv

Note that although these are in csv format, they may not all be in csv utf-8 format.

For each file you should open it in Excel and “save as” with the same name, specifically choosing CSV UTF-8 as the file format.

### Export MSaccess tables:

Open the MSAccess datable. For the following tables we need to export these as Excel files.

cube.

variable

domain

member

subdomain

subdomain_enumeration

cube_structure_item

variable_set_enumeration

if you want to run the transformations creator you need these following 2 files also:

transformations

tranformation_schemes

so we choose in turn each of these tables in the left hand navigation panel, and right click on it and choose export -> Excel. Once exported, save the Excel file as CSV UTF-8, and give it the same name as the table but in lower case.

This is all the files we need.

These files should be put in the ecore4reg\python\resources directory if running the matching algorithm on finrep 30 output layers (or the createECoreLDMWithJSON script to create an Ecore LDM) , or in ecore4reg\python\resourecesfinrep28 directory if running the creatTransformations script for finrep28 output layers and VTL transformations

## Running the import:

We should have a local copy of that Github repository, and a python interpreter installed.

Or Alternatively:

Using Github CodeSpaces is a super easy way to do this as it opens a version of VSCode in the browser and already has Python installed, and a terminal for running the script

We need to run this script in the root directory of the repository (this is the default directory opened in CodeSpaces):

./runMatchingAlgorithm.sh   (which creates the ecore, ecore4reg, and json files and also runs a matching algorithm between enriched input layer and output layer to provide matches files) you can look in the ecore4reg\python\results\  directory for results...and look at the sub-directories of this folder.
 
or you can run the create the script:

./createTransformationsWithJSON.sh

which will also create ecore files, json files, and  transformation rules as ecore4reg files, you can look in the ecore4reg\python\resultsfinrep28\   directory for results...and look at the sub-directories of this folder.

Also if you would like to create an ecore version of the LDM you can run:

./createECoreLDMWithJSON.sh 



