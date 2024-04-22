The IDHKP-IDH system controls the biosynthesis of cell constituents of the bacterium Escherichia Coli when it grows on substances that contain only a small quantity of carbon.
It regulates the phosporylation level of the TCA cycle enzyme IDH, i.e., the series of reactions necessary to produce energy: 
protein IDH regulates the flow of carbon through the system, but it is inactive when in phosphorylated form.

In what follows, let $I$ denote the IDH protein and let $Ip$ be its phosphorylated form.
Moreover, let $E$ be the bifunctional enzyme that (de)phosphorylates $I$. 
The system is characterised by the reactions:

$$
E + Ip \xrightleftharpoons[0.5]{0.02} EIp
\qquad
EIp + I \xrightleftharpoons[0.5]{0.02} EIpI
\qquad
EIp \xrightarrow{0.5} E + I
\qquad
EIpI \xrightarrow{0.1} EIp + Ip
$$

In our experiments, we considered the following initial concentrations:
* $E = 0.001$, 
* $I = 100$, 
* $Ip = 10000$, 
* $EIp = 10$.

Usually, robustness in a biochemical network is expressed in terms of variations in the concentration of a chosen (set of) species with respect to variation in the initial concentration of another (set of) species.
In this case study, we check whether the evolution of the concentration of species $I$ depends, or not, on the concentrations of species $E$ and $Ip$, i.e. we study the robustness of the system in the species $I$ with respect to species $E$ and $Ip$.

## Modelling the biochemical network

