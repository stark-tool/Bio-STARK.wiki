This interface specifying distance expressions to be evaluated over two evolution sequences and a computation step, has two main methods:
* **compute**, which returns the evaluation of the distance between two given evolution sequences at a given computation step.
* **evalCI**, which, besides making the same calculation of **compute**, computes also the related confidence interval by means of the bootstrap method with respect to a given number of repetitions and a given coverage probability.

All classes implementing the interface define these methods inductively with respect to the structure of distance expressions. 

The interface defines also two default versions of **compute** that, by exploiting the method **compute** described above, return an array with the evaluation of the distance between two given evolution sequences in all instants in a given interval.
