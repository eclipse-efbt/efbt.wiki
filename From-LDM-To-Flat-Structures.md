# This page is under construction

It is useful to be able to create a flat structure from the LDM (or ELDM) in BIRD.

It is not immediatealy obvios how to do this given the use of inheritence in the LDM

However this problem is not new, and there is lots of useul literature and frameworks in the field of Object Relationa Mapping to help us with this task.

Within Eclipse Free BIRD Tools we take the ELDM and create a prodcut specifc 'slice' of an Output Layer that is specific to a single regualtory report.

THe code to do this is at https://github.com/eclipse/efbt/blob/develop/birds_nest/pybirdai/process_steps/joins_meta_data/ldm_search.py 

We tqake an approach where we find the differnt entities of an LDM that need to be included in the flat structure.

The approach can be considered as recursively  going 'up and accross' form one or more entity in the LDM.

Here up means going up an inheretence tree and accross associations, but never down an inheritence tree.

We will describe this in more detail with picures and examples tomake it cleared.