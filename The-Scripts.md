# The scripts 
Eclipse Free BIRD Tools contains a number of easy to run scripts to perform useful tasks with the artifacts of BIRD. 

There are different ways to run any script, including an easy no-install approach using Github codespaces, running the scripts is documented at https://github.com/eclipse/efbt/wiki/Running-the-scripts

The input to the scripts is a set of files downloaded from the BIRD website.  Instructions of how to download the information from the BIRD website is documented at https://github.com/eclipse/efbt/wiki/Downloading-Files-from-the-ECB-website . The input files should be placed in the directory ecore4reg/python/resources. 

The results are placed in the sub-directories of ecore4reg/python/results which are cleared as the first step of all scripts.

Some scripts also require some CSV files exported form the SQLDeveloper version of the BIRD LDM or Enriched Input Layer . Instructions of how to export these are  documented at https://github.com/eclipse/efbt/wiki/Export-Files-form-SQLDeveloper . Note that some scripts require exports from a SQLdeveloper model using codes such as PRTY instead of full names such as Party. Some scripts need an export from the  Enriched Input Layer and some from the Logical Data Model.

## generate_generation_transformations.sh

This script creates generation transformations for Finrep in Excel format and in pseudoSQL. It does not require input files from SQLDeveloper.

## create_model_from_website.sh 

This script creates latest finrep ecore files including subdomains in the output layers...input layers come from website definition of input layer cubes (enriched input layer). Because  the website does not yet include the table relationship information in an easy to access way we supplement this with the relationship information from the SQLDeveloper export files. CORRECTION ...the website includes the relationships so we will amend and get this information from the website.

Here we must have exported the Enriched input layer (which uses codes) and not the Enriched input layer with full names

## create_transformations_and_model_with_codes.sh

Does the combined action of the 2 scripts above, and has the same requirements

## run_matching_algorithm_from_website.sh

runs a matching algorithm on input and output models using field name comparison. Input layers come from SQLDeveloper output layers come from the ECB website definition of output layers.
Here we must have exported the Enriched input layer with full names

## create_finrep30_ecore_without_subdomains.sh  

creates latest finrep ecore files not including subdomains in the output layers (we use the ultimate domain here)...input layers come from SQLDeveloper, here we must have exported the Enriched input layer with full names.currently creates input layer only.

## createECoreLDMWithJSON.sh 

creates an Ecore LDM from SQLdeveloper export files, here we must have exported the Logical Data Model when downloading from SQLDeveloper. This requires a file called arcs,csv which contains the information about disjoint subtypes. This file can be created by following the instructions at [get_arcs](https://github.com/eclipse/efbt/wiki/Running-the-Get_arcs-script)  

## explode_subtypes.sh

Takes the root tables from the LDM  and exands their subtypes and  disjoint subtypes. This requires a file called arcs.csv which contains the information about disjoint subtypes. This file can be created by following the instructions at [get_arcs](https://github.com/eclipse/efbt/wiki/Running-the-Get_arcs-script). The results are put in the results/csv directory. The results show summary breakdowns for the root table,showing valid combinations of subclass discriminators, and full breakdowns showing the required attributes for any discriminator combination.

## create_sdd_analysis_model_with_csv.sh
Takes lots of SDD information from the BIRD website downloads, and creates a usable Ecore4Reg model for doing analysis on SDD objects. It also exports one such analysis in the results/csv folder where the details of SDD combinations are output for each finrep report cell, alongside the cell details (template, column, row). We need more website files for this script since it captures almost all of SDD. These extra files are listed at https://github.com/eclipse/efbt/wiki/Downloading-Files-from-the-ECB-website
