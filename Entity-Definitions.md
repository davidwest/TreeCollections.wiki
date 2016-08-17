[< Basic Querying](https://github.com/davidwest/TreeCollections/wiki/Basic-Querying)

If you recall from the section [Creating Your First Entity Tree](#), we constructed the root node as follows:
```
var root = new ReadOnlyEntityTreeNode<int, Category>(c => c.CategoryId, rootItem);
```

The first parameter of the `ReadOnlyEntityTreeNode<TId, TItem>` constructor used here is a function specifying how to access the entity id from the core entity object.  Internally, this constructor is actually creating an object that implements `IEntityDefinition<int, Category>`.

That interface is shown here:

```
public interface IEntityDefinition<TId, in TItem>
{
    TId GetId(TItem value);
    IEqualityComparer<TId> IdEqualityComparer { get; }
    IEqualityComparer<TItem> AliasEqualityComparer { get; } 
}
```

The purpose of this interface is to create a *translation* mechanism for the tree that it is used in.  It provides essential meta information about the core entity pertaining to aspects of its identity - most notably those that deal with the entity id - and is the backbone of the tree's referential integrity capabilities.

>A future version of TreeCollections may allow core entity types to be decorated with custom attributes which could supply this meta info.  However, it was a primary design decision to *not* require core entity objects (or the assembly that contains them) to depend on artifacts of the TreeCollections library. Hence the use of an interface to keep responsibilities well-focused.

When the tree node constructor creates an object of this type, it transforms the provided id access function (in this case `c => c.CategoryId`) into the `GetId(Category item)` method of the entity definition object. 

Naturally, the property `IdEqualityComparer` provides an `IEqualityComparer<TId>` so the host tree knows how to compare entity ids.  In most cases, an entity id will be a primitive type so the default equality comparer of that type will suffice. However, if the id is a string, an explicit comparer may be required; if the id is a `class` or custom `struct` type, an explicit comparer is required.  This is true even if the core entity implements the `Equals` method because internal comparisons during tree operations always use the comparer specified by the `IEntityDefinition<TItem, TId>` object.


