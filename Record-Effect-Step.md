This record has two variables:
* **effect**, which is the list of updates (i.e. a list of [DataStateUpdate](https://github.com/stark-tool/Bio-STARK/wiki/Class-Data-State-Update)) that are applied on the data state at present computation step. 
* **next**, which is the new controller ([Controller](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Controller)) that will run at next computation step.  
 
This record offers the following public methods:

* **isCompleted**, which returns if the controller of this effect is not null.

* **apply**, which returns a new effect obtained from this by applying on the new controller a given unary operator.

* **parallel**, which returns a new effect obtained as the parallel application of this effect and a given effect.

* **applyBefore**, which returns a new effect obtained from this by concatenating the list of updates with a given list of updates.

* **applyAfter**, which returns either this effect, if it has a controller, namely if the controller is not null, or an effect given as parameter and modified by concatenating to its updates the updates of this, otherwise.
