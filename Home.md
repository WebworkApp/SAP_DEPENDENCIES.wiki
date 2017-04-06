![](https://blogs.sap.com/wp-content/uploads/2014/07/tools_492240.jpg)

If you need to know the scope and dependencies of a repository workbench object and if needed at the end prepare a coherent transport request this tool is what you are looking for.

You can even run cross-system version checks to detect objects differences and decide what to include in your transport or analyze each object using direct object editor navigation with all standard features.

Since SAP objects hierarchy is complex to understand this tool will be versioned and I hope one day more objects can be added.

Standard features:
Normally attached to each ABAP objects development transactions you can run Environment Analysis (menu Utilities) to list all used objects but without recursive check in founded ones.
The same for existent standard reports like RSDEPEND where you can display dependencies but without recursive check.
If none of these standard methods are suitable for you please implement the tool bellow.

How to implement:
Create a executable report in your SAP development system with name ZNM_OBJS_DEP_TRANS and description Object Dependencies and Transport using transaction SE38;
Copy past code bellow and activate the program;
Create/Fill corresponding Text Symbols and Selection Texts. Please check the meaning at top comments of the program;
Create GUI Status with name STATUS and add standard functions &ALL, &SAL, &OUP, &ODN, &ILT, %PC, &OL0, &OAD and &AVE.
Create customer function code TR :

![](https://blogs.sap.com/wp-content/uploads/2014/07/untitled_492938.png)

![](https://blogs.sap.com/wp-content/uploads/2014/07/untitled_492940.png)

Optional Step: To convert local class in code to Global in SE24 please follow this link: Convert local class in program to global class in SE24
After conversion change reference of global object variable GO_ODT to the new Global class and delete local class definition and implementation from code.

If you are not able to activate the program because of nonexistent standard objects please downgrade for earlier SAP versions. If you need help on it,please kept me informed.

Selection screen layout after implementation:

![](https://blogs.sap.com/wp-content/uploads/2014/07/untitled_493020.png)

Result objects list layout:

![](https://blogs.sap.com/wp-content/uploads/2014/07/untitled_492341.png)

Please consider before using:
This tool is not full tested and is not possible to ensure that all repository workbench objects can be checked or dependencies detected. Please give feedback if you notice missing objects to be improved.
ZNM_OBJS_DEP_TRANS works with most common and used objects. Exotic objects like Sapscript, Smart forms, IDOCs, Workflows and others for the moment are not fully supported.
For complex and big developments you should use it as an auxiliary tool and kept in mind that your brain is still needed to validate and create coherent transports.
You should have some technical background and ABAP knowledge to use and understand how to take full advantage of it.
Dependencies result objects list only includes main objects to be transported. This mean that for example if a function module and/or class method are detected the full function group and class are included and not their sub-objects. The same for special SAP code generated objects, only main objects are included because they are generated at import step and should not be transported.
Development packages and tables data are not displayed on dependencies result list and are added directly to transport request.
How to use:
Fill object selection using main objects like Tables, Programs, Classes, Functions Groups, development packages, etc to be checked.
Example to check dependencies in program ZNM_OBJS_DEP_TRANS:

https://blogs.sap.com/wp-content/uploads/2014/07/untitled_493025.png

If you don’t know the key of the object you what to check on each ABAP object editor open menu Go To and select Object Directory Entry:

![](https://blogs.sap.com/wp-content/uploads/2014/07/ex1_492309.png)

Check from existent transport request:
https://blogs.sap.com/wp-content/uploads/2014/07/untitled_492982.png

If needed please define the dependence deepness or kept black or 0 to check all:
https://blogs.sap.com/wp-content/uploads/2014/07/untitled_492980.png

To detected objects changes in destination system please flag Cross-system objects version check:
https://blogs.sap.com/wp-content/uploads/2014/07/ex2_492310.png

Include Standard objects option can lean to performance problems:
https://blogs.sap.com/wp-content/uploads/2014/07/untitled_492971.png

Flag additional options if needed to include or exclude specials objects:
https://blogs.sap.com/wp-content/uploads/2014/07/ex9_492311.png

Include Tables Maintenances: If exist in detected tables function groups and related table maintenance objects are included;
Include Tables Locks: If exist in detected tables lock objects are included;
Include Tables CDs: If exist in detected tables change documents are included;
Exclude RFCs if exist: Depending of your SAP systems landscape this option can be useful to exclude RFCs functions modules.


Double click rows to direct object editor navigation:
https://blogs.sap.com/wp-content/uploads/2014/07/untitled_493012.png

Select lines and click button ![](https://blogs.sap.com/wp-content/uploads/2014/07/ex1_492313.png) to create or add objects to transport request. 
