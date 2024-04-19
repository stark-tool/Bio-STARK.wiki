The package contains the following classes and interfaces:

* Interface [Perturbation](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Perturbation) specifies _perturbations_.
Perturbations are constructed in a compositional way by using suitable operators, and there is a class implementing the interface for each of those operators.

* Class [NonePerturbation](https://github.com/stark-tool/Bio-STARK/wiki/Class-NonePerturbation) implements harmless perturbations.

* Record [AtomicPerturbation](https://github.com/stark-tool/Bio-STARK/wiki/Record-AtomicPerturbation) implements perturbations that affect the behaviour of a system by corrupting the data state of the system configuration that will be reached from the current one after a given number of computation steps that depends on a countdown. After the data state's corruption, atomic perturbations terminate. 

* Record [SequentialPerturbation](https://github.com/stark-tool/Bio-STARK/wiki/Record-SequentialPerturbation) implements the sequential composition of two perturbations. More precisely, the second perturbation will be applied after the termination of the first.

* Record [IterativePerturbation](https://github.com/stark-tool/Bio-STARK/wiki/Record-IterativePerturbation) implements the iteration of a given body perturbation for a given number of times. More precisely, a new occurrence of the body perturbation is applied after the termination of the previous occurrence.

* Record [AfterPerturbation](https://github.com/stark-tool/Bio-STARK/wiki/Record-AfterPerturbation) implements the iteration of perturbations that will start after a given number of computation steps that depends on a countdown.

