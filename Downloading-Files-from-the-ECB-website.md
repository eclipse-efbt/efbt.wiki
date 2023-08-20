### Download files from website:

We need to download information about the following as csv files:

axis_ordinate

cube

cube_structure

cube_structure_item

domain

member

ordinate_item

subdomain

subdomain_enumeration

table

variable

variable_set_enumeration

member_mapping_item

If you are running the create_sdd_analysis_model_with_csv.sh script then you also need these following files too:

axis

axis_ordinate

cell_position

combination

combination_item

ordinate_item

table_cell

table

variable_set


We can find this information in the bird website meta data download page at https://bird.ecb.europa.eu/cm

Simply click Export in the top left, choose CSV as file type (not XLSX), choose the related cube, and choose export.

If you have slow/medium speed internet then you might find that larger files like ordinate_item take a longer time to start to download.

Do this for each item mentioned above, after each single file is exported save the file again as "CSV UTF-8"  with the lower case file name as above, such as variable.csv

This is all the files we need.

These files should be put in the ecore4reg\python\resources directory 
 