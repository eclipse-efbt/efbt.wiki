Using Github CodeSpaces is a super easy way to run the scripts. It opens a version of the popular Microsoft VSCode in a browser and already has Python installed, and a terminal for running the script.

Here are the steps to run a script:

Get the required input files from the website as documented at https://github.com/eclipse/efbt/wiki/Downloading-Files-from-the-ECB-website .
Some scripts also need files from SQLDeveloper, the documentation of the script at https://github.com/eclipse/efbt/wiki/The-Scripts will say if a script needs this or not. If needed follow the instructions at https://github.com/eclipse/efbt/wiki/Export-Files-form-SQLDeveloper.

Sign in to Github with an account (Github accounts are free)

Go to the eclipse EFBT Github page https://github.com/eclipse/efbt

Switch from master branch to its develop branch by clicking on “Master” and choosing “Develop”

Click on Code-> CodeSpaces -> “+” to create a new codespace on develop.

On codespaces file explorer navigate to ecore4reg->python-> resources

Right click on resources and choose “upload”, and choose the csv files that you have locally.

The bottom line of the browser will provide an update on progress of this upload, it should not take too long (maybe 30 seconds with medium speed internet)

When the upload is completed, then In the terminal on the bottom right just type the name of the script but with ./ before it, so for example:

./generate_generation_transformations.sh

you can look in the ecore4reg\python\results\ directory directory for results...and look at the sub-directories of this folder.

You can donwload any of these files such as generation_transformations.csv by right clicking and choosing download

Or Alternatively:

We should have a local copy of that Github repository, and a python interpreter installed.
