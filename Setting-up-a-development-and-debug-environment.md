# Setup development and debug environment

If you would just like to use the application to view and edit bird related artefacts, then you dont need to follow this step. However if you would like to amend or debug the efbt project code, or have a simpler navigation in order to understand the code,  then this is best done using the pre configured Eclipse development environment. We make use of a feature called Oomph profiles to easily set up a preconfigured Eclipse IDE suitable for developement on the project.

This document describes the steps to setup this environment. 

If you have any problems with the setup you can raise a query on the efbt [forum](https://www.eclipse.org/forums/index.php/f/518/)

## Requirements 

You may require admin privileges to install software on your machine and you will require that Java JDK version 11 is installed. Also you must have Maven installed (https://maven.apache.org/install.html)

## Set up the development environment

We use the eclipse installer to setup a custom Eclipse IDE for development, with all the required features preloaded. The 2 setup files required are part of the publicly available efbt  github repository. Firstly we download those 2 setup files locally, the easiest way to do this is to go first to https://raw.githubusercontent.com/eclipse/efbt/develop/dev/org.eclipse.efbt.oomph/FreeBIRDToolsProduct.setup  and right click on the page and choose "Save Page As" and choose a place to save the file. Then  go to https://raw.githubusercontent.com/eclipse/efbt/develop/dev/org.eclipse.efbt.oomph/FreeBIRDTools.setup and right click on the page and choose "Save Page As" and choose a place to save the file.

Download the latest Eclipse Installer from https://www.eclipse.org/downloads/packages/

As of Dec 2021 the latest release is 2021-12

![installer](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/setup_dev_env/eclipse_installer.PNG)
 
Run the downloaded exe.

On the top right corner choose advanced mode and choose to keep the installer in a permanent location.
A link should appear on your desktop if you are using windows.
Click on <User Products>. Click on + in the top right, and then choose "browse file system" to choose the FreeBIRDToolsProduct.setup file that you saved earlier.

**Note** that if you had an older version of the setup file, you would need to delete the reference to it here first, then add the more recent one.

![setup1](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/setup_dev_env/2eclipsesetup.png)
 

You should then see freebirdtools Profile added. Choose product version "latest", pick the justJ JRE 11 or JRE 16.02 (currently EFBT is compiled using java 11, tested on JustJ JRE 11 and JRE 16.02 at runtime) and ensure bundle_pools tickbox is clicked as follows:

![jre11](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/setup_dev_env/jre11.PNG)
 

Click next. You may find that freebird tools project has been added automatically to github projects, if not add it by selecting github Projects, then clicking + , then finding FreeBIRDTools.setup that you saved earlier. 

**Note **that if you had an older version of the profile file, you would need to delete the reference to it here first, then add the more recent one.

Select this project by pressing the checkbox as follows:

![setup3](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/setup_dev_env/4eclipsesetup3.png)
 

Click Next.

Choose a local installation directory, and click on "look at all variables".
 for the freebirdtools Github repository field click the dropdown and choose "HTTP readonly /anonymous" as follows:

![oomph_variables](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/setup_dev_env/oomphJDKVar.PNG)
 
or you may want to choose git@github.com:eclipse/efbt.git if you will be commiting changes to the repository.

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

A description of the file layout and overall design of Eclipse Free BIRD Tools is provided in a seperate wiki https://github.com/eclipse/efbt/wiki/File-Structure-and-Project-Design

## Generate java files from the models

For each model we have already generated the java files which represent this model and are stored in the src-gen directories.

A seperate wiki page is being created to show how to re-generate these jave files if you wish to change the model.

## Compile from within the IDE

Compilation from within the IDE is well tested with JustJ 11 and JustJ 16.02,

so you should choose the justJ JRE as default JRE and make sure it is default for JavaSE-11 environent. This can be done in the windws->preference->Java->installed JREs and  This can be done in the windows->preference->Java->installed JREs->Execution Environments tabs as below.

![installed_jres](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/setup_dev_env/Java_Installed_JRE.PNG)

![execution_environments](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/setup_dev_env/JAva_ExecutionEnvironemnts.PNG)

Compilation should be done to compliance level of Java 11 (even if using a Java 16 JRE), this should be set in the windows->preference->Java->Compiler settings as below.

![java_compiler](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/setup_dev_env/JavaCompiler.PNG)


### access dependencies

To compile from within the IDE we need to first close a few projects related to a dependency on a library called Jackcess. Jackcess is a Java library required for reading MSAccess databases, and is used to read from the current BIRD access database. All of the other compilation dependencies for EFBT are eclipse plugins. However Jackcess is available currently only as a Maven module (we hope to change this soon). 

To deal with this we create a wrapper for this Maven plugin and in our maven build we change it into an eclipse plugin. We dont foresee this wrapper code changing very often. Therefore in the pre-configured dev environment we have already installed the latest compiled version of this plugin, so it does not need to be compiled again from within the IDE. 

This means that we should close all the projects related to the wrapping of the Jackess module, and all of these are under the working set called smcubes_dependencies. So we should open the working set, select each project in there and right click and choose 'close projects'. After this the IDE should look like this:

![close_projects](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/setup_dev_env/close_dependencies.PNG)

choose 'file->refresh' from the toolbar

With the Java files generated, then subsequent changes to logic or UI can be compiled by choosing project->clean and from the tool bar and then choosing 'clean all projects' . 

Also if you choose 'project->build automatically' from the tools bar then updates to the logic or UI are automatically build as you change them. If you want to change a model (i.e. a file ending in '.ecore') then you will need to re-generate the java files for that model before building.

You may see some errors in the problems tab after compilation that state that pom.xml has some missing artefacts related to accessdb dependencies. This will not affect running the application. This occurs because Eclipse is checking that the  pom.xml file (used by the Maven build tool) has all dependencies available, even if you are not building with Maven. These errors should go away if you build the application using Maven also as described in https://github.com/eclipse/efbt/wiki/Building-the-application, you may then need to update the project from Eclipse also using right click->maven->update project on each pom.xml and clicking both access_dependencies_external and access_dependencies_plugin ......we are currently investigating a quicker way to do this.

### Run the application

From tool bar choose Run -> run configurations

Double click on Eclipse Application

Change the name to efbt

Chose JavaSE11 as exection environment

Then click apply.

![runconfig](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/setup_dev_env/runconfig.PNG)

To run this configuration go again to Run -> run configurations, choose the efbt run configuration and click run.

To degug this configuration go again to run -> debug configurations, choose the efbt run configuration and click debug.

when you run or debug then  second eclipse workbench should appear.

In debug mode you can set breakpoints in the initial IDE workbench.
 
Close the welcome tab.

Choose File->New->Example form the Toolbar

Choose 'EFBT Example' to open the example projects










