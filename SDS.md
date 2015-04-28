## Introduction : 

### Overview : 
This Document implements and discuss our app functionality and it's components,more details are displayed in which 
this the base for our next coding step.

###  1.Capabilities : 

|  -  | **Capabilities** | **Priority** | **Description** | **Risk** |
| --- | --- | ---| --- | --- |
| 1 | Facebook Login | High| Allows User To Add New Restaurants | Not Essential For Main Purpose |
| 2 | Geo-coding | Medium | Searches For Cities Using Google Maps Implementation | User Might Not Be Able To Get Restaurants Location In Advance |
| 3 | Reveal All Near Restaurants On Map | High | App's Main Purpose | User Will Not Be Able To Check Any Restaurant |
| 4 | Add Restaurants | High| Adding A Restaurant | If Not Implemented Then The Number Of Restaurants Saved In The Database Will Not Increase Fast |
| 5 | Rating Existing App | Medium | Rating A Restaurant So Other People Can Check It | If Not Implemented Then |
| 6 | Navigating | Medium | Navigating To Any Chosen Restaurant | Might Be A Trouble To Foreign People Trying To Find A Restaurant In An Unknown City To Them |
| 7 | Display Restaurants List According To Distance Or Rating | Medium | This Feature Helps Users To Find A Good Restaurant Even Faster | |

### 2.Deployment Diagram : 
<img src="http://imageupload.co.uk/images/2015/04/25/DeploymentDiagram2.jpg">

### 3. CRC Cards & Class/Object
<img src="http://imageupload.co.uk/images/2015/04/25/ServerSide.jpg">
</br>
<img src="http://imageupload.co.uk/images/2015/04/25/ClientSide.jpg">

### Cards :
</br>
<img src="http://imageupload.co.uk/images/2015/04/25/CRC.jpg">
### 4. Sequence Diagrams

<img src="http://imageupload.co.uk/images/2015/04/25/Sequence3e83a.jpg">
### 5. Persistence
<img src="http://imageupload.co.uk/images/2015/04/25/Persistence2.jpg">

### 6. Non Functional Requirements 
Nothing At This Point

### 7.Risk Management

| **Risk** | **Severity** | **Probability** | **Avoidance** |
| --- | --- | ---| --- |
| Non compatibility with different mobile screen sizes | High | Low | We will run the application at each stage of development using wide number of virtual devices to ensure that the application is compatible with all screen sizes.|
| A spamming bot | Medium | Medium | We will create an algorithm that catches any bot with high amount of restaurants adding, in case of which the bot is spamming with wrong information, the bot will be blocked according to its Facebook name. |
| A user posting false/bad information | High | High | There will be a button next to any restaurant or comment with the shape of an Exclamation Mark "!", that reports the user for bad posting |
| Lack of time for developing the App | High | Medium | We will start developing the essential parts of the app, making a working product, then focus on the features. |

### User Manual : 

<a href="https://github.com/MuhammadNe/Fast-Food/wiki/User-Manual">User Manual.</a>