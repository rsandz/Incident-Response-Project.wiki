## What exactly goes into a log?

The following items are recorded whenever a user enters a new log (Provided below are also examples of the items that can be contained in each category):

- **The Project** - The projects of the group.
- **The Team** - i.e. Management, Admin, etc.
- **The Action** - i.e. Altered Config, Added Dependencies, etc.
- **The Action Type** - i.e. Maintenance, Implementation
- **Date and Time**
- **Hours Doing the activity** (Optional)
- **Description** (Optional)

## Data Structure/Heirarchy ##

![Data Diagram](images/data_diagram.jpg)

The logging system of the application follows a hierarchy that allows data to be organized more effectively.

Most of the data that goes into a log are independent of each other. The only exception is 'actions'. Actions is dependent on both the project and the action type. This means that if the user selects a new action type or project, then the list of possible actions may change.

_For example:_
>Action 1 is of Type Action 1 and is assigned to Project 1. 
>
>If the user were to switch to Project 2 in making a log, then action 1 will no longer be available. The same can be said if the user switches to action type 2.

Once Exception is if the Action is set to be a global action during its creation. Doing so will allow the user to select that action regardless of the current project. _(Note that the action will still be bound to the action type.)_

For all other data, the user can change them without affecting other data on the page.

For Information on how to create logs, see [this page](Creating-Logs.md).