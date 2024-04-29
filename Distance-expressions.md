The package has the following classes and interfaces:

* Interface [DistanceExpression](https://github.com/stark-tool/Bio-STARK/wiki/Interface-DistanceExpression/) specifies _distance expressions_, which allow for defining _distances over evolution sequences parametric with respect to a time point_. Therefore, a distance expression is evaluated on two given evolution sequences and a given time point.
Distance expressions are constructed in a compositional way by means of suitable operators, and there is a class implementing the interface for each of those operators. 

* Class [AtomicDistanceExpression](https://github.com/stark-tool/Bio-STARK/wiki/Class-AtomicDistanceExpression/) implements a distance expression parametric with respect to a _rank function_ (which may be a _penalty function_ in suitable cases) assigning a real number to each system configuration and a _ground distance_ over real numbers. When evaluated on two evolution sequences and a time point, this expression considers the two distributions of configurations reached _at the given time point_, derives two distributions of reals by applying the penalty function to all configurations, and, then, computes the _Wasserstein lifting_ over these distributions of the ground distance over reals.

* Class [AtomicDistanceExpressionLeq](https://github.com/stark-tool/Bio-STARK/wiki/Class-AtomicDistanceExpressionLeq/) differs from [AtomicDistanceExpression](https://github.com/quasylab/jspear/wiki/Class-AtomicDistanceExpression/) since in this case the ground distance over reals is not a parameter, it is the maximum between zero and the difference between the second real and the first one. Therefore, by evaluating this distance expression on two distributions of configurations, one obtains the _Wasserstein hemimetric_ between the distributions of reals derived from the second distribution of configurations and that derived from the first one.

* Class [AtomicDistanceExpressionGeq](https://github.com/stark-tool/Bio-STARK/wiki/Class-AtomicDistanceExpressionGeq/) differs from [AtomicDistanceExpressionLeq](https://github.com/stark-tool/Bio-STARK/wiki/Class-AtomicDistanceExpressionLeq/) since the ground distance over two reals is obtained from that used in [AtomicDistanceExpressionLeq](https://github.com/stark-tool/Bio-STARK/wiki/Class-AtomicDistanceExpressionLeq/) by inverting the role of the two numbers. Therefore, by evaluating this distance expression on two distributions of configurations, one obtains the _Wasserstein hemimetric_ between the distributions of reals derived from the first distribution of configurations and that derived from the second one.


* Class [MaxDistanceExpression](https://github.com/stark-tool/Bio-STARK/wiki/Class-MaxDistanceExpression/) implements a distance expression that evaluates the maximum between two distance expressions.

* Class [MinDistanceExpression](https://github.com/stark-tool/Bio-STARK/wiki/Class-MinDistanceExpression/) implements a distance expression that evaluates the minimum between two distance expressions.

* Class [ConvexCombinationDistanceExpression](https://github.com/stark-tool/Bio-STARK/wiki/Class-ConvexCombinationDistanceExpression/) implements a distance expression that evaluates the convex combination of a set of distance expressions.

* Class [MaxIntervalDistanceExpression](https://github.com/stark-tool/Bio-STARK/wiki/Class-MaxIntervalDistanceExpression/)  implements a distance expression that evaluates a distance expression in all instants in a time points interval and returns the maximum over the obtained values.
          
* Class [MinIntervalDistanceExpression](https://github.com/stark-tool/Bio-STARK/wiki/Class-MinIntervalDistanceExpression/)  implements a distance expression that evaluates a distance expression in all instants in a time points interval and returns the minimum over the obtained values.

* Class [UntilDistanceExpression](https://github.com/stark-tool/Bio-STARK/wiki/Class-UntilDistanceExpression/) implements the quantitative version of the bounded until operator, where existential quantification are interpreted as minima and universal quantification as maxima.

* Class [ThresholdDistanceExpression](https://github.com/stark-tool/Bio-STARK/wiki/Class-ThresholdDistanceExpression/) implements a distance expression parametric with respect to a body distance expression, a relational operator over reals and a threshold. The evaluation of the body expression is compared with the threshold by employing the relational operator. 
