I work at a company that uses Salesforce.  For those of you unfamiliar, Salesforce is a CRM (Customer Relationship Management) for data storage.  Under the hood, the data is essentially a SQL table (it probably IS just a SQL table): users can define data types (called "Objects" or "Record Types") that have various data fields on them.  Often, the business wants to implement logic - "If -x- is updated, and -x.y- is set to "New Customer", go update -z- to ... blah blah.  We have tens of thousands of lines of automation programmed into our instance.


**What is Datagrid?**

It's a CRM, but designed from the ground-up to be easily automated.  The primary functionality is the creation of logic in a visual format, designed and modeled after Unread Engine 4's "Blueprint Scripting".  Nodes representing function can be chained together to create logical data flows/subroutines for automation, easily - without wasting valuable developer time.

![Example of UE4 Blueprint Scripting](https://docs.unrealengine.com/Images/ProgrammingAndScripting/Blueprints/UserGuide/Timelines/Examples/OpeningDoors/DoorNetwork.png)

Stack:
- Javascript-heavy, some SQL, potentially some python
- Vue.js frontend
- Possible Three.js for flow/blueprint manipulation
- AWS Stack for data management
- - SQL Instances, Lambdas for data processing, etc.

This project is designed to be monetized, and participants will discuss ownership.

Interested:

- Joshua Broekhuijsen (creator)