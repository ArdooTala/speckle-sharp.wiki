# Speckle at Heart

The system is based on **[Speckle](https://speckle.systems/)** platform, which is an independent, object based real-time version control for BIM & CAD data. Following is a basic introduction to Speckle terminology that will be used throughout this document.

## Speckle Web App

> from [Speckle Docs](https://speckle.guide/#speckle-web-app):  
> The Speckle Web App lets you manage and coordinate your data directly from your web browser. It includes a management interface to help you administer your various streams and a 3D model viewer to let see your projects.

![speckle web app](./assets/WebApp.png "Speckle Web App")

Some operations such as users management, and reverting a project to an earlier status can be done through this interface. Other tasks like adding or removing projects are also possible through the Web App, but can also be done directly from inside the Grasshopper as well.

## Streams, Branches, Commits

These are the organizational elements of _Speckle_ that are extensively used in this project. (Read more about [Streams, Branches, Commits](https://speckle.guide/user/concepts.html#streams-branches-and-commits) in _Speckle Docs_.)

### Streams

> The main data structure in Speckle is the stream. A stream is simply a collection of data with some additional information to help you manage and retrieve them.

In this system, there is one stream, named **"Sheets"**, for all the nested sheets, and each machining project has a dedicated stream, named after the project, that holds all the `Part`s, and metadata (such as deadlines) of that project.

### Branches

> Branches give you an extra layer of organisation within a stream. Speckle users frequently use branches to carry out parallel studies / design options.

- The **_sheets stream_** has two main branches, **queue**, and **done**, each of them having multiple sub-branches for each different material and thickness.

- Each **_project stream_** has multiple branches.
  - `main`: is the main branch of the project that holds all the `Part`s, regardless of their status (uploaded, nested, machined,...).
  - `uploaded`: holds a copy of all the parts that are available for nesting, but still not nested.
  - `nested`: holds a copy of all the pieces that has been nested.
  - `done`: holds a copy of all the parts that are already machined and produced.

![Project Branches](./assets/PrjBranches.png "Project Branches")

### Commits

> Commits are essentially a snapshot of your data - a point in time where you have "committed" your changes. They allow you to track the changes in your stream and easily see who changed what and when.

## Base Object

> The `Base` object is the building block of Speckle data. It is a dynamic object that is the "base" of all other Speckle objects.

Read more about [Base Object](https://speckle.guide/user/concepts-advanced.html#the-base-object-%F0%9F%9F%A6) in _Speckle Docs_.

# Speckle, Extended

In order to help utilize the _Speckle_ system in this project, a set of custom tools and plugins has been developed.

## Speckle Query System

_Speckle_ uses a query language called **_GraphQL_** at its core, that enables running efficient queries on the data. In order to utilize this functionality, a library has been developed in C# that adds a higher level of abstraction to the current API and let's the user run queries on the data without directly interacting with _GraphQL_. The flexibility of this library is on account of its layered architecture that enables the user to run nested queries on the data. To use this functionality in Grasshopper, a plugin has been developed that interfaces this library and let's any user run _GraphQL_ queries from inside Grasshopper.

![Query System](./assets/QuerySystem.png "Speckle Query System")

## BCF Speckle Kit

> In short - Speckle Kits are custom translators to get data to (and from) Speckle's native object model.

For this project, a custom kit named `BCF Kit` has been developed that adds custom `Base` objects. These custom types are:

### BCF_Part

It is an extended `Base` object that represents a single part that needs machining. It has the following fields:

| Field        | Type    | Usage                                     |
| ------------ | ------- | ----------------------------------------- |
| part_name    | text    | A **_Unique_** name or ID for the part    |
| material     | text    | Part's material                           |
| thickness    | text    | Part's thickness                          |
| project_name | text    | The project that includes this part       |
| project_code | text    | ID of the project that includes this part |
| deadline     | numeric | Deadline for this part                    |
| area         | numeric | Area of this part in square mm            |
| geometry     | Base    | The geometry of the part as a Brep.       |
| client       | text    | The client who has ordered this part      |

> **_Note_**  
> _Project_name_ must be the same as the project's `stream` name

> **_Note_**  
> Currently, only a single Brep is accepted as the part's geometry.

### BCF_Sheet

It is an extended `Base` object that represents a sheet with a specific material and thickness, and all the parts that are nested inside it.

| Field      | Type     | Usage                                          |
| ---------- | -------- | ---------------------------------------------- |
| sheet_name | text     | A **_Unique_** name or ID for the sheet        |
| material   | text     | Sheet's material                               |
| thickness  | text     | Sheet's thickness                              |
| outline    | Base     | A curve representing the outline of the sheet. |
| deadline   | numeric  | Deadline for this sheet                        |
| efficiency | numeric  | Nesting efficiency of this sheet               |
| spacing    | numeric  | Spacing between the nested parts               |
| parts      | BCF_Part | List of parts that are nested in the sheet     |

## BCF Speckle Library

**BCF Speckle Library** is a library developed in C# that implements functionalities required for the **BCF** project based on **Speckle** technology. This library is the backbone of the **BCF Grasshopper Plugin**, which ships all these functionalities to the **Grasshopper** environment for easier interfacing and integration.

## BCF Grasshopper Plugin

**BCF GH Plugin** is a Grasshopper plugin that implements the _Speckle Query System_, _BCF Speckle Library_, and _BCF Speckle Kit_, to enable utilizing their functionalities in Grasshopper. It depends on and extends **_Speckle Grasshopper Connector_** and adds extra functionalities such as creating machining projects, parts, and sheets.

## Grasshopper Interfaces

The main interface for this system is a set of Grasshopper _definitions_. They are developed based on the standard workflow for this system, and yet let's the user to easily hack and modify the workflow and adjust it to the particular needs. The flexibility in modifying the workflow that a graphical programming language like grasshopper provides to the user is a necessary part of this project, although this way of interfacing might not be as convenient as a GUI windows application.

![GH Interfaces](./assets/GHInterfaces "GH Interfaces")
