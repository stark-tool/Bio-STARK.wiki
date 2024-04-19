This class implements interface [RobustnessFormula](https://github.com/stark-tool/Bio-STARK/wiki/Interface-RobustnessFormula/).

Method **eval** returns the interpretation over **T** of the formula (i.e. a [RobustnessFunction\<T\>](https://github.com/stark-tool/Bio-STARK/wiki/Interface-RobustnessFunction)) by calling method **evalFalse** on the given visitor (a [RobustnessFormulaVisitor\<T\>](https://github.com/stark-tool/Bio-STARK/wiki/Interface-RobustnessFormulaVisitor)).

