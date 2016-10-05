[[< Move Nodes|Move Nodes]]

Internally, the node `Move` operations use a `Detach` / `Attach` sequence if the node to move is going to a new parent.  If you simply need to remove a portion of a tree starting at a given node, `Detach` can be used.  It is also possible to graft an existing tree into another by using one of the `Attach` operations.

### Detach Nodes

```
public virtual void Detach()
```

Invoking this method on a node will separate it (along with its descendants) from the tree to which it is an element. Attempting this on the root will cause an exception. Once removed, the detached node now acts as root to the tree it represents; this "new" tree can be queried and operated upon in the same way as the tree from which it came.

Note that in detaching a node, any errors that exist may will automatically go away depending on the type of error and the placement of the node. Likewise, some errors may carry over to the "new" tree.

### Attach Nodes
```
public virtual void AttachChild(TNode node, int? insertionIndex = null)
public virtual void AttachAtAdjacentPosition(TNode node, Adjacency adjacency)
```

Unlike `Add` operations, these methods allow _existing_ nodes to be spliced into another tree.  Note that if an attempt is made to directly `Attach` a node from a tree to another location in the _same_ tree, an exception will be thrown; a `Move` (or `Detach`/`Attach`) should be used instead.  Another restriction is that the node to `Attach` must be a root; you cannot directly `Attach` a non-root node from within a tree to another tree.

>**IMPORTANT**

The source node being attached to a destination tree must hold a reference to the **identical `IEntityDefinition<TId, TItem>` instance**.  If you have two or more trees that were created independently of each other and you plan on splicing them, it is recommended to make a singleton `IEntityDefinition<TId, TItem>` instance that their root node constructors can share.  A node that is detached from a tree already holds a reference to the same `IEntityDefinition<TId, TItem>` object as the tree and can be spliced back into that same tree without any concern.

[[Reorder Children >|Reorder Children]]