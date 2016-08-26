[< Entity Aliases](https://github.com/davidwest/TreeCollections/wiki/Entity-Aliases)

### Detection Options 

Recall from the section [Creating Your First Entity Tree](https://github.com/davidwest/TreeCollections/wiki/Creating-Your-First-Entity-Tree) how we created the root node:

```
var root = new ReadOnlyEntityTreeNode<int, Category>(c => c.CategoryId, rootItem);
```

In this constructor (and all subsequent node constructors we'll discuss) there's a third, optional parameter that we haven't discussed until now.  It's an `enum` of type `ErrorCheckOptions`, and it lets us define what errors will be detected as the tree is being built (and for mutable trees, when it is being modified). 

`ErrorCheckOptions` elements are flags and can be combined to form a complex specification. The flags are as follows:

- `None` : No error checking
- `CyclicIdDuplicates` : detect cycles based on entity id
- `SiblingIdDuplicates` : detect duplicate sibling ids
- `SiblingAliasDuplicates` : detect duplicate sibling alias
- `TreeScopeDuplicates` : detect duplicate ids across entire tree

Example:

```
var option = ErrorCheckOptions.SiblingAliasDuplicates | ErrorCheckOptions.CyclicIdDuplicates;
```

The default is...TO BE CONTINUED
 
### Assessing Errors

IN PROGRESS