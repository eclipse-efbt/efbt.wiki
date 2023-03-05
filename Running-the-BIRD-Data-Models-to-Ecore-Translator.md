# Running the BIRD Data Models to Ecore Translator

Eclipse free BIRD Tools provides a configurable tools which takes files representing the BIRD datamodel, published by the ECB, and converts them into  a Datmodel in the open Ecore standard.

BIRD currently publishes the input layer and logical data model in a format specifi to the free (but not open source) SQLDeveoper data modelling tool. BIRD publishes the output layers currently as MSAccess databases (lthought this may change to a web based API in the near future)
Ecore models can be stored as XMI or as human readable XCore format, the tool produces both. The XCore and XMI files contain the sam information, we can always easily convert from Ecore to Xcore and back again without loss of information.

So the process has 2 steps

1.)	Get the files for translation, and put them in one directory

2.)	Run the translation tool

## Get the files for translation
We can get the SQLDevelopor MSAcess files at at the BIRD Content page  https://www.ecb.europa.eu/stats/ecb_statistics/co-operation_and_standards/reporting/html/bird_content.en.html  . We have tested this with the BIRD 6.1 files for input layers in  SQLdeveloper and the MSAccess 5.0 output layers …we prefer 5.0 over 5.02 as it contains finrep output layers.

From SQLDeveloper and MSAccess we need to export CSV files, and ensure that they are in UTF-8 file format.

### Steps for Exporting SQLDeveloper files.

Unzip the SQLDeveloper files.

Download and start the Oracle SQLdeveloper tool.

Open the datamodel by choosing file->data modeler->open and choose the dmd file from the unzipped content.

To export choose file->data modeler-export->CSV.

You can then choose which model you want to export. This could be LDM or a relational Input Layer, for input layer you can choose enriched or not, or with full names or not. You can choose one. If you are choosing an input layer we find that enriched with full names is a good choice.
Note that some of these files exported are more relevant for th relational  input layer (such as DM_tables.csv and DM_Columns.csv) and may be empty if you are exporting the LDM.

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

Note that although these are in csv format, they may not all bi in csv utf-8 format.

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

so we choose in turn each of these tables in the left hand naviation panel, and right click on it and choose export -> Excel. Once exported, save the Excel file as CSV UTF-8, and give it the same name as the table but in lower case.

This is all the files we need.

## Runnning the import:

We need to run this file in a Python interpreter :

https://github.com/eclipse/efbt/blob/develop/openregspecs/python/src/ecore/import_to_ecore_manager.py

This means we should have a local copy of that github repository, and a python interpreter installed.

Using Github CodeSpaces is a super easy way to do this as it opens a version of VSCode in the browser and already has Python installed, and a terminal for running pip and python commands.

The file has 2 dependencies which can usually be installed by typing:

pip install pyecore

pip install unidecode

We can makes some changes to some variables in the file to change the behaviour.
The defaults are:

importLDM = False

importIL=True

importROL=True

persistToXML = True

persistToRPMN = True

context.useSubDomains = True

context.fileDirectory = 'C:\\Users\\LENOVO\\freebirdtools-develop-dec22\\git\\efbt\\openregspecs\\python\\resources24jan'

context.outputDirectory = 'C:\\Users\\LENOVO\\freebirdtools-develop-dec22\\ws\\results3\\src'

You should certainly change the fileDirectory to point to where you have stored the csv files.

Change the outputDirectory to where you would like the output files stored.

Set importLDM=True and importIL=False if you want to import the LDM instead of the input layer.

You can usually run the python program just by running 

python import_to_ecore_manager.py, from within the same directory as this file.
