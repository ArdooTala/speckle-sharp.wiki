BCF project consists of multiple pieces that work together. These pieces need to be installed on a **Windows machine** separately.

# TL;DR

## Install

1. Download and Install
   - Rhino 7.23 (Incl. GH v. 9 Oct 22)
   - Speckle Manager
     - Connector Speckle GH v.2.7.5
2. Download ZIP file: `GH Plugin V0.5`
3. Unzip the folder and then move the folders to the right place on you computer
   - SpeckleExtension >> C:\Users\...\AppData\Roaming\Grasshopper\Libraries
   - ZBCF >> C:\Users\...\AppData\Roaming\Speckle\Kits
4. Check all the files are unlocked (right click on each .gha and check file properties).
5. Restart Rhino

## Login

1. Register on Speckle server.
2. Login on Speckle Manager.

# In-depth Instructions

## Speckle Manager

BCF Library and Plugin use **Speckle Manager** to authenticate the users.

> The Speckle Manager is a desktop application that handles accounts and connectors on your machine. You'll need to add a Speckle account to your computer using Speckle Manager in order to be authorised to send or access data to/from a Speckle Server.

Speckle Manager can be downloaded from Speckle website at [Speckle.systems](https://speckle.systems/download/)  
After installing the Speckle Manager app, the user should sign-in using their credentials and set the account they want to use with the BCF platform as the default user.

## BCF Speckle Kit

> In short - Speckle Kits are custom translators to get data to (and from) Speckle's native object model.

The **BCF Speckle Kit** is specifically developed for this project and includes definitions for _Part_ and _Sheet_ objects. It should be installed by copying the folder _ZBCF_ to the following directory:  
`%APPDATA%\Roaming\Speckle\Kits`

This location is where Speckle looks for the Speckle Kits by defualt.

## BCF Grasshopper Plugin

The **BCF GH Plugin** adds the extra components to the original **Speckle Grasshopper Connector**. Please note that its functionality depends on the original connector and it cannot be used as a stand-alone plugin. The current version depends on **Speckle Grasshopper Connector** version `2.7.5`.

> **Speckle Grasshopper Connector** version `2.7.5` can be installed using the Speckle Manager.

After installiong the original connector, copy the plugin folder to Grasshopper's _components_ folder. By default, the _components_ folder is:  
`%AppData%\Roaming\Grasshopper\Libraries`

> Make sure that all the files are unblocked by right clicking on each `.gha` file and checking the file properties.
