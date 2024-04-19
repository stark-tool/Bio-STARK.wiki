This class implementing interface [RobustnessFormula](https://github.com/stark-tool/Bio-STARK/wiki/Interface-RobustnessFormula/) has four private final variables:
* **perturbation**, which models the perturbation ([Perturbation](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Perturbation)) that is applied to the evolution sequence.
* **relop**, which is the relational operator used to compare di distance between the nominal and the perturbed evolution sequence with respect to the threshold.
* **expr**, which is the distance expression ([DistanceExpression](https://github.com/stark-tool/Bio-STARK/wiki/Interface-DistanceExpression)) that models the distance between the nominal and the perturbed evolution sequences.
* **threshold**, which is a real modelling the threshold.


Method **eval** returns the interpretation over **T** ([RobustnessFunction\<T\>](https://github.com/stark-tool/Bio-STARK/wiki/Interface-RobustnessFunction)) for the atomic formula by calling method **evalAtomic** on the given visitor ([RobustnessFormulaVisitor\<T\>](https://github.com/stark-tool/Bio-STARK/wiki/Interface-RobustnessFormulaVisitor)).
