# Speckle Query System

## Query Parameter

This component creates a single criteria for the query. Multiple of this component can be used to query for multiple parameters, in which case, all the criteria are combined using the **AND** operator.

![QueryParamComponent](./assets/components/QueryParamComponent.png "QueryParamComponent")

| Inputs         | Description                                                            |
| -------------- | ---------------------------------------------------------------------- |
| Key (K)        | _Property to query for_.                                               |
| Value (V)      | _The value of the property to query for._                              |
| Operator (O)   | _Operator to be used for comparison. (1: Equals, 2:NOT Equals, 3:...)_ |
| Value Type (T) | _Type of the property. (0: text Value, 1: Numerical Value)_            |

| Outputs   | Description                                                          |
| --------- | -------------------------------------------------------------------- |
| Param (P) | _A single criteria that can be used in a **Query Layer** component._ |

## Query Layer

This component is used to combine multiple query criteria together and extract specific fields from the query result.

![QueryLayerComponent](./assets/components/QueryLayerComponent.png "QueryLayerComponent")

| Inputs     | Description                                                                   |
| ---------- | ----------------------------------------------------------------------------- |
| Layers (L) | _Previous Layer, used for querying nested objects_.                           |
| Params (P) | \*Query Params to use for the query.                                          |
| Select (S) | _Which properties of the objects that meet the criteria should be extracted?_ |
| Depth (D)  | _How many layers of nested objects to search?_                                |

| Outputs   | Description                                                    |
| --------- | -------------------------------------------------------------- |
| Layer (L) | _The query layer that can be inputed into the Query Component_ |

> **_Note_**  
> _If multiple params are used, they are combined using the **AND** operator._

## Query

This component runs the query and outputs the results. Currently, only the deepest layer of the query is returned. (This will change soon to return all of the objects in all the query layers)

![QueryComponent](./assets/components/QueryComponent.png "QueryComponent")

| Inputs      | Description                                                          |
| ----------- | -------------------------------------------------------------------- |
| Account (A) | _Speckle Account to be used for the query._                          |
| ID/URL      | _ID or URL of the stream, branch, or commit that should be queried._ |
| Layers (L)  | _Query layer that holds all the parameters and requested fields._    |

| Outputs         | Description                                                                                      |
| --------------- | ------------------------------------------------------------------------------------------------ |
| Stream ID (SID) | _Speckle Stream ID of each of the queried streams._                                              |
| Object ID (OID) | _Speckle Object ID of the objects that met the query criteria._                                  |
| Results (RES)   | _Object URL of the objects that met the query criteria._                                         |
| Fields (FIL)    | _The fields values, in the same order as inputed to the **S** input of the **Layer** component._ |
| out             | _Raw output of the query. (for debugging)_                                                       |

> **_Note_**  
> _If Object's ID is not one of the inputs to **S**, it will be included in the output as the last item._

## Query Results

This component expands the result of a nested query and return the requested fields at each layer and its child objects from the next query layer. It can be used to explore the parent/child relationship of the objects in two consecuitive layers.

![QueryResultsComponent](./assets/components/QueryResultsComponent.png "QueryResultsComponent")

| Inputs      | Description                                                          |
| ----------- | -------------------------------------------------------------------- |
| Account (A) | _Speckle Account to be used for the query._                          |
| ID/URL      | _ID or URL of the stream, branch, or commit that should be queried._ |
| Layers (L)  | _Query layer that holds all the parameters and requested fields._    |

| Outputs         | Description                                                                                      |
| --------------- | ------------------------------------------------------------------------------------------------ |
| Stream ID (SID) | _Speckle Stream ID of each of the queried streams._                                              |
| Object ID (OID) | _Speckle Object ID of the objects that met the query criteria._                                  |
| Results (RES)   | _Object URL of the objects that met the query criteria._                                         |
| Fields (FIL)    | _The fields values, in the same order as inputed to the **S** input of the **Layer** component._ |
| out             | _Raw output of the query. (for debugging)_                                                       |

> **_Note_**  
> _If Object's ID is not one of the inputs to **S**, it will be included in the output as the last item._

---

# BCF Plugin

## Part V2

This component creates a BCF **Part** object (derived from Speckle Base Object) using a _Brep_ and the part's properties.

![PartV2Component](./assets/components/PartV2Component.png "PartV2Component")

| Inputs             | Description                                                                                                     |
| ------------------ | --------------------------------------------------------------------------------------------------------------- |
| Project Name (PRJ) | _The Project that this part belongs to. Must be the same as the stream's name._                                 |
| Part Name (NAM)    | **[Optional]** _A **UNIQUE** name for this part object. If not provided, a GUID is generated as the part name._ |
| Material (MAT)     | _Part's material._                                                                                              |
| Thickness (TCK)    | _Thickness of the part in millimeters._                                                                         |
| Geometry (GEO)     | _A single Brep object. Can be either a solid polysurface or an open Brep object._                               |
| Area (ARE)         | _The Area of the part in square millimeters._                                                                   |
| Deadline (DLN)     | **[Optional]** _Deadline for machining this part._                                                              |
| Client (CLI)       | **[Optional]** _The client who has ordered this part. The default value is "unknown."_                          |

| Outputs           | Description                    |
| ----------------- | ------------------------------ |
| Part Object (PRT) | _The created **Part** object._ |

