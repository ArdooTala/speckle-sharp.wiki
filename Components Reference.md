# Speckle Query System

## Query Parameter
This component creates a single criteria for the query. Multiple of this component can be used to query for multiple parameters, in which case, all the criteria are combined using the **AND** operator.

![QueryParamComponent](./assets/components/QueryParamComponent.png "QueryParamComponent")

| Inputs        |  Description |
| ---           | ---
| Key (K)       | *Property to query for*. 
| Value (V)     | *The value of the property to query for.*
| Operator (O)  | *Operator to be used for comparison. (1: Equals, 2:NOT Equals, 3:...)*
| Value Type (T) | *Type of the property. (0: text Value, 1: Numerical Value)*

| Outputs       |  Description |
| ---           | ---
| Param (P)     | *A single criteria that can be used in a **Query Layer** component.*


## Query Layer
This component is used to combine multiple query criteria together and extract specific fields from the query result.

![QueryLayerComponent](./assets/components/QueryLayerComponent.png "QueryLayerComponent")

| Inputs        |  Description |
| ---           | ---
| Layers (L)    | *Previous Layer, used for querying nested objects*.
| Params (P)    | *Query Params to use for the query.
| Select (S)    | *Which properties of the objects that meet the criteria should be extracted?*
| Depth (D)     | *How many layers of nested objects to search?*

| Outputs   |  Description |
| ---       | ---
| Layer (L) | *The query layer that can be inputed into the Query Component*

> ***Note***  
*If multiple params are used, they are combined using the **AND** operator.*


## Query
This component runs the query and outputs the results. Currently, only the deepest layer of the query is returned. (This will change soon to return all of the objects in all the query layers)

![QueryComponent](./assets/components/QueryComponent.png "QueryComponent")

| Inputs        |  Description |
| ---           | ---
| Account (A)   | *Speckle Account to be used for the query.* 
| ID/URL        | *ID or URL of the stream, branch, or commit that should be queried.*
| Layers (L)    | *Query layer that holds all the parameters and requested fields.*

| Outputs           |  Description |
| ---               | ---
| Stream ID (SID)   | *Speckle Stream ID of each of the queried streams.*
| Object ID (OID)   | *Speckle Object ID of the objects that met the query criteria.*
| Results (RES)     | *Object URL of the objects that met the query criteria.*
| Fields (FIL)      | *The fields values, in the same order as inputed to the **S** input of the **Layer** component.*
| out               | *Raw output of the query. (for debugging)*


> ***Note***  
*If Object's ID is not one of the inputs to **S**, it will be included in the output as the last item.*



---


# BCF Plugin

## Part V2
This component creates a BCF **Part** object (derived from Speckle Base Object) using a *Brep* and the part's properties.

![PartV2Component](./assets/components/PartV2Component.png "PartV2Component")

| Inputs                |  Description |
| ---                   | ---
| Project Name (PRJ)    | *The Project that this part belongs to. Must be the same as the stream's name.*
| Part Name (NAM)       | **[Optional]** *A **UNIQUE** name for this part object. If not provided, a GUID is generated as the part name.*
| Material (MAT)        | *Part's material.*
| Thickness (TCK)       | *Thickness of the part in millimeters.*
| Geometry (GEO)        | *A single Brep object. Can be either a solid polysurface or an open Brep object.*
| Area (ARE) | *The Area of the part in square millimeters.*
| Deadline (DLN) | **[Optional]** *Deadline for machining this part.*
| Client (CLI) | **[Optional]** *The client who has ordered this part. The default value is "unknown."*

| Outputs           |  Description |
| ---               | ---
| Part Object (PRT) | *The created **Part** object.*


## Sheet V2
This component creates a BCF **Sheet** object (derived from Speckle Base Object) from the sheet properties and the nested **Part** objects. The nested parts should be of the BCF **Part** type.

![SheetV2Component](./assets/components/SheetV2Component.png "SheetV2Component")

| Inputs            |  Description |
| ---               | ---
| Sheet Name (NAM)  | *A **UNIQUE** name for the sheet.*
| Outline (OTL)     | *A single Curve object that defines the shape of the sheet.*
| Deadline (DLN)    | **[Optional]** *Deadline for machining this sheet.*
| Spacing (SPC)     | *The spacing between the parts that are nested in this sheet, in millimeters.*
| Parts (PTS)       | *A list of the **Part** objects that are nested in this sheet.*

