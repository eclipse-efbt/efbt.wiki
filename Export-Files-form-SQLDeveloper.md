### Steps for Exporting SQLDeveloper files.

You can get the SQLDeveloper version of the BIRd data model from https://github.com/DGSbird/BIRD-data-models.

Choose Code->local-> download as zip, and then Unzip the SQLDeveloper files.

Download and start the Oracle SQLdeveloper tool.

Open the datamodel by choosing file->data modeler->open and choose the dmd file from the unzipped content.

To export choose file->data modeler-export->CSV.

You can then choose which model you want to export. This could be LDM or a relational Input Layer, for input layer you can choose enriched or not, or with full names or not. If you will be running the createECoreLDMWithJSON script you should choose the Logical Data Model. If you are choosing an input layer then you might find you need enriched input layer or just enriched input layer (which uses codes)...the script documentation will tell you which to use, if there are 2 of these choose the one with less tables.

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
