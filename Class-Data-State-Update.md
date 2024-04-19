This class implementing updates on data states has two private instance variables: 

* **index**, which identifies the datum to be updated as its position in the array in [DataState](https://github.com/stark-tool/Bio-STARK/wiki/CLass-DataState/) hosting data values. 

* **value**, which is the value to be assigned to that datum.

Besides constructors and get methods, the class offers the static method **set**, which takes an index and a value and returns a random function mapping a data state to a list of updates consisting of a single update, built with the given index and the given value. 
 