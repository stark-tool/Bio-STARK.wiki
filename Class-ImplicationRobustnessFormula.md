This class implements [RobustnessFormula](https://github.com/stark-tool/Bio-STARK/wiki/Interface-RobustnessFormula/).

The class has the private final variables **leftFormula** and **rightFormula**, which model the two RobTL formulae to which implication operator is applied.

Get methods for both these argument formulae are provided.

Method **eval** returns the interpretation over **T** of the formula (i.e. a [RobustnessFunction\<T\>](https://github.com/stark-tool/Bio-STARK/wiki/Interface-RobustnessFunction)) by calling method **evalImplication** on the given visitor (a [RobustnessFormulaVisitor\<T\>](https://github.com/stark-tool/Bio-STARK/wiki/Interface-RobustnessFormulaVisitor)).
