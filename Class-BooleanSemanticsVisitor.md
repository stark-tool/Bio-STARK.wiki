This class implements interface [RobustnessFormulaVisitor<Boolean>](https://github.com/stark-tool/Bio-STARK/wiki/Interface-RobustnessFormulaVisitor).

This class has a variable **parallel**, which determines whether the interpretations over time intervals of formulae that are argument of temporal operators will be performed in parallel.

The class offers methods that allows for deriving interpretations for formulae.

The method **eval** is the only one that is available when the structure of the formula is not known.
The method applies to any RobTL formula (i.e. a [RobustnessFormula](https://github.com/stark-tool/Bio-STARK/wiki/Interface-RobustnessFormula)) and simply calls method **eval** of that formula on this, where
the method **eval** of the formula calls one the methods described below in order to obtain the interpretation.


For each operator over formulae (namely for each class implementing [RobustnessFormula](https://github.com/quasylab/jspear/wiki/Interface-RobustnessFormula)), this class offers a method that can be applied to a formula having that operator as outermost one and returns an interpretation over boolean values for that formula, where we remind that an interpretation (an element in [RobustnessFunction](https://github.com/stark-tool/Bio-STARK/wiki/Interface-RobustnessFunction)) is a mapping from a triple consisting of an evolution sequence (i.e. an [EvolutionSequence](https://github.com/stark-tool/Bio-STARK/wiki/Class-EvolutionSequence/)), a computation step and a size for perturbed sample sets ([SampleSet](https://github.com/stark-tool/Bio-STARK/wiki/Class-SampleSet)\<[PerturbedSystem](https://github.com/stark-tool/Bio-STARK/wiki/Class-PerturbedSystem)\>), to a truth value in **Boolean**. 
The methods are the following:




* **evalTrue**, which takes a RobTL formula true (a [TrueRobustnessFormula](https://github.com/stark-tool/Bio-STARK/wiki/Class-TrueRobustnessFormula)) and returns a function  mapping all triples to true.

* **evalFalse**, which takes a RobTL formula false (a [FalseRobustnessFormula](https://github.com/stark-tool/Bio-STARK/wiki/Class-FalseRobustnessFormula)) and returns a function mapping all triples to false.

* **evalAtomic**, which takes an atomic RobTL formula (an [AtomicRobustnessFormula](https://github.com/stark-tool/Bio-STARK/wiki/Class-AtomicRobustnessFormula)) and returns a function that takes a triple of the form described above and works as follows: 1) the [perturbation](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Perturbation) in the atomic formula is applied to all [system configurations](https://github.com/qstark-tool/Bio-STARK/wiki/Interface-SystemState) in the [evolution sequence](https://github.com/stark-tool/Bio-STARK/wiki/Class-EvolutionSequence) in the triple generated at the computation step in the triple; 2) a distance between the [evolution sequence](https://github.com/stark-tool/Bio-STARK/wiki/Class-EvolutionSequence) in the triple and the obtained [perturbed evolution sequence](https://github.com/stark-tool/Bio-STARK/wiki/Class-PerturbedEvolutionSequence) is computed according to the [distance expression](https://github.com/stark-tool/Bio-STARK/wiki/Interface-DistanceExpression) in the formula; 3) the relational operator in the formula is applied to the obtained distance and the threshold in the formula, and the obtained result is returned.

* **evalNegation**, which takes a formula consisting of the negation of an argument formula (a [NegationRobustnessFormula](https://github.com/stark-tool/Bio-STARK/wiki/Class-NegationRobustnessFormula)), obtains the interpretation of the argument formula through method **eval**, and returns a function mapping a triple of the form described above to the negation of the result obtained by applying the interpretation of the argument formula to that triple.

* **evalConjunction**, which takes a formula consisting of the conjuntion of two argument formulae (a [ConjunctionRobustnessFormula](https://github.com/stark-tool/Bio-STARK/wiki/Class-ConjunctionRobustnessFormula)), obtains the interpretations of the argument formulae through method **eval**, and returns a function mapping a triple of the form described above to the conjunction of the results obtained by applying the interpretations of the argument formulae to that triple.

* **evalDisjunction**, which takes a formula consisting of the disjuntion of two argument formulae (a [DisjunctionRobustnessFormula](https://github.com/stark-tool/Bio-STARK/wiki/Class-DisjunctionRobustnessFormula)) and is similar to **evalConjunction**.

* **evalImplication**, which takes a formula consisting of the implication of two argument formulae (an [ImplicationRobustnessFormula](https://github.com/stark-tool/Bio-STARK/wiki/Class-ImplicationRobustnessFormula)) and is similar to **evalConjunction**.

* **evalAlways**, which takes a formula consisting of the application of the always temporal operator on an argument formula (an [AlwaysRobustnessFormula](https://github.com/stark-tool/Bio-STARK/wiki/Class-AlwaysRobustnessFormula)), obtains the interpretation of the argument formula through method **eval**, and returns a function mapping a triple of the form described above to the conjunction of the results obtained by applying the interpretation of the argument formula to all the triples that are obtained by replacing the step element of the original triple with the same step delayed by a number of steps corresponding to an element of the interval. The interpretation of the argument formula to all the obtained triples is applied either in parallel, or sequentially, depending on the value of the variable **parallel**. 

* **evalEventually**, which takes a formula consisting of the application of the eventually temporal operator on an argument formula (an [EventuallyRobustnessFormula](https://github.com/stark-tool/Bio-STARK/wiki/Class-EventuallyRobustnessFormula)), and is similar to **evalAlways**.

* **evalUntil**, which takes a formula consisting of the application of the until temporal operator on two argument formulae (an [UntilRobustnessFormula](https://github.com/stark-tool/Bio-STARK/wiki/Class-UntilRobustnessFormula)), and is similar to **evalUntil**.
