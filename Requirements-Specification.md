## Task Basics

### US 01.01.01
As a task requester, I want to add a task to my tasks, each denoted with a title, brief description, and initial status: requested.

#### Use Case 1:  Add Task

|  Category | Description |   
|---|---|  
| **Participating Actors** | Task Requester |
| **Goal** | Add task to my tasks |
| **Trigger** | Task Requester has a task they would like to have completed |
| **PreCondition** | Task Requester knows the title for the task, description of the task and the status of the task |
| **PostCondition**| Task is added to the Task Requester's task list |
| **Flow** | 1. Task Requestor requests to add a task <br> 2. App prompts Task Requestor for title for the task, a brief description of the task, and the status of the task. <br> 3. Task Requestor enters the information for the task. <br> 4. App saves all of the information regarding the task and adds it to the Task Requestor's task list.    |
| **Exceptions** | 3. Task Requester doesn't enter information into mandatory text fields. <br> 3.1 App prompts the Task Requestor again for missing information <br> 3.2 Task Requester enters mandatory information into text fields. <br> 3.3 App saves the data entered by Task Requester. <br> 4. App is unable to save the information. <br> 4.1 Task that is unable to be saved is not stored in the database and error is shown to owner.  | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |

### US 01.02.01
As a task requester, I want to view a list of my tasks, with their titles and statuses.

#### Use Case 2:  View Tasks

|  Category | Description |   
|---|---|  
| **Participating Actors** | Task Requester |
| **Goal** | View all tasks that the Task Requestor has created |
| **Trigger** | Task Requester wants to view all of the tasks that they have created  |
| **PreCondition** | Task Requester must have at least one task to view |
| **PostCondition**| Task Requester can view all of the tasks in their task list |
| **Flow** | 1. Task Requester requests the information about their tasks from the App <br> 2. App requests for the information from the App's database. <br> 3. App shows the user all of their tasks.  |
| **Exceptions** | 3.1 With no tasks in the task list, there is nothing displayed.  | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |

### US 01.03.01
As a task requester, I want to edit the details for any one of my tasks.

#### Use Case 3:  Edit Task Details

|  Category | Description |   
|---|---|  
| **Participating Actors** | Task Requester |
| **Goal** | Task Requester is able to change details for one or more of their tasks. |
| **Trigger** | Task Requester wants to edit details of one or more tasks.  |
| **PreCondition** | Task Requester has at least one item (or more) to edit. |
| **PostCondition**| Information of the tasks is edited and updated.  |
| **Flow** | 1. Task Requestor selects task to edit. <br> 2. App prompts user for the information they would like to edit from the existing task. <br> 3. Task Requester enters the new information for the task. <br> 4. App updates the task, saves the new information and displays the updated task to the screen.  |
| **Exceptions** | 2.1 Task Requester decides not to update the task. <br> 2.2 App closes dialog box and doesn't save or edit any task information. <br> 4.1 App fails to save information, displays error message. <br> 4.2 App refers back to old data for edited task.  | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |

### US 01.04.01
As a task requester, I want to delete a task of mine.

#### Use Case 4:  Delete Task

|  Category | Description |   
|---|---|  
| **Participating Actors** | Task Requester |
| **Goal** | Delete a task from Task Requester's task list |
| **Trigger** | Task Requester wants to delete task from task list  |
| **PreCondition** | Task Requester must have at least one item to delete |
| **PostCondition**| The task is deleted from the task list |
| **Flow** | 1. Task Requester clicks on task they would like to delete. <br> 2. App prompts Task Requester if they would like to delete the task. <br> 3. Task Requester agrees to delete task. <br> 4. App deletes task from Task Requester's task list.   |
| **Exceptions** | 2.1 Task Requester cancels deleting the task. <br> 2.2 App leaves task unchanged and in the task list. <br> 4.1 App can't delete the task, displays error to the screen. <br> 4.2 App displays task in the list with information.  | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |

## Task Details

### US 02.01.01
As a task requester or provider, I want to view all the details for a given task, including its title, description, status, and lowest bid so far (if any).

#### Use Case 5:  View Task Details

