# Open Architecture for Regulatory Testing Tools

## Introduction

The BIRD project sets out one data model for use in many regulations, usable by any financial institutions reporting in line with these regulations. This can replace a more siloed approach to individual vendors and banks making their own data models for regulatory logic , and in turn can  replace siloed testing. This brings opportunities in shared testing, standards in testing and tools for the testing standard.

Regulatory Testing is a complex field, we go over some of the concerns in the wiki document [Regulatory Testing Pattern Catalog](https://github.com/eclipse/efbt/wiki/Regulatory-Testing-Pattern-Catalog) 

In the Eclipse Free Bird Tools we set out  an "Open Architecture For Regulatory Testing Tools" (OA4RTT), the aim is to set one useful standard, managed in a vendor neutral way under governance of the Eclipse Foundation,  and this allows companies to provide interoperable , interchangeable,  tools to meet the standard. This standard also allows for more sharing of test cases as test cases which meet the standard should be usable in different tools that support the standard.

## Definition
The Open Architecture For Regulatory Testing Tools  is described using 2 things:

1.) A Model, this is a UML class diagram with no methods operation functions

2.) A set of components interfaces. These are a group of function call interfaces (with no implementation) grouped into components. The function calls may use elements of the model as types in the function signatures.

## Java  skeleton

It is the goal of the Open Architecture For Regulatory Testing Tools  that tools implementing the architecture can be implemented in multiple technologies , e.g. webservices and Python.

Within the Eclipse Free BIRD Tools project we provide an example of the interfaces using Java, and  a way of generating a java class per UML class using Ecore (Ecore is an implementation of Essential Meta Object Facility , an OMG standard for model driven engineering).

The project files related to the Open Architecture For Regulatory Testing Tools  all start with org.eclipse.efbt.oa4rr . project files  with the word 'component' show the component interfaces, the projects with the word 'model' in the name are for the model. Note that the component interfaces do not have an implementation of the interface, just a definition of the interface.

For now this Java Skeleton is the definition of the open architecture , but this will change shortly.

## BIRD Integration

Within the Eclipse Free BIRD Tools project we provide a java implementation of BIRD specific components which meet the Open Architecture for Regulatory Testing Tools , this does have an implementation of some of the interfaces.