| Outputs       |  Description |
| ---           | ---
| Sheet (SHT)   | *The created **Sheet** object.*


## Project
This component is used for creating and accessing project streams on a *Speckle* server. It can also validate the project and report the errors and list of parts in each branch of the stream.

![ProjectComponent](./assets/components/ProjectComponent.png "ProjectComponent")

| Inputs        |  Description |
| ---           | ---
| Account (A)   | *The Speckle Account to use for this transaction.*
| Name (N)      | *Name of the project to retrieve.*
| Branch (B)    | **[Optional]** *Which branch of the project to retrieve.*
| Validate (V)  | *Whether to validate the results or not.*

| Outputs       |  Description |
| ---           | ---
| Stream (S)    | *The project's stream ID.*
| Branches (B)  | *The project's stream branches' names.*
| URLs (U)      | *The URL of each branch in the project.*
| Valid (V)     | *Results validity. (True \| False)*
| Parts (P)     | *List of the **Part**s in the project.*
| Errors (E)    | *The *Errors* list, if the results are not valid.*

| Buttons       |  Description |
| ---           | ---
| Create        | *Creates a new stream on the server using the given project's name and generates the required branches.*
| Sync          | *Syncs the project by checking all the nested parts from the **sheets** stream and moving all the parts to the corresponding branch.*

> ***Note***  
If a branch is not specified, it outputs all the branches of the project. The ***Parts*** output will also return the parts in each branch as a DataTree.  

> ***Note***  
*If not validated, only the first three outputs are generated.*


## Sheets
This component is used for creating and accessing the **Sheets** streams on the server. It can also validate the sheets and report the errors and list of parts in nested in each sheet.

![SheetsComponent](./assets/components/SheetsComponent.png "SheetsComponent")

| Inputs        |  Description |
| ---           | ---
| Account (A)   | *The Speckle Account to use for this transaction.*
| Material (M)  | *Sheet's Material.*
| Thickness (T) | *Sheet's Thickness.*
| Branch (B)    | *A boolean value that defines which top branch to retrieve. (False: QUEUE \| True: DONE)*
| Validate (V)  | *Whether to validate the results or not.*

| Outputs       |  Description |
| ---           | ---
| Stream (S)    | *The **sheets** stream ID.*
| Branch (B)    | *The **sheets** stream branch with the specified material and thickness.*
| Sheets (S)    | *List of sheets' names in this branch.*
| URLs (U)      | *The URL of each sheet in the branch.*
| Valid (V)     | *Results validity. (True \| False)*
| Parts (P)     | *List of the nested **Part**s in each sheet.*
| Errors (E)    | *The *Errors* list, if the results are not valid.*

> ***Notes***  
*If not validated, only the first two outputs are generated.*     


## Update Project
This component is used for moving specific **Part**s in a project to a specific branch. It automatically removes the **Part** from any other branch.

![UpdateProjectComponent](./assets/components/UpdateProjectComponent.png "UpdateProjectComponent")

| Inputs        |  Description |
| ---           | ---
| Account (A)   | *The Speckle Account to use for this transaction.*
| Project (P)   | *The name of the project.*
| Branch (B)    | *The branch that the parts should move to.*
| Parts (P)     | *list of the parts' Names that should be moved to the specified branch.*

| Outputs       |  Description |
| ---           | ---
| Info (I)      | *ID of the commits that were made for this update.*


## Update Sheet
This component is used for moving a specific **Sheet** to the **Done** branch.

![UpdateSheetComponent](./assets/components/UpdateSheetComponent.png "UpdateSheetComponent")

| Inputs        |  Description |
| ---           | ---
| Account (A)   | *The Speckle Account to use for this transaction.*
| Material (M)  | *Material of the sheet to be moved.*
| Thickness (T) | *Thickness of the sheet to be moved.*
| Sheet (S)     | *Name of the sheet to be moved to **Done** branch.*

| Outputs       |  Description |
| ---           | ---
| Info (I)      | *ID of the commits that were made for this update.*
