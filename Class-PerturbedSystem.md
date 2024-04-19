This class implementing [SystemState](https://github.com/stark-tool/Bio-STARK/wiki/Interface-SystemState) and modelling configurations affected by perturbations has two private final instance variables:

* **perturbedSystem**, which models a system configuration as a [SystemState](https://github.com/stark-tool/Bio-STARK/wiki/Interface-SystemState).

* **perturbation**, which models a perturbation as a [Perturbation](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Perturbation).

Method **getDataState** returns the data state in the configuration, by simply calling the method **getDataState** of class [SystemState](https://github.com/stark-tool/Bio-STARK/wiki/Interface-SystemState) on **perturbedSystem**.

Method **setDataState** returns a new perturbed configuration having a system configuration with the same controller and environment of the current one and a given data state, and as perturbation the current one.

Method **sampleNext** realises one computation step and perturbs the obtained configuration. 
Firstly, the method calls method **sampleNext** of [SystemState](https://github.com/stark-tool/Bio-STARK/wiki/Interface-SystemState) to **perturbedSystem**, thus realising a computation step unaffected by perturbation. 
Such a configuration is then perturbed, meaning that the effects of the perturbation **perturbation** are applied to the data state.
Finally, the configuration obtained and the perturbation that will work at next step (obtained from the current one by applying to **perturbation** method **next**) form the perturbed configuration returned by the method.
