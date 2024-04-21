Package **robtl** contains the following interfaces:

* Interface [RobustnessFormula](https://github.com/stark-tool/Bio-STARK/wiki/Interface-RobustnessFormula) specifies _RobTL formulae_. Formulae are built compositionally by means of suitable operators. There is a class implementing this interface for each of those operators. 

* Interface [RobustnessFunction<T>](https://github.com/stark-tool/Bio-STARK/wiki/Interface-RobustnessFunction) is parametric with respect a set **T** of truth values and specifies _interpretations of formulae_, namely mappings from a triple consisting of an evolution sequence (i.e. an [EvolutionSequence](https://github.com/stark-tool/Bio-STARK/wiki/Class-EvolutionSequence/)), a computation step and a size for perturbed sample sets ([SampleSet](https://github.com/stark-tool/Bio-STARK/wiki/Class-SampleSet/)\<[PerturbedSystem](https://github.com/stark-tool/Bio-STARK/wiki/Class-PerturbedSystem)\>), to a truth value in **T**.  

* Interface [RobustnessFormulaVisitor<T>](https://github.com/stark-tool/Bio-STARK/wiki/Interface-RobustnessFormulaVisitor) is parametric with respect a set **T** of truth values and specifies _visitors_, which offer the methods that allow a formula to be equipped with its interpretation over **T**.

Three classes model constant formulae:

* Class [TrueRobustnessFormula](https://github.com/stark-tool/Bio-STARK/wiki/Class-TrueRobustnessFormula) models the formula true.

* Class [FalseRobustnessFormula](https://github.com/stark-tool/Bio-STARK/wiki/Class-FalseRobustnessFormula) models the formula false.

* Class [AtomicRobustnessFormula](https://github.com/stark-tool/Bio-STARK/wiki/Class-AtomicRobustnessFormula) models RobTL atomic formulae. An atomic formula is parametric with respect to: 1) a perturbation (i.e. a [Perturbation](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Perturbation)), which is applied to the nominal evolution sequence (an [EvolutionSequence](https://github.com/stark-tool/Bio-STARK/wiki/Class-EvolutionSequence)) and at the time point on which the formula is evaluated, thus originating a perturbed evolution sequence (a [PerturbedEvolutionSequence](https://github.com/stark-tool/Bio-STARK/wiki/Class-PerturbedEvolutionSequence)); 2) a distance expression (a [DistanceExpression](https://github.com/stark-tool/Bio-STARK/wiki/Interface-DistanceExpression)), which defines a distance between the original and the perturbed evolution sequences; 3) a threshold, which is a real value; and 4) a relational operator that allows for comparing the distance between the two evolution sequences and the threshold.

Four classes model RobTL formulae constructed by using boolean operators:

* Class [NegationRobustnessFormula](https://github.com/stark-tool/Bio-STARK/wiki/Class-NegationRobustnessFormula) models the negation of a RobTL formula:

* Class [ConjunctionRobustnessFormula](https://github.com/stark-tool/Bio-STARK/wiki/Class-ConjunctionRobustnessFormula) models the conjunction of two RobTL formulae.

* Class [DisjunctionRobustnessFormula](https://github.com/stark-tool/Bio-STARK/wiki/Class-DisjunctionRobustnessFormula) models the disjunction of two RobTL formulae.

* Class [ImplicationRobustnessFormula](https://github.com/stark-tool/Bio-STARK/wiki/Class-ImplicationRobustnessFormula) models the implication between two RobTL formulae.

Three classes model RobTL formulae constructed by using temporal operators:

* Class [AlwaysRobustnessFormula](https://github.com/stark-tool/Bio-STARK/wiki/Class-AlwaysRobustnessFormula) models _always_ temporal operator, which specifies that an argument RobTL formula must be satisfied in all instants in a given time points interval.

* Class [EventuallyRobustnessFormula](https://github.com/stark-tool/Bio-STARK/wiki/Class-EventuallyRobustnessFormula) models _eventually_ temporal operator, which specifies that an argument RobTL formula must be satisfied in at least one point in a given time points interval.

* Class [UntilRobustnessFormula](https://github.com/stark-tool/Bio-STARK/wiki/Class-UntilRobustnessFormula) models _until_ temporal operator, which specifies how two arguments RobTL formulae must hold in a given time points interval: the second one must be satisfied in an arbitrary point in the interval, and the first one in all earlier points.

Two classes implementing [RobustnessFormulaVisitor<T>](https://github.com/stark-tool/Bio-STARK/wiki/Interface-RobustnessFormulaVisitor) model visitors over booleans and [TruthValues](https://github.com/stark-tool/Bio-STARK/wiki/Class-TruthValues).

* Class [BooleanSemanticsVisitor](https://github.com/stark-tool/Bio-STARK/wiki/Class-BooleanSemanticsVisitor) offer the methods that allow a formula to be equipped with its interpretation over boolean values.

* Class [ThreeValuedSemanticsVisitor](https://github.com/stark-tool/Bio-STARK/wiki/Class-ThreeValuedSemanticsVisitor) offer the methods that allow a formula to be equipped with its interpretation over [TruthValues](https://github.com/stark-tool/Bio-STARK/wiki/Class-TruthValues).

Finally, class [TruthValues](https://github.com/stark-tool/Bio-STARK/wiki/Class-TruthValues) defines the three values of the three-valued semantics, TRUE, FALSE, and UNKNOWN, and the truth tables of standard Boolean operators for them.
