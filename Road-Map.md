There are still many things that need to be implemented from the [[Business Logic]] requirements. This is a list of features that need to be implemented. If there is an issue relating to the feature someone may already be working on it, if not then feel free to open an issue and/or start developing it.

Alpha
======
 * [User Interfaces](http://imgur.com/a/o6zaU)

The UI will stay the same as the [previous design](https://github.com/paddatrapper/CaseTrackerOld/). The functionality, however, needs to be removed from the GUI classes and moved to separate classes and interfaces (Separation of Concerns).

 * Case management

The core of CaseTracker is managing cases. This needs to be implemented. Users need to be able create and edit cases. 

* User management

Admins need to be able to create, edit and remove users. They must be able to reset passwords when the need arises.

* Vehicle management

Defendants often make use of vehicles and these need to be traced and managed. Editors need to be able to add vehicles to a defendant as well as edit and delete them.

* Calendar

Users must be able to view upcoming return visits and court dates. Ideally this will integrate with Microsoft Outlook and other calendar applications.

* Reporting

Useful reports need to be generated from the cases. The reports need to be able to be viewed, saved to file and/or printed out. Some ideas are:
 1. New complaints within a time frame
 1. Pending cases
 1. Animals involved broken down by species and/or breed
 1. Cases broken down by region