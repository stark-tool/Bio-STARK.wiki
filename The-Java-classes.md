***
Let us now explore the classes of BIO-STARK.

There are several classes and interfaces allowing for modelling systems and their evolutions. More precisely, these [classes and interfaces](https://github.com/stark-tool/Bio-STARK/wiki/Systems) allow for modelling [system configurations](https://github.com/stark-tool/Bio-STARK/wiki/the-theory-behind-the-tool#evolution-sequences), sets of system configurations representing _distributions_ over system configurations, and sequences of sets of system configurations representing [evolution sequences](https://github.com/stark-tool/Bio-STARK/wiki/the-theory-behind-the-tool#evolution-sequences).

Then, there are several packages that group classes and interfaces modelling specific aspects:

* The package [ds](https://github.com/stark-tool/Bio-STARK/wiki/Data-States) contains all classes and interfaces allowing for modelling [data spaces](https://github.com/stark-tool/Bio-STARK/wiki/the-theory-behind-the-tool#modelling-the-data-space). 
In particular, the module allows for modelling the _data states_, where we recall that a data state is the current state of the data space, the _updates_ on data states, and the _functions_ and the _expressions_ over them.

* The package [controller](https://github.com/stark-tool/Bio-STARK/wiki/Controllers) contains all classes and interfaces that allows for modelling _controllers_, where a controller is an [agent](https://github.com/stark-tool/Bio-STARK/wiki/the-theory-behind-the-tool#modelling-the-agents) that, at each time instant, is able to read the date state and to produce an [effect](https://github.com/stark-tool/Bio-STARK/wiki/the-theory-behind-the-tool#effects-on-the-data-state), which consists in two entities: a list of updates on data state and the controller that will work at next instant of time.

* The package [distance](https://github.com/stark-tool/Bio-STARK/wiki/Distance-expressions) contains all classes and interfaces that allows for modelling [distance expressions](https://github.com/stark-tool/Bio-STARK/wiki/the-theory-behind-the-tool#distances-over-evolution-sequences), where a distance expression allows for quantifying the differences between the evolution of two systems.


* The package [perturbation](https://github.com/stark-tool/Bio-STARK/wiki/Perturbations) contains all classes and interfaces that allows for modelling [perturbations](https://github.com/stark-tool/Bio-STARK/wiki/the-theory-behind-the-tool#perturbations), where a perturbation affects the behaviour of systems by corrupting their data state at proper computation steps. Note that perturbations _evolve_ and _terminate_, namely: 1) at each computation step, a perturbation evolves to another perturbation that, in general, corrupts systems' data state in a different way; 2) after a proper number of computation steps, a perturbation terminates and will be no more able to corrupt systems' data state.


* The package [robtl](https://github.com/stark-tool/Bio-STARK/wiki/RobtTL-formulae) contains all classes and interfaces that allow for modelling [RobTL formulae](https://github.com/stark-tool/Bio-STARK/wiki/the-theory-behind-the-tool#the-robustness-temporal-logic), where a RobTL formula expresses a property of robustness of a system with respect to a given perturbation affecting its behaviour and a proper distance expression that quantifies the behavioural differences between the nominal system and the perturbed one.