A system modelling the considered biochemical network is an instance of [TimedSystem](https://github.com/stark-tool/Bio-STARK/wiki/Class-TimedSystem), created as follows:

```
Controller controller = new NilController();
RandomGenerator rand = new DefaultRandomGenerator();
DataState state = getInitialState(1.0,0.0,0.0,0.0);
TimedSystem system = new TimedSystem(controller, (rg, ds) -> ds.apply(selectAndApplyReaction(rg, ds)), state, ds->selectReactionTime(rand,ds));
```
            
Essentially, <code>system</code> is an instance of [TimedSystem](https://github.com/stark-tool/Bio-STARK/wiki/Class-TimedSystem) such that:
* The agent does nothing, therefore it is an instance of [NilController](https://github.com/stark-tool/Bio-STARK/wiki/Class-NilController).
* The initial state is the [data state](https://github.com/stark-tool/Bio-STARK/wiki/Data-States) returned by static method <code>getInitialState</code>. The four arguments correspond to the four variables necessary to deal with the passage of time: `gran` for _granularity_, `Tstep` for the current _time point_, `Treal` for the total _elapsed time_, and `Tdelta` for the last evaluated _time jump_.

```
public static DataState getInitialState(double gran, double Tstep, double Treal, double Tdelta) {
  Map<Integer, Double> values = new HashMap<>();
  double initE = 0.001;
  double initI = 100.0;
  double initIp = 10000.0;
  double initEIp = 10.0;
  double initEIpI = 0.0;
  values.put(E, initE);
  values.put(I, initI);
  values.put(Ip, initIp);
  values.put(EIp, initEIp);
  values.put(EIpI, initEIpI);
  return new DataState(NUMBER_OF_VARIABLES, i -> values.getOrDefault(i, Double.NaN), gran, Tstep, Treal, Tdelta);
}
```

* The environment is the [function over data states](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Data-State-Function) returned by static method <code>selectAndApplyReaction</code>. 
The function selects the next reaction according to Gillespie algorithm and modifies the state accordingly, namely by adding products and removing reactants.

```
public static List<DataStateUpdate> selectAndApplyReaction(RandomGenerator rg, DataState state) {
  List<DataStateUpdate> updates = new LinkedList<>();
  double[] lambda = new double[6];
  double[] lambdaParSum = new double[6];
  double lambdaSum = 0.0;

  for (int j=0; j<6; j++){
    double weight = 1.0;
    for (int i=0; i<5; i++){
      weight = weight * Math.pow(state.get(i),r_input[j][i]);
    }
    lambda[j] = r_k[j]* weight;
    lambdaSum = lambda[j]+lambdaSum;
    lambdaParSum[j] = lambdaSum;
  }

  if(lambdaSum > 0){
    double token = 1 - rg.nextDouble();
    int selReaction = 0;
    while (lambdaParSum[selReaction] < token * lambdaSum) {
      selReaction++;
    }
    selReaction++;
    if (selReaction == 1) {
      for (int i = 0; i < 5; i++) {
        double newArity = state.get(i) + r1_output[i] - r1_input[i];
        updates.add(new DataStateUpdate(i, newArity));
      }
    }
    if (selReaction == 2) {
      for (int i = 0; i < 5; i++) {
        double newArity = state.get(i) + r2_output[i] - r2_input[i];
        updates.add(new DataStateUpdate(i, newArity));
      }
    }
    if (selReaction == 3) {
      for (int i = 0; i < 5; i++) {
        double newArity = state.get(i) + r3_output[i] - r3_input[i];
        updates.add(new DataStateUpdate(i, newArity));
      }
    }
    if (selReaction == 4) {
      for (int i = 0; i < 5; i++) {
        double newArity = state.get(i) + r4_output[i] - r4_input[i];
        updates.add(new DataStateUpdate(i, newArity));
      }
    }
    if (selReaction == 5) {
      for (int i = 0; i < 5; i++) {
        double newArity = state.get(i) + r5_output[i] - r5_input[i];
        updates.add(new DataStateUpdate(i, newArity));
      }
    }
    if (selReaction == 6) {
      for (int i = 0; i < 5; i++) {
        double newArity = state.get(i) + r6_output[i] - r6_input[i];
        updates.add(new DataStateUpdate(i, newArity));
      }
    }
  } else {
      System.out.println("Missing reagents");
  }
  return updates;
}
```

* The function selecting the time jump is the [expression over data states](https://github.com/stark-tool/Bio-STARK/wiki/Interface-Data-State-Expression) returned by static method <code>selectReactionTime</code>. This expression selects the reaction time according to Gillespie algorithm.

```
public static double selectReactionTime(RandomGenerator rg, DataState state){
  double rate = 0.0;
  double[] lambda = new double[6];
  for (int j=0; j<6; j++){
    double weight = 1.0;
    for (int i=0; i<5; i++){
      if(r_input[j][i] > 0) {
        weight = weight * Math.pow(state.get(i), r_input[j][i]);
      }
    }
    lambda[j] = r_k[j] * weight;
    rate = rate + lambda[j];
  }
  double rand = rg.nextDouble();
  return (1/rate)*Math.log(1/rand);
}
```

Then we create an [evolution sequence](https://github.com/stark-tool/Bio-STARK/wiki/Class-EvolutionSequence):

            int size = 100;
            EvolutionSequence sequence = new EvolutionSequence(rand, rg -> system, size);

Variable <code>size</code> gives the number of runs that are used to obtain the evolution sequence.
More in detail, <code>sequence</code> is a sequence of [sample sets](https://github.com/stark-tool/Bio-STARK/wiki/Class-SampleSet) of system [configurations](https://github.com/stark-tool/Bio-STARK/wiki/Class-TimedSystem), where each sample set has cardinality <code>size</code>
The first sample set consists in <code>size</code> copies of <code>system</code>, the others will be created _on demand_, for instance when we simulate the system




## Perturbations
We use perturbations to simulate the variations in the initial concentration of species:
%For instance, 
%we can simulate the addition to the mixture of a given number of molecules of one or more species at a given (set of) time point(s).
%Since we want to study the robustness of $\I$ with respect to variations in the initial concentrations of $\E$ and $\Ip$, 
%In this case study, 
%We consider the 
perturbation
$
\p_\I(x,y) = \mathtt{EandIp}(x,y)@0
$,
where function $\mathtt{EandIp}(x,y)$ is applied at the same time $0$,
%at which $\p_\I$ is applied (given by $@0$) 
and it simulates the addition of $x$ molecules of $\E$ and $y$ molecules of $\Ip$ to the mixture.
%through the following system of equations:
%\[
%\mathtt{changeEandIp}(x,y) = 
%\begin{cases}
%\ds(\E) = \ds(\E) + x \\
%\ds(\Ip) = \ds(\Ip) + y.
%\end{cases}
%\]
To measure the variation in the species $\I$, we use the rank function
$
\rho_\I(\ds) = \ds(\I)/\max(\I)
$
to collect the normalised number of molecules of $\I$, and the distance expression
$
\exp_\I = \always{[400,1000]}\sx{\rho^\I}
$
to evaluate the maximal difference in the concentration over the interval $[400,1000]$.
Robustness with respect to a specific variation is given by testing at time $0$ the following RobTL formula
\[
\varphi_{\I,x,y} = \Delta(\exp_\I, \p_\I(x,y)) \le \zeta
\]
where $\zeta \in [0,1]$ is a chosen tolerance.
%, and $\Delta(\exp_\I, \p_\I(x,y))$ is the evaluation of $\exp_\I$ between the nominal \traccione{} and its perturbation via $\p_\I(x,y)$ applied at $0$.
%As an example, i
 
In Fig.~\ref{fig:iso_distance}, we report the pointwise evaluation, in the interval $[200,1200]$, of the atomic distance $\sx{\rho_\I}$ between the nominal system and the ones obtained by applying, respectively, $\p_\I(0.001,100)$, $\p_\I(0.001,500)$ and $\p_\I(10,1000)$ in the left-hand figure, and $\p_\I(1,500)$, $\p_\I(10,100)$ and $\p_\I(50,300)$ in the right-hand figure.
The first three perturbations are the same used to study $\alpha$-robustness in~\cite{Nasti20}, where it is argued that the system, at steady state, is $0$-robust.
Here, we capture the tiny discrepancies between the nominal system and its perturbations, and conclude that, for $\zeta \ge 0.04$, the system is robust. 
