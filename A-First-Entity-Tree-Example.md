Let's jump right into an example using the default **`ReadOnlyTreeNode<TId, TItem>`** class. To populate this tree, we'll use our previously-defined "data" tree which is composed of `CategoryDataNode` objects as the source.

First, let's define a core entity type:

```
public class Category
{
    public Category(int id, string name)
    {
        Id = id;
        Name = name;
    }
         
    public int Id {get;}
    public string Name {get;}
}
```

Assuming the variable `dataRoot` holds our `CategoryDataNode` (source) root, let's create a root entity item:

```
var rootItem = new Category(dataRoot.Id, dataRoot.Name);
```

Next, we create our root node of the desired type: 

```
var root = new ReadOnlyTreeNode<int, Category>(c => c.Id, rootItem);
```

Let's examine the type parameters first.

- The first type parameter indicates that our entity has an id of type `int`. 
- The second type parameter indicates that our core entity type is `Category`.  

Note the similarity between this type signature and the .NET `Dictionary<TKey, TValue>` signature.

Now a brief explanation about the constructor parameters.

NOTE: the constructor we used above is one of two possible constructors.  The other constructor uses the `IEntityDefinition<TId, TItem>` interface which we'll discuss in the next section.  For now, we're choosing this constructor for simplicity.

- The first parameter is a selector function; it tells the node how to get the id of a `Category` object.  
- The second parameter is the root `Category` object.

So far, we have the desired root type.  Now let's build the rest of the tree:

```
root.Build(dataRoot, dataNode => new Category(dataNode.Id, dataNode.Name);
```







