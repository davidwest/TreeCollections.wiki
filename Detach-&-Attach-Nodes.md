[[< Move Nodes|Move Nodes]]

Internally, the node `Move` operations use a `Detach` / `Attach` sequence if the node to move is going to a new parent.  If you simply need to remove a portion of a tree starting at a given node, `Detach` can be used.  It is also possible to splice an existing tree into another by using one of the `Attach` operations.

### Detach Nodes

```
public virtual void Detach()
```

Invoking this method on a node will separate it (along with its descendants) from the tree to which it is an element. Attempting this on the root will cause an exception. Once removed, the detached node now acts as root to the tree it represents; this "new" tree can be queried and operated upon in the same way as the tree from which it came.

Note that in detaching a node, any errors that exist may will automatically go away depending on the type of error and the placement of the node. Likewise, some errors may carry over to the "new" tree.

### Attach Nodes
