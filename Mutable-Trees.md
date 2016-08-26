[< Error Detection](https://github.com/davidwest/TreeCollections/wiki/Error-Detection)

Let's create our first mutable tree with the built-in concrete class **`MutableEntityTreeNode<TId, TItem>`**.

Construction and initial population of this tree will be identical to how it was shown in the section [Creating Your First Entity Tree](https://github.com/davidwest/TreeCollections/wiki/Creating-Your-First-Entity-Tree) (with our source data tree coming from the section [Up & Running](https://github.com/davidwest/TreeCollections/wiki/Up-&-Running).

```
var rootItem = new Category(dataRoot.Id, dataRoot.Name);

var root = new MutableEntityTreeNode<int, Category>(c => c.CategoryId, rootItem);

root.Build(dataRoot, dataNode => new Category(dataNode.Id, dataNode.Name);
```

### Operations Overview ###
Here are all major operations that can be used to modify an entity tree.  Signatures of the primary `public` members corresponding to these operations are shown: 

####[Add New Node >](https://github.com/davidwest/TreeCollections/wiki/Add-New-Node)####
```
public virtual TNode AddChild(TItem item, int? insertIndex = null)
public virtual TNode AddAtAdjacentPosition(TItem item, Adjacency adjacency)
```

####[Move Node >](#)####
```
public virtual void MoveToParent(TId parentId, int? insertIndex = null)
public virtual void MoveToAdjacentPosition(TId targetId, Adjacency adjacency)
public virtual void IncrementSiblingPosition()
public virtual void DecrementSiblingPosition()
```

####[Detach Node >](#)####
```
public virtual void Detach()
public virtual void DetachWhere(Func<TNode, bool> satisfiesCondition)
public virtual void DetachChildren()
```

####[Attach Node >](#)####
```
public virtual void AttachChild(TNode node, int? insertionIndex = null)
public virtual void AttachAtAdjacentPosition(TNode node, Adjacency adjacency)
```

####[Ordering Children >](#)####
```
public virtual void OrderChildrenAscending<TOrderKey>(Func<TItem, TOrderKey> selectKey)
public virtual void OrderChildrenDescending<TOrderKey>(Func<TItem, TOrderKey> selectKey)
public virtual void OrderChildren(IComparer<TItem> itemComparer)
public virtual void OrderChildren(params TId[] preferredOrder)
```

[Add New Node >](https://github.com/davidwest/TreeCollections/wiki/Add-New-Node)