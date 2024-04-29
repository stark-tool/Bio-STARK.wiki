Stochastic simulation is fundamental in system biology, since it allows for capturing the effects of external interference and internal fluctuations on the behaviour of a system.
These _perturbations_ might be due to an unpredictable environment; to a dynamic, noisy, behaviour of the system itself; or even to the lack of knowledge on the exact behaviour of, e.g., a disease.
Moreover, the complex behaviour of systems arises from the interaction of their numerous components: malfunctioning or corruption of these interactions may originate in severe diseases, such as cancer or diabetes.

It is then crucial to study the effects of perturbations on a system, and whether the system maintains its nominal behaviour in spite of their presence.
We have introduced BIO-STARK with this exact purpose.


BIO-STARK is an extension of the tool [_STARK_](https://github.com/quasylab/jspear), which was proposed for the specification, analysis and verification of robustness properties of Cyber-Physical Systems (CPSs).

As in the case of STARK, the core of BIO-STARK is constituted by the [_evolution sequence model_](https://doi.org/10.46298/lmcs-19%283:2%292023) for the representation of the behaviour of systems, and on [_Robustness Temporal Logic_](https://arxiv.org/abs/2212.11158) (_RobTL_) for the specification of robustness properties. 

Differently from STARK, BIO-STARK bases on a _time points_ approach: time is continuous, systems evolve step-by-step consuming some quantity of time for each step, and we observe and compare them at fixed time points that are chosen parametrically with respect to a given _granularity_. 

In the bibliographical references reported at the end of this page, we have argued that, using the evolution sequence model, the study of robustness boils down to being able to measure both, the effect of **perturbations** on the behaviour of a given system, and the capability of a (perturbed) system to fulfill its original tasks.
To this end, we make use of a **distance over distributions on data states**, measuring their differences with respect to a given target, and then we exploit the operators of RobTL to analyse the evolution of this distance on the evolution sequences, while possibly taking into consideration _different objectives and perturbations in time_.




# The evolution sequence model in BIO-STARK

As in STARK, the basic idea behind the evolution sequence model is to model the _agents_ and the _environment_ as separate entities, and then model their interaction in terms of the changes that they induce on a shared _data space_ **D**. 
The environment is used in STARK to model the physical components of CPSs and is used in BIO-STARK to model biochemical reactions, intracellular behaviour, regulatory networks, biomolecular interactions, etc. The agents are used in STARK to model the cyber component of 
CPSs, and are used in BIO-STARK to model entities that aim to control the system, such as a therapy scheduling.
In STARK, the data space contains the values assumed by the _parameters_ and _variables_ necessary to represent the considered system.
In BIO-STARK, the data space contains also the variables that allow for managing time.

We call **system configuration** the tuple consisting of: 1) the set of internal states of the agents, 2) the set of functions constituting the environment, 3) the current state of the data space, called **data state** and represented by a mapping **d** from variables to values, and 4) the expression that evaluates on the data state and gives the time of the next computation step.

BIO-STARK bases on a time points approach, assuming step-by-step evolution of the system with each step consuming some quantity of time, and allowing for observing it time point-by-time point. Time points are defined by choosing a suitable granularity, which coincides with the distance between two time points.
In each computation step, the agents and the environment induce some changes on the data state providing thus a new data state at the next computation step. Those modifications are also subject to the presence of uncertainties, meaning that it is not always possible to determine exactly the values assumed by data at the next computation step. Hence, we model the changes induced at each computation step as a probability measure on the attainable data states. 
More precisely, a single computation step starts with the agents that induce some instantaneous changes on the data state, then the environment induces some changes on the data state consuming some quantity of time. Also the consumed quantity of time is uncertain, therefore it is modelled as a probability measure.
Observations are done every time the computation step consumes an amount of time that implies the crossing of a time point.

The behaviour of the system is then entirely expressed by its **evolution sequence**, i.e., the sequence of probability measures over the data states obtained at each time point.


## Modelling the data space

We define the data space by means of two kind of variables.

We have four variables allowing for managing time, namely:
* _timeStep_, representing the last time point that was reached; 
* _timeReal_, representing the total time elapsed since the beginning of the computation; 
* _timeDelta_, representing the duration of the current computation step; 
* _granularity_, representing the chosen granularity, i.e., the time interval between time points,

