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

The main assumtion of the algorithm  is to extract and recompose the necessary elements of the queue using a single point of reference.

The equation contains a series of differently prioritized three element operations, which are expressed in roughly the same way : `operand1` `operator` `operand2`.
As the scheme remains unchanged, and the algorithm basic iteration results in a strictly shaped binary tree, the `operator` becomes a natural born reference point, especially that it's priority is vital to the succession of the queue conversion in general.

The the point of reference (an operator of a proper priority) it - together with its neighborhood - is considered a subqueue constisting of 3 consecutive actual queuers 

* que1
* que2
* que3

connected with the "local head" : que1's successor, and the "local tail" which is a que3's follower.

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

The process even tho quite nice, is faulty, and needs further redesign, e.g.: `1 + 2 * 3 / 4`.


The first local tree to reconstruct is `2 * 3`, and this will result in  `1 + 6 / 4`.
The next local tree would be then `6 / 4`.
By definition however `6` is not connected to the `+`, so the procedure step #3 - pointless,  step #2 is impossible assuming that process is based on que2 as a sole reference point.

The not-so-nice solution would be a `private cache` keeping a reference to a previous `operator`:
1. once the queuer is recognized as an `operator':
2. if it's prioritized it's converted, and the cache is used as a `localHead`
3. if it is not prioritized or has been just converted, it's saved to the `cache`, and the search continues.