|  Category | Description |   
|---|---|  
| **Participating Actors** | Task Requester |
| **Goal** | Task Requester can view details of specific task |
| **Trigger** | Task Requester chooses to view task  |
| **PreCondition** | Task Requester must have at least one item to view |
| **PostCondition**| App displays the task and all of its details |
| **Flow** | 1. Task Requester selects the task they would like to view. <br> 2. App retrieves information for the specific task from the database. <br> 3. App displays information for the task.   |
| **Exceptions** | 2.1 App can't retrieve information from the database. <br> 2.2 App fails to display the item.  | 
| **Includes**| |
| **Extends** | View Tasks |
| **Related Artifacts** | |

### US 02.02.01
As a task requester or provider, I want a task to have a status to be one of: requested, bidded, assigned, or done.

#### Use Case 6:  Task Status

|  Category | Description |   
|---|---|  
| **Participating Actors** | |
| **Goal** | |
| **Trigger** |  |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** |   |
| **Exceptions** |  | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |


## User Profile

### US 03.01.01
As a user, I want a profile with a unique username and my contact information.

#### Use Case 7:  Create User

|  Category | Description |   
|---|---|  
| **Participating Actors** | |
| **Goal** | |
| **Trigger** |  |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** |   |
| **Exceptions** |  | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |

### US 03.02.01
As a user, I want to edit the contact information in my profile.

#### Use Case 8:  Edit Contact Information

|  Category | Description |   
|---|---|  
| **Participating Actors** | |
| **Goal** | |
| **Trigger** |  |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** |   |
| **Exceptions** |  | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |

### US 03.03.01
As a user, I want to, whenever a username is shown, be able to retrieve and see its corresponding contact information.

#### Use Case 9:  Get User Contact Information

|  Category | Description |   
|---|---|  
| **Participating Actors** | |
| **Goal** | |
| **Trigger** |  |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** |   |
| **Exceptions** |  | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |

## Searching

### US 04.01.01
As a task provider, I want to specify a set of keywords, and search for all tasks, with status: requested or bidded, whose description contains all the keywords.

#### Use Case 10:  Search for Tasks

|  Category | Description |   
|---|---|  
| **Participating Actors** | |
| **Goal** | |
| **Trigger** |  |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** |   |
| **Exceptions** |  | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |

### US 04.02.01
As a task provider, I want search results to show each task with its task requester username, title, status, lowest bid so far (if any).

#### Use Case 11:  Display Search Results

|  Category | Description |   
|---|---|  
| **Participating Actors** | |
| **Goal** | |
| **Trigger** |  |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** |   |
| **Exceptions** |  | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |

## Task Bidding

### US 05.01.01
As a task provider, I want to make a bid on a given task with status: requested or bidded, using a monetary amount.

#### Use Case 12:  Bid on Task

|  Category | Description |   
|---|---|  
| **Participating Actors** | |
| **Goal** | |
| **Trigger** |  |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** |   |
| **Exceptions** |  | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |

### US 05.02.01 (revised 2018-02-14)
As a task provider, I want to view a list of tasks that I have bidded on, each with its task requester username, title, status, lowest bid so far, and my bid.

#### Use Case 13:  View Bids

|  Category | Description |   
|---|---|  
| **Participating Actors** | |
| **Goal** | |
| **Trigger** |  |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** |   |
| **Exceptions** |  | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |

### US 05.03.01
As a task requester, I want to be notified of a bid on my tasks.

#### Use Case 14:  Notify of Bids

|  Category | Description |   
|---|---|  
| **Participating Actors** | |
| **Goal** | |
| **Trigger** |  |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** |   |
| **Exceptions** |  | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |

### US 05.04.01
As a task requester, I want to view a list of my tasks with status bidded, each having one or more bids.

#### Use Case 15:  View Bidded Tasks

|  Category | Description |   
|---|---|  
| **Participating Actors** | |
| **Goal** | |
| **Trigger** |  |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** |   |
| **Exceptions** |  | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |

### US 05.05.01
As a task requester, I want to view the bids on one of my tasks.

#### Use Case 16:  View Task Bids

|  Category | Description |   
|---|---|  
| **Participating Actors** | |
| **Goal** | |
| **Trigger** |  |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** |   |
| **Exceptions** |  | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |

### US 05.06.01
As a task requester, I want to accept a bid on one of my tasks, setting its status to assigned, and clearing any other bids on that task.

#### Use Case 17:  Accept Bid

|  Category | Description |   
|---|---|  
| **Participating Actors** | |
| **Goal** | |
| **Trigger** |  |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** |   |
| **Exceptions** |  | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |

### US 05.07.01
As a task requester, I want to decline a bid on one of my tasks.

#### Use Case 18:  Decline Bid

