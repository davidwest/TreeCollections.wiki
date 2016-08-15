### Find a Single Node By Id

If we want to get a single node with a known entity id, use the indexer operator like this:
```
var thingsNode = root[7];    
```

Here, we're starting from the root and searching downward for the first (and ostensibly only) node whose entity id is 7. Next, if we did the following:

```
var mathNode = thingsNode[19]
```

the search would commence from `thingsNode` downward until it found the node whose entity id is 19.

Note that the following alternatives would achieve the same result:
```
var mathNode = root[7][19];    // 2 distinct searches as before (not very practical)
var mathNode = root[19];       // only 1 search
```

### General LINQ Operations

As demonstrated earlier in the [overview of entity trees](https://github.com/davidwest/TreeCollections/wiki/Entity-Trees), we can invoke any LINQ operation on any node in the tree to return an enumerable sequence of nodes. By default, the enumerator will begin with the given node and continue with descendant nodes in depth-first traversal order.  Subsequently there's no limit to the query expressions we can create using LINQ.

### Depth-Optimized Enumeration

Consider the following query:

