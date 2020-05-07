# Queueable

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

1. A sub queue consisting a local tree elements.

![queue](https://github.com/vitalispopoff/calculator/blob/master/src/docs/UML/reorderScheme/static/_01_queue.png)

2. The subqueue head is reattached to the 1st queuer's follower.

![queue](https://github.com/vitalispopoff/calculator/blob/master/src/docs/UML/reorderScheme/static/_02_queue.png)

3. The follower attaches its left(branch) to the 1st queuer.

![queue](https://github.com/vitalispopoff/calculator/blob/master/src/docs/UML/reorderScheme/static/_03_queue.png)

4. The follower attaches its rite(branch) to the last queuer (i.e. follower's follower)

![queue](https://github.com/vitalispopoff/calculator/blob/master/src/docs/UML/reorderScheme/static/_04_queue.png)

5. The subqueue tail is reattached from the last queuer to the follower (i.e. 2nd queuer)

![queue](https://github.com/vitalispopoff/calculator/blob/master/src/docs/UML/reorderScheme/static/_05_queue.png)

6. The follower's root is disconnected from the last queuer.

![queue](https://github.com/vitalispopoff/calculator/blob/master/src/docs/UML/reorderScheme/static/_06_queue.png)

7. The last queuer connects with the root to the follower. 

![queue](https://github.com/vitalispopoff/calculator/blob/master/src/docs/UML/reorderScheme/static/_07_queue.png)
