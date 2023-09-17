# LDM as a horizontal and vertical composition of small and simple tables

We discuss here a way of looking at the LDM, which can influence some design decisions on a more LDM focused implementation of transformation in this project.

We introduce 5 ideas as a means to achieve this

## A root concept

this is the root Entities  of the LDM, they are also the root tables in the  forward engineered Input Layer, such as Party and Instrument.

## Business concept

A business concept is a concept of data such as ‘other loans’ or ‘Balance sheet recognized financial asset instrument according to International Financial Reporting Standard (IFRS)’. 

They relate to specific choices of discriminator fields in the LDM. 

An ‘instance’ of a business concept (like 1 other loan) would have a primary key. 

Business concepts have a single hierarchy which is for a single Root concept, only leaves are concrete. 

For each root concept we have multiple business concepts in a hierarchy. 

We can describe a group of concepts by pointing to a non-leaf node in the hierarchy. 

From the LDM we can derive the entire set of allowable concepts from the allowed combination of discriminators.

Note that the choice of some discriminators precludes the existence of others. 

## Business concept table

A table that has just the attributes required for that concept and no more. It can be considered as horizontal concatenation of the attributes from a set of  table sections.

  
## Table section

this is a group of columns always grouped together, there is one for each individual entities in the LDM. 

Different business concept tables can be composed of different mixtures of table sections. 

Table Sections may have primary keys and foreign keys but not ‘relationships’..i.e. they contain attributes of basic types like String, number, etc and can be represented as a csv file or a relational table

## Vertical Composition of Business concepts tables.

As a visualization technique, if we want to show some instance data for some similar concepts, e.g. 1 Other loan and 1 Credit Card debt (which are under the same root concept) then we show a grid of data which has as columns the union of columns from both business concept tables (they will have some overlap in column names) and have a row of data for the other loan, and one for the credit card.

## Questions To Consider

We want to consider here also some questions:

1.)	Within root concept, will all the business concepts have the same granularity?

2.)	For a business concept do the individual Table sections have the same granularity

3.)	Can we deal with links across 2 root concepts, like can we have other loans’ that are  ‘Balance sheet recognized financial asset instrument according to International Financial Reporting Standard (IFRS)’

4.)	Are there hidden challenges when we have foreign keys in a Table Section, particularly if it links to a table under a different root concept..

