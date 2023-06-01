# Running the BIRD Data Models to Ecore Translator

Eclipse free BIRD Tools provides a configurable tools which takes files representing the BIRD datamodel, published by the ECB, and converts them into  a data model in the open Ecore standard.

BIRD currently publishes the input layer and logical data model in a format specific to the free (but not open source) SQLDeveloper data modelling tool. BIRD publishes previous output models as MSAccess databases and current and newer ones are published on the bird website with a csv download available.
Ecore models can be stored as XMI or as JSON or as human readable XCore or human readable Ecore4Reg format.

So the process has 2 steps

1.)	Get the files for translation, and put them in one directory

2.)	Run the translation tool


## Get the files for generating ecore
We can get the SQLDeveloper and MSAcess files at at the BIRD Content page  https://www.ecb.europa.eu/stats/ecb_statistics/co-operation_and_standards/reporting/html/bird_content.en.html  . We have tested this with the BIRD 6.1 files for input layers in  SQLdeveloper and the MSAccess 5.0 output layers …we prefer 5.0 over 5.02 as it contains Finrep output layers.

From SQLDeveloper and MSAccess we need to export CSV files, and ensure that they are in UTF-8 file format.

### Steps for Exporting SQLDeveloper files.

Unzip the SQLDeveloper files.

Download and start the Oracle SQLdeveloper tool.

Open the datamodel by choosing file->data modeler->open and choose the dmd file from the unzipped content.

To export choose file->data modeler-export->CSV.

You can then choose which model you want to export. This could be LDM or a relational Input Layer, for input layer you can choose enriched or not, or with full names or not. If you will be running the createECoreLDMWithJSON script you should choose the Logical Data Model. If you are choosing an input layer we find that enriched input layer (not enriched input layer with full names ) is a good choice...if there are 2 of these choose the one with less tables.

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

### Download files from website:

We need to download these as csv files.

cube.

variable

domain

member

subdomain

subdomain_enumeration

cube_structure

cube_structure_item

variable_set_enumeration

We can find these in the bird website meta data donwload page at https://bird.ecb.europa.eu/cm.

Simply choose the related cube, and export as csv, one by one (do not download multiple cubes at a time in excel).

Once exported, save file again as CSV UTF-8.

This is all the files we need.

These files should be put in the ecore4reg\python\resources_website directory if running the scripts create_model_from_website or run_matching_algorithm_from_website. 

or in

ecore4reg\python\resources directory if running the scripts create_finrep30_ecore_with_subdomains,create_finrep30_ecore_without_subdomains, createECoreLDMWithJSON, run_matching_algorithm 

 

## Running the import:

We should have a local copy of that Github repository, and a python interpreter installed.

Or Alternatively:

Using Github CodeSpaces is a super easy way to do this as it opens a version of VSCode in the browser and already has Python installed, and a terminal for running the script

We need to run the script in the root directory of the repository (this is the default directory opened in CodeSpaces):


The script will create ecore files, json files, ecore4reg files, xcore files you can look in the ecore4reg\python\results\   directory or ecore4reg\python\results_website directory for results...and look at the sub-directories of this folder.

## The scripts 
To run the scripts from VSCode or github Codespaces just use the terminal and type ./ followed by the script name as below.

./create_model_from_website.sh (RECOMMENDED) creates latest finrep ecore files including subdomains in the output layers...input layers come from website definition of input layer cubes (enriched input layer)...as the website does not yet include the table relationship information in an easy to access way we supllement this with the realtionship information from the SQLDeveloper export files.

./run_matching_algorithm_from_website.sh : runs a matching algorithm on input and output models using field name comparison input layers come from SQLDeveloper   exports

./run_matching_algorithm.sh (depricated): runs a matching algorithm on input and output models using field name comparison. 

./create_finrep30_ecore_with_subdomains.sh  : creates latest finrep ecore files including subdomains in the output layers...input layers come from SQLDeveloper

./create_finrep30_ecore_without_subdomains.sh  : creates latest finrep ecore files not including subdomains in the output layers (we use the ulatimate domain here)...input layers come from SQLDeveloper

./createECoreLDMWithJSON.sh : creates and LDM from SQLdeveloper export files, here we must have exported the Logicla Data Model when downloading from SQLDeveloper







