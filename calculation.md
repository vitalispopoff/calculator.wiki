The package contains interfaces and classes representing single elements of the equation:

* numbers
* arithmetic operations
* brackets

These are in an almost straight relation to the calculator buttons, hence closely connected to them.
List of micro-operations performed by the calculation package objects in response to the button actions:

```
1. dumps parsercache
	calculations: 
		exponent,
		root,
		multiply,
		divide,
		add,
		subtract,
	other:
		bracketIn
		bracketOut
	(...):
		evaluate
2. construct object, wrap and add to mainQueue 
	calculations:
		exponent,
		root,
		multiply,
		divide,
		add,
		subtract,
	other:
		bracketIn
		bracketOut
3. take buttons symbol, and add to parserCache
	other:
		value,
4. switch the isValueNegative state
	other:
		spin,
5. calls convertToTree() on mainQueue
	(...):
		evaluate
6. calls Memory.reset(), reconstructs mainQueue

```
# Structure

![Structure of calculation package](https://github.com/vitalispopoff/calculator/blob/master/src/main/resources/UML/calculation/calculation.png)

## Typical

## [Nodeable](https://github.com/vitalispopoff/calculator/wiki/calculation.Nodeable)




