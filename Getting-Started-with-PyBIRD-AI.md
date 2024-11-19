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

## Step 2 - Setup environment

Install Python if not installed

Install an editor (tested with VSCode on windows and Github codespaces which is VSCode on Linux in the cloud in a web-browser)……current paths in the code should work well in Github codespaces Github codespaces  but can be a bit slow compared to a good local development machine.

Run these commands in the terminal:

python -m pip install Django

pip install pyecore

pip install unidecode

change to the birds_nest directory:

cd birds_nest

python manage.py runserver

go to the website link shown, add /pybirdai to the link

http://127.0.0.1:8000/pybirdai (don’t forget the /pybirdai at the end or you will see a 404 page not found error)

Go through the steps in order on the webpage.
Not that when there are multiple 'buttons' you should go through them in order. 

Note that some steps take longer 2 -10 minutes. It is imprtant to let the step finish and not click on something else in the application while it is running. In futere we will add a progress bar and a pop-up message instructing users to wait.

When steps have completed you will see a message to say it is completed, you should then click 'back' in your browser to go back to see what is the next task to run. If you have run all the taks on a screen (e.g. hit all the buttons on a screen in turn) you should go back also. We will try to make this guidance more explicit in the user interface with explicit back buttons/links and breadcrumbs to show location in the flow of steps, and perhaps showing the last step that you run, or next step in the sequence.



