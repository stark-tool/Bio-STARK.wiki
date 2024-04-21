The package has the following classes and interfaces:

* Functional interface [Controller](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Controller/) specifies controllers. 
Controllers are constructed in a compositional way by using suitable operators, and there is a class implementing the interface for each of those operators.

* Class [ControllerRegistry](https://github.com/stark-tool/Bio-STARK/wiki/Controller-Registry/) model registries of controllers.

* Record [EffectStep](https://github.com/stark-tool/Bio-STARK/wiki/Record-Effect-Step/) models the _effects_ of a computation step performed by a controller, where an effect consists in a _list of updates_ that must be applied on the current data state (i.e. a list of [DataStateUpdate](https://github.com/stark-tool/Bio-STARK/wiki/Class-Data-State-Update)) and the _new controller_ that will run at next step. Effects are computed inductively with respect to the structure of the controller and depend on the current data state.

* Class [NilController](https://github.com/stark-tool/Bio-STARK/wiki/Class-Nil-Controller/) implements a  controller that does not perform anything at any computation step, namely a controller that produces an empty list of updates at each time point.

* Class [ActionController](https://github.com/stark-tool/Bio-STARK/wiki/Class-Action-Controller/) implements a controller consisting of both an _action_, which consists in the reading of the data state and producing a list of updates that are applied on that data state in the present computation step, and a controller, which will run at next time point.  

* Class [AssignmentController](https://github.com/stark-tool/Bio-STARK/wiki/Class-Assignment-Controller/) implements a controller consisting of a list of assignments, that have to be immediately applied to the data state, and a controller that runs at the present computation step on the obtained data state. 

* Class [ExecController](https://github.com/stark-tool/Bio-STARK/wiki/Class-Exec-Controller/) implements a controller consisting of a controller that starts running at present computation step.

* Class [StepController](https://github.com/stark-tool/Bio-STARK/wiki/Class-Step-Controller/) implements a controller consisting of a countdown and a controller that will run after a number of time points determined by the countdown.

* Class [IfThenElseController](https://github.com/stark-tool/Bio-STARK/wiki/Class-If-Then-Else-Controller/) implements a controller consisting of a guard and two controllers, the idea being that by evaluating the guard on the data state, one of those two controllers is selected for running. 

* Class [GenerativeChoiceController](https://github.com/stark-tool/Bio-STARK/wiki/Class-Generative-Choice-Controller/) implements a controller consisting of a probability weight and two controllers, the idea being that one of those two controllers is probabilistic selected for running.

* Class [ParallelController](https://github.com/stark-tool/Bio-STARK/wiki/Class-Parallel-Controller/) implements a controller consisting of two controllers that run synchronously in parallel. 

* Class [ProbabilisticInterleavingController](https://github.com/stark-tool/Bio-STARK/wiki/Class-Probabilistic-Interleaving-Controller/) implements a controller consisting of two controllers that run in probabilistic interleaving. 








