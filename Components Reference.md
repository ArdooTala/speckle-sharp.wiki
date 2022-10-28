# Speckle Query System

## Query Parameter
This component creates a single criteria for the query. Multiple of this component can be used to query for multiple parameters, in which case, all the criteria are combined using **AND** operator.

![Query Param Component](./assets/components/QueryParamComponent.png "Query Param Component")

| Inputs | Outputs
| ---|---
| **Key(K)** <br> *Property to query for*. | **Param(P)** <br> *A single criteria that can be used in a **Query Layer** component.*
| **Value(V)** <br> *The value of the property to query for.* | 
| **Operator(O)** <br> *Operator to be used for comparison. (1: Equals, 2:NOT Equals, 3:...)* |
| **Value Type(T)** <br> *Type of the property. (0: text Value, 1: Numerical Value)*


## Query Layer
This component is used to combine multiple query criteria together and extract specific fields from the query result.

![Query Param Component](./assets/components/QueryLayerComponent.png "Query Param Component")

| Inputs | Outputs
| ---|---
| **Layers(L)** <br> *Previous Layer, used for querying nested objects*. | **Layer(L)** <br> *The query layer that can be inputed into the Query Component*
| **Params(P)** <br> *Query Params to use for the query. If multiple params are used, they are combined using **AND** operator.* | 
| **Select(S)** <br> *Which properties of the objects that meet the criteria should be extracted?* |
| **Depth(D)** <br> *How many layers of nested objects to search?* | 


## Query
This component runs the query and outputs the results. Currently, only the deepest layer of the query is returned. (This will change soon to return all of the objects in all the query layers)

![Query Component](./assets/components/QueryComponent.png "Query Component")

| Inputs | Outputs
| ---|---
| **Account(A)** <br> *Speckle Account to be used for the query.* | **Stream ID(SID)** <br> *Speckle Stream ID of each of the queried streams.*
| **ID/URL** <br> *ID or URL of the stream, branch, or commit that should be queried.* | **Object ID(OID)** <br> *Speckle Object ID of the objects that met the query criteria.*
| **Layers(L)** <br> *Query layer that holds all the parameters and requested fields.* | **Results(RES)** <br> *Object URL of the objects that met the query criteria.*
| | **Fields(FIL)** <br> *The fields values, in the same order as inputed to the **S** input of the **Layer** component. If Object's ID is not one of the inputs to **S**, it will be included in the output as the last item.*
| | **out** <br> *Raw output of the query. (for debugging)*


---


# BCF Plugin

## Part V2
This component creates a BCF **Part** object (derived from Speckle Base Object) using a *Brep* and the part's properties.

![Query Component](./assets/components/PartV2Component.png "Query Component")

| Inputs | Outputs
| ---|---
| **Project Name(PRJ)** <br> *The Project that this part belongs to. Must be the same as the stream's name.* | **Part Object(PRT)** <br> *The created **Part** object.*
| **Part Name(NAM)** <br> **[Optional]** <br> *The **UNIQUE** name of this part object. If not provided, a GUID is generated as the part name.* | 
| **Material(MAT)** <br> *Part's material.* |
| **Thickness(TCK)** <br> *Thickness of the part in millimeters.*
| **Geometry(GEO)** <br> *A single Brep object. Can be either a solid polysurface or an open Brep object.*
| **Area(ARE)** <br> *The Area of the part in square millimeters.*
| **Deadline(DLN)** <br> **[Optional]** <br> *Deadline for machining this part.*
| **Client(CLI)** <br> **[Optional]** <br> *The client who has ordered this part. The default value is "unknown."*


## Sheet V2
This component creates a BCF **Sheet** object (derived from Speckle Base Object) from the sheet properties and the nested **Part** objects. The nested parts should be of the BCF **Part** type.

![Query Component](./assets/components/SheetV2Component.png "Query Component")

