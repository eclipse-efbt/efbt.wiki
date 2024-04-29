### Steps for Exporting SQLDeveloper files.

You can get the SQLDeveloper version of the BIRD Content sectionof the 'About BIRD' page on the BIRD website  https://bird.ecb.europa.eu/projectDefinition. Extract the files fromt the downloaded zip file into  to a local directory.

Download and start the Oracle SQLdeveloper tool.

Open the datamodel by choosing file->data modeler->open and choose the dmd file from the unzipped content.

To export choose file->data modeler-export->CSV.

You can then choose which model you want to export. You should choose the Logical Data Model.

Not all the files are needed for the running the script, the subset we use is as follows:

DM_Domains.csv

DM_Domain_AVT.csv

DM_Logical_To_Native.csv

DM_Entities.csv

DM_Attributes.csv

DM_Relations.csv

DM_Mapping.csv

Note that although these are in csv format, they may not all be in csv utf-8 format.

For each file you should open it in Excel and “save as” with the same name, specifically choosing CSV UTF-8 as the file format.
