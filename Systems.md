The classes and interfaces modelling systems and their evolutions are the following:

* Interface [SystemState](https://github.com/stark-tool/Bio-STARK/wiki/Interface-SystemState) specifies [system configurations](https://github.com/stark-tool/Bio-STARK/wiki/the-theory-behind-the-tool#evolution-sequences).

* Class [TimedSystem](https://github.com/stark-tool/Bio-STARK/wiki/Class-TimedSystem) models system configurations consisting of a _data state_ (i.e., a [DataState](https://github.com/stark-tool/Bio-STARK/wiki/Class-DataState)), a _controller_ (i.e., a [Controller](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Controller)), an _environment_ (i.e., a [DataStateFunction](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Data-State-Function)) and a _time evolution_ (i.e., a [DataStateExpression](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Data-State-Expression)). 

* Class [PerturbedSystem](https://github.com/stark-tool/Bio-STARK/wiki/Class-PerturbedSystem) models system configurations (i.e., [SystemState](https://github.com/stark-tool/Bio-STARK/wiki/Interface-SystemState)) affected by a perturbation (i.e., a [Perturbation](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Perturbation)).

* Class [SampleSet](https://github.com/stark-tool/Bio-STARK/wiki/Class-SampleSet)\<T extends [SystemState](https://github.com/stark-tool/Bio-STARK/wiki/Interface-SystemState)\> models sets of system configurations, which are used for representing distributions of system configurations. 


* Class [EvolutionSequence](https://github.com/stark-tool/Bio-STARK/wiki/Class-EvolutionSequence) models sequences of sets of system configurations (i.e., sequences of [SampleSet](https://github.com/stark-tool/Bio-STARK/wiki/Class-SampleSet)\<T extends [SystemState](https://github.com/stark-tool/Bio-STARK/wiki/Interface-SystemState)\>, representing sequences of distributions of system configurations. These sequences are used to model [evolution sequences](https://github.com/stark-tool/Bio-STARK/wiki/the-theory-behind-the-tool#evolution-sequences).


* Class [PerturbedEvolutionSequence](https://github.com/stark-tool/Bio-STARK/wiki/Class-PerturbedEvolutionSequence) models evolution sequences (i.e., [EvolutionSequence](https://github.com/stark-tool/Bio-STARK/wiki/Class-EvolutionSequence)) under the effect of a perturbation (i.e., a [Perturbation](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Perturbation)).

* Interface [SimulationMonitor](https://github.com/stark-tool/Bio-STARK/wiki/Interface-SimulationMonitor) specifies monitors for simulations.

* Class [ConsoleMonitor](https://github.com/stark-tool/Bio-STARK/wiki/Class-ConsoleMonitor) implements [SimulationMonitor](https://github.com/stark-tool/Bio-STARK/wiki/Interface-SimulationMonitor) and allows for monitoring a simulation by having a feedback whenever a new computation step is completed.

* Class [SystemSpecification](https://github.com/stark-tool/Bio-STARK/wiki/Class-SystemSpecification) provides the methods allowing for carrying out the analysis on a given system specification.





