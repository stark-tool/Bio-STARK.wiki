This record implementing interface [Perturbation](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Perturbation) models perturbations that affect the behaviour of a system by corrupting the data state of the system configuration that will be reached from the current one after a given number of computation steps that depends on a countdown. After the data state's corruption, atomic perturbations terminate.



The record has two variables:
* **afterSteps**, which models the countdown and simply consists in the number of time steps to wait before applying the effects of the perturbation.
* **perturbationFunction**, which models the effects of the perturbation as a random function over data states (i.e. a [DataStateFunction](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Data-State-Function)).

The three non-default methods of the interface are implemented as follows:
* **isDone** returns false.
* **effect** returns either **perturbationFunction**, if the countdown has expired, or [optional.empty( )](https://docs.oracle.com/javase/8/docs/api/java/util/Optional.html#empty--), otherwise.
* **next** returns either an harmless perturbation (i.e. a [NonePerturbation](https://github.com/quasylab/jspear/wiki/Class-NonePerturbation/)), if the timeout has expired, or an atomic perturbation having the same effect of this and the decremented timeout.
