Continuing with our first entity tree (composed of concrete type `ReadonlyEntityTreeNode<int, Category>`) which was sourced from our `CategoryDataNode` tree, let's take a look at the most common queries we can perform.

All examples below assume the variable `root` holds our root node.

### Find a Single Node By Id

If we want to get a single node with a known entity id, use the indexer operator like this:
```
var thingsNode = root[7];    
```

Here, we're starting from the root and searching downward for the first (and ostensibly only) node whose entity id is 7. 

Next, if we did the following:

```
var mathNode = thingsNode[19]
```

the search would commence from `thingsNode` downward until it found the node whose entity id is 19.

Note that the following alternatives would achieve the same result:
```
var mathNode = root[7][19];    // 2 distinct searches as before (not very practical)
var mathNode = root[19];       // might as well make it only 1 search
```

Finally, consider:

```
var unknown = root[111];   
```

This would yield a `null` because no entity has an id of 111.

### The `Item` and `Id` Property
On any **EntityTreeNode** object, the core entity object can be accessed through the `Item` property.

For example:

```
var mathName = root[19].Item.Name;     // "Math";
var mathId = root[19].Item.CategoryId; // 19
```

The **EntityTreeNode** class has the shortcut property `Id` to make the second example above even simpler:

```
var mathId = root[19].Id;   // 19
```

This is made possible by the fact that the tree knows (thanks to our root node constructor) that `Category.CategoryId` represents our entity id.  


### General LINQ Operations

As demonstrated earlier in the [overview of entity trees](https://github.com/davidwest/TreeCollections/wiki/Entity-Trees), we can invoke any LINQ operation on any node in the tree to return an enumerable sequence of nodes. By default, the enumerator will begin with the given node and continue with descendant nodes in depth-first traversal order.  Subsequently there's no limit to the query expressions we can create using LINQ.

Example:

```
var allIds = root.Select(node => node.Id);
```
Alternate enumerators will be introduced in a later section.

### Hierarchical Properties and Built-In Queries

The following code snippets illustrate various properties and some pre-defined useful queries:

```
var places = root.First(n => n.Item.Name == "Places");

var parent = places.Parent;
var children = places.Children;

var descendants = places.SelectDescendants();
var leaves = root.SelectLeaves();

var siblings = places.SelectSiblings();
var siblingsBefore = places.SelectSiblingsBefore();
var siblingsAfter = places.SelectSiblingsAfter();

var pathUpward = places.SelectPathUpward();       // from self to root
var pathDownward = places.SelectPathDownward();   // from root to self

var ancestorsUpward = places.SelectAncestorsUpward();
var ancestorsDownward = places.SelectAncestorsDownward();

bool isRoot = places.IsRoot;
bool isLeaf = places.IsLeaf;
var level = places.Level;  // note: root is level 0
var depth = root.Depth;    // i.e. max level of the tree

bool isDescendant = places.IsDescendantOf(root[22]);
bool isAncestor = places.IsAncestorOf(root[15]);
bool isSibling = places.IsSiblingOf(root[12]);
``` 

