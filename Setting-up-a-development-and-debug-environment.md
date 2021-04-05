# Setup development and debug environment

If you would just like to use the application to view and edit bird related artefacts, then you dont need to follow this step. However if you would like to amend or debug the efbt project code, or have a simpler navigation in order to understand the code,  then this is best done using the pre configured Eclipse development environment. We make use of a feature called Oomph profiles to easily set up a preconfigured Eclipse IDE suitable for developement on the project.

This document describes the steps to setup this environment. 

If you have any problems with the setup you can raise a query on the efbt [forum](https://www.eclipse.org/forums/index.php/f/518/)

## Requirements 

You may require admin privileges to install software on your machine and you will require that Java JDK version 11 is installed. Also you must have Maven installed (https://maven.apache.org/install.html)

## Set up the development environment

We use the eclipse installer to setup a custom Eclipse IDE for development, with all the required features preloaded. The 2 setup files required are part of the publicly available efbt  github repository. Firstly we download those 2 setup files locally, the easiest way to do this is to go to https://github.com/eclipse/efbt in a web browser, choose the develop branch, and click on "clone or download" and choose download as ZIP.

 ![dowloadZIP](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/setup_dev_env/downloadZIP.PNG)

Extract this zip file to some location.
If you see a problem  on windows that file path is too long, then you can get a copy of jsut the 2 files required instead, these are

https://github.com/eclipse/efbt/blob/develop/dev/org.eclipse.efbt.oomph/FreeBIRDToolsProduct.setup

and

https://github.com/eclipse/efbt/blob/develop/dev/org.eclipse.efbt.oomph/FreeBIRDTools.setup

Download the Eclipse Installer from https://www.eclipse.org/downloads/packages/
![installer](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/setup_dev_env/eclipse_installer.PNG)
 
Run the downloaded exe.

On the top right corner choose advanced mode and choose to keep the installer in a permanent location.
A link should appear on your desktop if you are using windows.
Click on <User Products>. Click on + in the top right, and then choose "browse file system" to choose the following file from the ZIP that you downloaded and extracted from GitHub efbt-develop\dev\org.eclipse.efbt.oomph\FreeBIRDToolsProduct.setup

**Note** that if you had an older version of the setup file, you would need to delete the reference to it here first, then add the more recent one.

![setup1](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/setup_dev_env/2eclipsesetup.png)
 

You should then see freebirdtools Profile added. Choose product version "latest", pick the justJ JRE 11 and ensure bundle_pools tickbox is clicked as follows:

![jre11](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/setup_dev_env/jre11.PNG)
 

Click next. You may find that freebird tools project has been added automatically to github projects, if not add it by selecting github Projects, then clicking + , then finding efbt-develop\dev\org.eclipse.efbt.oomph\FreeBIRDTools.setup . 

**Note **that if you had an older version of the profile file, you would need to delete the reference to it here first, then add the more recent one.

Select this project by pressing the checkbox as follows:

![setup3](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/setup_dev_env/4eclipsesetup3.png)
 

Click Next.

Choose a local installation directory, and click on "look at all variables".
 for the freebirdtools Github repository field click the dropdown and choose "HTTP readonly /anonymous" as follows:

![oomph_variables](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/setup_dev_env/OomphVariables.PNG)
 
Also make sure you choose your ** version 11 ** JDK.
Click Next then Finish, Accept the licenses . 
You may be asked if you accept the unsigned content , you can accept this.

If you are doing this for the first time it will take some time to download all the related stuff.

When it is finished you can click finish in the Eclipse installer, you will see "Press Finish to close the dialogue"
An Eclipse workspace should open automatically, and it should execute startup tasks, which should set up a local git repository in the git sub directory of the installation directory you chose, it should clone the code from the GitHub website, and import it into Eclipse as folders. 

In the unlikely case that this fails these steps would need to be done manually.

Close the welcome screen to see the folders.

This step also installs all necessery and useful tools to do developement. It also installs all plugins which are required to build the project.

You will see under the chosen installation directory is now an eclipse directory which includes the eclipse exectable needed to run the IDE in future, a ws (workspace directory) for storing working settings and eclipse configuration, and also a git directory which stores the code.

## Simplifying layout using working sets

To simplify the navigation of the code we split the code into "working sets". To see these working sets click on the 3 dots which allows us to choose some presentation options in the Eclipe IDE as shown here : ![presentation](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/setup_dev_env/presentation_dots.PNG)

And then choose "top level elements->Working sets"

Then click again on the 3 dots and choose "select working set" and choose all working sets except for "Java Main Sources" and "Java Test Sources".

The Model Explorer tab in your IDE setup should then look like this:

![working sets](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/setup_dev_env/working_sets.PNG)

## File and design Overview

A description of the file layout and overall design of Eclipse Free BIRD Tools is provided in a seperate wiki (link to follow)

## Generate java files from the models

You may notice if you look at the problems tab that there are a set of src-gen directories missing for model projects. These are created by the Maven build for these projects, they can also be generated from within the IDE.

![missingsrcgen](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/setup_dev_env/srcgenmissing.PNG)

For each model we need to generate the java files which represent this model and are stored in the srg-gen directories.

To get started the easiest way to do this is to run the mavan build script which generates all these required java files and compiles all the code.
To do this open a command shell or terminal, go to the git directory created under the installation folder , cd into the enclosed efbt directory. Check that you are using java 11 for compilation by typing java -version. Then run maven_build.bat (windows) or maven_build.sh (unix\linux). This may take about 10 minutes. 

Note thatyo may seesome warnings which is ok. You will see one java 'stack trace' also which you can ignroe, as shown below:

![mvnerror](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/setup_dev_env/MavenError.PNG)

Note that this step also does all the generation and compilation steps required to build the cocason DSL. This build step will put artefacts of a generated 'langauge server into the directory cocason\org.eclipse.efbt.cocason.dsl.cocason.parent\org.eclipse.efbt.cocason.dsl.cocason.ide\target . before running or re-rerunning the maven build you should remove any contents in this directory or the build will fail.

In rare occasions you may need to update the maven repository if the maven build is missing requirements.

This generation step could also be done for individual projects from within the IDE by running the appropriate .genmodel file or the appropriate install for a maven pom file. 

## Compile from within the IDE

### access dependencies

To compile from within the IDE we need to first close a few projects related to a dependency on a library called Jackcess. Jackcess is a Java library required for reading MSAccess databases, and is used to read from the current BIRD access database. All of the other compilation dependencies for EFBT are eclipse plugins. However Jackcess is available currently only as a Maven module (we hope to change this soon). To deal with this we create a wrapper for this Maven plugin and in our maven build we change it into an eclipse plugin. We dont foresee this wrapper code changing very often. Therefore in the pre-configured dev environment we have already installed the latest compiled version of this plugin, so it does not need to be compiled again from within the IDE. This means that we should close all the projects related to the wrapping of the Jackess module, and all of these are under the working set called smcubes_dependencies. So we should open the working set, select each project in there and right click and choose 'close projects'. After this the IDE should look like this:

![close_projects](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/setup_dev_env/close_dependencies.PNG)

choose 'file->refresh' from the toolbar

With the Java files generated, then subsequent changes to logic or UI can be compiled by choosing project->clean and from the tool bar and then choosing 'clean all projects' . You will notice in the problems tab some MWE2 errors, thes are ok, the MWE2 files are used primarily by the Maven build. An example of the errors is shown below:

![mwe2problem](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/setup_dev_env/MWE2Problem.PNG)

Also if you choose 'project->build automatically' from the tools bar then updates to the logic or UI are automatically build as you change them. If you want to change a model (i.e. a file ending in '.ecore') then you will need to re-generate the java files for that model before building.

### Run the application

From tool bar choose Run -> run configurations

Double click on Eclipse Application

Change the name to efbt

Chose JRE-11

Then click apply.

![runconfig](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/setup_dev_env/runconfig.PNG)

To run this configuration go again to Run -> run configurations, choose the efbt run configuration and click run.

To degug this configuration go again to run -> debug configurations, choose the efbt run configuration and click debug.

when you run or debug then  second eclipse workbench should appear.

In debug mode you can set breakpoints in the initial IDE workbench.
 
Close the welcome tab.

Choose File->New->Example form the Toolbar

Choose 'CoCaSon Example' to open the example projects










