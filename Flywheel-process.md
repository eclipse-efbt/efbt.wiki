Flywheel process (under construction)

We provide a repeatable process for creating BIRD content, using only open ource tools.

Below are the set of steps to extend BIRD with a new report (or part of a report)

* 1.)	choose your report
* 2.)	choose your base repos, as IL or LDM, e.g FreeBIRD or FreeBIRD_IL
* 3.)	choose your subset of the report
* 4.)	find the dimensions and members needed by looking at the COREP template
* 5.)	create the annotated template in SMCubes using the DPM tool 
* 6.)	consider carefully the mapping to the subpart of the reference annotated template.
* 7.)	Create mappings analysis for these in Excel first 
* 8.)	Add any newly required dimensions and members to the SQLDeveloper data model, export to CSV.
* 9.)	If using IL, consider where these should be put in LDM add to LDM then forward engineer to IL
* 10.)	Create any new dimension/subdimensions in  the BIRD meta data.
* 11.)	Create any new hierarchies with the hierarchy editor, or with eh LDM->hierarchy editor tool
* 12.)	Create the mappings in the tool
* 13.)	Create the Reference annotated template 
* 14.)	Create the Reference output layer
* 15.)	Update the joins file
* 16.)	Run the gap analysis
* 17.)	Compliment the Python.

