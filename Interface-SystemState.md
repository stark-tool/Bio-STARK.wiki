This interface specifying system configurations has the following methods:

* **getDataState**, which returns the data state (i.e., a [DataState](https://github.com/stark-tool/Bio-STARK/wiki/Class-DataState/)) in the configuration.

* **setDataState**, which returns a new configuration obtained from the current one by replacing the data state with a given one.

* **sampleNext**, which returns one configuration chosen probabilistically among those that can be reached from the current one through one computation step.

Moreover, the interface has the default method **apply**, which returns a new configuration obtained from the current one by applying to the data state a given function from data states to data states (i.e. a [DataStateFunction](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Data-State-Function)).

Finally, the interface has several utility methods that allow for collecting information on the values assumed by the data state along a computation. 