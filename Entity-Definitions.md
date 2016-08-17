[< Basic Querying](https://github.com/davidwest/TreeCollections/wiki/Basic-Querying)

If you recall from the section [Creating Your First Entity Tree](#), we constructed the root node as follows:
```
var root = new ReadOnlyEntityTreeNode<int, Category>(c => c.CategoryId, rootItem);
```

The first parameter of the `ReadOnlyEntityTreeNode<TId, TItem>` constructor used here is a function specifying how to access the entity id from core entity object.  Internally, this constructor is actually creating an object that implements IEntityDefinition<Category, int>.
