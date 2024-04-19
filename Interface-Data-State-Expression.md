This functional interface extends the functional interface [ToDoubleFunction<DataState>](https://docs.oracle.com/javase/8/docs/api/java/util/function/ToDoubleFunction.html) and specifies expressions over data states (i.e. [DataState](https://github.com/stark-tool/Bio-STARK/wiki/Class-DataState)).

The interface has two methods: 
* **eval**, which evaluates the expression on a given data state, thus returning a real value.
* **applyAsDouble**, which overrides method [applyAsDouble](https://docs.oracle.com/javase/8/docs/api/java/util/function/ToDoubleFunction.html#applyAsDouble-T-) by calling previous method **eval**. 

Then, it offers two default methods:
* **apply**, which returns a composed expression that applies a given unary operator to the value obtained by evaluating this expression.
* **apply**, which returns a composed expression that applies a given binary operator to the values obtained by evaluating this expression and a given expression.