This class modelling sample sets of system configurations, has a private final variable:

*  **states**, which implements a sample set of system configurations as a list of [SystemState](https://github.com/stark-tool/Bio-STARK/wiki/Interface-SystemState).

The class has the following public methods:

* **add**, which adds a given system configuration (i.e. a [SystemState](https://github.com/stark-tool/Bio-STARK/wiki/Interface-SystemState)) to the set.

* **size**, which returns the cardinality of the set.

* **evalPenaltyFunction**, which firstly evaluates in parallel a given expression (i.e., a [DataStateExpression](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Data-State-Expression)) on the data state of each system configuration in the set, then inserts the obtained results in an ordered array, and finally returns that array. 

* **distance**, which returns the distance between the current sample set and a given one according to a given expression on data states (i.e. a [DataStateExpression](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Data-State-Expression)) and a given ground distance on real values, which is a binary operator over reals. 
In detail, the method first exploits method **evalPenaltyFunction** described above to evaluate the given expression on the data state of each system configuration in the set and on the data state of each system configuration in the argument sample set. 
Then, the methods returns the distance between the two sets of obtained real values, which is computed as the _Wasserstein lifting_ of the given ground distance. In particular, the  Wasserstein lifting is computed by private method **computeDistance**.
There are three methods that can be viewed as tailored version of **distance** and that do not have the ground distance among their arguments:

> **distance**, where the ground distance between two reals is the absolute value of their difference.

>  **distanceLeq**, where the ground distance between two reals is the maximum between zero and the difference between the second and the first.

>  **distanceGeq**, where the ground distance between two reals is the maximum between zero and the difference between the first and the second.

* **bootstrapDistance**, which returns the bounds of the confidence interval, computed with empirical _bootstrap_ method, of the distance between the current sample set and a given one according to four given parameters: an expression on data states (i.e. a [DataStateExpression](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Data-State-Expression)), a distance on sets of real values, which is a binary operator mapping two arrays of reals to a real, a number of applications of bootstrapping, and a quantile of standard-normal distribution.
There are three methods that can be viewed as tailored version of **bootstrapDistance** and that do not have the distance on sets of real values as an argument:

> **bootstrapDistance**, which as a distance over sets of reals uses the Wasserstein lifting of the ground distance over reals consisting in the absolute value of their difference.

> **bootstrapDistanceLeq**, which as a distance over sets of reals uses the Wasserstein lifting of the ground distance over reals consisting in the maximum between zero and the difference between the second and the first.

> **bootstrapDistanceGeq**, which as a distance over sets of reals uses the Wasserstein lifting of the ground distance over reals consisting in the maximum between zero and the difference between the first and the second.


* **replica**, which returns a new sample set containing a given number of copies of each configuration in the sample set.

* **apply**, which returns a new sample set obtained by applying a given function to all configurations in the current sample set.
