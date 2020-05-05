package [calculation](https://github.com/vitalispopoff/calculator/wiki/Package:-Calculation);


## Nodeable

The interface represents a single node in the equation tree i.e. roots and branches.

### Node
 abstract class to enable a unified declaration for the elements of an equation sentence, and constrain initialization in accordance to their respective types:

* operands (numbers),
* arithmetic operations,
* brackets.

At the same time Node is thought as a single element of an equation tree, therefore it needs an apropriate features, both object- , and class-level.

### mainRoot

### localRoot

### branchLeft, branchRite

### value

