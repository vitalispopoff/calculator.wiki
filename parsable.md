For an equation two types of data are essential. While one of them, the arithmetic operations, is pretty straightforward, the other, the numbers, need an additional effort before it can be operational.

The interface is supposed to deliver all the necessary tools to cover the issue.

## Parser

The class implementing the interface contains two static fields
* a boolean indicator for the `∓` sign,
* a string for the actual characters to build the number from.

As a chosen number format is double the test for the string is required to prevent the convertion issues, e.g. `1.2.220054'. The test is solely based on the NumberFormatException coupled with a Double.parseDouble("string").

No hardware calculator GUI behaviour simulation is taken into account at this stage, for instance `.` being equal to `0.0`.



