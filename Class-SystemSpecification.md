This class providing the methods necessary to carry out the analysis on a given system specification has the following variables:

* **system**, which is the starting configuration (i.e., a [ControlledSystem](https://github.com/stark-tool/Bio-STARK/wiki/Class-ControlledSystem)) of the system under analysis.

* **penalties**, which is a set of expressions (i.e., a [DataStateExpression](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Data-State-Expression)) over data states that can be used to assign a score to the data state of a configuration.

* **expressions**, which is a set of distance expressions (i.e., a [DistanceExpression](https://github.com/stark-tool/Bio-STARK/wiki/Interface-DistanceExpression)) that evaluate over pairs of evolution sequences and can be used to quantify a difference over the two sequences in the pair.

* **perturbations**, which is a set of perturbations (i.e., a [Perturbation](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Perturbation))  that can be used to perturb the evolution of systems.

* **formulas**, which is a set of RobTL formulae (i.e., a [RobustnessFormula](https://github.com/stark-tool/Bio-STARK/wiki/Interface-RobustnessFormula)) that can be used to express property of robustness of systems.

* **sequence**, which is the evolution sequence (i.e., a [EvolutionSequence](https://github.com/stark-tool/Bio-STARK/wiki/Class-EvolutionSequence)) that will be used to simulate the behaviour of **system**.

* **m**, which gives the number of repetition of bootstrap method that will be done whenever that method will be used. 

* **z**, the quantile of the standard normal distribution corresponding to the desired coverage probability.

* **size**, which is the cardinality of the sample sets of configurations (modelled as [SampleSet](https://github.com/stark-tool/Bio-STARK/wiki/Class-SampleSet)\<[SystemState](https://github.com/stark-tool/Bio-STARK/wiki/Interface-SystemState)\>) in the evolution sequences.

* **rg**, which is a random generator (i.e., [RandomGenerator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/random/RandomGenerator.html)) that is exploited to model the uncertainty in the evolution of systems.
     
The class offers set and get methods for **size**, **z** and **m**:

* Method **setSize** allows for modifying the value of **size**.

* Method **getSize** allows for getting the value of **size**.

* Method **setZ** allows for modifying the value of **z**.

* Method **getZ** allows for getting the value of **z**.

* Method **setN** allows for modifying the value of **m**.

* Method **getM** allows for getting the value of **m**.

The following methods can be used to get a penalty function / distance expression / perturbation / RobTL formula with a given name or to obtain the names of all penalty functions / distance expressions / perturbations / RobTL formulas: 

* Method **getPenalty** returns the penalty in **penalties** having a given name.

* Method **getPenalties** returns an arrays containing the names of all penalties in **penalties**.

* Method **getDistanceExpression** returns the distance expression in **expressions** having a given name.

* Method **getDistanceExpressions** returns an arrays containing the names of all distance expressions in **expressions**.

* Method **getPerturbation** returns the perturbation in **perturbations** having a given name.

* Method **getPerturbations** returns an arrays containing the names of all perturbations in **perturbations**.

* Method **getFormula** returns the formula in **formulas** having a given name.

* Method **getFormulas** returns an arrays containing the names of all formulae in **formulas**.



Method **sequence** allows us to initialise **sequence** as an evolution sequence with precisely one set of cardinality **size** of system configurations that are copies of **system**.  

Method **getSequence** returns **sequence**. Notice that if **sequence** has not been generated yet, then by exploiting method **sequence** discussed above,  **sequence** is generated before being returned.

The methods allowing for analysing the robustness of **system** are the following: 

* Private method **eval** applies a given interpretations of some RobTL formula over a set of truth values **T** (i.e., a given [RobustnessFunction](https://github.com/stark-tool/Bio-STARK/wiki/Interface-RobustnessFunction)\<**T**\>)) on a triple formed by **sequence**, a given computation step and a given size for perturbed sample sets ([SampleSet](https://github.com/stark-tool/Bio-STARK/wiki/Class-SampleSet)\<[PerturbedSystem](https://github.com/quasylab/jspear/wiki/Class-PerturbedSystem)\>).

* Other two private methods **eval** apply the previous method **eval** at several computation steps and store the results in a given array of truth values. 

* Method **evalBooleanSemantics** obtains the interpretation over Boolean of a formula with a given name and, by exploiting method **eval**, applies it to a triple formed by **sequence**, a given computation step and a given size for perturbed sample sets. 
Notice that, in order to get the interpretation over Boolean of the formula, method **getBooleanEvaluationFunction** of [RobustnessFormula](https://github.com/stark-tool/Bio-STARK/wiki/Interface-RobustnessFormula) is used.

* Other two methods **evalBooleanSemantics** are provided, which differ from the previous one since several computation steps instead of a single one are considered.

* Method **evalThreeValuedSemantics** obtains the interpretation over [TruthValues](https://github.com/stark-tool/Bio-STARK/wiki/Class-TruthValues) of a formula with a given name and, by exploiting method **eval**, applies it to a triple formed by **sequence**, a given computation step and a given size for perturbed sample sets. 
Notice that, in order to get the interpretation over Boolean of the formula, method **getThreeValuedEvaluationFunction** of [RobustnessFormula](https://github.com/stark-tool/Bio-STARK/wiki/Interface-RobustnessFormula) is used.

* Other two methods **evalThreeValuedSemantics** are provided, which differ from the previous one since several computation steps instead of a single one are considered.
