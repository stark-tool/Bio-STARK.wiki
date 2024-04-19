This class implementing [DistanceExpression](https://github.com/stark-tool/Bio-STARK/wiki/Interface-DistanceExpression) models distance expressions that evaluates the maximum of two distance expressions.

The class has two private final variable:
* **leftExpression**, which models a distance expression.
* **rightExpression**, which models a distance expression.

Method **compute** calls **compute** over **leftExpression** and **rightExpression** and returns the maximum of the obtained results.

Method **evalCI** calls **evalCI** over **leftExpression** and **rightExpression** and returns the maximum of the obtained results, component by component.
