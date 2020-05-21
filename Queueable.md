As the equation is being written down by a user, its basic elements are translated into objects and organized in a structured manner.

The interface represents both: the objects, and the structure that contains them.

## Node

The class implementing the interface contains a static anchor supposed to operate as a memory queue.

The queue itself is based on a <s>unidirectional</s> bidirectional linked list <s>referencing towards its tail</s>. 

The object consists of four referencing fields:

* head / left
* tail / rite
* prev
* next

And when representing the queue uses the left and rite fields as a head and tail respectively. While functioning as a queuer it uses the prev and next fields for a reference to the queue precursor or follower.

Upon solving the equation the queue is collapsed, as its queuers order is reorganized into a (binary) tree.
In this arrangement the objects use left and rite fields to reference to the apropriate branches.
The connection towards the root is considered irrelevant, except for the local root which remains a full-fledged queuer.

The solution is processed at a local tree levels at the time of their construction, so the solving algorithm could be based on a recursion.
The solved queue consists of a single object carring a double val.

### [Reconfiguration to a binary tree](https://github.com/vitalispopoff/calculator/wiki/Reconfiguration-to-the-binary-tree).

The main assumtion of the algorithm  is to extract and recompose the necessary elements of the queue using a single point of reference.

