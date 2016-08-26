[[< Add New Node|Add New Node]]

### Move Current Node To Another Parent ###
```
public virtual void MoveToParent(TId parentId, int? insertIndex = null)
```
The first parameter identifies the target parent by entity id.

The second, optional parameter allows the moving node to be inserted at a particular child order index.  If it is specified and greater than the current number of children, the node is added as the last child.

### Move Current Node to an Adjacent Position ###
```
public virtual void MoveToAdjacentPosition(TId targetId, Adjacency adjacency)
```

The first parameter identifies the target node by entity id.

The following shortcut methods exist:

```
void MoveToPositionBefore(TId targetId)
void MoveToPositionAfter(TId targetId)
```

There are two additional methods that can make cases where a node only has to move among its current siblings even easier:

```
public virtual void IncrementSiblingPosition()
public virtual void DecrementSiblingPosition()
```

[[Detach Node >|Detach Node]]