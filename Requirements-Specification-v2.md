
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
| **Participating Actors** | Task Requester|
| **Goal** | Add Photo to a task|
| **Trigger** | Requester initiates add photo to task |
| **PreCondition** | |
| **PostCondition**| Photo Added to task |
| **Flow** |  1. Requester Selects task to add photo to. <br> 2. Requester Selects Photo to upload. <br> 3. Systems adds photo to task  |
| **Exceptions** |  | 
| **Includes**| |
| **Extends** | Case 5: Edit Task |
| **Related Artifacts** | |

### US 09.02.01
As a task requester or provider, I want to view any attached photograph for a task.

#### Use Case 25:  View Photos

|  Category | Description |   
|---|---|  
| **Participating Actors** | User |
| **Trigger** | User requests to see a picture  |
| **PreCondition** | Task has photos|
| **PostCondition**| Photos are displayed |
| **Flow** | 1.  User Views Task <br> 2. System Fetches Images <br> 3. System displays Images |
| **Exceptions** |  2 No Images <br> 2.1 System does not display images| 
| **Includes**| |
| **Extends** | Case 5: View Task Details|
| **Related Artifacts** | |

### US 09.03.01
As a sys admin, I want each photograph to be under 65536 bytes in size.

#### Use Case 26:  Limit Photo Size

|  Category | Description |   
|---|---|  
| **Participating Actors** | User|
| **Goal** | Photos are limited to 64kB in size |
| **Trigger** | Any photo upload |
| **PreCondition** | |
| **PostCondition**| Photo has a maximum size of 64kB|
| **Flow** | 1. User Selects a photo to upload <br> 2. System checks photo size <br> 3. System automatically rescales photo |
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
| **Participating Actors** | Task Requester |
| **Goal** | Add geolocation to task |
| **Trigger** | Requester initiates request to add geolocation |
| **PreCondition** | |
| **PostCondition**| Map data added to task details  |
| **Flow** | 1. User indicates they want to edit map data <br> 2. User chooses location on a map <br> 3. System updates task geolocation data |
| **Exceptions** |  | 
| **Includes**| |
| **Extends** | Use Case 3: Edit Task Details |
| **Related Artifacts** | |

### US 10.02.01
As a task requester or provider, I want to view any geo location for a task, on a map.

#### Use Case 28:  Map data

|  Category | Description |   
|---|---|  
| **Participating Actors** | User |
| **Goal** | View Map Data for task |
| **Trigger** | User requests to see task details|
| **PreCondition** | Task has geolocation data |
| **PostCondition**| Map is shown in Task View|
| **Flow** |  1. User requests to see task details <br> 2. System gets task data <br> 3. System displays task data including map to user |
| **Exceptions** | 3 No geolocation data <br> 3.1 Map is not shown | 
| **Includes**|  |
| **Extends** | Use Case 5: View Task Details |
| **Related Artifacts** | |

### US 10.03.01
As a task provider, I want to see a map of all tasks (that have locations), with status: requested or bidded, that are within 5 km of my current location.

#### Use Case 29:  View Map of Tasks

|  Category | Description |   
|---|---|  
| **Participating Actors** | Task provider |
| **Goal** | View Tasks close to provider |
| **Trigger** | Provider indicates that he wants to see a map view of close tasks  |
| **PreCondition** | |
| **PostCondition**| A map of close tasks is shown (within 5km) |
| **Flow** |  1. Provider indicates they want to see a map of views. <br> 2. System fetches all tasks <br> 3. System calculates close tasks <br> 4. System displays tasks on a map |
| **Exceptions** |  | 
| **Includes**| |
| **Extends** | Case 2: View Tasks|
| **Related Artifacts** | |

## "Wow" Factor

Non-trivial, visible requirement(s) of your choice that fit with the app, on approval from your TA. This should be decided for the initial use cases.

An example could be a way to rate task providers and see their ratings. Another could be dealing with tasks (that have locations) from a map view.

#### Use Case 30:  Buy Promoted Ads

|  Category | Description |   
|---|---|  
| **Participating Actors** | Task Requester |
| **Goal** | Task is promoted to top of feed |
| **Trigger** | Task Requester wants to promote a task |
| **PreCondition** | 1. Task Requester pays for ad <br> 2. Task Requester Chooses display length |
| **PostCondition**| Promoted Task is Created that can be served to users |
| **Flow** | 1. Requester chooses an ad they want to promote <br> 2. Requester is prompted for payment <br> 3. Ad is created |
| **Exceptions** | 2. Payment Fails <br> 2.1 Re-prompt User for payment or cancel| 
| **Includes**| |
| **Extends** | Case 3: Edit Task Details|
| **Related Artifacts** | |

#### Use Case 31:  Buy Promoted Ads

|  Category | Description |   
|---|---|  
| **Participating Actors** | Task Provider |
| **Goal** | Show promoted tasks to providers|
| **Trigger** | Provider opens Task View |
| **PreCondition** | There are promoted ads to show|
| **PostCondition**| The system displays promoted ads that aren't owed by the task provider |
| **Flow** | 1. Provider Looks for tasks <br>  2. System searches for ads <br> 3. System selects up to two ads to display <br> 3. Up to two ads are displayed |
| **Exceptions** | 2 No ads are found <br> 2.1 Display no ads  | 
| **Includes**| |
| **Extends** | Case 2: View Tasks |
| **Related Artifacts** | |