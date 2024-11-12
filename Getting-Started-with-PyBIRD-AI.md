

# Introduction

We describe the steps below to run PyBIRD AI, they can easily be run in Microsofts Free VSCode editor, or in Github CodeSpaces (VSCode in the cloud) which requires no local install or local execution of code. It is always best to use code from the develop branch of Eclipse Free BIRD Tools.
Install and run steps

## Step 0

If working on a local machine (instead of github codespaces on the web), download the repository (develop branch) or clone the repository and switch to the develop branch

for example in a command line window or a terminal (such as VSCode terminal ):

git clone https://github.com/eclipse-efbt/efbt.git

git checkout develop

If using Github codespaces you can open the codespace from github for the develop branch

## Step 1

Get the SQLDeveloper files that you want to use to create the BIRD Input Layer or LDM  information in PyBIRD AI. 

Currently the process is better tested with the Input Layer and so this is the default. We recommend trying the Input Layer first.

If you are using the LDM you should change the variable ldm_or_il  in the file birds_nest\pybirdai\context\context.py  to equal ‘ldm’ . You can edit the SQLDeveloper model first if you want to play with a locally edited model (PyBIRD AI enable local edits of anything in BIRD) or get from  branch that you like. Follow the wiki https://github.com/eclipse/efbt/wiki/Export-Files-from-SQLDeveloper

If using the input layer put the files in birds_nest/resources/il  if using the LDM put the files in the folder birds_nest/resources/ldm

## Step 2

If using the Input Layer, then this step is not required. If using the LDM, get the detailed subtyping information from SQLDeveloper using the script get_arcs.txt under /birds_nest/sqldev_scripts by following the wiki https://github.com/eclipse/efbt/wiki/Running-the-Get_arcs-script
Put the result in resources director (birds_nest/resources)

## Step 3

Get the csv files needed from the BIRD websites technical export , mostly related to output information (e.g. report templates) by following the wiki https://github.com/eclipse/efbt/wiki/Downloading-Files-from-the-ECB-website

In addition to files requested in the wiki you will also need cube_mapping.csv, member_mapping.csv, variable_mapping.csv, variable_mapping_item.csv,
Put these in the resources director (birds_nest/resources)

## Step 4

Get or create some configuration information.

Currently there are 4 configuration files, and ready made versions are available at https://github.com/regcommunity/FreeBIRD/tree/main/birds_nest/resources
Theses files are [in_scope_reports_FINREP_REF.csv](https://github.com/regcommunity/FreeBIRD/tree/main/birds_nest/resources/in_scope_reports_FINREP_REF.csv) , [table_part_ldm_definitions_FINREP_REF.csv](https://github.com/regcommunity/FreeBIRD/tree/main/birds_nest/resources/table_part_ldm_definitions_FINREP_REF.csv) , 
And [table_part_to_reference_category_FINREP_REF.csv](https://github.com/regcommunity/FreeBIRD/tree/main/birds_nest/resources/table_part_to_reference_category_FINREP_REF.csv)

Documentation on creating these is to follow, basically they list the reports in scope, and show which tables in BIRD input layer or LDM are used for each products used in reports (like debt securities used in Finrep) .

Put these in the resources director (birds_nest/resources)

## Step 5

Setup environment:

Install Python if not installed

Install an editor (tested with VSCode on windows and Github codespaces which is VSCode on Linux in the cloud in a web-browser)……current paths in the code should work well in Github codespaces Github codespaces  but can be a bit slow compared to a good local development machine.

Install prerequisites:

Run these commands in the terminal:

python -m pip install Django

pip install pyecore

pip install unidecode

change to the birds_nest directory:

cd birds_nest

setup environment variables:

unix/linux:

PYTHONPATH='.'      
 
export PYTHONPATH

DJANGO_SETTINGS_MODULE='birds_nest.settings'

export DJANGO_SETTINGS_MODULE

windows powershell or windows VSCode terminal:

$env:DJANGO_SETTINGS_MODULE='birds_nest.settings'

$env:PYTHONPATH='.'    

windows cmd command line:

set PYTHONPATH=.

set DJANGO_SETTINGS_MODULE=birds_nest.settings

## Step 7

Create the Django file form SQLdevelepor export files:

Delete existing birds_nest\results\models.py and birds_nest\results\admin.py if they exist.

Run ‘python pybirdai/entry_points/create_django_models.py’ (note path separator will be different  in windows/linux)

If using the LDM you will see  a few warning messages like ‘association with cardinality of N does not have an opposite relationship’ which is fine.

Look in birds_nest\results directory for the results which is a models.py file and an admin.py file.

Copy the content of models.py into birds_nest\pybirdai\ldm_models.py 

If using the LDM , then delete these 2 lines (which are accidental included twice ) from ldm_models.py

from .ldm_models import NT_MMBR_EU

admin.site.register(NT_MMBR_EU)

Append the contents of the birds_nest\results\admin.py file (except for the first line ‘from django.contrib import admin’ to birds_nest\pybirdai\admin.py

## Step 8:

create the empty  sqllite database:

First delete the old db (birds_nest/db.sqlite3) and any migrations file birds_nest\pybirdai\migrations\0001_initial.py if they exist.

Run the Django scripts to create the db

python manage.py makemigrations pybirdai

If using the ldm  you might see a message complaining about the use of a double underscore in a relationship, name (OTHR_INTNGBL_ASST_NT_TKN_INT_PSSSSN_to__to_Model_Context_specifies_Other_intangible_asset_not_taken_into_possessions) then you can delete the extra underscore in the ldm_models.py file.

python manage.py migrate

you will see some warnings like ‘ SQLite does not support comments on columns (db_comment) ‘ which is fine

Step 9: 

make the admin user:

python manage.py createsuperuser  
       
complete the prompts for user name , email and password 

check that you can login to the UI:

python manage.py runserver

go to the website link shown, add /pybirdai to the link

http://127.0.0.1:8000/pybirdai (don’t forget the /pybirdai at the end or you will see a 404 page not found error)

## Step 11 

Run through the steps on the website in order, except for the last step of  ‘View Populated Templates’ ..For now there is not a good information that a step is running, only rotating dots on the web page tab. It is important for each step to run completely in order, some steps take 30 seconds, one takes ten minutes on a good developement machine. In future we will add a progress window for each step to show it is executing.

## Step 12

Copy all files from birds_nest\results\generated_html  into birds_nest\pybirdai\templates\pybirdai

Copy all files from birds_nest\results\generated_python into birds_nest\pybirdai\process_steps\filter_code 

## Step 13

Click on ‘View Populated Templates’, choose a report, then choose report cell.

Clicking on the report cell should show the value for that report cell. Note that currently we have some error in this step that we are fixing in issue :  https://github.com/eclipse/efbt/issues/1418