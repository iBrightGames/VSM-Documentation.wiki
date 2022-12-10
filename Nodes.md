### How to Add Nodes

1. Create a new C# script that inherits from StateNodeData.cs.
2. Create a new C# script in Editor folder that inherits from StateNode.cs.

_Note: You can create add your custom type to NodeTypes by customizing NodeType.cs code. It's default location is:,<br/>_
`./DialogueSystem/Runtime/NodeUtilities/NodeType.cs`

_Check base scripts for override functions._

### How to Edit Nodes

1. Find related node's C# script.
2. If you want to edit the view of the node, you should go for Editor folder and [nodeName].cs
3. If you want to edit the data of the node, you should go for [nodeeName]Data.cs
4. You can edit these C# scripts as you wish.


### How to Implement Nodes on Logics
To use newly created nodes, you should implement them into related logics.<br/>
Find/Create your custom logic script and implement these nodes into SearchTreeEntries and OnSelectEntry methods. This will result you nodes to be shown on pop-up menu with related database.


### How to Create new Database
To use different logic, you need different databases. You can create custom databases easily.

1. Create C# script that inherits from StateData.cs
2. Voila! You now have custom database.
3. You can add your new nodes in your custom database List<newNode> and start using it.