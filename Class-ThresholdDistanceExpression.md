This class implementing [DistanceExpression](https://github.com/stark-tool/Bio-STARK/wiki/Interface-DistanceExpression) model 
distance expressions parametric with respect to a body distance expression, a relational operator over reals and a threshold.

The class has three private final variables:
* **threshold**, which is a real value modelling the threshold.
* **relop**, which is a relational operator over reals.
* **expression**, which is the distance expression whose evaluation has to be compared with the threshold.

Method **compute** calls **compute** on **expression** and returns either 1.0, if the comparison of the obtained result with **threshold** according to **relop** is true, or 0.0, otherwise.

Method **evalCI** calls **evalCI** on **expression** to evaluate the body expression and to compute the related confidence interval. Then, the result of the evaluation of the body expression is compared with the threshold **threshold** by applying operator **relop**.
If the comparison is positive, then the overall result is set to 1.0, otherwise, it is set to 0.0.
If the threshold **threshold** is within the confidence interval of the body expression, then the confidence interval computed by the method is the largest possible one, namely [0.0 , 1.0].
Otherwise it is the one-point interval having as bounds the result of the evaluation. 
