This class modelling sequences of sets of system configurations has the following instance variables:

* **lastGenerated**, which is a set of system configurations (i.e. a [SampleSet](https://github.com/stark-tool/Bio-STARK/wiki/Class-SampleSet)<[SystemState](https://github.com/stark-tool/Bio-STARK/wiki/Interface-SystemState)>).

* **sequence**, which is a sequence of sets of system configurations, implemented as a list, where the last element of the list will always coincide with **lastGenerated**.
All sets have the same number of configurations.
Moreover, given any set and the subsequent one, it always holds that for each configuration in the former set there is a configuration in the latter set that is reached from the previous one through one computation step, thus implying that the sequence models an evolution sequence.


* **rg**, which is a [random generator](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/random/RandomGenerator.html).

* **monitor**, which is a [SimulationMonitor](https://github.com/stark-tool/Bio-STARK/wiki/Interface-SimulationMonitor) used to monitor the simulation.

The class has four constructors:

* the first constructor assigns to **rg** and **monitor** a given random generator and a given monitor, respectively, and, then, creates a set of configurations of a given cardinality by exploiting a given random generator of configurations. This set of configurations is assigned to **lastGenerated** and is the only set of configurations in **sequence**. 

* the second constructor differs from the previous one since the random generator is not given and a new random generator is created and assigned to **rg**.

* the third constructor receives a random generator, a monitor and a list of sets of configurations as arguments for **rg**, **monitor** and **sequence**, respectively, and assigns the last element of the list to **lastGenerated**.

* the fourth constructors exploits a given evolution sequence and a given position _n_ to construct a new evolution sequence having as sequence of sets of system configurations the first n element of the sequence in the given evolution sequence. 

The class has the following public methods:

* **length**, which returns the length of the sequence.

* **generateNextStep**, which returns a set of configurations obtained by taking, for each configuration in **lastGenerated**, one of the configurations that can be reached from it in one computation step. 

* **generateUpTo**, which exploits method **generateNextStep** described above in order to generate, and add to **sequence**, a proper number of sets of configurations such that **sequence** reaches a length not less than a given number. 

* **get**, which returns the set of configurations  in a given position in the sequence. Note that if the sequence is too short and that position does not exist, then by exploiting method **generateUpTo** a proper set of sets of configurations is generated and added to the sequence until the sequence reaches the required length.

* **select**, which returns the list of the sets of configurations that appear in the sequence in-between two given positions. Note that if the sequence is too short and those positions do not exist, then by exploiting method **generateUpTo** a proper set of sets of configurations is generated and added to the sequence until the sequence reaches the required length.

* **select**, which differs from the previous one since only one position is given: the method returns the list of the sets of configurations that appear in the sequence in between the beginning and the given position.

* **apply**, which returns a perturbed evolution sequence (i.e., a [PerturbedEvolutionSequence](https://github.com/stark-tool/Bio-STARK/wiki/Class-PerturbedEvolutionSequence)) constructed starting from a given perturbation, a given computation step _n_, and a given scale _s_, as follows.
Firstly, an evolution sequence is constructed by selecting the first _n_ elements of the current evolution sequence. Then, to this sequence a set of perturbed system configurations is added which is obtained by taking the set of configurations in position _n_ of the current sequence, by replicating _s_ times each configuration, and by perturbing it by the effect of the given perturbation.
The evolution sequence obtained and the given perturbation form the perturbed evolution sequence that is returned.
