This interface specifying functions from data states (i.e. [DataState](https://github.com/stark-tool/Bio-STARK/wiki/Class-DataState)) to data states 
has two methods:

* **apply**, which applies the function to a given random generator and a given data state, thus returning a new data state.

* **compose**, which returns the function obtained by composing a given function with the current one.
