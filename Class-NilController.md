Method **next** simply returns the empty list of updates and this as a new controller.

### Class **ActionController**
This class implements **Controller**. The class has two private final instance variables:
* **action**, which is a random function mapping a data state to a list of updates.
* **controller**, which is the controller that will run at next step.

Method **next** returns an effect consisting of the list of updates obtained by applying **action** on the current data state, and **controller**.

### Class **AssignmentController**
This class implements **Controller**. The class has two private final instance variables:
* **assignments**, which is a list of updates.
* **controller**, which is the controller.

Method **next** returns the effect of **controller** with the updates concatenated with those in **assignment**. 
Technically, method **applyBefore** of class **EffectStep** is exploited to obtain such a concatenation.


### Class **ExecController** 
This class implements **Controller**. The class has a private final instance variable **nextController**, which is the controller that starts immediately.

Method **next** simply calls method **next** of **nextController**.

### Class **StepController**

This class implements **Controller**. The class has two private final instance variables:
* **steps**, which implements the countdown as a random function from data states to integers.
* **nextController**, which is the controller that starts when the countdown is zero.

Method **next** first applies function **step** to the data state. 
If the result is positive, then the method returns an effect consisting of the empty list of updates and a new **StepController** that differs from this since the function **step** returns the same result returned by function **step** of this minus one.
Otherwise, the method returns the effect consisting of the empty list of updates and **nextController**.


### Class **IfThenElseController**

This class implements **Controller**. The class has three private final instance variables:
* **guard**, which is a random predicate that is applied to the data state.
* **thenController**, which is the controller that runs if **guard** evaluates to true.
* **elseController**, which is the controller that runs if **guard** evaluates to false.

Method **next** evaluates **guard** and calls either method **next** of **thenController**, if **guard** returns true, or method **next** of **elseController**, otherwise.

### Class **GenerativeChoiceController**

This class implements **Controller**. The class has three private final instance variables:
* **p**, which is a probability weight.
* **leftController**, which is the controllers that runs with probability **p**.
* **rightController**, which is the controllers that runs with probability **1-p**.

Method **next** generates a random number.
If this number is less than **p**, then the method **next** of **leftController** is called, otherwise the method **next** of **rightController** is called.


### Class **ParallelController**

This class implements **Controller**. The class has two private final instance variables:
* **leftController**, which is one of the two controllers running in parallel.
* **rightController**, which is the other controller running in parallel.

Method **next** returns the effect obtained by the parallel application of the effects obtained by applying **next** to **leftController** and to **rightController**. This parallel application of effects is obtained by exploiting method **parallel** of **EffectStep**.


### Class **ProbabilisticInterleavingController**

This class implements **Controller**. The class has three private final instance variables:
* **p**, which is a probability weight.
* **leftController**, which is one of the two controllers running in interleaving.
* **rightController**, which is the other controller running in interleaving.

Method **next** generates a random number.
If this number is less than **p**, then **leftController** moves, otherwise **rightController** moves.
In the former case, the method obtains an effect by calling the method **next** of **leftController** and returns it after having composed its new controller in probabilistic interleaving with **rightController**.
In the latter case, the method obtains an effect by calling the method **next** of **rightController** and returns it after having composed its new controller in probabilistic interleaving with **leftController**.
