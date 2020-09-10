Using Maven, run the build as maven install from the org.eclipse.efbt.dependencies directory, then run maven install from the org.eclipse.efbt.parent directory. mvn install -U may be requred if maven is not fully updated (-U option means it will takelonger).
then run mvn install -skiptests from the org.eclipse.efbt.cocason directory .

A zip file of the CoCaMo repository will be created under org.eclipse.efbt.parent\releng\org.eclipse.efbt.cocamo.repository\target . Install this repository into an instance of the Eclipse Modelling Tools Package.

A zip file of the CoCaSon repository will be created under org.eclipse.efbt.cocason\releng\org.eclipse.efbt.cocason.repository\target . Install this repository into an instance of the Eclipse Modelling Tools Package.




