[[< Detach & Attach Nodes|Detach & Attach Nodes]]

```
public virtual void OrderChildrenAscending<TOrderKey>(Func<TItem, TOrderKey> selectKey)
public virtual void OrderChildrenDescending<TOrderKey>(Func<TItem, TOrderKey> selectKey)
public virtual void OrderChildren(IComparer<TItem> itemComparer)
public virtual void OrderChildren(params TId[] preferredOrder)
```

The first two method signatures are similar to the familiar LINQ `.OrderBy` and `.OrderByDescending` methods.  The third method allows an explicit `IComparer<TItem>` parameter.

The fourth method signature is a bit different, but can be quite useful.