Then we have and a _finite_ set $\mathrm{Var}$ of variables carrying all quantities of the system, such as the number of molecules of a given species or the constant rate of a reaction.
Without loosing generality, we can assume that each variable $x$ takes values over some domain $D_x$ that is either a finite set, or a compact subset of $\mathbb{R}$.
Moreover, as the set of variables is finite, we can always assume it to be ordered.

Elements in a data space are then $(n+4)$-ples of the form $(t_1,\dots,t_4,v_1,\dots,v_n)$, with $v_i \in D_{x_i}$, which can be also identified by means of functions from { _timeStep_, _timeReal_, _timeDelta_, _granularity_ } $\cup$ $\mathrm{Var}$ to $\mathbb{R}$, with $\mathbf{d}(x) \in D_x$ for all $x \in \mathrm{Var}$. 
Each function $\mathbf{d}$ identifies a particular configuration of the data in the data space, and it is thus called a **data state**.


## Modelling the agents

We introduce a simple process calculus allowing us to specify the behaviour of agents that interact with a data state in a given environment.

$$P ::= (\overline{e} \text{ <- } \overline{x}).P_1 \text{ } | \text{ } \text{ if } [e] P_1 \text{ else } P_2 \text{ } | \text{ } \sum_{i \in I} r_i \cdot P_i \text{ } | \text{ } P_1 ||_r P_2 \text{ } | \text{ } P_1 || P_2 \text{ } | \text{ } A$$

$$e ::= v \in \mathbb{R} \text{ } | \text{ } x \in \mathrm{Var} \text{ } | \text{ } op_{k}(e_1,\ldots,e_k)$$

where $P,P_i$ range over processes, $e,e_i$ range over expressions, $r,r_i,\ldots$ range over probability weights in $[0,1]$, $I$ is finite, $A$ ranges over process variables, and $op_k$ indicates a measurable operator $\mathbb{R}^{k}\rightarrow \mathbb{R}$.
We assume that for each process variable $A$ we have a single definition $A \stackrel{\mathit{def}}{=} P$. 
Moreover, we require that $\sum_{i \in I} r_i =1$, and that $\mathrm{var}(P_1) \cap \mathrm{var}(P_2) = \emptyset$ for any process $P_1 || P_2$, where $\mathrm{var}(P)$ is the set of variables occurring in $P$.
Finally, $\overline{e}$ denotes a sequence of expressions, and $\overline{x}$ a sequence of variables.

* In a single action a process can read and update a set of state variables. This is done via _prefix_ $(\overline{e} \text{ <- } \overline{x}).P$ that first evaluates the sequence of expressions $\overline{e}$ in the current data state, and then assigns the results to sequence of variables $x$, which are stored in the data state and evolve according to the environment before being available at next step, when the process will behave as $P$.
We use $\surd$ to denote the empty prefix, i.e., the prefix in which the sequences $\overline{e}$ and $\overline{x}$ are empty, meaning that, in the current time step, the process does not read or update variables.

* Process $\text{if } [e] P_1 \text{ else } P_2$ behaves either as $P_1$, if $e$ evaluates to $1$, or as $P_2$, if $e$ evaluates to $0$.

* Then, $\sum_{i\in I}r_i \cdot P_i$ is the _generative probabilistic choice_: it has probability $r_i$ to behave as $P_i$.

* The _generative probabilistic interleaving_ construct $P_1 ||_r P_2$ lets the two argument processes to interleave their actions, where at each step the first process moves with probability $r$ and the second with probability $(1-r)$.

* We also provide a _synchronous parallel composition_ construct $P_1 || P_2$ that lets the two arguments perform their actions in a synchronous fashion, provided $P_1$ and $P_2$ do not modify the same variables.

* Finally, process variable $A$ allows us to specify recursive behaviours by equations of the form $A \stackrel{\text{def}}{=} P$.
To avoid Zeno behaviours we assume that all occurrences of process variables appear guarded by prefixing constructs in $P$. 

### Effects on the data state

Actions performed by a process can be abstracted in terms of the **effects** they have on the data state, i.e., via _substitutions_ of the form $\theta = [x_{i_1}\leftarrow v_{i_1},\ldots, x_{i_k}\leftarrow v_{i_k}]$, also denoted by $\overline{x}\leftarrow \overline{v}$ for $\overline{x}=x_{i_1},\ldots,x_{i_k}$ and $\overline{v}=v_{i_1},\ldots,v_{i_k}$. 
Notice that variables modelling time are not considered by effects.
Since process operations on data and expressions are assumed to be measurable, we can model the effects as measurable functions $\theta \colon D \to D$ such that $\theta(\mathbf{d}) = \mathbf{d}[\overline{x}=\overline{v}]$ whenever $\theta = \overline{x} \leftarrow \overline{v}$.
We denote by $\Theta$ the set of effects.
The behaviour of a process can then be defined by means of a function $\mathsf{pstep}$ that given a process $P$ and a data state $\mathbf{d}$ yields a discrete distribution over the pairs effect-process.


## Modelling the environment

To model the action of the environment on data we use a mapping $\mathcal{E}$ taking a data state to a distribution over data states.

Due to the interaction with the program, in our model the probability induced by $\mathcal{E}$ at the next step **depends only** on the current state of the data space.
It is then natural to assume that the behaviour of the environment is modelled as a discrete time Markov process, and to define function $\mathcal{E}$ we only need the initial distribution on data states.

Since the environment is an ensemble of physical phenomena, it is represented by a system of equations of the form $x' = f(x)$, for $x \in \mathrm{Var}$, and thus with the obvious syntax.
Hence, for simplicity, we do not explicitly present a syntactic definition of the environment, but we model it directly as a function over data states.  

## Modelling evolution of time

To model the time consumed by a single computation step, we use a _time evolution_ expression, which maps a data state to a distribution over time values. 

## Evolution sequences

We call _configuration_ the tuple $(P,\mathbf{d},\mathcal{E},\mathcal{te})$ consisting of the current state of the agents $P$, the current data state $\mathbf{d}$, the environment $\mathcal{E}$ and the time evolution $\mathcal{te}$.

As the agents-environment interplay can be observed only in the changes they induce on the data states, we define the *evolution sequence* of a configuration as the sequence of distributions over data states that are reached by it, time-point-by-time-point. 




# Distances over evolution sequences

In most application contexts, we have that the observation of the behaviour of the system can be expressed in a purely data-driven fashion.
We capture it by **rank functions**, assigning a rank to each data state and, consequently, to each configuration.
These ranks are then used to define a **ground distance on data states**, expressing how much a data state differs from another with respect to the point of view identified by the rank.
We then use **distance expressions** to extend this ground distance to distributions and evolution sequences. 

In particular, in some contexts rank function can be used to express any difference between the desired value of some parameters of interest and the data actually obtained, which can be interpreted as a flaw in the behaviour of the system.
In this case we may name rank functions as **penalty functions** and use them to define a **ground hemidistance on data states**, expressing how much a data state is worse than another with respect to the task identified by the penalty. 




## Rank functions

To capture how well a system is fulfilling a particular task, we use a **rank function** $\rho \colon \mathbf{D} \to [0,1]$, i.e., a continuous function that assigns to each data state $\mathbf{d}$ a rank in $[0,1]$ expressing an observation on the status of the system.

We can then use a rank function $\rho$ to obtain a **distance on data states**, i.e., the following $1$-bounded _metric_:

$$m_{\rho,\tau}(d_1,d_2) = |\rho_{\tau}(d_2) - \rho_{\tau}(d_1)|$$

We use the term **penality function** if the rank function expresses 
how far the values of the parameters of interest (i.e., related to the considered task) in $\mathbf{d}$ are from their desired ones.
In this case, $\rho(\mathbf{d}) = 0$ if $\mathbf{d}$ respects all the parameters. 
Moreover, function $\rho$ is used to obtain a **hemidistance on data states**, i.e., the following $1$-bounded _hemimetric_:

$$m_{\rho,\tau}(d_1,d_2) = \max (\rho_{\tau}(d_2) - \rho_{\tau}(d_1), 0)$$

$m_{\rho,\tau}(\mathbf{d}_1,\mathbf{d}_2)$ expresses how much $\mathbf{d}_2$ is _worse_ than $\mathbf{d}_1$ according to the parameters that are of of interest at time $\tau$.


## Distance over distributions

We now need to lift the (hemi)metric $m_{\rho,\tau}$ to a (hemi)metric over distributions over data states.
To this end, we use the Wasserstein lifting:

