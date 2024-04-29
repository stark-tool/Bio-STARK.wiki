This class implementing [DistanceExpression](https://github.com/quasylab/jspear/wiki/Interface-DistanceExpression) 
models distance expressions parametric with respect to a rank/penalty function assigning a real number to each system configuration and a ground distance over real numbers.

The class has two private final variable:
* **rho**, which models the rank/penalty function over system configurations as an expression over their data states (i.e. a [DataStateExpression](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Data-State-Expression)).
* **distance**, which models the ground distance over reals as a binary operator over reals.

Methods **compute** extract from the two given evolution sequences ([EvolutionSequence](https://github.com/stark-tool/Bio-STARK/wiki/Class-EvolutionSequence) or [PerturbedEvolutionSequence](https://github.com/stark-tool/Bio-STARK/wiki/Class-PerturbedEvolutionSequence)) the two sample sets of system configurations ([SampleSet](https://github.com/stark-tool/Bio-STARK/wiki/Class-SampleSet)\<[SystemState](https://github.com/stark-tool/Bio-STARK/wiki/Interface-SystemState)\>) representing the two distributions over system configurations reached at the given time point. Then, the penalty function modelled by **rho** is applied to each element in the two sample sets and the Wasserstein lifting of the ground distance over reals modelled by **distance** is computed, where, technically, such a computation is obtained by exploiting method **distance** of class [SampleSet<Controller>](https://github.com/stark-tool/Bio-STARK/wiki/Class-SampleSet).

Methods **evalCI** works as **compute** and, furthermore, it applies the bootstrap method to compute the confidence interval by exploiting the method **bootstrapDistance** of [SampleSet<Controller>](https://github.com/stark-tool/Bio-STARK/wiki/Class-SampleSet).
