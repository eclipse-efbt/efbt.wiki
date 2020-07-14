Using Maven, run the build as maven install from the org.eclipse.efbt.dependencies direcotry, then run maven install from the org.eclipse.efbt.parent directory. mvn install -U may be requred if maven is not fully updated (-U option means it will takelonger)

A zip file of the repository wil be created under org.eclipse.efbt.aorta.repository\target . Install this repository into an instance of the Eclipse Modelling Tools Package.

Currently issue https://github.com/eclipse/efbt/issues/168 highlights one issue with running the application.