|  Category | Description |   
|---|---|  
| **Participating Actors** | |
| **Goal** | |
| **Trigger** |  |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** |   |
| **Exceptions** |  | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |

## Task Assigned

### US 06.01.01
As a task provider, I want to view a list of tasks I am assigned, each task with its task requester username, title, status, and my accepted bid.

#### Use Case 19:  View Assigned Tasks (Provider)

|  Category | Description |   
|---|---|  
| **Participating Actors** | |
| **Goal** | |
| **Trigger** |  |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** |   |
| **Exceptions** |  | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |


### US 06.02.01
As a task requester, I want to view a list of my tasks with status: assigned, each task with its task provider username, title, status, and accepted bid.

#### Use Case 20:  View Assigned Tasks (Requester)

|  Category | Description |   
|---|---|  
| **Participating Actors** | |
| **Goal** | |
| **Trigger** |  |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** |   |
| **Exceptions** |  | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |

## Task Done

### US 07.01.01
As a task requester, I want to set a task with status: assigned to have status: done, when it is completed.

#### Use Case 21:  Complete Task

|  Category | Description |   
|---|---|  
| **Participating Actors** | |
| **Goal** | |
| **Trigger** |  |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** |   |
| **Exceptions** |  | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |

### US 07.02.01
As a task requester, I want to set a task with status: assigned to have status: requested, when it is not completed.

#### Use Case 22:  Request Task

|  Category | Description |   
|---|---|  
| **Participating Actors** | |
| **Goal** | |
| **Trigger** |  |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** |   |
| **Exceptions** |  | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |

## Offline behavior

### US 08.01.01
As a task requester, I want to add or edit tasks while off the network, and have these changes synchronized once I regain connectivity.

#### Use Case 23:  Offline Sync

|  Category | Description |   
|---|---|  
| **Participating Actors** | |
| **Goal** | |
| **Trigger** |  |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** |   |
| **Exceptions** |  | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |

## Photographs

### US 09.01.01
As a task requester, I want to optionally attach one or more photographs as further viewable details to a task of mine.

#### Use Case 24:  Add Photo

|  Category | Description |   
|---|---|  
| **Participating Actors** | |
| **Goal** | |
| **Trigger** |  |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** |   |
| **Exceptions** |  | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |

### US 09.02.01
As a task requester or provider, I want to view any attached photograph for a task.

#### Use Case 25:  View Photos

|  Category | Description |   
|---|---|  
| **Participating Actors** | |
| **Goal** | |
| **Trigger** |  |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** |   |
| **Exceptions** |  | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |

### US 09.03.01
As a sys admin, I want each photograph to be under 65536 bytes in size.

#### Use Case 26:  Limit Photo Size

|  Category | Description |   
|---|---|  
| **Participating Actors** | |
| **Goal** | |
| **Trigger** |  |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** |   |
| **Exceptions** |  | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |

## Geolocation and Maps

### US 10.01.01
As a task requester, I want to specify a geo location on a map as further viewable details to a task of mine.

#### Use Case 27:  

|  Category | Description |   
|---|---|  
| **Participating Actors** | |
| **Goal** | |
| **Trigger** |  |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** |   |
| **Exceptions** |  | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |

### US 10.02.01
As a task requester or provider, I want to view any geo location for a task, on a map.

#### Use Case 28:  Map data

|  Category | Description |   
|---|---|  
| **Participating Actors** | |
| **Goal** | |
| **Trigger** |  |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** |   |
| **Exceptions** |  | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |

### US 10.03.01
As a task provider, I want to see a map of all tasks (that have locations), with status: requested or bidded, that are within 5 km of my current location.

#### Use Case 29:  View Map of Tasks

|  Category | Description |   
|---|---|  
| **Participating Actors** | |
| **Goal** | |
| **Trigger** |  |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** |   |
| **Exceptions** |  | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |

## "Wow" Factor

Non-trivial, visible requirement(s) of your choice that fit with the app, on approval from your TA. This should be decided for the initial use cases.

An example could be a way to rate task providers and see their ratings. Another could be dealing with tasks (that have locations) from a map view.

#### Use Case 30:  Promoted Ads

|  Category | Description |   
|---|---|  
| **Participating Actors** | |
| **Goal** | |
| **Trigger** |  |
| **PreCondition** | |
| **PostCondition**| |
| **Flow** |   |
| **Exceptions** |  | 
| **Includes**| |
| **Extends** | |
| **Related Artifacts** | |