The concept of an *alias* as it pertains to a tree node is strongly related to the notion of the core entity's *name*.  Compared to the entity's actual id which should be *globally* unique to the entity tree, the entity's alias would be a property or set of properties that could identify it uniquely among its *siblings* in the tree.  This is motivated by, among other things, a fairly common requirement that a node's *name path* is unique.  

For example:

Suppose there are two nodes that have the same name but are *not* siblings.  Their *name paths* may look something like this:

Catalog / Sporting Goods / Fishing Gear / **Boots**

Catalog / Apparel / Woman's / Footwear / **Boots**

