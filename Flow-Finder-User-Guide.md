# Introduction
Welcome to the Flow Finder User Guide. This tool has several features

* View a list of all Cloud Flows in an Environment, which solutions there are within and other metadata.
* Update the solutions the Cloud Flow is located in, either adding or removing them from the solution.
* Update the Co-owner(s) of a Cloud Flow.
* Filter the list of flows via Solutions.
* Hide Cloud Flows inside managed solutions.
* Export a list of flows, filtered by solution.
* Highlights flows where the Owners or Co-owners are disabled

## UI Guide

<img width="1908" height="187" alt="image" src="https://github.com/user-attachments/assets/48a8f1e6-e8fa-489f-beb9-51ca4ef2528d" />

1. List Flows - This button should be pressed first and loads a list of all the flows in an environment.
2. Manage Co-Owners - This button opens a dialog, this allows users to update the co-owners, either adding new co-owners or removing co-owners.
3. Manage Solutions - This button opens a dialog, this allows user to update the solution the flow is within, either adding them to a new solution or removing them from a solution.
4. Settings - This opens the settings menu. The settings allow users to change the behaviour of the list of flows and when they reload.
5. Solution Filter - This is a drop down, that allows you to filter the list of flows by the solution.
6. Hide Managed - This button will hide or show flows at are in managed solutions. This allows users to hide flows that might be inside 1st or 3rd party solutions in development environments.
7. Export Flows - This will export a list of flows based on the flows displayed in the grid. This can be affected by the Solution filter.


<img width="764" height="160" alt="image" src="https://github.com/user-attachments/assets/a97ca0cd-a049-4522-a3b1-6c28e6602b9c" />

Flows that contain one of more disabled users, either as Primary Owner of Co-owners are highlighted a different colour. Users that are disabled also have the word (disabled) next to their name, so users can understand which user might need to be removed.

<img width="693" height="401" alt="image" src="https://github.com/user-attachments/assets/89e50200-6a53-490d-b5bb-0104f3883c6d" />

Most column headers should be self explanatory, but there are details pulled from a column in Dataverse and parsed to try and give an indication as to how the flow is triggered, which entity/table it is triggered from (if it's provided), and data sources contained in the flow. The tool does it's best to put the friendly names in, not all can be resolved. 

## Settings
<img width="635" height="283" alt="image" src="https://github.com/user-attachments/assets/1a773889-0df7-442d-b171-6016211720a9" />

The settings allow for 3 different behaviours of the loading of the flow list. Each of these is based on the dialog closing for either the Manage Solutions or Co-owners. The default behaviour is "Refresh only the flow that was changed", this will reload the details of that flow, showing the change that was just made.

Other settings include "Do not refresh after dialogs" which can be used for environments with lots of flows and "Refresh the entire flows list", which could be used for environments where there are lots of changes occurring, but performance may vary with this setting.

There is also an option here to provide feedback to this GitHub from the tool. This can also be found under the "Help" menu of the XrmToolBox.
