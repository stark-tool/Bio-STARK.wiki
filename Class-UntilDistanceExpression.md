This class implementing [DistanceExpression](https://github.com/stark-tool/Bio-STARK/wiki/Interface-DistanceExpression/) model distance expressions that implement the quantitative version of the bounded until operator over two distance expressions.

The class has four private final variables:
* **leftExpression**, which is the distance expression having the role of first argument of until operator.
* **from**, which is the left bound of the time points interval.
* **to**, which is the right bound of the time points interval.
* **rightExpression**, which is the distance expression having the role of second argument of until operator.

Method **compute** returns the minimum, over all time points _t_ in the interval, of the maximum between the evaluation of **rightExpression** in _t_ and the maximum of the evaluation of **rightExpression** in interval [**from** , _t_).

Method **evalCI** returns the minimum, component by component, over all times _t_ in the interval, of the maximum between the evaluation of **rightExpression** in _t_ and the maximum of the evaluation of **rightExpression** in interval [**from** , _t_).
