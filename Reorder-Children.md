[[< Detach & Attach Nodes|Detach & Attach Nodes]]

```
public virtual void OrderChildrenAscending<TOrderKey>(Func<TItem, TOrderKey> selectKey)
public virtual void OrderChildrenDescending<TOrderKey>(Func<TItem, TOrderKey> selectKey)
public virtual void OrderChildren(IComparer<TItem> itemComparer)
public virtual void OrderChildren(params TId[] preferredOrder)
```

The first two method signatures are similar to the familiar LINQ `.OrderBy` and `.OrderByDescending` methods.  The third method allows an explicit `IComparer<TItem>` parameter.

The fourth method signature is a bit different, but can be quite useful. It allows for an order to be explicitly defined by providing the preferred order of child entity ids via an array.  If an entity id is specified in the array but does not correspond with a child, it is ignored.  If not all existing children entity ids are specified in the array, the children corresponding to the specified ones will come first according to the preferred order. 

[[Custom Node Classes >|Custom Node Classes]]