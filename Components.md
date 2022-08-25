# Components Reference

## Speckle Query System

### Query Parameter
This component creates a single criteria for the query. Multiple of this component can be used to query for multiple parameters, in which case, all the criteria are combined using **AND** operator.

![Query Param Component](./assets/QueryParamComponent.png "Query Param Component")

| Inputs | Outputs
| ---|---
| **Key(K)** <br> *Property to query for*. | **Param(P)** <br> *A single criteria that can be used in a **Query Layer** component.*
| **Value(V)** <br> *The value of the property to query for.* | 
| **Operator(O)** <br> *Operator to be used for comparison. (1: Equals, 2:NOT Equals, 3:...)* |
| **Value Type(T)** <br> *Type of the property. (0: text Value, 1: Numerical Value)*


### Query Layer
This component is used to combine multiple query criteria together and extract specific fields from the query result.

![Query Param Component](./assets/QueryLayerComponent.png "Query Param Component")

| Inputs | Outputs
| ---|---
| **Layers(L)** <br> *Previous Layer, used for querying nested objects*. | **Layer(L)** <br> *The query layer that can be inputed into the Query Component*
| **Params(P)** <br> *Query Params to use for the query. If multiple params are used, they are combined using **AND** operator.* | 
| **Select(S)** <br> *Which properties of the objects that meet the criteria should be extracted?* |
| **Depth(D)** <br> *How many layers of nested objects to search?* | 


### Query
This component runs the query and outputs the results. Currently, only the deepest layer of the query is returned. (This will change soon to return all of the objects in all the query layers)

![Query Component](./assets/QueryComponent.png "Query Component")

| Inputs | Outputs
| ---|---
| **Account(A)** <br> *Speckle Account to be used for the query.* | **Stream ID(SID)** <br> *Speckle Stream ID of each of the queried streams.*
| **ID/URL** <br> *ID or URL of the stream, branch, or commit that should be queried.* | **Object ID(OID)** <br> *Speckle Object ID of the objects that met the query criteria.*
| **Layers(L)** <br> *Query layer that holds all the parameters and requested fields.* | **Results(RES)** <br> *Object URL of the objects that met the query criteria.*
| | **Fields(FIL)** <br> *The fields values, in the same order as inputed to the **S** input of the **Layer** component. If Object's ID is not one of the inputs to **S**, it will be included in the output as the last item.*
| | **out** <br> *Raw output of the query. (for debugging)*


## BCF Plugin

### Part

### Sheet

### Project

### Sheets
