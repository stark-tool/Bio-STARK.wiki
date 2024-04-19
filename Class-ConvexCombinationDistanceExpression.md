This class implementing [DistanceExpression](https://github.com/stark-tool/Bio-STARK/wiki/Interface-DistanceExpression) models a distance expression that evaluates the convex combination of a set of distance expressions.

The class has two private final variables:
* **weights**, which is an array of probability weights.
* **expressions**, which is an array of distance expressions.

Method **compute** calls **compute** on all distance expressions in **expressions** and returns their summation, weighted according to the probability weights in **weights**.

Method **evalCI** calls **evalCI** on all distance expressions in **expressions** and returns their summation, weighted according to the probability weights in **weights**, component by component.
