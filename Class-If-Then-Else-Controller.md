This class implements interface [Controller](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Controller). The class has three private final instance variables:
* **guard**, which is a random predicate that is applied to the data state.
* **thenController**, which is the controller that runs if **guard** evaluates to true.
* **elseController**, which is the controller that runs if **guard** evaluates to false.

Method **next** evaluates **guard** and calls either method **next** of **thenController**, if **guard** returns true, or method **next** of **elseController**, otherwise.