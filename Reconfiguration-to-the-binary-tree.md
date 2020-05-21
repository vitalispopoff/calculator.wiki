[Queueable](https://github.com/vitalispopoff/calculator/wiki/Queueable) : 
[Node](https://github.com/vitalispopoff/calculator/wiki/Queueable#node)
([code](https://github.com/vitalispopoff/calculator/blob/master/src/main/java/data/Node.java))
___

The main assumtion of the algorithm  is to extract and recompose the necessary elements of the queue using a single point of reference.

The equation contains a series of differently prioritized three element operations, which are expressed in roughly the same way : `operand1` `operator` `operand2`.
As the scheme remains unchanged, and the algorithm basic iteration results in a strictly shaped binary tree, the `operator` becomes a natural born reference point, especially that it's priority is vital to the succession of the queue conversion in general.

The the point of reference (an operator of a proper priority) it - together with its neighborhood - is considered a subqueue constisting of 3 consecutive actual queuers 

* Q1
* Q2
* Q3

connected with a local head `Q0` : que1's successor, and a local tail `QN` which is a que3's follower.

![starters](https://github.com/vitalispopoff/calculator/blob/master/src/docs/UML/convertToLocalTree/static/00.png)

In the convertToLocalTree process are involved all 5 queuers.

![1. behead!](https://github.com/vitalispopoff/calculator/blob/master/src/docs/UML/convertToLocalTree/static/01.png)

1. The `localHead` is reconnected from the `Q1` to the `Q2`.

![2. behead](https://github.com/vitalispopoff/calculator/blob/master/src/docs/UML/convertToLocalTree/static/02.png)

2. Similarly: the `localTail` is reconnected from the `Q3` to the `Q2`.

![3. behead i say!](https://github.com/vitalispopoff/calculator/blob/master/src/docs/UML/convertToLocalTree/static/03.png)

3. The `Q2.rite` is connected to the `Q3`.

![leave him be!](https://github.com/vitalispopoff/calculator/blob/master/src/docs/UML/convertToLocalTree/static/04.png)

4. The `Q2.next` is reconnected from the `Q3` to the `localTail`.

![Freedom!1](https://github.com/vitalispopoff/calculator/blob/master/src/docs/UML/convertToLocalTree/static/05.png)

5. The `Q3.next` is disconnect from the `localTail`.

![Flaaaaaylaaaaaikaneeeeeegooool!](https://github.com/vitalispopoff/calculator/blob/master/src/docs/UML/convertToLocalTree/static/06.png)

6. Similarly The `Q1.prev` is disconnected from the `localHead`.

![almost there](https://github.com/vitalispopoff/calculator/blob/master/src/docs/UML/convertToLocalTree/static/07.png)

7. `Q2.prev` is reconnected from the `Q1` to the `localHead`.

![done.](https://github.com/vitalispopoff/calculator/blob/master/src/docs/UML/convertToLocalTree/static/08.png)

8. Finally the `Q2.left` is reconnected to the `Q1`.

Succession of steps in the algorithm should allow limitation to a single point of reference: the `Q1` as the first element of the queue to be included in the local tree.

The implementation has to keep each new tree structure compliant to the queue. This is important in border cases: the leftmost element was the `queue head` in the first place, similarly when the rightmost element of the tree was originally the `queue tail`.

That's why points 1 and 2, have to take into account fact, that `Q0`doesn't exist which prevents it from connecting to the `Q2`. By analogy the if `QN` ain't there, it cannot be connected with `Q2` either.
These situations call for an update on the queue level : as the `Q1` and `Q3` are removed from the queue, the `queue head` and `queue tail` may need an update to `Q2`. This situation will definitely appear in the very final conversion to the local tree.



<i> As the local root keeps the bidirectionality of the queue the paragraph marked with `*` doesn't apply anymore</i>

> The process even tho quite nice, is faulty, and needs further redesign, e.g.: `1 + 2 * 3 / 4`.
>
> The first local tree to reconstruct is `2 * 3`, and this will result in  `1 + 6 / 4`.
> The next local tree would be then `6 / 4`.
> By definition however `6` is not connected to the `+`, so under the preliminary assumption the procedure step #1 is impossible, as there's no reference leading from the `que2` to the `localHead`.
>
> The not-so-nice solution would be a `private cache` keeping a reference to a previous `operator`:
> 1. once the queuer is recognized as an `operator':
> 2. if it's prioritized it gets converted, and the cache is used as a `localHead`
> 3. if it is not prioritized it gets saved to the `cache`, and the search continues.