$$W(m_{\rho,\tau})(\mu,\nu) = \inf_{c \in C(\mu,\nu)} \int_{D \times D} m_{\rho,\tau}(d,d') \partial c(d,d')$$

where $C(\mu,\nu)$ is the set of the _couplings_ of $\mu$ and $\nu$, namely the set of distributions $c$ over the product space having $\mu$ and $\nu$ as left and right marginal, respectively, namely $c(\mathbb{D} \times \mathbf{D}) = \mu(\mathbb{D})$ and $c(\mathbf{D} \times \mathbb{D}) = \nu(\mathbb{D})$.



## Distance expressions

Now that we have a way to measure the distance between two distributions over data states, we can define distances between evolution sequences.
To this end, we introduce a simple language for the specification of distance expressions:

$$\mathtt{exp} ::= \text{ } <^{\rho} \text{ } | \text{ } >^{\rho} \text{ } | \text{ } F^{I} \mathtt{exp} \text{ } | \text{ } G^{I} \mathtt{exp} \text{ } | \text{ } \mathtt{exp} U^{I} \mathtt{exp} \text{ } | \text{ } \min (\mathtt{exp}, \mathtt{exp}) \text{ } | \text{ } \max (\mathtt{exp}, \mathtt{exp}) \text{ } | \text{ } \sum_{k \in K} r_k \cdot \mathtt{exp}_k \text{ } | \text{ } \sigma(\mathtt{exp},\bowtie \zeta)$$

We use expressions $\mathtt{exp}$ to define distances between two evolution sequences, $S_1,S_2$, starting from a given time step, $\tau$:

* _Atomic expressions_ $<^{\rho}$ and $>^{\rho}$ are used to evaluate the distance between two distributions, at a given time point, with respect to the rank function $\rho$.
Specifically: 
$$<^{\rho}(S_1,S_2,\tau) = W(m_{\rho,\tau})(S_{1}^{\tau},S_{2}^{\tau})$$ 
$$>^{\rho}(S_1,S_2,\tau) = W(m_{\rho,\tau})(S_{2}^{\tau},S_{1}^{\tau})$$ 
where $S_x^\tau$ denotes the distribution reached at time point $\tau$ in the evolution sequence $S_x$.
We remark that if the ground distance $m_{\rho,\tau}$ is a hemimetric, then, in general the results of the computation of the two atomic expressions will be different (as hemimetrics are pseudometrics that are not necessarily symmetric).
On the contrary, if the ground distance $m_{\rho,\tau}$ is a metric, then symmetry implies that the results given by the two atomic expressions will be the same.

* Then we provide three _temporal expression_ operators, namely $F^{I}$, $G^{I}$ and $U^{I}$, allowing for the evaluation of minimal and maximal distances over a given time-points interval.
Specifically:

$$F^{I}\text{ } \mathtt{exp} (S_1,S_2,\tau) = \min_{t \in I + \tau} \mathtt{exp}(S_1,S_2,t);$$

$$G^{I}\text{ } \mathtt{exp} (S_1,S_2,\tau) = \max_{t \in I + \tau} \mathtt{\exp}(S_1,S_2,t);$$

