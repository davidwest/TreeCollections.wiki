### The Concept ###
The concept of an *alias* as it pertains to a tree node is strongly related to the notion of the core entity's *name*.  Compared to the entity's actual id which should be *globally* unique to the entity tree, the entity's alias would be a property or set of properties that could identify it uniquely among its *siblings* in the tree.  This is motivated by, among other things, a fairly common requirement that a node's *name path* is unique.  

For example:

Suppose there are two distinct entities (with ids 52 and 111) that have the same name but are *not* siblings in a hierarchy.  Their *name paths* may look something like this:

- Catalog / Sporting Goods / Fishing Gear / **Boots (52) **

- Catalog / Apparel / Women / Footwear / **Boots (111) **

This re-use of names seems reasonable. Now suppose there are two distinct entities (with ids 206 and 19) that have the same name and *are* siblings in a hierarchy:

- Catalog / Electronics / TVs / Smart TVs (206)
- Catalog / Electronics / TVs / Smart TVs (19)

Obviously, ambiguity and confusion would ensue. If we needed to make a URL out of these name paths, we couldn't because they clearly don't appear to be unique resources.  Nor would this duplication be tolerated in a file system.
