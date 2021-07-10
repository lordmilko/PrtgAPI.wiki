### Contents
* [Core Concepts](Tree)
* [[Tree Creation]]
* [[Infrastructure As Code]]
* **Tree Manipulation**
    * [C#](#c)
        * [Visualization](#visualization)
    * [PowerShell](#powershell)
        * [Visualization](#visualization-1)

## C#

PrtgAPI provides several mechanisms to access the children of a node. Children can be accessed via the `Children` member, `dynamic` or an indexer.

```c#
//Get the first child of a tree
var child = deviceNode.Children[0];
```
```c#
//Get the "Ping" child the device with ID 1001
dynamic deviceNode = client.GetTree(1001);
var ping = deviceNode.Ping;
```
```c#
var ping = deviceNode["Ping"];
```
When indexing into nodes, by default PrtgAPI will perform a case-sensitive lookup for the specified value. If you wish to ignore case, the `ignoreCase` parameter can be specified

```c#
var ping = deviceNode["ping", true];
```
If no matches are found when indexing into a value, `null` will be returned. If you are trying to index several levels deep without running into a `NullReferenceException` you can utilize null-conditional indexers.

```c#
var ping = probeNode["dc-1"]?["ping", true];
```

Nodes contain a number of helper methods that can be used for performing analytics across multiple nodes. The following table illustrates the methods that are available to `PrtgNode` objects

| Method                   | Description                                         | Example
| ------------------------ | --------------------------------------------------- | --------
| `Ancestors`              | Gets all ancestor nodes                             | `node.Ancestors()`
| `AncestorsAndSelf`       | Gets all ancestor nodes (including this node)       | `node.AncestorsAndSelf()`
| `Contains`               | Gets whether a node is a descendant of another node | `parent.Contains(descendant)`
| `CompareTo`              | Describes the differences between two trees         | `first.CompareTo(second)`
| `DescendantNodes`        | Gets all descendant nodes                           | `node.DescendantNodes()`
| `DescendantNodesAndSelf` | Gets all descendant nodes (including this node)     | `node.DescendantNodesAndSelf()`
| `FindNode(s)`            | Finds nodes that match a specified predicate        | `node.FindNodes(n => n.Name == "Ping")`
| `InsertNode(s)After`     | Inserts new nodes after another node in a tree      | `node.InsertNodesAfter(descendant, newNodes)`
| `InsertNode(s)Before`    | Inserts new nodes before another node in a tree     | `node.InsertNodesBefore(descendant, newNodes)`
| `PrettyPrint`            | Pretty prints a tree                                | `node.PrettyPrint(writer)`
| `RemoveNode(s)`          | Removes nodes from a tree                           | `node.RemoveNode(otherNode)`
| `ReplaceNode(s)`         | Replaces nodes in a tree                            | `node.ReplaceNode(oldNode, newNode)`
| `WithChildren`           | Updates the children of a node                      | `node.WithChildren(newChildren)`
| `With{Object}`           | Updates the object a node encapsulates              | `sensorNode.WithSensor(newSensor)`

### Advanced

For scenarios in which you need to perform advanced manipulations/analytics, custom *visitor* types can be defined. PrtgAPI defines several base types you can leverage in designing your visitor:

| Visitor                             | Result     | Base                 | Description |
| ----------------------------------- | ---------- | -------------------- | ----------- |
| **PrtgNodeVisitor**                 | `void`     |                      | Visits a single `PrtgNode`. Fully abstract class. |
| **PrtgNodeVisitor&lt;T&gt;**        | `T`        |                      | Visits a single `PrtgNode` and returns a value of type `T`. Fully abstract class |
| **PrtgNodeWalker**                  | `void`     | **PrtgNodeVisitor**    | Traverses every node of a `PrtgNode` tree |
| **PrtgNodeRewriter**                | `PrtgNode` | **PrtgNodeVisitor&lt;T&gt;** | Traverses every node of a `PrtgNode` tree, rewriting parent nodes when child nodes are changed |
| **PrtgNodeDefaultVisitor**          | `void`     | **PrtgNodeVisitor**    | Visits a single `PrtgNode` and performs a common action for each node by default |
| **PrtgNodeDefaultVisitor&lt;T&gt;** | `T`        | **PrtgNodeVisitor&lt;T&gt;** | Visits a single `PrtgNode` and performs a common action for each node that returns a value of type `T` by default

The following table outlines the scenarios each visitor should be used, and provides examples of where the visitor has been used within PrtgAPI for reference purposes.

| I want to... | Recommended Visitor | Examples |
| ------------ | ------------------- | --------- |
| Read all the nodes in a tree, performing a common action for most or all node types | `PrtgNodeDefaultVisitor` | `PrtgNodePrettyTreeVisitor` |
| Read all the nodes in a tree, performing a different action for each node type | `PrtgNodeWalker`
| Modify the nodes of a tree | `PrtgNodeRewriter` | `PrtgNodeListEditor`, `PrtgNodeRemover`, `PrtgNodeReplacer` |
| Transform the nodes of a tree into completely unrelated types, performing a common transformation for each node type | `PrtgNodeDefaultVisitor<T>` | `CompareTreeVisitor` |
| Read a custom set of nodes from a tree, potentially performing a different transformation on each node type | `PrtgNodeVisitor`, `PrtgNodeVisitor<T>` | 

Generally speaking, `PrtgNodeDefaultVisitor`, `PrtgNodeWalker` and `PrtgNodeRewriter` are sufficient for most purposes. Even when the purpose of your visitor is to construct some value that should eventually be returned, it is often best to do so using an instance member, rather than returning this value over and over again as you would in visitors like `PrtgNodeVisitor<T>`.

## PowerShell

### Advanced