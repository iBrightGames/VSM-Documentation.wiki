### What is Logic
Logic is script that decides the behavioral activity of Graph. Different Logics means different graphs. This systems allows to use different systems on combination with each-other without rewriting all scripts at all. Different logics can use same nodes and systems at all.

There is a public static GetLogic(StateData) function in the StateGraphLogic.cs
This functions returns which logic should be used for each different StateData. Different State Data's may use same logic.

### How to Use Logics
Logics can be used to change behavioral activity of the Graph. Creating new logic and changing the GetLogic method for related StateData will change the activity of all graphs for that data type.

### How to Create Custom Logic
Creating new C# script inheriting StateGraphLogic will result a new logic. Placing this logic into GetLogic function will change the activity. 

1. Create a new C# script
2. Make sure using same libraries with StateGraphLogic.cs
3. Change Monobehaviour to StateGraphLogic
4. Add new Logic into StateGraphLogic.GetLogic(StateData) function's switch statement.
5. Customize your logic as you wish.


### How to Customize a Logic
Logics use some specific methods to change activities of graph. You can override these methods and write your own activities inside them. Methods and properties are listed below:

* **public override List<SearchTreeEntry> SearchTreeEntries(Texture2D)**<br/>
This method overrides the popup menu that opens when creating new nodes. You should create a list of SearchTreeEntry in order and return that.<br/>
_Check StateGraphLogic.cs for more detail._

* **public override bool OnSelectEntry(StateGraphView, object, Vector2)**<br/>
This method overrides when user selects a node from the pop-up menu. You should pass a creating node for all entries passed in SearchTreeEntries.<br/>
_Check StateGraphLogic.cs for more detail._

* **public override void CreateAllNodes(StateGraphView, StateData)**<br/>
This method is called when user tries to open a related Database as a whole. You should create all nodes that exists in related database here.<br/>
_Check StateGraphLogic.cs for more detail._