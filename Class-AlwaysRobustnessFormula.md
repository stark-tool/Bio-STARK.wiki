This class implements [RobustnessFormula](https://github.com/stark-tool/Bio-STARK/wiki/InterfaceRobustnessFormula/).

The class has three private final variables:
* **formula**, which models the argument RobTL formula that must be satisfied in all instants of the interval.  
* **from**, which models the left bound of the interval. 
* **to**, which models the right bound of the interval. 

Get methods for the argument formula and the bounds of the interval are provided.

Method **eval** returns the interpretation over **T** of the formula (i.e. a [RobustnessFunction\<T\>](https://github.com/stark-tool/Bio-STARK/wiki/Interface-RobustnessFunction)) by calling method **evalAlways** on the given visitor (a [RobustnessFormulaVisitor\<T\>](https://github.com/stark-tool/Bio-STARK/wiki/Interface-RobustnessFormulaVisitor)).
