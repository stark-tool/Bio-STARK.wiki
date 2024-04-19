This class implements [Controller](https://github.com/stark-tool/Bio-STARK/wiki/Controller/). 
The class has two private final instance variables:
* **steps**, which implements the countdown as a random function from data states to integers.
* **nextController**, which is the controller that starts when the countdown is zero.

Method **next** first applies function **steps** to the current data state. 
If the result is positive, then the method returns an effect (i.e. an [EffectStep](https://github.com/stark-tool/Bio-STARK/wiki/Record-Effect-Step/)) consisting of the empty list of updates (list of [DataStateUpdate](https://github.com/stark-tool/Bio-STARK/wiki/Class-Data-State-Update/)) and a new **StepController** that differs from this since the function **steps** returns the same result returned by function **steps** of this minus one, thus implementing an updated countdown.
Otherwise, the method returns the effect consisting of the empty list of updates and **nextController**.
