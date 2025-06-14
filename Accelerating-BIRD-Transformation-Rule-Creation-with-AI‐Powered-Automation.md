# Accelerating BIRD Transformation Rule Creation with AI-Powered Automation

In the BIRD transformation rules for **FINREP**, we currently manage around **15 derivation rules** — compact pieces of logic that are relatively simple.

However, the vast majority of the work lies in creating the **generation rules** — the detailed transformation logic that drives how each report is constructed. In fact, these generation rules make up approximately **98% of the full transformation effort**.

To streamline this process, we use the **Eclipse Free BIRD Tools** with our [NExtGEN](https://github.com/eclipse-efbt/efbt/wiki/BIRD-NEXtGEN) automation engine — which executes the rule creation process with high precision.

## How It Works

The input to this process consists of:

- **EBA-annotated templates** — providing clear, EBA-driven report requirements broken down into dimensions and members.
- A **mapping** between EBA members/dimensions and those of the **ECB’s Single Data Dictionary (SDD)** — a mature dictionary at the core of BIRD already used in **AnaCredit**.

## The Two-Phase NextGen Process

### Phase 1

NextGen generates transformation rules in **SMCubes format**. These are about **98% complete** and require only minor adjustments in well-specified areas. Our tooling supports this tuning step, guided by a comprehensive **gap analysis** between the BIRD Logical Data Model (LDM) and/or the BIRD Ecnriched Input Layer and the target output.

### Phase 2

NextGen produces an **executable Python version** of the transformation rules. Again, the output is approximately **98% complete**, with tool-supported refinements applied where needed.

## Bringing AI into the Process

We already provide tools to help create the critical **EBA-to-SDD mappings** — a key enabler of the entire transformation flow.

Today, we are launching a new initiative to bring **AI assistance** into this mapping process. Our goal is to move towards a **highly assisted, AI-augmented creation pipeline** for BIRD transformations — with a **human-in-the-loop** to ensure accuracy and quality.

By applying AI to the mapping step, we aim to:

- **Accelerate** the overall transformation rule creation process  
- **Improve consistency** across mappings  
- **Reduce manual effort**  
- **Scale** to new reporting domains more easily  

This is a key step in our vision for a **next-generation, automated BIRD transformation pipeline** — powered by AI and expert validation.

## AI Approach

We consider 2 styles of approach, and we can use a mixture of the two

### Pattern recognition

We have a lot of existing mappings for Finrep and Asset Encumberance in BIRD, and these contain a lot of details of the relationship between EBA and SDD dictionaries already. We also have textual descriptions of all dictionary members. 

AI is great at pattern matching on large data sets.

 We can consider extracting  patterns and then applying these to new templates (such as COREP), we may find that this solution can also suggest some new SDD dictionary items if we do not already have candidates for these for target EBA templates, or that we can first introduce the candidates using work already done on making a candidate input layer for COREP.

### Evolution of artefacts, to match verifyable results

AI is getting better and better at evolving candidate solution (programs) and matching them to verifyable results. 

Googles Alpha Evolve is a key example of this. Still it is better with smaller code bases (like matrix multiplication) since there are so many possible combinations of possible source code. 

The mappings between EBA and SDD dictionaries have a strict structure well defined by the SMCubes standard,  and this limits the 'search space' of possible combinations to a more managable set. 

The creation of verifyable results requires some work and potentially business expertise. A mixture of pattern matching and evolution of possible mappings to meet a goal can be promising in extending the mappings for existing EBA templates to ones not yet covered in BIRD (E.g COREP) 