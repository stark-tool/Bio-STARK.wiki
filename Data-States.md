The package contains the following classes and interfaces:

* Class [DataState](https://github.com/stark-tool/Bio-STARK/wiki/CLass-DataState/) models [_data states_](https://github.com/stark-tool/Bio-STARK/wiki/the-theory-behind-the-tool#modelling-the-data-space), where a data state consists in the _current value_ and the admissible range of values of data and variables modelling time. 
A data state is used as a component of a system configuration (i.e. a [SystemState](https://github.com/stark-tool/Bio-STARK/wiki/Interface-SystemState)).

* Record [DataRange](https://github.com/stark-tool/Bio-STARK/wiki/Record-DataRange/) models _value ranges_, where a value range consists in the _range of values_ that can be assumed by a datum.

* Class [DataStateUpdate](https://github.com/stark-tool/Bio-STARK/wiki/Class-Data-State-Update/) models _updates_ on data states, where an update consists in the assignment of a new value to a datum.

* Enum [RelationOperator](https://github.com/stark-tool/Bio-STARK/wiki/Enum-Relation-Operator/) models classical _ordering relations_ over reals.

* Interface [DataStateFunction](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Data-State-Function/) specifies _random functions_ from data states to data states.

* Interface [DataStateExpression](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Data-State-Expression/) specifies _expressions_ over data states.

* Interface [DataStateRandomExpression](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Data-State-Random-Expression/) specifies _random expressions_ over data states.



