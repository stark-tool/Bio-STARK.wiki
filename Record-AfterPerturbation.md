This record implementing [Perturbation](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Perturbation/) model
the iterations of perturbations that will start after a given number of computation steps that depends on a countdown.

The record has two private final instance variables:
* **steps**, which models the countdown in terms of the number of steps after which the perturbation will start.
* **body**, which is the perturbation that will start when the countdown expires. 

The three non-default methods of the interface are implemented as follows:
* **isDone** returns false.
* **effect** returns [optional.empty( )](https://docs.oracle.com/javase/8/docs/api/java/util/Optional.html#empty--).
* **next** returns either the atomic perturbation with the same body perturbation and with the countdown decremented by 1, if the countdown has not expired, or the body perturbation, otherwise.