| Inputs | Outputs
| ---|---
| **Sheet Name(PRJ)** <br> *A **UNIQUE** name for the sheet.* | **Sheet(SHT)** <br> *The created **Sheet** object.*
| **Outline(OTL)** <br> *A single Curve object that defines the shape of the sheet.*
| **Deadline(DLN)** <br> **[Optional]** <br> *Deadline for machining this sheet.*
| **Spacing(SPC)** <br> *The spacing between the parts that are nested in this sheet, in millimeters.*
| **Parts(PTS)** <br> *A list of the **Part** objects that are nested in this sheet.*


## Project
This component is used for creating and accessing project streams on a *Speckle* server. It can also validate the project and report the errors and list of parts in each branch of the stream.

![Query Component](./assets/components/ProjectComponent.png "Query Component")

| Inputs | Outputs
| ---|---
| **Sheet Name(PRJ)** <br> *A **UNIQUE** name for the sheet.* | **Sheet(SHT)** <br> *The created **Sheet** object.*
| **Outline(OTL)** <br> *A single Curve object that defines the shape of the sheet.*
| **Deadline(DLN)** <br> **[Optional]** <br> *Deadline for machining this sheet.*
| **Spacing(SPC)** <br> *The spacing between the parts that are nested in this sheet, in millimeters.*
| **Parts(PTS)** <br> *A list of the **Part** objects that are nested in this sheet.*

**Create** (`Button`): Creates a new stream on the server using the given project's name and generates the required branches.

**Sync** (`Button`): Syncs the project by checking all the nested parts from the **sheets** stream and moving all the parts to the corresponding branch.


## Sheets
This component is used for creating and accessing the **Sheets** streams on the server. It can also validate the sheets and report the errors and list of parts in nested in each sheet.

![Query Component](./assets/components/SheetsComponent.png "Query Component")

| Inputs | Outputs
| ---|---
| **Sheet Name(PRJ)** <br> *A **UNIQUE** name for the sheet.* | **Sheet(SHT)** <br> *The created **Sheet** object.*
| **Outline(OTL)** <br> *A single Curve object that defines the shape of the sheet.*
| **Deadline(DLN)** <br> **[Optional]** <br> *Deadline for machining this sheet.*
| **Spacing(SPC)** <br> *The spacing between the parts that are nested in this sheet, in millimeters.*
| **Parts(PTS)** <br> *A list of the **Part** objects that are nested in this sheet.*


## Update Project
This component is used for moving specific **Part**s in a project to a specific branch. It automatically removes the **Part** from any other branch.

![Query Component](./assets/components/UpdateProjectComponent.png "Query Component")

| Inputs | Outputs
| ---|---
| **Account(A)** <br> *The Speckle Account to use for this transaction.* | **Info(I)** <br> *ID of the commits that were made for this update.*
| **Project(P)** <br> *The name of the project.*
| **Branch(B)** <br> *The branch that the parts should move to.*
| **Parts(P)** <br> *list of the parts' Names that should be moved to the specified branch.*


## Update Sheet
This component is used for moving a specific **Sheet** to the **Done** branch.

![Query Component](./assets/components/UpdateSheetComponent.png "Query Component")

| Inputs | Outputs
| ---|---
| **Account(A)** <br> *The Speckle Account to use for this transaction.* | **Info(I)** <br> *ID of the commits that were made for this update.*
| **Material(M)** <br> *Material of the sheet to be moved.*
| **Thickness(T)** <br> *Thickness of the sheet to be moved.*
| **Sheet(S)** <br> *Name of the sheet to be moved to **Done** branch.*

| Inputs ||
| --- | --- |
| **Account(A)** | *The Speckle Account to use for this transaction.*
| **Material(M)** | *Material of the sheet to be moved.*
| **Thickness(T)** | *Thickness of the sheet to be moved.*
| **Sheet(S)** | *Name of the sheet to be moved to **Done** branch.*

| Outputs ||
| ---|---
| **Info(I)** | *ID of the commits that were made for this update.*
