# Setup development and debug environment

If you would like to amend or debug the project code, or have a simpler navigation in order to understand the code,  then this is best done using the pre configured Eclipse development environment

This document describes the steps to setup this environment. 

If you have any problems with the setup you can reaise a query on the efbt [forum](https://www.eclipse.org/forums/index.php/f/518/)

## Requirements 

You may require admin privileges to install software on your machine and you will require that Java JDK 11 is installed.

## Set up the development environment

We use the eclipse installer to setup a custom Eclipse IDE for development, with all the required features preloaded. The 2 setup files required are part of the publicly available efbt  github repository. Firstly we download those 2 setup files locally, the easiest way to do this is to go to https://github.com/eclipse/efbt in a web browser, choose the develop branch, and click on "clone or download" and choose download as ZIP.

 ![dowloadZIP](https://github.com/eclipse/efbt/blob/develop/build_documentation/downloadZIP.PNG)

Extract this zip file to some location.
Download the Eclipse Installer from https://www.eclipse.org/downloads/packages/
![installer](https://github.com/eclipse/efbt/blob/develop/build_documentation/1EclipseInstaller.png)
 
Run the downloaded exe.

On the top left corner choose advanced mode and choose to keep the installer in a permanent location.
A link should appear on your desktop if you are using windows.
Click on <User Products>. Click on + in the top right, and then choose "browse file system" to choose the following file from the ZIP that you downloaded and extracted from GitHub efbt-develop\dev\org.eclipse.efbt.oomph\FreeBIRDToolsProduct.setup

**Note** that if you had an older version of the setup file, you would need to delete the reference to it here first, then add the more recent one.

![setup1](https://github.com/eclipse/efbt/blob/develop/build_documentation/2eclipsesetup.png)
 

You should then see freebirdtools Profile added. Choose product version "latest", pick a java JVM (version 11) and ensure bundle_pools tickbox is clicked as follows:

![setup2](https://github.com/eclipse/efbt/blob/develop/build_documentation/3eclipsesetup2.png)
 

Click next. You may find that freebird tools project has been added automatically to github projects, if not add it by selecting github Projects, then clicking + , then finding efbt-develop\dev\org.eclipse.efbt.oomph\FreeBIRDTools.setup . 

**Note **that if you had an older version of the profile file, you would need to delete the reference to it here first, then add the more recent one.

Select this project by pressing the checkbox as follows:

![setup3](https://github.com/eclipse/efbt/blob/develop/build_documentation/4eclipsesetup3.png)
 

Click Next.

Choose a local installation directory, and click on "look at all variables".
 for the freebirdtools Github repository field click the dropdown and choose "HTTP readonly /anonymous" as follows:

![oomph_variables](https://github.com/eclipse/efbt/blob/develop/build_documentation/OomphVariables.PNG)
 

Click Next then Finish, Accept the licenses . 

If you are doing this for the first time it will take some time to download all the related stuff.

When it is finished you can click finish in the Eclipse installer, you will see "Press Finish to close the dialogue"
An Eclipse workspace should open automatically, and it should execute startup tasks, which should set up a local git repository in the git sub directory of the installation directory you chose, it should clone the code from the GitHub website, and import it into Eclipse as folders. 

In the unlikely case that this fails these steps would need to be done manually.

Close the welcome screen to see the folders.

This step also installs all necessery and useful tools to do developement. It also installs all plugins which are required to build the project.

## Simplifying layout using working sets

To simplify the navigation of the code we split them into "working sets". To see these working sets click on the 3 dots which allow us to choose some presentation options in the Eclipe IDE as shown here : ![pressentation](presentationdots)

And then choose "top level elements->Working sets"

Then click again on the 3 dots and choose "select working set" and choose all working sets except for "Java Main Sources" and "Java Test Sources".

The Model Explorer tab in your IDE setup should then look like this:

![working sets](working sets)






