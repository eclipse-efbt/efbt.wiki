SparkSQL is a language based on SQL 1999 standard which included ways of dealing with more structured data (particularly structs and arrays).

SparkSQL can run on the popular Apache Spark analytics engine.

Like VTL, SparkSQL focusses on chaining together dataset transformations which are immutable and side effect free, this makes transformations easier to test and easier to run in a fast and parallel fashion.

The goal of SparkSQL for LDM is to allow more concise transformations, by allowing a component (column) of an intermediate dataset to be a full entity (like an instrument) instead of only primitive types (numbers, strings and enumerations), and also to allow for differentiating behaviour based on subtypes, but done in a way that is intuitive to users of SQL (hence allowing for some useful levels of abstraction).

Some overall aspects defining SparkSQL for LDM are below:

We create a table for each entity in the BIRD Logical Data Model, we call these the input layer tables.

Tables have one column per attribute, and one column per attribute on any supertypes.

We perform transformations on tables by creating views on top of the tables.

We Also create views on top of views in order to chain more complex logic together, similar to the transformation chains described by VTL.

SQL1999 has the concept of structs which can be considered as a special column which consists of a set group of other columns. We introduce a special type of struct which also has a ‘type’ the type is just the name of one of the input layer tables, we call it a TypedStruct

We add a special statement  “MakeStruct” which takes as input an input layer table. MakeStruct creates a view consisting of 1 row per row in the input layer table, and just 1 column, which is a TypedStruct, the type of the TypedStruct is the name of the input layer table, the columns within the struct are the columns of the input layer table.

We introduce a function called isType(Column, tableName) which can take a TypedStruct column as a parameter and the name of an input layer table. IsType returns true if the contents of the TypedStruct column has a type equal to the tableName. Importantly IsType also returns true if the contents of the TypedStruct column has a type which is a subtype of the tablename according to the LDM inheritance relationships.

IsType helps us to filter a table based upon the type of contents in one of the StructTyped Columns, which is extremely useful.

We also introduce to the language, similar to the AS clause in SQL, a clause called AsType, which is to be used in conjunction with AS , and can only be used with TypedStruct columns. e.g. ‘select equity from trades AS theInstrument ASType Instrument’ forces the type of a resulting TypedStruct column to be Instrument . In this example the column equity is a TypeStruct column of type Equity, and Equity is a subtype of Instrument as defined in the LDM. 

Note that a TypedStruct Column of type Instrument may hold structs which are of Type instrument or any subtype of Instrument as defined by the inheritance relationships in the LDM. Note that the isType function looks at the type of struct, not the type of the column. Note that AsType can only be used to create a column as the same type as it was or a supertype as in the example.

Here is an example visualization of the Attribute Lineage Model we plan to produce from the language:

![attribute_lineage_model](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/sql_ldm/fullPicWithTracability.PNG)



