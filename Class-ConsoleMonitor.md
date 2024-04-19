This class implementing interface [SimulationMonitor](https://github.com/stark-tool/Bio-STARK/wiki/Interface-SimulationMonitor) has two private instance variables:

* **label**, which is the name of the simulation.

* **last**, which records the time at which the last computation step started.

Method **startSamplingOfSteps** prints a message on the screen to alert that the generation of the given computation step has started, and registers the time in **last**.

Method **endSamplingOfSteps** prints a message on the screen to alert that the generation of the given computation step has completed. The message includes the time required for the generation of the step.

Method **hasBeenCancelled** returns false.