$$\mathtt{exp}1 \text{ } U^{I} \text{ } \mathtt{exp}2 (S_1,S_2,\tau) = \min_{t \in I + \tau} \max ( \mathtt{exp}2(S_1,S_2,t), \max_{t' \in I+\tau, t'< t} \mathtt{exp}1(S_1,S_2,t') ).$$


* The $\mathtt{min},\mathtt{max}$ and _convex combination_ $\sum_{K} w_k$ operators allow us to evaluate the corresponding mathematical functions over expressions.

* Finally, the _comparison operator_ $\sigma(\mathtt{exp},\bowtie \zeta)$ returns a value in $\{0,1\}$ used to establish whether the evaluation of $\mathtt{exp}$ is in relation $\bowtie$ with the threshold $\zeta$.
Specifically: 

$$
\sigma(\mathtt{exp},\bowtie \zeta)(S_1,S_2,\tau) = 
\begin{cases}
0 & \text{ if } \mathtt{\exp}(S_1,S_2,\tau) \bowtie \zeta, \\
1 & \text{ otherwise.}
\end{cases}
$$ 

Summarising, by means of expressions we can measure the differences between evolution sequences with respect to various observations (rank functions) or tasks (penalty functions), and temporal constraints (temporal operators in the expressions).



# Perturbations

We use a **perturbation** to represent the effects of unpredictable, unreliable events on the current state of the system.
Hence, we model it as a function that maps a data state into a distribution over data states.
To account for possibly repeated, or different effects in time of a single perturbation, we make their definition also time-dependent.
Informally, we can think of a perturbation function as a list of mappings in which the $i$-th element describes the effects at time point $i$.

To model perturbations, we offer the following simple language:

$$
\mathtt{p} ::= \text{ } \mathtt{nil} \text{ } | \text{ } \mathtt{f}@\tau \text{ } | \text{ } \mathtt{p}_1 ; \mathtt{p}_2 \text{ } | \text{ }
\mathtt{p}^n
$$

where:
* $\mathtt{nil}$ is the perturbation with _no effects_;

* $\mathtt{f}@\tau$ is an _atomic perturbation_, i.e., a function $\mathtt{f}$ that maps a data state to a distribution over data states, and that is applied precisely after $\tau$ time points from the current instant;

* $\mathtt{p}_1 ; \mathtt{p}_2$ is a _sequential perturbation_, i.e., perturbation $\mathtt{p}_2$ is applied at the time point subsequent to the (final) application of $\mathtt{p}_1$;

* $\mathtt{p}^n$ is an _iterated perturbation_, i.e., perturbation $\mathtt{p}$ is applied for a total of $n$ times.

Given the specification of a perturbation, its effects on the current data state are obtained by means of two functions: $\mathsf{effect}(\mathtt{p})$, that describes the effect of $\mathtt{p}$ at the current time point, and $\mathsf{next}(\mathtt{p})$, that identifies the perturbation that will be applied at the next time point.
Both functions are defined inductively on the structure of perturbations.

$$
\mathsf{effect}(\mathtt{nil}) = \mathtt{id}
$$

$$
\mathsf{effect}(\mathtt{f}@\tau) = 
\begin{cases}
\mathtt{id} & \text{ if } \tau>0, \\
\mathtt{f} & \text{ if } \tau=0
\end{cases}
$$

$$
\mathsf{effect}(\mathtt{p}^n) = \mathsf{effect}(\mathtt{p})
$$

$$
\mathsf{effect}(\mathtt{p}_1; \mathtt{p}_2) = \mathsf{effect}(\mathtt{p}_1)
$$

$$
\mathsf{next}(\mathtt{nil}) = \mathtt{nil}
$$

$$
\mathsf{next}(\mathtt{f}@\tau) = 
\begin{cases}
\mathtt{f}@(\tau-1) & \text{ if } \tau>0, \\
\mathtt{nil}  & \text{ otherwise}
\end{cases}
$$

$$
\mathsf{next}(\mathtt{p}^n) =
\begin{cases}
\mathsf{next}(\mathtt{p});\mathtt{p}^{n-1} & \text{ if } n>0,\\
\mathtt{nil}  & \text{ otherwise}
\end{cases}
$$

$$
\mathsf{next}(\mathtt{p}_1; \mathtt{p}_2) = 
\begin{cases}
\mathsf{next}(\mathtt{p}_1); \mathtt{p}_2 & \text{ if } \mathsf{next}(\mathtt{p}_1) \neq \mathtt{nil}, \\
\mathtt{p}_2 & \text{ otherwise.}
\end{cases}
$$



# The Robustness Temporal Logic

We have introduced RobTL as the first logic allowing one to express _temporal properties of distances_ over systems behaviours.
This is made possible by using atomic propositions of the form $\Delta(\mathtt{exp},\mathtt{p}) \bowtie \eta$ to evaluate the distance between an evolution sequence and its perturbed version at a given time point, where the distance is specified by an expression $\mathtt{exp}$ and the perturbation is specified by a perturbation function $\mathtt{p}$, and to compare it with the threshold $\eta$.
Then, we combine atomic propositions with classic Boolean and temporal operators, in order to extend these evaluations to the entire evolution sequence.

Hence, there are three main components constituting RobTL formulae: 
* the language to specify _distance expressions_;
* the language to specify _perturbations_;
* classic Boolean and temporal operators to specify requirements on the _evolution of distances in time_.

$$
\varphi :: = \text{ } \top \text{ } | \text{ } \Delta(\mathtt{exp},\mathtt{p}) \bowtie \eta \text{ } | \text{ } \neg \varphi \text{ } | \text{ } \varphi_1 \wedge \varphi_2 \text{ } | \text{ } \varphi_1 U^{I} \varphi_2
$$

Let $S$ be an evolution sequence, and $\tau$ a time step.
The satisfaction relation $\models$ is defined inductively on the structure of formulae as:

* $S,\tau \models \top$ for all $S,\tau$;

* $S,\tau \models \Delta(\mathtt{exp},\mathtt{p}) \bowtie \eta$ if and only if $\mathtt{exp}(S,S_{|_{\mathtt{p},\tau}},\tau) \bowtie \eta$ 
  * where $S_{|_{\mathtt{p},\tau}}$ is the evolution sequence that we obtain by applying the perturbation $\mathtt{p}$ to $S$ at time point $\tau$;

* $S,\tau \models \neg \varphi$ if and only if $S,\tau \not\models \varphi$;

* $S,\tau \models \varphi_1 \wedge \varphi_2$ if and only if $S,\tau \models \varphi_1$ and $S,\tau \models \varphi_2$;

* $S,\tau \models \varphi_1 U^{I} \varphi_2$ if and only if there is a $\tau' \in I+\tau$ such that 
  * $S,\tau' \models \varphi_2$ and 
  * for all $\tau'' \in I+\tau, \tau''<\tau'$ it holds that $S,\tau'' \models \varphi_1$, where, for $I = [a,b]$, we let $I + \tau = \[a+\tau, b+\tau\]$.

### A note on temporal operators and time points

We remark that:

* The temporal operators in the logic determine, together with the time point at which we evaluate the formula, the time point at which the perturbation is applied to the given evolution sequence, as well as the time point at which we start the evaluation of the distance.

* The temporal operators in the distance expressions allow us to evaluate, and compare, the distance between the evolution sequence at different time points, but they never affect the time point at which perturbations are applied.



# Bibliographical references

If you want to discover more about the theoretical foundations of STARK, the following papers might be of interest to you:

* [STARK: A Software Tool for the Analysis of Robustness in the unKnown environment](https://drive.google.com/file/d/1mW1gIQLxNe-er-BmkEnB_7GxSiRXv-Y5/view?usp=share_link), Valentina Castiglioni, Michele Loreti and Simone Tini, Proceedings of COORDINATION 2023, Lecture Notes in Computer Science vol. 13908, pages 115-132, [https://doi.org/10.1007/978-3-031-35361-1_6](https://doi.org/10.1007/978-3-031-35361-1_6), 2023

* [A framework to measure the robustness of programs in the unpredictable environment](https://arxiv.org/abs/2111.15319), Valentina Castiglioni, Michele Loreti and Simone Tini. Logical Methods in Computer Science, vol. 19(3), [https://doi.org/10.46298/lmcs-19(3:2)2023](https://doi.org/10.46298/lmcs-19%283:2%292023), 2023.

* [RobTL: A Temporal Logic for the Robustness of Cyber-Physical Systems](https://arxiv.org/abs/2212.11158), Valentina Castiglioni, Michele Loreti, and Simone Tini. 

* [DisTL: A Temporal Logic for the Analysis of the Expected Behaviour of Cyber-Physical Systems](https://drive.google.com/file/d/1SWZoBb9pBcmcOggB1xNbP4DW430i2iXW/view?usp=sharing), Valentina Castiglioni, Michele Loreti and Simone Tini. Proceedings of ICTCS 2023, CEUR Workshop Proceedings, vol. 3587, pages 15-30, 2023.

* [How Adaptive and Reliable is your Program?](https://drive.google.com/file/d/1Lt45b-Oz2NjBbDlF55v3jpVUoKMTnMDQ/view?usp=sharing), Valentina Castiglioni, Michele Loreti and Simone Tini, Proceedings of FORTE 2021, Lecture Notes in Computer Science vol. 12719, pages 60-79, [https://doi.org/10.1007/978-3-030-78089-0_4](https://doi.org/10.1007/978-3-030-78089-0_4), 2021