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

NextGen generates transformation rules in **SMCubes format**. These are about **98% complete** and require only minor adjustments in well-specified areas. Our tooling supports this tuning step, guided by a comprehensive **gap analysis** between the BIRD Logical Data Model (LDM) and the target output.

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
