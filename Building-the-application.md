Requirements: Maven and Java 11.

To build the application you should:

Clone the github repository into a directory.

Run the following commands:

cd org.eclipse.efbt.cocamo.core

mvn install

cd ..

cd org.eclipse.efbt.dependencies.accessdb

mvn install

cd ..

cd org.eclipse.efbt.cocamo.smcubes

mvn install

cd ..
 
cd org.eclipse.efbt.cocamo.functions

mvn install

cd ..

cd org.eclipse.efbt.cocamo.lineage_core

mvn install

cd ..

cd org.eclipse.efbt.cocamo.attributelineage

mvn install

cd ..

cd org.eclipse.efbt.cocamo.datalineage

mvn install

cd ..                    

cd org.eclipse.efbt.ldm

mvn install

cd ..

cd org.eclipse.efbt.cocamo.trl

mvn install

cd ..

cd org.eclipse.efbt.controller.model

mvn install

cd ..

cd org.eclipse.efbt.cocason.dsl.cocason.parent -DskipTests

mvn install

cd ..                    

cd org.eclipse.efbt.cocason

mvn install 

cd ..

cd org.eclipse.efbt.controller.component

mvn install

cd ..

cd org.eclipse.efbt.complete_repo

mvn install

cd ..

The following zip file will be produced under the root directory to where the GitHub repository was cloned.:

org.eclipse.efbt.complete_repo\releng\org.eclipse.efbt.repository\target\org.eclipse.efbt.repository-1.0.0-SNAPSHOT.zip

This zip file is an eclipse repository and can be used to install Eclipse Free BIRD Tools into an Eclipse IDE.
We show how to do this in "Installing the Application" in this Wiki.




