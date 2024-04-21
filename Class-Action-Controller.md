This class implements [Controller](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Controller). The class has two private final instance variables:
* **action**, which is a random function mapping a data state (i.e a [DataState](https://github.com/stark-tool/Bio-STARK/wiki/Class-DataState)) to a list of updates (i.e. a list of [DataStateUpdate](https://github.com/stark-tool/Bio-STARK/wiki/Class-Data-State-Update)).
* **controller**, which is the controller that will run at next time point.

Method **next** returns an effect (i.e. an [EffectStep](https://github.com/stark-tool/Bio-STARK/wiki/Record-Effect-Step)) consisting of the list of updates obtained by applying the function **action** on the current data state, and **controller**.
