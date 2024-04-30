
The **repressilator** network consists in several genes forming a directed cycle of _negative interactions_.


## Description of the system

Following [Herbach et al.](https://bmcsystbiol.biomedcentral.com/articles/10.1186/s12918-017-0487-0), we model the regulatory network as follows: 
* we adopt the "two state model" of gene expression, where the gene promoter can be either active or inactive, 
* we consider both mRNA molecules, which can be transcribed only during the active period, and proteins,
* we specify the system by means of chemical reactions.

As in [Herbach](https://www.springerprofessional.de/en/harissa-stochastic-simulation-and-inference-of-gene-regulatory-n/26022658), we model a network with 3 genes.

For $i=1, 2, 3$ we have the following variables that will allow us to model the status of such a kind of system:
* $G_i$: models the inactive promoter, $G_i$ is 1 if the promoter is inactive, otherwise $G_i$ is 0;
* $AG_i $: models the active promoter, $AG_i$ is 1 if the promoter is active, otherwise $AG_i$ is 0;
* $X_i$: amount of mRNA molecules;
* $Z_i$: amount of proteins;
* $kon_{i}$: rate constant of gene i activation;
* $koff_{i}$ : rate constant of gene i deactivation;
* $s_{0,i}$ : rate constant of transcription;
* $s_{1,i}$ : rate constant of translation;
* $d_{0,i}$ : rate constant of mRNA degradation;
* $d_{1,i}$ : rate constant of protein degradation.

Then we have the following chemical reactions:

* activation of the promoter, modelled by reaction $G_i$ --- $kon_{i}$ ---> $AG_i$;
* deactivation of the promoter, modelled by reaction $AG_i$ --- $koff_{i}$ ---> $G_i$; 
* transcritpion, modelled by reaction $AG_i$ --- $s_{0,i}$ ---> $X_i$ + $AG_i$;
* translation, modelled by reaction $X_i$ --- $s_{1,i}$ ---> $X_i$ + $Z_i$;
* mRNA degradation, modelled by reaction $X_i$ --- $d_{0,i}$ ---> $\emptyset$;
* protein degradation, modelled by reaction $Z_i$ --- $d_{1,i}$ ---> $\emptyset$.

Clearly, $X_i$ and $Z_i$ are not conserved quantities, whereas $G_i$ and $AG_i$ satisfy the conservation relation $G_i$ + $AG_i$ = 1.
    
The value of $Z_1$, $Z_2$, $Z_3$ will impact on $kon_{1}$, $kon_{2}$, $kon_{3}$, thus realising gene interaction.
    
It holds that $s_{0,i}$ >> $d_{0,i}$ and $koff_{i}$ >> $kon_{i}$, so that mRNA is transcribed in "burst".

As in [Herbach](https://www.springerprofessional.de/en/harissa-stochastic-simulation-and-inference-of-gene-regulatory-n/26022658),
we consider the following values:
$koff_{i} = 5$, 
$s_{0,i}=250$,
$s_{1,i}=7$,
$d_{0,i}=1$,
$d_{1,i}=1$,then 

$$
kon_{i} =
\frac{k_{0,i} + k_{1,i} \exp{(\beta_i + \Sigma_{j=1}^{3} \theta_{j,i}Z{j}})}
{1 + k_{1,i} \exp{(\beta_i + \Sigma_{i=1}^{3} \theta_{j,i} Z{j}})}
$$

 with
$\theta_{j,i} = -10$
 for 
$(j,i)=(1,2),(2,3),(3,1)$.

    

   
   
## Modelling the network

A system modelling a network with 3 genes is an instance of [TimedSystem](https://github.com/stark-tool/Bio-STARK/wiki/Class-TimedSystem), created as follows:

            Controller controller = new NilController();
            DataState state = getInitialState(1.0,0.0,0.0,0.0);
            RandomGenerator rand = new DefaultRandomGenerator();
            TimedSystem system = new TimedSystem(controller, (rg, ds) -> ds.apply(selectAndApplyReaction(rg, ds)), state, ds->selectReactionTime(rand,ds));

            


Essentially, <code>system</code> is a configuration, namely an instance of [TimedSystem](https://github.com/stark-tool/Bio-STARK/wiki/Class-TimedSystem), such that:
* the controller does nothing, therefore it is an instance of [NilController](https://github.com/stark-tool/Bio-STARK/wiki/Class-NilController). We remind that, in general, controllers can be used to control the system, like, e.g., if we want to model a therapy scheduling. In this example we do not need them;
* the initial state is the [data state](https://github.com/stark-tool/Bio-STARK/wiki/Data-States) returned by static method <code>getInitialState</code>. This methods sets the values of the four variables representing time with the values given as arguments and, then, it assigns the initial value to all variables representing active or inactive promoter, number of mRNA molecules and proteins and constant rates for all reactions;
* the environment is the [function over data states](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Data-State-Function) returned by static method <code>selectAndApplyReaction</code>. The function selects the next reaction according to Gillespie algorithm and modifies the state accordingly, namely by adding products, removing reactants and adjusting the rate constant of promoters' activation according to the new value of proteins (which may be reactants or products of reactions);
* the function selecting the next reaction time is the [expression over data states](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Data-State-Expression) returned by static method <code>selectReactionTime</code>. This expression selects the reaction time according to Gillespie algorithm.

Then we create an [evolution sequence](https://github.com/stark-tool/Bio-STARK/wiki/Class-EvolutionSequence):

            int size = 100;
            EvolutionSequence sequence = new EvolutionSequence(rand, rg -> system, size);

Variable <code>size</code> gives the number of runs that are used to obtain the evolution sequence.
More in detail, <code>sequence</code> is a sequence of [sample sets](https://github.com/stark-tool/Bio-STARK/wiki/Class-SampleSet) of system [configurations](https://github.com/stark-tool/Bio-STARK/wiki/Class-TimedSystem), where each sample set has cardinality <code>size</code>
The first sample set consists in <code>size</code> copies of <code>system</code>, the others will be created _on demand_, for instance when we simulate the system.
            
           
## Perturbing the system

We consider the static method <code>itZ1TranslRate</code> returning a [perturbation](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Perturbation):


    private static List<DataStateUpdate> upd_s11(RandomGenerator rg, DataState state, double x){
        List<DataStateUpdate> updates = new LinkedList<>();
        updates.add(new DataStateUpdate(s11,Math.max(state.get(s11)+x,0)));
        return updates;
    }
 
     public static Perturbation itZ1TranslRate(double x, int w1, int w2, int replica){
           return new IterativePerturbation(replica, new SequentialPerturbation(   
                        new AtomicPerturbation(w1,(rg,ds) -> ds.apply(upd_s11(rg,ds,x))) ,    
                        new AtomicPerturbation(w2,(rg,ds) -> ds.apply(upd_s11(rg,ds,-x)))
          );
     }

The method returns a perturbation that affects the translation rate $s_{1,1}$ of gene 1. 
The perturbation is cyclic: for <code>replica</code> times, it has no effect for the first <code>w1</code> time points, i.e., the system behaves regularly, then in the subsequent <code>w2</code> time points, $s_{1,1}$ is decremented by <code>x</code>, which impacts directly on the evolution of $Z_1$ and, through interactions, on $Z_2$ and $Z_3$.


## Simulation

The method _sample_ of [SystemState](https://github.com/stark-tool/Bio-STARK/wiki/Interface-SystemState) is one of the methods implementing the simulator.
We use it to simulate a nominal and a perturbed evolution sequence.
Both sequences consists in a sequence of <code>N</code> [sampled sets](https://github.com/stark-tool/Bio-STARK/wiki/Class-SampleSet) of cardinality <code>size</code> of [configurations](https://github.com/stark-tool/Bio-STARK/wiki/Class-TimedSystem), with the first sample set containing <code>size</code> copies of <code>system</code>.
The average valued obtained in each sample set for $Z_1$, $Z_2$, $Z_3$, $X_1$, $X_2$, $X_3$ are stored in .csv files. 

            int N = 1000;
            double x = -3.0; 
            int w1=50; 
            int w2=50;
            int replica= 5;

            ArrayList<DataStateExpression> F = new ArrayList<>();
            F.add(ds->ds.get(G1));
            F.add(ds->ds.get(AG1));
            F.add(ds->ds.get(X1));
            F.add(ds->ds.get(Z1));
            F.add(ds->ds.get(G2));
            F.add(ds->ds.get(AG2));
            F.add(ds->ds.get(X2));
            F.add(ds->ds.get(Z2));
            F.add(ds->ds.get(G3));
            F.add(ds->ds.get(AG3));
            F.add(ds->ds.get(X3));
            F.add(ds->ds.get(Z3));


            double[][] plot_z1 = new double[N][1];
            double[][] plot_z2 = new double[N][1];
            double[][] plot_z3 = new double[N][1];

            double[][] plot_x1 = new double[N][1];
            double[][] plot_x2 = new double[N][1];
            double[][] plot_x3 = new double[N][1];

            double[][] data = SystemState.sample(rand, F, system, N, size);
            for (int i = 0; i<N; i++){
                plot_z1[i][0] = data[i][3];
                plot_z2[i][0] = data[i][7];
                plot_z3[i][0] = data[i][11];

                plot_x1[i][0] = data[i][2];
                plot_x2[i][0] = data[i][6];
                plot_x3[i][0] = data[i][10];
            }
            Util.writeToCSV("./new_plotZ1.csv",plot_z1);
            Util.writeToCSV("./new_plotZ2.csv",plot_z2);
            Util.writeToCSV("./new_plotZ3.csv",plot_z3);

            Util.writeToCSV("./new_plotX1.csv",plot_x1);
            Util.writeToCSV("./new_plotX2.csv",plot_x2);
            Util.writeToCSV("./new_plotX3.csv",plot_x3);

            double[][] plot_pz1 = new double[N][1];
            double[][] plot_pz2 = new double[N][1];
            double[][] plot_pz3 = new double[N][1];

            double[][] plot_px1 = new double[N][1];
            double[][] plot_px2 = new double[N][1];
            double[][] plot_px3 = new double[N][1];

            double[][] pdata = SystemState.sample(rand, F, itZ1TranslRate(x,w1,w2,replica), system, N, size);
            for (int i = 0; i<N; i++){
                plot_pz1[i][0] = pdata[i][3];
                plot_pz2[i][0] = pdata[i][7];
                plot_pz3[i][0] = pdata[i][11];

                plot_px1[i][0] = pdata[i][2];
                plot_px2[i][0] = pdata[i][6];
                plot_px3[i][0] = pdata[i][10];
            }
            Util.writeToCSV("./new_pplotZ1.csv",plot_pz1);
            Util.writeToCSV("./new_pplotZ2.csv",plot_pz2);
            Util.writeToCSV("./new_pplotZ3.csv",plot_pz3);

            Util.writeToCSV("./new_pplotX1.csv",plot_px1);
            Util.writeToCSV("./new_pplotX2.csv",plot_px2);
            Util.writeToCSV("./new_pplotX3.csv",plot_px3);



## Distance evaluation

By using the BIO-STARK module for the evaluation of distances we can compare the behaviour of the nominal and the perturbed system, for instance with respect to the protein level.

We define the [perturbed evolution sequence](https://github.com/stark-tool/Bio-STARK/wiki/Class-PerturbedEvolutionSequence) <code>sequence_p</code>, obtained from <code>sequence</code> by applying the perturbation defined above.
The size of <code>sequence_p</code> is the size of <code>sequence</code> multiplied by <code>scale</code>: we add more samples for guaranteeing statistical relevance of the collected data.
Therefore, the first sample set of <code>sequence_p</code> contains the perturbed version of <code>scale</code> copies of each configuration in the first sample set of <code>sequence</code>.

Then, we define three atomic distances between evolution sequences, named <code>atomicZi</code>, for i=1,2,3.
Intuitively, <code>atomicZi</code> compares two configurations with respect to the level of Zi.
Technically, <code>distanceZi</code> is an instance of
            class [AtomicDistanceExpression](https://github.com/stark-tool/Bio-STARK/wiki/Class-AtomicDistanceExpression), which consists in a [data state expression](https://github.com/stark-tool/Bio-STARK/wiki/Interface-DataStateExpression),
            which maps a data state to a number, or rank, and a binary operator. In this case,
            given two configurations, the data state expression allows us to get the normalised value of protein Zi,
            which is a value in [0,1], from both configurations, and the binary operator gives us their difference, which,
            intuitively, is the difference with respect to the level of Zi between the two configurations.
The method <code>compute</code> of [AtomicDistanceExpression](https://github.com/stark-tool/Bio-STARK/wiki/Class-AtomicDistanceExpression) lifts this difference to two sample sets of configurations.
Therefore, the distances are evaluated, time-point by time-point, over evolution sequence <code>sequence</code> and its perturbed version <code>sequence_p</code>, and the results are stored in .csv files.

Notice that, in order to get the normalised value of protein Zi, we use the maximal value that Zi can assume.
If we do not know this value, we can estimate it, by simulating both the nominal and the perturbed system.
The code used for such an estimation can be found in the implementation of the example and is not reported here.

            

            int scale=5;
            EvolutionSequence sequence_p = sequence.apply(itZ1TranslRate(x, w1, w2, replica),0,scale);


            int leftBound = 0;
            int rightBound = 1000;


            AtomicDistanceExpression atomicZ1 = new AtomicDistanceExpression(ds->ds.get(Z1)/normalisationZ1,(v1, v2) -> Math.abs(v2-v1));
            AtomicDistanceExpression atomicZ2 = new AtomicDistanceExpression(ds->ds.get(Z2)/normalisationZ2,(v1, v2) -> Math.abs(v2-v1));
            AtomicDistanceExpression atomicZ3 = new AtomicDistanceExpression(ds->ds.get(Z3)/normalisationZ3,(v1, v2) -> Math.abs(v2-v1));

            double[][] direct_evaluation_atomic_Z1 = new double[rightBound-leftBound][1];
            double[][] direct_evaluation_atomic_Z2 = new double[rightBound-leftBound][1];
            double[][] direct_evaluation_atomic_Z3 = new double[rightBound-leftBound][1];


            for (int i = 0; i<(rightBound-leftBound); i++){
                direct_evaluation_atomic_Z1[i][0] = atomicZ1.compute(i+leftBound, sequence, sequence_p);
                direct_evaluation_atomic_Z2[i][0] = atomicZ2.compute(i+leftBound, sequence, sequence_p);
                direct_evaluation_atomic_Z3[i][0] = atomicZ3.compute(i+leftBound, sequence, sequence_p);
            }

            Util.writeToCSV("./atomic_Z1.csv",direct_evaluation_atomic_Z1);
            Util.writeToCSV("./atomic_Z2.csv",direct_evaluation_atomic_Z2);
            Util.writeToCSV("./atomic_Z3.csv",direct_evaluation_atomic_Z3);




## Model checking
We employ the model checker of BIO-STARK to verify a robustness property of the repressilator.
In particular, we want to check to which extent the system satisfies a property expressing robustness in protein level with respect to protein translation deregulation.

Protein translation deregulation is modelled through the perturbation given by <code>itZ1TranslRate</code>, with parameters 
<code>replica</code>=5, <code>w1</code>=50, <code>w2</code>=50, which implies that the perturbations terminates its effects after 500 time points.

In order to check whether the perturbed systems re-aligns with the nominal one, we measure a distance between them in the interval [800,900], and we check whether this distance is below a given threshold.
The distance corresponds to the maximal distance, in all points in the interval [800,900], with respect to the level of all proteins.

Technically, we proceed as follows.
Firstly, we combine the distances <code>distanceZi</code>, with i=1,2,3, to obtain their maximal one.
This is the distance <code>dMax</code>, which is an instance of [MaxDistanceExpression](https://github.com/stark-tool/Bio-STARK/wiki/Class-MaxDistanceExpression).
Then, we define the distance <code>intdMax</code> as the maximal value returned by <code>dMax</code> in interval [800,900].
<code>intdMax</code> is an instance of [MaxIntervalDistanceExpression](https://github.com/stark-tool/Bio-STARK/wiki/Class-MaxIntervalDistanceExpression).


Finally, we define a robustness formula, in particular an atomic formula, namely an instance of <code>AtomicRobustnessFormula</code>.
This formula will be evaluated on the evolution sequence <code>sequence</code> and expresses that the distance, according to expression distance <code>distanceMaxZ1Z2Z3</code>, between <code>sequence</code> and the evolution sequence obtained from it by applying the perturbation returned by method <code>itZ1TranslRate(x)</code>, is below a given threshold.
In particular, we check twenty values for the threshold: 0.01, 0.02, 0.03, .... , 0.20.
By evaluating the formula we get a [truth value](https://github.com/stark-tool/Bio-STARK/wiki/Class-TruthValues) in a three-value interpretation.
The results obtained for the twenty values of the threshold are stored in a .csv file.
           


            DistanceExpression dMax = new MaxDistanceExpression(
                    distanceZ1,
                    new MaxDistanceExpression(distanceZ2, distanceZ3)
            );

            DistanceExpression intdMax = new MaxIntervalDistanceExpression(
                    dMax,
                    800,
                    900
            );

            double[][] robEvaluations = new double[20][2];

            RobustnessFormula robustF;

            int index=0;

            for(double thresholdV = 0.01; thresholdV<0.21 ; thresholdV = thresholdV + 0.01){
                robustF = new AtomicRobustnessFormula(itZ1TranslRate(x,w1,w2,replica),
                        intdMax,
                        RelationOperator.LESS_OR_EQUAL_THAN,
                        thresholdV);
                TruthValues value1 = new ThreeValuedSemanticsVisitor(rand,50,1.96).eval(robustF).eval(5, 0, sequence);
                System.out.println(" ");
                System.out.println("\n robustF evaluation at " + thresholdV + ": " + value1);
                robEvaluations[index][1]=value1.valueOf();
                robEvaluations[index][0]=thresholdV;
                index++;
            }
            Util.writeToCSV("./evalR.csv",robEvaluations);


The complete script, can be found [here](https://github.com/stark-tool/Bio-STARK/blob/Tony/examples/Repressilator/src/main/java/it/unicam/stark-tool/Bio-STARK/examples/Repressilator/Main.java)
