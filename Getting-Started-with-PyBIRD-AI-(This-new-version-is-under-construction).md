# Getting Started with PyBIRD AI 

This new version is under construction and will take effect soon, for now use the exsitng Getting Started with PyBIRD AI guide at https://github.com/eclipse-efbt/efbt/wiki/Getting-Started-with-PyBIRD-AI

## Step 1

If working on a local machine (instead of github codespaces on the web), download the repository (develop branch) or clone the repository and switch to the develop branch

for example in a command line window or a terminal (such as VSCode terminal ):

git clone https://github.com/eclipse-efbt/efbt.git

git checkout develop

If using Github codespaces you can open the codespace from github for the develop branch

Currently the process is better tested with the Input Layer and so this is the default. We recommend trying the Input Layer first.

If you are using the LDM you should change the variable ldm_or_il  in the file birds_nest\pybirdai\context\context.py  to equal ‘ldm’

## Step 2

Setup environment:

Install Python if not installed

Install an editor (tested with VSCode on windows and Github codespaces which is VSCode on Linux in the cloud in a web-browser)……current paths in the code should work well in Github codespaces Github codespaces  but can be a bit slow compared to a good local development machine.

Run these commands in the terminal:

python -m pip install Django

pip install pyecore

pip install unidecode

change to the birds_nest directory:

cd birds_nest

python manage.py runserver



