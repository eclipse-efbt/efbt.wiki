Using Github CodeSpaces is a super easy way to do this as it opens a version of VSCode in the browser and already has Python installed, and a terminal for running the script.

Here are the steps to run a script

get the required input files from the website as documented at https://github.com/eclipse/efbt/wiki/Downloading-Files-from-the-ECB-website .
Some scripts also need files from SQLDeveloper, the documentation of the script at https://github.com/eclipse/efbt/wiki/The-Scripts will say if this is needed or not. If needed follow the instructions at https://github.com/eclipse/efbt/wiki/Export-Files-form-SQLDeveloper.

Sign in to Github with an account (Github accounts are free)

Go to the eclipse EFBT github page https://github.com/eclipse/efbt

Switch from master branch to its develop branch by clicking on “Master” and choosing “Develop”

Click on Code-> CodeSpaces -> “+” to create a new codespace on develop.

On codespaces file explorer navigate to ecore4reg->python-> resources

Right click on resources and choose “upload”, and choose the csv files that you have locally.


In the terminal on the bottom just tpe teh name of the script but with ./ before it so example:

./generate_generation_transformations.sh

you can look in the ecore4reg\python\results\ directory directory for results...and look at the sub-directories of this folder.

Or Alternatively:

We should have a local copy of that Github repository, and a python interpreter installed.
