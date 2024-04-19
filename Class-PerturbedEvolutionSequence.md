This class extending [EvolutionSequence](https://github.com/stark-tool/Bio-STARK/wiki/Class-EvolutionSequence) and modelling evolution sequences affected by a perturbation has an instance variable:

* **p**, which is a perturbation (i.e. a [Perturbation](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Perturbation)).
We will always use this class so that all configurations in the last set in the sequence have been already affected by the effect of **p**. As a consequence, when the next set of configurations will be generated, those configurations will be affected by the effect of the perturbation that follows **p**.

The class has a constructor, which constructs a perturbed evolution sequence from a given monitor, a given random generator, a given evolution sequence, a given sample set of configurations and a given perturbation.
By exploiting the constructor of the superclass, an evolution sequence with the given monitor, random generator and sequence is created.
Then, a new sample set of configurations, obtained by perturbing with the effect of the given perturbation all configurations in the given sample set of configurations, is added to that sequence. 
The obtained evolution sequence and **p** form the perturbed evolution sequence that is constructed.

Protected method **doApply** applies the effect (which is an [Optional](https://docs.oracle.com/javase/8/docs/api/java/util/Optional.html)<[DataStateFunction](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Data-State-Function)>) of perturbation **p**  to each configuration  in a given sample set of configurations ([SampleSet](https://github.com/stark-tool/Bio-STARK/wiki/Class-SampleSet)<[SystemState](https://github.com/stark-tool/Bio-STARK/wiki/Interface-SystemState)>).
If the effect is present, then the method returns a set of perturbed configurations ([SampleSet](https://github.com/stark-tool/Bio-STARK/wiki/Class-SampleSet)<[PerturbedSystem](https://github.com/stark-tool/Bio-STARK/wiki/Class-PerturbedSystem)>), where each of these perturbed configurations consists in: 1) a configuration in the given set whose data state ([DataState](https://github.com/stark-tool/Bio-STARK/wiki/Class-DataState)) component has been modified by the effect of **p**; and 2) the perturbation **p**.
Otherwise, since the effect is not present, then the method returns the given sample set of configurations without any change.

Method **generatenextStep** returns a set of configurations (i.e. a [SampleSet](https://github.com/quasylab/jspear/wiki/Class-SampleSet)<[SystemState](https://github.com/stark-tool/Bio-STARK/wiki/Interface-SystemState)>), obtained in two steps.
In the first step, method **generatenextStep** of the superclass is exploited in order to obtain, for each configuration in the last set of the sequence, one of the configurations that can be reached in one computation step. 
In the second step, method **step** of class [Perturbation](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Perturbation) is applied to **p** in order to obtain the perturbation that follows **p** and, then, by exploiting method **doApply** described above,
its effect are applied to all configurations obtained at first step.
