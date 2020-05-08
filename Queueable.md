As the equation is being written down by a user, its basic elements are translated into objects and organized in a structured manner.

The interface represents both: the objects, and the structure that contains them.

## Node

The class implementing the interface contains a static anchor supposed to operate as a memory queue.

The queue itself is based on a unidirectional linked list referencing towards its tail. 
The object, when representing the queue uses the left and rite fields as a head and tail respectively, and while functioning as a queuer it uses the root field for a reference to the queue follower.

Upon solving the equation the queue is collapsed, as its queuers order ar reorganized into a (binary) tree.
The solution is processed at a local tree levels at the time of their construction, so the solving algorithm could be based on a recursion.
The solved queue consists of a single object carring a double val.

### Reconfiguration to a tree.

The main assumtion of the algorithm  is to extract and recompose the necessary elements of the queue using a single point of reference.

[Reconfiguration to a binary tree](https://github.com/vitalispopoff/calculator/wiki/Reconfiguration-to-the-binary-tree)