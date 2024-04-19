This functional interface specifies controllers.

The abstract method of the interface is method **next**, which specifies the action that a controller has to perform in a single computation step: reading the data state for deriving an effect (i.e. an [EffectStep](https://github.com/stark-tool/Bio-STARK/wiki/Record-Effect-Step)), which consists of both the list of updates (list of [DataStateUpdate](https://github.com/stark-tool/Bio-STARK/wiki/Class-Data-State-Update)) to be applied on that data state and the controller that will run at next step. 

Notably the classes implementing the interface will realise this method inductively with respect to the structure of controllers.

The interface has also several static methods, allowing for constructing controllers of a proper kind.