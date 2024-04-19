This class implements interface [RobustnessFormulaVisitor<Boolean>](https://github.com/quasylab/jspear/wiki/Interface-RobustnessFormulaVisitor).

This class has the following variables:
* **rg**, a random generator that will be used by the bootstrap method.
* **m**, which gives the number of repetitions of the bootstrap method that are used to determine the confidence interval.
* **z**, which gives the quantile of the normal distribution encoding the desired coverage probability.

The class offers methods that allows for deriving interpretations for RobTL formulae.

The method **eval** is the only one that is available when the structure of the formula is not known.
The method applies to any RobTL formula (i.e. a [RobustnessFormula](https://github.com/quasylab/jspear/wiki/Interface-RobustnessFormula)) and simply calls method **eval** of that formula on this, where
the method **eval** of the formula calls one the methods described below in order to obtain the interpretation.


For each operator over formulae (namely for each class implementing [RobustnessFormula](https://github.com/quasylab/jspear/wiki/Interface-RobustnessFormula)), this class offers a method that can be applied to a formula having that operator as outermost one and returns an interpretation over [TruthValues](https://github.com/quasylab/jspear/wiki/Class-TruthValues) for that formula, where we remind that an interpretation (an element in [RobustnessFunction](https://github.com/quasylab/jspear/wiki/Interface-RobustnessFunction)) is a mapping from a triple consisting of an evolution sequence (i.e. an [EvolutionSequence](https://github.com/quasylab/jspear/wiki/Class-EvolutionSequence/)), a computation step and a size for perturbed sample sets ([SampleSet](https://github.com/quasylab/jspear/wiki/Interface-SampleSet/)\<[PerturbedSystem](https://github.com/quasylab/jspear/wiki/Class-PerturbedSequence/)\>), to a truth value in [TruthValues](https://github.com/quasylab/jspear/wiki/Class-TruthValues).
The methods are the following:




* **evalTrue**, which takes a RobTL formula true (a [TrueRobustnessFormula](https://github.com/quasylab/jspear/wiki/Class-TrueRobustnessFormula)) and returns a function  mapping all triples to [TruthValues.TRUE](https://github.com/quasylab/jspear/wiki/Class-TruthValues).

* **evalFalse**, which takes a RobTL formula false (a [FalseRobustnessFormula](https://github.com/quasylab/jspear/wiki/Class-FalseRobustnessFormula)) and returns a function mapping all triples to [TruthValues.FALSE](https://github.com/quasylab/jspear/wiki/Class-TruthValues).

* **evalAtomic**, which takes an atomic RobTL formula (an [AtomicRobustnessFormula](https://github.com/quasylab/jspear/wiki/Class-AtomicRobustnessFormula)) and returns a function that takes a triple of the form described above and works as follows: 1) the [perturbation](https://github.com/quasylab/jspear/wiki/Interface-Perturbation) in the atomic formula is applied to all [system configurations](https://github.com/quasylab/jspear/wiki/Interface-SystemState) in the [evolution sequence](https://github.com/quasylab/jspear/wiki/Class-EvolutionSequence) in the triple generated at the computation step in the triple; 2) a distance between the [evolution sequence](https://github.com/quasylab/jspear/wiki/Class-EvolutionSequence) in the triple and the obtained [perturbed evolution sequence](https://github.com/quasylab/jspear/wiki/Class-PerturbedEvolutionSequence) is computed according to the [distance expression](https://github.com/quasylab/jspear/wiki/Interface-DistanceExpression) in the formula, together with the related confidence interval; 3) if the threshold in the formula is in the confidence interval, then [TruthValues.UNKNOWN](https://github.com/quasylab/jspear/wiki/Class-TruthValues) is returned, otherwise the relational operator in the formula is applied to the obtained distance and either the obtained result is true, which implies that the method returns [TruthValues.TRUE](https://github.com/quasylab/jspear/wiki/Class-TruthValues), or the result is false, which implies that the method returns [TruthValues.FALSE](https://github.com/quasylab/jspear/wiki/Class-TruthValues).

* **evalNegation**, which takes a formula consisting of the negation of an argument formula (a [NegationRobustnessFormula](https://github.com/quasylab/jspear/wiki/Class-NegationRobustnessFormula)), obtains the interpretation of the argument formula through method **eval**, and returns a function mapping a triple of the form described above to the result obtained by applying the negation operator [TruthValues.neg](https://github.com/quasylab/jspear/wiki/Class-TruthValues) to the interpretation of the argument formula to that triple.

* **evalConjunction**, which takes a formula consisting of the conjuntion of two argument formulae (a [ConjunctionRobustnessFormula](https://github.com/quasylab/jspear/wiki/Class-ConjunctionRobustnessFormula)), obtains the interpretations of the argument formulae through method **eval**, and returns a function mapping a triple of the form described above to the result obtained by applying the conjunction operator [TruthValues.and](https://github.com/quasylab/jspear/wiki/Class-TruthValues) to the results obtained by applying the interpretations of the argument formulae to that triple.

* **evalDisjunction**, which takes a formula consisting of the disjuntion of two argument formulae (a [DisjunctionRobustnessFormula](https://github.com/quasylab/jspear/wiki/Class-DisjunctionRobustnessFormula)) and is similar to **evalConjunction**.

* **evalImplication**, which takes a formula consisting of the implication of two argument formulae (an [ImplicationRobustnessFormula](https://github.com/stark-tool/Bio-STARK/wiki/Class-ImplicationRobustnessFormula)) and is similar to **evalConjunction**.

* **evalAlways**, which takes a formula consisting of the application of the always temporal operator on an argument formula (an [AlwaysRobustnessFormula](https://github.com/stark-tool/Bio-STARK/wiki/Class-AlwaysRobustnessFormula)), obtains the interpretation of the argument formula through method **eval**, and returns a function mapping a triple of the form described above to the conjunction realised by [TruthValues.and](https://github.com/stark-tool/Bio-STARK/wiki/Class-TruthValues) of the results obtained by applying the interpretation of the argument formula to all the triples that are obtained by replacing the step element of the original triple with the same step delayed by a number of steps corresponding to an element of the interval. 

* **evalEventually**, which takes a formula consisting of the application of the eventually temporal operator on an argument formula (an [EventuallyRobustnessFormula](https://github.com/stark-tool/Bio-STARK/wiki/Class-EventuallyRobustnessFormula)), and is similar to **evalAlways**.

* **evalUntil**, which takes a formula consisting of the application of the until temporal operator on two argument formulae (an [UntilRobustnessFormula](https://github.com/stark-tool/Bio-STARK/wiki/Class-UntilRobustnessFormula)), and is similar to **evalUntil**.
