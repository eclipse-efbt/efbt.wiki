# !! currently being amended to reflect new build structure
#  Build Instructions for Eclipse Free BIRD Tools

This document describes the steps to build and run the Eclipse Free BIRD Tools (efbt) project.
It is split into 4 steps, some of these are automated, some are manual but are planned for automation in the future.

1. Set up the development environment.
2. Create the Java files from the aorta ecore files.
3. Build Aorta and the langauge server for Aorta (which can be used in the web front end Eclipse Theia)
4. Build Bird and its desktop user interface
5. Run the desktop user interfae.

If you have any problems with these setup steps feel free to ask for help by emailing  info@birdsoftwaresolutions.com

## Requirements 

You will require admin privileges to install software on your machine and you will require that Java as installed, version  1.8 or above.

## Set up the development environment

We use the eclipse installer to setup a custom Eclipse IDE for development, with all the required features preloaded. The 2 setup files required are part of the publicly available efbt  github repository. Firstly we download those 2 setup files locally, the easiest way to do this is to go to https://github.com/eclipse/efbt in a web browser, choose the develop branch, and click on ‘clone or download’ and choose download as ZIP.

 ![dowloadZIP](https://github.com/eclipse/efbt/blob/develop/build_documentation/downloadZIP.PNG)

Extract this zip file to some location.
Download the Eclipse Installer from https://www.eclipse.org/downloads/packages/
![installer](https://github.com/eclipse/efbt/blob/develop/build_documentation/1EclipseInstaller.png)
 
Run the downloaded exe.
On the top left corner choose advanced mode and choose to keep the installer in a permanent location.
A link should appear on your desktop if you are using windows.
Click on <User Products>. Click on + in the top right, and then choose ‘browse file system’ to choose the following file from the ZIP that you downloaded and extracted from GitHub “efbt-develop\efbt\org.eclipse.efbt.oomph\FreeBIRDToolsProduct.setup”

**Note** that if you had an older version of the setup file, you would need to delete the reference to it here first, then add the more recent one.

![setup1](https://github.com/eclipse/efbt/blob/develop/build_documentation/2eclipsesetup.png)
 

You should then see freebirdtools Profile added. Choose product version ‘latest’, pick a java JVM and ensure bundle_pools tickbox is clicked as follows:

![setup2](https://github.com/eclipse/efbt/blob/develop/build_documentation/3eclipsesetup2.png)
 

Click next. You may find that freebird tools project has been added automatically to github projects, if not add it by selecting github Projects, then clicking + , then finding efbt-develop\bundles\org.eclipse.efbt.oomph\FreeBIRDTools.setup . 

**Note **that if you had an older version of the profile file, you would need to delete the reference to it here first, then add the more recent one.

Select this project by pressing the checkbox as follows:

![setup3](https://github.com/eclipse/efbt/blob/develop/build_documentation/4eclipsesetup3.png)
 

Click Next.

Choose a local installation directory, and click on “look at all variables”.
 for the freebirdtools Github repository field click the dropdown and choose “HTTP readonly /anonymous” as follows:

![oomph_variables](https://github.com/eclipse/efbt/blob/develop/build_documentation/OomphVariables.PNG)
 

Click Next then Finish, Accept the licenses . 

If you are doing this for the first time it will take some time to download all the related stuff.

When it is finished you can click finish in the Eclipse installer, you will see ‘Press Finish to close the dialogue.’
An Eclipse workspace should open automatically, and it should execute startup tasks, which should set up a local git repository in the git sub directory of the installation directory you chose, it should clone the code from the GitHub website, and import it into Eclipse as folders. 

In the unlikely case that this fails these steps would need to be done manually.

Close the welcome screen to see the folders.

## Create the Java files from the Aorta Ecore Model files

In future this will be done by an automated step (using the Maven or Gradle build system) however we need to do it manually for now.

We have several projects which are responsible for just one thing, defining part of the model.
These projects have names starting with  org.eclipse.efbt.bird.model or org.eclipse.efbt.oa4rr.model.
Each of these projects has a directory called model. The model directory will have some .ecore files which represent a model, and one .genmodel which generates java classes from the .ecore models.
the .genmodel can be run by double-clicking it to open it (it will open in the top right panel), then right-clicking on the root element in the top right panel and choosing "generate all". 

![generate_all](https://github.com/eclipse/efbt/blob/develop/build_documentation/generateAll.PNG)

You should see src directory appear in the project, and 3 other projects being created( with extensions .edit, .editor and .testing).

In theory, this can be done for the projects in any order (and there will be temporary compile errors until they have all been done), but its best to do in the order of dependency which is:

module_management

input_data_structures

deep_structure

column_structures

column_structured_data

output_data_structures

report_structures

functions

requirements_text

spreadsheet_lineage

functionality_breakdown

Dataset_based_functional_domain_breakdown

report_based_report_based_functional_domain_breakdown

technical_specification_breakdown

execution_environment

test_definition

requirements_based_test_definition

structural_change_test_definitions

test

requirements_artefacts

bdd_test_definitions

bird_artefacts






While doing this the very bottom right corner should say building workspace, this should allow all workspaces to be built and not have red crosses describing compile errors.

This completes the build of the generated java code.

## Ensure build path is correct
As we do not yet have an automated Maven build, for now we need to download 1 dependant jar files and it to the correct build path manually.

The org.eclipse.efbt.bird.component.rules_and_data_structures_manager project needs a jar file called jackcess-3.0.1 to compile.

Download this jar file from https://sourceforge.net/projects/jackcess/files/ .

Add it to the build path by right clicking on org.eclipse.efbt.bird.component.rules_and_data_structures_manager project and choosing build path -> configure build path, then in the Libraries Tab choose 'add external Jar', add the saved jar file and choose ‘Apply and Close’
 
![add_external_jar](https://github.com/eclipse/efbt/blob/develop/build_documentation/addexternaljar.PNG)
So after you should see : 
 
![jakcess added](https://github.com/eclipse/efbt/blob/develop/build_documentation/jacckess_added.PNG)



## Run the application
from top menu choose Run -> run configurations
Double click on Eclipse Application
Change the name to FreeBIRDTools
 then click run

A second eclipse workbench should appear.
 
Close the welcome tab.

Chose the perspective widget , choose git, click  open

![git_perspective](https://github.com/eclipse/efbt/blob/develop/build_documentation/7gitperspective.png)
 
Choose add an existing local Git Repository.

Browse and Choose the git directory  under the installation folder that you chose.
For me its under C:\Users\Neil\freebirdtools-develop\git\ 

![addgit1](https://github.com/eclipse/efbt/blob/develop/build_documentation/addgit.PNG)

Select the efbt repo and click add:

![](https://github.com/eclipse/efbt/blob/develop/build_documentation/addgit2.PNG)


 
Click on open perspective and choose modelling.

![modelling](https://github.com/eclipse/efbt/blob/develop/build_documentation/modelling_perspective.PNG)
 
Then in the model explorer right click and choose import->git->Projects from Git.
![projects_from_git](https://github.com/eclipse/efbt/blob/develop/build_documentation/8projectsfromgit.png)
 
Then choose “ existing local repository” , click next.

Choose efbt, then click next.

“import existing eclipse projects” checkbox should be clicked.

Highlighted should be “Working tree”, click next.

Choose deselect all.

Select 
org.eclipse.efbt.oa4rr.ui.sirius.testmanager
org.eclipse.efbt.oa4rr.example.testing
org.eclipse.efbt.bird.ui.sirius
org.eclipse.efbt.bird.example

The pic below shows 3 of these projects as that's all that fits on one screen. remember to choose all 4.

 ![project_selection](https://github.com/eclipse/efbt/blob/develop/build_documentation/inportprojects2.PNG)

Click finish.

Select org.eclipse.efbt.bird.example\bird_import\variables.efbt_defintions

![release](https://github.com/eclipse/efbt/blob/develop/build_documentation/variablesfile.PNG)
 
Can you see an arrow next to it?

If not it may be that the model nature is not yet applied.

If you find this is the case then you can remove and reapply the modelling nature by right clicking on the org.eclipse.efbt.bird.example project and choosing configure->remove Modelling Project nature. 

Then right-clicking on the project  again and choosing “configure->convert to modelling project”
Click the arrow next to variables.efbt_defintions to drilldown and then Right Click on 'country of residence'.

Choose “new representation” and then “new VARIABLE” or “Other”, whichever appears.

If given a choice choose VARIABLE and choose from the one with the folder and sunshine icon, not just the sunshine, and click finish after you chose.

Click OK.

It should appear, if not try right click and “new representation” again.

You should see one of many visual representations from Eclipse Free BIRD Tools:
 
![show diagram](https://github.com/eclipse/efbt/blob/develop/build_documentation/country.PNG)

you can do the same with the example processing element of the functional_modules.functionality_module file in 
the org.eclipse.efbt.oa4rtt.example.testing project under the example/extra directory

![show diagram2](https://github.com/eclipse/efbt/blob/develop/build_documentation/exampleProcessing.PNG)


