The Calculator is probably the most standard portfolio project You could think of, hence a great example in showing the way the author approaches certain problems. 
This might be a good example especially if - like in this particular case - the whole project is based on an informed choices and decissions rather, than ready-to-go solutions found somewhere in the Internet.

## Methodologies

Even tho this particular project is more about testing the ideas, and learn how not to do things, still it attempts to follow the TDD, and Clean Code principles.

## Architecture

The general scheme divides classes into packages according to their assumed function.

![architecture](https://github.com/vitalispopoff/calculator/blob/master/src/docs/UML/architecture.png)

----------

### `logic`

Package consists of two interfaces.

![package_logic](https://github.com/vitalispopoff/calculator/blob/master/src/docs/UML/logic/static/logic.png)

[`solvable`](https://github.com/vitalispopoff/calculator/wiki/solvable) represents the only method by definition essential for the calculator.

[`parsable`](https://github.com/vitalispopoff/calculator/wiki/parsable)
provides the functionalities necessary to translate a stream of characters into a `double`-formatted value.

----------

### `data`

The package contains the interfaces providing the designed implementation of the calculator.

![package_data](https://github.com/vitalispopoff/calculator/blob/master/src/docs/UML/data/static/data.png)

`Queueable` defines the queue storing the elements of the equation.

`Treeable` declares functionality of binary tree structures.

Both interfaces are implemented by the [`Node`](https://github.com/vitalispopoff/calculator/wiki/Node) class.

----------

### `interaction`

Connects the inner packages with GUI.

![package_interaction](https://github.com/vitalispopoff/calculator/blob/master/src/docs/UML/interaction/static/interaction.png)

the package provides the contexts of actions to the GUI buttons, and initiates the processes of the `data` package.

----------

### [`gui`](https://github.com/vitalispopoff/calculator/wiki/gui)

Pretty self-explanatory package.

![gui scheme](https://github.com/vitalispopoff/calculator/blob/master/src/docs/UML/gui/static/gui.png)