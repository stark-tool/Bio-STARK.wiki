This interface has the method **eval**, which exploits a given visitor of type **T** (i.e. a [RobustnessFormulaVisitor\<T\>](https://github.com/stark-tool/Bio-STARK/wiki/Interface-RobustnessFormulaVisitor/)) and returns an interpretation over **T** (i.e. a [RobustnessFunction\<T\>](https://github.com/stark-tool/Bio-STARK/wiki/Interface-RobustnessFunction)) for the RobTL formula.

Then, this interface has two static methods:
* **getBooleanEvaluationFunction**, a static method that returns an interpretation over booleans (i.e. a [RobustnessFunction\<Boolean\>](https://github.com/stark-tool/Bio-STARK/wiki/Interface-RobustnessFunction)).
* **getThreeValuedEvaluationFunction**, a static method that returns an interpretation over elements in [TruthValues](https://github.com/stark-tool/Bio-STARK/wiki/Class-TruthValues/) (i.e. a [RobustnessFunction\<ThruthValues\>](https://github.com/stark-tool/Bio-STARK/wiki/Interface-RobustnessFunction)).
