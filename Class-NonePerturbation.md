This class implementing [Perturbation](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Perturbation) and modelling the harmless perturbations, realises the three non-default methods of the interface as follows:
* **isDone** returns true.
* **effect** returns the empty optional random function over data states [optional.empty( )](https://docs.oracle.com/javase/8/docs/api/java/util/Optional.html#empty--).
* **next** returns this.
