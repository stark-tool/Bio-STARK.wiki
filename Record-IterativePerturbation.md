This record implementing interface [Perturbation](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Perturbation) model the iterations of perturbations for a given number of times.

The record has two instance variables:
* **replica**, which gives the number of times the body perturbation must be iterated.
* **body**, which is the perturbation that will be iterated.

The three non-default methods of the interface are implemented as follows:
* **isDone** returns true if and only if the number of remaining iterations is zero.
* **effect** returns either the effect of the body perturbation, if the number of remaining iterations is positive, or [optional.empty( )](https://docs.oracle.com/javase/8/docs/api/java/util/Optional.html#empty--), otherwise.
* **next** returns either the perturbation that follows the body perturbation composed in sequel with the body perturbation, if the number of remaining iterations is positive, or the empty perturbation, otherwise.

