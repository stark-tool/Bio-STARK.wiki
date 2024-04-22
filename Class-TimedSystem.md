This class implementing [SystemState](https://github.com/stark-tool/Bio-STARK/wiki/Interface-SystemState) and modelling system configurations consisting of a _data state_, a _controller_, an _environment_ and an _expression over data states_, has three private final instance variables:

* **controller**, which models the controller, as a [Controller](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Controller).

* **environment**, which models the environment, as a [DataStateFunction](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Data-State-Function).

* **state**, which models the data state, as a [DataState](https://github.com/stark-tool/Bio-STARK/wiki/Class-DataState).

* **generateNextTime**, which models the computation of time of next computation step, as a [DataStateExpression](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Data-State-Expression)

Method **getDataState** returns the data state.

Method **setDataState** returns a new configuration with the same controller and environment of the current one and a new data state.

Method **sampleNext** realises the computation between two time points. Iteratively, the time of the next computation step is computed by
means of **generateNextTime** and the computation step is realised by means of **sampleNextMicro**, until the next time point is reached.

Method **sampleNextMicro** realises one computation step. Firstly, the method realises the task of the controller, by applying the method [next](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Controller) to **controller**, thus obtaining an _effect_ (i.e. an [EffectStep](https://github.com/stark-tool/Bio-STARK/wiki/Record-Effect-Step)) consisting of a list of updates (i.e. a list of [DataStateUpdate](https://github.com/stark-tool/Bio-STARK/wiki/Class-Data-State-Update)) and a new controller.
Then, the method returns a new system configuration, where:
1) the controller is that in the effect,
2) the environment is the current one,
3) the data state is obtained by firstly applying to the current data state the list of updates in the effect and, then, by applying the changes of the environment.
