
The **repressilator** network consists in several genes forming a directed cycle of _negative interactions_.


## Description of the system

Following [Herbach et al.](https://bmcsystbiol.biomedcentral.com/articles/10.1186/s12918-017-0487-0), we model the regulatory network as follows: 
* we adopt the "two state model" of gene expression, where the gene promoter can be either active or inactive, 
* we consider both mRNA molecules, which can be transcribed only during the active period, and proteins,
* we specify the system by means of chemical reactions.

As in [Herbach](https://www.springerprofessional.de/en/harissa-stochastic-simulation-and-inference-of-gene-regulatory-n/26022658), we model a network with 3 genes.

For $i=1, 2, 3$ we have the following variables that will allow us to model the status of such a kind of system:
* $G_i$: models the inactive promoter, $G_i$ is 1 if the promoter is inactive, otherwise $G_i$ is 0
* $AG_i $: models the active promoter, $AG_i$ is 1 if the promoter is active, otherwise $AG_i$ is 0
* $X_i$: amount of mRNA molecules
* $Z_i$: amount of proteins
* $kon_{i}$: rate constant of gene i activation
* $koff_{i}$ : rate constant of gene i deactivation
* $s_{0,i}$ : rate constant of transcription
* $s_{1,i}$ : rate constant of translation
* $d_{0,i}$ : rate constant of mRNA degradation
* $d_{1,i}$ : rate constant of protein degradation

Then we have the following chemical reactions:

* activation of the promoter, modelled by reaction $G_i$ -- $kon_{i}$ --> $AG_i$
* deactivation of the promoter, modelled by reaction $AG_i$ -- $koff_{i}$ --> $G_i$ 
* transcritpion, modelled by reaction $AG_i$ -- $s_{0,i}$ --> $X_i$ + $AG_i$
* translation, modelled by reaction $X_i$ -- $s_{1,i}$ --> Xi + $Z_i$
* mRNA degradation, modelled by reaction $X_i$ -- $d_{0,i}$ --> $\emptyset$
* protein degradation, modelled by reaction $Z_i$ -- $d_{1,i}$ --> $\emptyset$.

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

            RandomGenerator rand = new DefaultRandomGenerator();

            TimedSystem system = new TimedSystem(controller, (rg, ds) -> ds.apply(selectAndApplyReaction(rg, ds)), state, ds->selectReactionTime(rand,ds));

            RandomGenerator rand = new DefaultRandomGenerator();

            TimedSystem system = new TimedSystem(controller, (rg, ds) -> ds.apply(selectAndApplyReaction(rg, ds)), state, ds -> selectReactionTime(rand,ds));


Essentially, _system_ an instance of [TimedSystem](https://github.com/stark-tool/Bio-STARK/wiki/Class-TimedSystem) such that:
* the controller does nothing, therefore it is an instance of [NilController](https://github.com/stark-tool/Bio-STARK/wiki/Class-NilController);
* the environment is the [function over data states](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Data-State-Function) returned by static method _selectAndApplyReaction_. The function selects the next reaction according to Gillespie Algorithm and modifies the state accordingly, namely by adding products, removing reactants and adjusting the rate constant of promoters' activation according to the new value of proteins (which may be reactants or products of reactions);
* the function selecting the next reaction time is the [expression over data states](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Data-State-Expression) returned by static method _selectReactionTime_. This expression selects the reaction time according to Gillespie algorithm;
* the initial state is the [data state](https://github.com/stark-tool/Bio-STARK/wiki/Data-States) returned by static method _getInitialState_.

Then we create an [evolution sequence](https://github.com/stark-tool/Bio-STARK/wiki/Class-EvolutionSequence):

            int size = 100;

            EvolutionSequence sequence = new EvolutionSequence(rand, rg -> system, size);

Variable _size_ gives the number of runs that are used to obtain the evolution sequence.
More in detail, _sequence_ is a sequence of [sample sets](https://github.com/stark-tool/Bio-STARK/wiki/Class-SampleSet) of system [configurations](https://github.com/stark-tool/Bio-STARK/wiki/Class-TimedSystem), where each sample set has cardinality _size_
The first sample set consists in _size_ copies of _system_, the others will be created on demand.
            
           
## Perturbing the system

We consider the static method _itZ1TranslRate_ returning a [perturbation](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Perturbation):
 
     public static Perturbation itZ1TranslRate(double x, int w1, int w2, int replica){

           return new IterativePerturbation(replica, new SequentialPerturbation_(
    
                        new AtomicPerturbation(w1,(rg,ds) -> ds.apply(upd_s11(rg,ds,x))) , 
    
                        new AtomicPerturbation(w2,(rg,ds) -> ds.apply(upd_s11(rg,ds,-x)))
          );

     }

The method returns a perturbation that affects the translation rate $s_{1,1}$ of gene 1. 
The perturbation is cyclic: for _replica_ times, it has no effect for the first $w_{1}$ time points, i.e., the system behaves regularly, then in the subsequent $w_{2}$ time points, $s_{1,1}$ is decremented by $x$, which impacts directly on the evolution of $Z_1$ and, through interactions, on $Z_2$ and $Z_3$.


## Simulation

The method _sample_ of [SystemState](https://github.com/stark-tool/Bio-STARK/wiki/Class-System-State) implements the simulator.
The following code allows us to simulate a nominal and a perturbed evolution sequence.
Both sequences consists in a sequence of 1000 sampled sets of cardinality 100 of configurations, with the first sample set containing 100 copies of _system_.
For readability, in the figures we represent each distribution
with the average value assumed in it by Z1, Z2, Z3. While in Bio-STARK the parameters
x, a, b can be randomised at each cycle, we fixed them to have reproducible results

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





## The properties we want to analyse