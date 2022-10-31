The goal of this system is to enable managing multiple machining projects at the same time. This requires operations such as storing, accessing, nesting and tracking machining parts accross multiple projects conveniently through an standard workflow.

This section describes the standard workflow of utilizing the developed system for managing and nesting pieces from multiple different projects into sheets and keeping tracks of both the projects and the sheets status.

# Creating Parts and Projects

The first step is converting the parts to the standard format. Standard parts can be created using the **Part V2** component in Grasshopper by the geometry of the pieces and their corresponding properties and metadata.

The next step is associating the parts with a project on the server. A new project can be initiated using the **Project** component in Grasshopper. Initiating a project will generate a _Stream_ on the server with four branches. Alternatively, an existing project can be accessed using the same component. The parts can then be sent to the stream using the _Stream ID_ of the project which by default puts them into the `main` branch of the stream. Using the **Sync** button of the **Project** component will automatically copy the parts to the `uploaded` stream as well.

![](assets/Workflows/AddingProjects.png)

# Nesting Parts into Sheets

There results of each step of this process is validated with the server to avoid any errors such as nesting a duplicate part, or pushing a sheet to the server twice. The main stages of validation are as follows.

![](assets/Workflows/NestingAll.png)

## Retrieving Parts from Projects

This step allows nesting parts from multiple projects at the same time. For this reason, first of all, a serie of projects are chosen and parts that have a specific `material` and `thickness` in those projects are detected. These parts are then retrieved and their geometry is extracted for nesting.

![](assets/Workflows/Nesting_1.png)

Before retrieving parts from a project, the project is validated to make sure that:

- all the parts are in their corresponding branch
- no parts are missing
- there are no duplicate parts in the project

> **Note**  
> If there are any issues found in any of the projects, the errors are reported and that project will not be included in the process.

## Nesting and Validation

After nesting the geometries into one or more sheets, the efficiency of each sheet is evaluated. If a certain efficiency treshold is reached, the parts that are nested into the sheet are duplicated and updated with the transformed geometry and a **Sheet** object is created.

Depending on the number and geometry of the parts that are being nested, the nesting process can be a lengthy process. Since the status of the parts may be altered during this time, the validations from the previous steps may not be valid anymore. Therefore, a second round of validation is executed on the nested parts. There validations make sure that:

- the parts that are nested exist in the project's stream
- the parts have not been nested before
- there are no duplicate parts
- the generated sheet names are unique

## Uploading Sheets & Updating the Projects

The last step of the nesting process is to push the generated sheets to the corresponding branch in the **sheets** stream on the server, and update the projects' stream to reflect the changes. To avoid pushing a sheet to the server twice, the sheet name is checked to be unique before sending it to the server.

# Retrieving Sheets and Machining

## Retrieving Sheets

Retrieving the sheets for the machining can be done using the **Sheets** component in Grasshopper. The `material` and `thickness` of the intended sheets are specified and the component will return the list of all the sheets in the corresponding branch of the **sheets** stream. The component also runs the following validations on the sheets:

- the parts that are nested in the sheets exist in their project's stream
- there are no duplicate parts
- there are no duplicate sheets

The URL of the desired sheet can then be used to retrieve it from the server. A Grasshopper definitions will generate a set of labels for each part that is nested in the sheet and saves them to a specified location for printing.  
Another Grasshopper definition will generate the edge pieces based on a set of parameters such as:

- maximum width of the edge parts
- minimum width of the edge pieces
- minimum length of the edge pieces
- spacing between the edge pieces and the nested parts
- corner types (smooth/jagged)

## Updating Sheet's Status

When a sheet is finally sent for machining, the status of the sheet needs to be updated on the server. This can be done using the **Update Sheets** component in Grasshopper. This component will move the sheet from the `queue` branch of the **sheets** stream, to the `done` branch, and will also update all the associated project streams to reflect the changes by moving the parts from `nested` to `done` branch of the project's stream.

![](assets/Workflows/SheetManagement.png)
