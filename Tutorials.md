# Instructions / Tutorials

## Users Management
To be documented

## Projects Management
The current workflow, each machining project includes one dedicated *Stream* with four branches: `main`, `uploaded`, `nested`, and `done`. The *Streams* can be managed both through the *Web App* and from inside Grasshopper using the **Project** component of **BCF Plugin**.

### Accessing a Projects Stream
The easiest way to access a project is using the **Project** component in Grasshopper. To get the project's stream and its branches, a user account (with required access) and **ID/URL** (the name) of the project(s) should be provided. The component will return the *Stream ID* of the project and all of its branches, plus the *URL* of each branch in the same order of the branch names. If multiple project names are provided, the output data will be structured accordingly.

![Accessing One Project](./assets/GettingOneProject.png "Accessing One Project")
![Accessing Multiple Projects](./assets/GettingMultiProjects.png "Accessing Multiple Projects")

### Creating an empty Project
The **Project** component has a **Create** button on it. When pressed, it create a project with the name that is provided as the second input (considering that another project with that name does not already exist) and will create all the four required branches automatically. Also, if the project does already exist, it will check for the four required branches in that stream and if any of them is missing, it will add it to the stream.  
Please note that when you input a project's name that does not exist, the component will turn red to indicate an error. It is the designed behavior and the **Create** button will still be active. The component will turn white after the button is pressed and the project is successfully created.

### Removing a Project
To completely remove a project, use the *Speckle Web App* to delete the project's stream. Open the stream in the *Web App* and using the **Settings** panel of the stream, press **Permanently Delete Stream**. *Speckle* will ask you to type in the name of the stream to prevent accidental deleting of a project.

![Removing a Project](./assets/DeletingProject.png "Removing a Project")

### Creating Machining Parts
To create a machining *Part* (refered to as ***Part*** in this document), use the **Part** component in Grasshopper. The **Part** component has multiple mandatory inputs and some optional inputs. The component outputs a **Part** object when all the mandatory inputs are provided.

![Creating Part Object](./assets/CreatePart.png "Creating Part Object")

- Mandatory Inputs:

  - **Part Name [NAM]**  
    A ***UNIQUE*** name or identifier for the part.

  - **Material [MAT]**  
    Material of the part as text.

  - **Thickness [TCK]**  
    Thickness of the part in millimeters.

  - **Project Name [PRJ]**  
    The name of the project that this part belongs to. Should be the same as the name of the project's stream.

  - **Project Code [PID]**  
    ID of the project that this part belongs to.

  - **Geometry [GEO]**  
    All the geometry of the part, wrapped in a `Base` object. (Currently, only one Brep geometry is accepted)

- Optional Inputs:

  - **Deadline [DLN]**  
    Deadline for delivering this part.

  - **Area [ARE]**  
    Area of the part.

  - **Original Ref [REF]**  
    [Deprecated] ~~ID of the original part object~~

  - **Client [CLI]**
    The name of the party who has ordered this part. Especially useful for tagging the parts that are added by the artist.

### Adding parts to a Project
After creating **Parts**, they can be added to any project. All the **Part**s should be added to the `main` branch of the stream first. `main` branch acts as a complete list of **Part**s in a stream. After that, in order to queue them for the nesting process, the **Part**s should be added to the `uploaded` branch as well. The nesting process will only take the parts from the `uploaded` branch of each stream and will move them to the `nested` branch after they are nested in sheets.

![Uploading Parts to a Project](./assets/UploadingParts.png "Uploading Parts to a Project")

### Validating a Project
The **Project** component in Grasshopper has an input named **Validate [V]** that takes a boolean as the input which is **False** by default. If set to **True**, the component will retrieve all the parts from different branches in the stream and will do a set of validation checks.  
When validated, the component outputs any errors or problems that are found, as well as the list of all the **Part** names in the project (only if project is valid).

![Project Validation](./assets/ProjectValidation.png "Project Validation")
![Invalid Project](./assets/InvalidProject.png "Invalid Project")

Here is the list of the validations:
- Validation 1
- Validation 2
- Validation 3


## Nesting Parts
Nesting parts into sheets include


## Sheets Management
To be documented


## Running Queries
**Speckle Query** is a part of the Grasshopper plugin that has been developed for this project. It enables the user to generate and run **GraphQL** queries on the streams and branches, from inside the Grasshopper.

### Simple Queries

### Nested Queries

