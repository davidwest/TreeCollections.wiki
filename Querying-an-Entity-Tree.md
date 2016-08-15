### Find a Single Node By Id

If we want to get a single node with a known entity id, use the indexer operator like this:
```
var mathNode = root[19];    
```

Here, we're starting from the root and searching for the first (and ostensibly only) node whose entity id == 19.

Note two things:
1) There is an Id property of the tree node that exposes the underlying entity id. Thus: 
`mathNode.Item.CategoryId == mathNode.Id`
2) 