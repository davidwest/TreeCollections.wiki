## Overview
The rest of the TreeCollections library focuses on the **EntityTreeNode** class, specifically its 2 variations: **MutableEntityTreeNodeBase** and **ReadOnlyEntityTreeNodeBase**. Before diving into examples, let's look at some of the goals and reasoning behind these classes.

### Mutable and Immutable
The ability to distinguish between read-only trees and those that can be modified was a fundamental design decision. When building applications, it is often desirable to expose information through a query-able structure which does not allow changes. The **ReadOnlyEntityTreeNodeBase** class allows for this immutability.

### Composition Over Inheritance
A tree node *contains* an inner entity object which is exposed through the `Item` property.  This allows the core entity class to be designed independently of the container node class (and thus independent of the TreeCollections library); no inheritance required. This promotes a clean separation of concerns between an entity's core properties/behaviors and its hierarchical aspects.

### Class Extensibility

### Intuitive Querying

### Referential Integrity

### Mapping





