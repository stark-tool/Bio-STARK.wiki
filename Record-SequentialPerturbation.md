This record implementing interface [Perturbation](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Perturbation) model the sequential composition of two perturbations.


The record has two instance variables:
* **first**, which is the first perturbation that is applied.
* **second**, which is the perturbation that will be applied after the termination of the first.

The three non-default methods of the interface are implemented as follows:
* **isDone** returns true if and only if both perturbations have terminated.
* **effect** returns either the effect of the first perturbation, if it has not yet terminated, or the effects of the second one, otherwise.
* **next** returns either the perturbation that follows the first composed in sequel with the second, if the first has not yet terminated, or perturbation that follows the second, otherwise.
