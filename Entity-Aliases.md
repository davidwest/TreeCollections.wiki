### The Concept ###
The concept of an *alias* as it pertains to a tree node is strongly related to the notion of the core entity's *name*.  Compared to an entity's actual id which should be *globally* unique to the entity tree, an entity's alias would be a property or set of properties that could distinguish it among its *siblings* in the tree, usually in a human-readable sense.  This is motivated by, among other things, a fairly common requirement that a node's *name path* be unique.  

For example:

Suppose there are two distinct entities (with ids 52 and 111) that have the same name but are *not* siblings in a hierarchy.  Their *name paths* may look something like this:

- Catalog / Sporting Goods / Fishing / **Boots (52)**
- Catalog / Apparel / Women / Footwear / **Boots (111)**

This re-use of names seems reasonable; uniqueness is achieved through the signature of the entire path. Now suppose there are two distinct entities (with ids 206 and 19) that have the same name and *are* siblings in a hierarchy:

- Catalog / Electronics / TVs / **Smart TVs (206)**
- Catalog / Electronics / TVs / **Smart TVs (19)**

Obviously, ambiguity and confusion would ensue. If we hoped to make a natural URL out of these name paths, we could not because they clearly don't appear to be unique resources.  Nor would this kind of duplication be tolerated in a file system.

### Applying This

Getting back to the 'IEntityDefinition<TId, TItem>', the `AliasEqualityComparer` property instructs the host tree how to compare entities on the basis of their *alias*.  If there is a property (or properties) that make up an entity's alias (e.g. `Category.Name`), the entity definition does not need to know those details; it just needs to know how to distinguish between two entities in terms of their alias.

Going back to our example, let's see how we could create an entity definition that assumes `Category.Name` to be the sole property that carries the entity alias and that equality tests of these values should be case insensitive:



>Note that if an entity does not naturally have the concept of an *alias*, all of this is a non-issue; the alias comparer is an optional parameter in the `EntityDefinition` constructor.  In such a case, the `AliasEqualityComparer` property would simply default to the default equality comparer for the type `TItem` (which will be an object reference comparison unless `TItem` overrides the `Equals` method).
