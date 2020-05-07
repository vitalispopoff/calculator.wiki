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

A tree is analyzed as local subqueues constisting of 3 consecutive queuers connected with the "local head" : 1st's successor, and the "local tail" which is a 3rd's follower.

In the convertToLocalTree process are involved all 5 queuers.

![starters](https://github.com/vitalispopoff/calculator/blob/master/src/docs/UML/reorderScheme/static/_00_queue.png)

1. The `localHead` is reconnected from the `que1` to the `que2`.

![1. behead!](https://github.com/vitalispopoff/calculator/blob/master/src/docs/UML/reorderScheme/static/_01_queue.png)

2. The `localTail` is reconnected from the `que3` to the `que2`.

![2. behead](https://github.com/vitalispopoff/calculator/blob/master/src/docs/UML/reorderScheme/static/_02_queue.png)

3. The `que2.rite` is connected to the `que3`.

![3. behead i say!](https://github.com/vitalispopoff/calculator/blob/master/src/docs/UML/reorderScheme/static/_03_queue.png)

4. the `que2.root` is reconnected from the `que3` to the `localTail`.

![leave him be!](https://github.com/vitalispopoff/calculator/blob/master/src/docs/UML/reorderScheme/static/_04_queue.png)

5-6. The `que3.root` is reconnected from the `localTail` to the `que2`.
The step is divided in two to prevent the confusion in graphics...

The `que3.root` is disconnected from the `localTail'...

![free to go](https://github.com/vitalispopoff/calculator/blob/master/src/docs/UML/reorderScheme/static/_05_queue.png)

... and reconnected to the `que2'.

![catch me if you can](https://github.com/vitalispopoff/calculator/blob/master/src/docs/UML/reorderScheme/static/_06_queue.png)

7. The `que3.root` is disconnected from the `localTail`

![off we go!](https://github.com/vitalispopoff/calculator/blob/master/src/docs/UML/reorderScheme/static/_07_queue.png)

8. The `que2.root` is disconnected from the `que3`.

![hang in there!](https://github.com/vitalispopoff/calculator/blob/master/src/docs/UML/reorderScheme/static/_08_queue.png)


9. the `que3.root` is connected to the `que2`.

![...](https://github.com/vitalispopoff/calculator/blob/master/src/docs/UML/reorderScheme/static/_09_queue.png)

The process even tho quite nice, is faulty, and needs further redesign, e.g.: `1 + 2 * 3 / 4`.

The first local tree to reconstruct is `2 * 3`, and this will result in  `1 + 6 / 4`.
The next local tree would be then `6 / 4`.
By definition however `6` is not connected to the `+`, so the procedure step #3 - pointless,  step #2 is impossible assuming that process is based on que2 as a sole reference point.