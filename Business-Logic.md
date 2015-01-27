Scenario
========
The National Society for the Prevention of Cruelty to Animals (NSPCA) requires an information system to keep track of open cases and all related information. This includes information such as video and photographic evidence, the physical address where the offence took place and the details of the animals. It must also track and remind inspectors about follow up inspections.

Investigation
=============
## Introduction
CaseTracker will be an information system for the National Council of SPCAs (NSPCA) tracking information relating cases of animal cruelty in the areas of South Africa where there is no local SPCA. The NSPCA is in need of this system as they currently do not have a centralised way of tracking open cases or any methods of automatically reminding inspectors to perform return inspections when necessary.

## Similar Information Technology Systems
There are many useful examples of similar software aimed at legal practices to keep track of their open cases and to follow the progress of the cases. In particular I will use Time Matters developed by LexisNexis (Figure 1) as a project example. Time Matters allows users, once logged on, to monitor, update and generate reports about various cases that their firm is currently pursuing. It allows them to add matters and once added to view all related information. CaseTracker would allow users to do this for cases that opened against people accused of animal cruelty. It would display all photographic and video evidence as well as other details such as address and whether there should be a return inspection or not.

## Input Data Types
CaseTracker will need to collect and process information from various sources. Namely these will be from text files, data captured elsewhere, and from the data capture form provided by the program. It will require the user to provide details such as when the case was opened and where it occurred, the animals involved and who the offenders are. The location must be in the form of GPS coordinates as often the cases occur in rural areas and in remote locations where street addresses are inaccurate.

## Key Features
One key feature that CaseTracker will provide is the ability for investigators to place reminders about return visits to a location. These reminders will then remind the investigators to return to check up on an offender a set number of days before the return visit is due. 
Another function will be for CaseTracker will be to display previous convictions and warnings related to offenders found guilty of animal cruelty. It will also give details about those previous convictions.
The final feature will be the tracking of current court cases relating to animal cruelty. It will allow investigators to see when the next court date is as well as review evidence, both photographic and video.

## Conclusion
Thus CaseTracker will help correlate open cases, give the investigators background on repeat offenders and remind them about upcoming return visits and court dates.

Analysis
========
## User Types
There are three types of users that will make use of CaseTracker: Administrators, Editors and viewers. Administrators will be able to view and manage cases as well as user accounts. These users will be the IT administrators of the NSPCA. Editors will be the investigators. They will be able to view and manage cases. Viewers will the users who can view details about a case or offender, but cannot make any changes to the cases.

### Administrators
Administrator type users will be the managers of the application. They will have wide reaching access to many features in the program. Administrators will manage user accounts with the ability to create users, manage permission groups as well as performing password resets. They will be the users who will decide the requirements of other employees and provide them with accounts accordingly.
0
### Editors
Investigators will be the primary editors of CaseTracker. They will be able to create, delete, view and edit case records and add and view offender records. They will not be able to manage user accounts or delete offender records. Editors will the main group of users and will maintain much of the daily operations of CaseTracker.

### Viewers
Views will be people who will be able to view cases and offenders, but will not be able to edit or create them. They will also not have access to the user accounts’ information.

## Use Case Diagram
![](http://i.imgur.com/F2BWtEq.png)