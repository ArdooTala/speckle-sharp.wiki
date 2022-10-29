# Parts

## Creating Machining Parts

To create a machining _Part_ (refered to as **_Part_** in this document), use the **Part** component in Grasshopper. The **Part** component has multiple mandatory inputs and some optional inputs. The component outputs a **Part** object when all the mandatory inputs are provided.

![Creating Part Object](./assets/CreatePart.png "Creating Part Object")

# Projects

Each machining project has one dedicated _Stream_ with four branches: `main`, `uploaded`, `nested`, and `done`. The _Streams_ can be managed both through the _Web App_ and from inside Grasshopper using the **Project** component of **BCF Plugin**.

## Accessing a Projects Stream

The easiest way to access a project is using the **Project** component in Grasshopper. To get the project's stream and its branches, a user account (with required access) and **ID/URL** (the name) of the project(s) should be provided. The component will return the _Stream ID_ of the project and all of its branches, plus the _URL_ of each branch in the same order of the branch names. If multiple project names are provided, the output data will be structured accordingly.

![Accessing One Project](./assets/GettingOneProject.png "Accessing One Project")
![Accessing Multiple Projects](./assets/GettingMultiProjects.png "Accessing Multiple Projects")

## Creating an empty Project

The **Project** component has a **Create** button on it. When pressed, it create a project with the name that is provided as the second input (considering that another project with that name does not already exist) and will create all the four required branches automatically. Also, if the project does already exist, it will check for the four required branches in that stream and if any of them is missing, it will add it to the stream.  
Please note that when you input a project's name that does not exist, the component will turn red to indicate an error. It is the designed behavior and the **Create** button will still be active. The component will turn white after the button is pressed and the project is successfully created.

## Removing a Project

To completely remove a project, use the _Speckle Web App_ to delete the project's stream. Open the stream in the _Web App_ and using the **Settings** panel of the stream, press **Permanently Delete Stream**. _Speckle_ will ask you to type in the name of the stream to prevent accidental deleting of a project.

![Removing a Project](./assets/DeletingProject.png "Removing a Project")

## Adding parts to a Project

After creating **Parts**, they can be added to any project. All the **Part**s should be added to the `main` branch of the stream first. `main` branch acts as a complete list of **Part**s in a stream. After that, in order to queue them for the nesting process, the **Part**s should be added to the `uploaded` branch as well. The nesting process will only take the parts from the `uploaded` branch of each stream and will move them to the `nested` branch after they are nested in sheets.

![Uploading Parts to a Project](./assets/UploadingParts.png "Uploading Parts to a Project")

## Validating a Project

The **Project** component in Grasshopper has an input named **Validate [V]** that takes a boolean as the input which is **False** by default. If set to **True**, the component will retrieve all the parts from different branches in the stream and will do a set of validation checks.  
When validated, the component outputs any errors or problems that are found, as well as the list of all the **Part** names in the project (only if project is valid).

![Project Validation](./assets/ProjectValidation.png "Project Validation")
![Invalid Project](./assets/InvalidProject.png "Invalid Project")

Here is the list of the validations:

- Validation 1
- Validation 2
- Validation 3

# Sheets

To be documented