## Sheet V2

This component creates a BCF **Sheet** object (derived from Speckle Base Object) from the sheet properties and the nested **Part** objects. The nested parts should be of the BCF **Part** type.

![SheetV2Component](./assets/components/SheetV2Component.png "SheetV2Component")

| Inputs           | Description                                                                    |
| ---------------- | ------------------------------------------------------------------------------ |
| Sheet Name (NAM) | _A **UNIQUE** name for the sheet._                                             |
| Outline (OTL)    | _A single Curve object that defines the shape of the sheet._                   |
| Deadline (DLN)   | **[Optional]** _Deadline for machining this sheet._                            |
| Spacing (SPC)    | _The spacing between the parts that are nested in this sheet, in millimeters._ |
| Parts (PTS)      | _A list of the **Part** objects that are nested in this sheet._                |

| Outputs     | Description                     |
| ----------- | ------------------------------- |
| Sheet (SHT) | _The created **Sheet** object._ |

## Project

This component is used for creating and accessing project streams on a _Speckle_ server. It can also validate the project and report the errors and list of parts in each branch of the stream.

![ProjectComponent](./assets/components/ProjectComponent.png "ProjectComponent")

| Inputs       | Description                                               |
| ------------ | --------------------------------------------------------- |
| Account (A)  | _The Speckle Account to use for this transaction._        |
| Name (N)     | _Name of the project to retrieve._                        |
| Branch (B)   | **[Optional]** _Which branch of the project to retrieve._ |
| Validate (V) | _Whether to validate the results or not._                 |

| Outputs      | Description                                        |
| ------------ | -------------------------------------------------- |
| Stream (S)   | _The project's stream ID._                         |
| Branches (B) | _The project's stream branches' names._            |
| URLs (U)     | _The URL of each branch in the project._           |
| Valid (V)    | _Results validity. (True \| False)_                |
| Parts (P)    | _List of the **Part**s in the project._            |
| Errors (E)   | *The *Errors* list, if the results are not valid.* |

| Buttons | Description                                                                                                                           |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Create  | _Creates a new stream on the server using the given project's name and generates the required branches._                              |
| Sync    | _Syncs the project by checking all the nested parts from the **sheets** stream and moving all the parts to the corresponding branch._ |

> **_Note_**  
> If a branch is not specified, it outputs all the branches of the project. The **_Parts_** output will also return the parts in each branch as a DataTree.

> **_Note_**  
> _If not validated, only the first three outputs are generated._

## Sheets

This component is used for creating and accessing the **Sheets** streams on the server. It can also validate the sheets and report the errors and list of parts in nested in each sheet.

![SheetsComponent](./assets/components/SheetsComponent.png "SheetsComponent")

| Inputs        | Description                                                                               |
| ------------- | ----------------------------------------------------------------------------------------- |
| Account (A)   | _The Speckle Account to use for this transaction._                                        |
| Material (M)  | _Sheet's Material._                                                                       |
| Thickness (T) | _Sheet's Thickness._                                                                      |
| Branch (B)    | _A boolean value that defines which top branch to retrieve. (False: QUEUE \| True: DONE)_ |
| Validate (V)  | _Whether to validate the results or not._                                                 |

| Outputs    | Description                                                               |
| ---------- | ------------------------------------------------------------------------- |
| Stream (S) | _The **sheets** stream ID._                                               |
| Branch (B) | _The **sheets** stream branch with the specified material and thickness._ |
| Sheets (S) | _List of sheets' names in this branch._                                   |
| URLs (U)   | _The URL of each sheet in the branch._                                    |
| Valid (V)  | _Results validity. (True \| False)_                                       |
| Parts (P)  | _List of the nested **Part**s in each sheet._                             |
| Errors (E) | *The *Errors* list, if the results are not valid.*                        |

> **_Notes_**  
> _If not validated, only the first two outputs are generated._

## Update Project

This component is used for moving specific **Part**s in a project to a specific branch. It automatically removes the **Part** from any other branch.

![UpdateProjectComponent](./assets/components/UpdateProjectComponent.png "UpdateProjectComponent")

| Inputs      | Description                                                              |
| ----------- | ------------------------------------------------------------------------ |
| Account (A) | _The Speckle Account to use for this transaction._                       |
| Project (P) | _The name of the project._                                               |
| Branch (B)  | _The branch that the parts should move to._                              |
| Parts (P)   | _list of the parts' Names that should be moved to the specified branch._ |

| Outputs  | Description                                         |
| -------- | --------------------------------------------------- |
| Info (I) | _ID of the commits that were made for this update._ |

## Update Sheet

This component is used for moving a specific **Sheet** to the **Done** branch.

![UpdateSheetComponent](./assets/components/UpdateSheetComponent.png "UpdateSheetComponent")

| Inputs        | Description                                         |
| ------------- | --------------------------------------------------- |
| Account (A)   | _The Speckle Account to use for this transaction._  |
| Material (M)  | _Material of the sheet to be moved._                |
| Thickness (T) | _Thickness of the sheet to be moved._               |
| Sheet (S)     | _Name of the sheet to be moved to **Done** branch._ |

| Outputs  | Description                                         |
| -------- | --------------------------------------------------- |
| Info (I) | _ID of the commits that were made for this update._ |
