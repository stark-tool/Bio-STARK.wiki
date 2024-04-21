
The **repressilator** network consists in several genes forming a directed cycle of _negative interactions_.

# General setting

## Description of the system

Following [Herbach et al.](https://bmcsystbiol.biomedcentral.com/articles/10.1186/s12918-017-0487-0), we model the regulatory network as follows: 
* we adopt the "two state model" of gene expression, where the gene promoter can be either active or inactive, 
* we consider both mRNA molecules, which can be transcribed only during the active period, and proteins,
* we specify the system by means of chemical reactions.

We model a network with 3 genes.

For $i=1, 2, 3$ we have the following variables that will allow us to model the status of such a kind of system:
* $G_i$: models the inactive promoter, $G_i$ is 1 if the promoter is inactive, otherwise $G_i$ is 0.
* $AG_i $: models the active promoter, $AG_i$ is 1 if the promoter is active, otherwise $AG_i$ is 0. 
* $X_i$: amount of mRNA molecules.
* $Z_i$: amount of proteins.
* $kon_{i}$: rate constant of gene i activation
* $koff_{i}$ : rate constant of gene i deactivation
* $s_{0,i}$ : rate constant of transcription
* $s_{1,i}$ : rate constant of translation
* $d_{0,i}$ : rate constant of mRNA degradation
* $d_{1,i}$ : rate constant of protein degradation.

Then we have the following reactions:

* activation of the promoter, modelled by reaction $G_i$ -- $kon_{i}$ --> $AG_i$.
* deactivation of the promoter, modelled by reaction $AG_i$ -- $koff_{i}$ --> $G_i$ ,
* transcritpion, modelled by reaction $AG_i$ -- $s_{0,i}$ --> $X_i$ + $AG_i$,
* translation, modelled by reaction $X_i$ -- $s_{1,i}$ --> Xi + $Z_i$,
* mRNA degradation, modelled by reaction $X_i$ -- $d_{0,i}$ --> empty set,
* protein degradation, modelled by reaction $Z_i$ -- $d_{1,i}$ --> empty set.

Clearly, it always holds that: $G_i$ + $AG_i$ = 1.

    It holds that koffi >> koni and koffi >> d0i, so that mRNA is transcribed in "burst".

    

    SPECIFYING THE TWO STATE MODEL OF THE REPRESSILATOR WITH CHEMICAL REACTIONS

    As in "Herbach et al: ''Inferring gene regulatory networks from single-cell data: a mechanistic approach'',
    BMC Systems Biology (2017) 11:105", we use chemical reactions for specifying the repressilator in the two state
    model approach.
    In particular, reactions model the following dynamics:
    - activation of the promoter, modelled by reaction $G_i$ -- $kon_{I}$ --> $AG_i$
    - deactivation of the promoter, modelled by reaction AGi -- koffi --> Gi,
    - transcritpion, modelled by reaction AGi -- s0i --> Xi + AGi,
    - translation, modelled by reaction Xi -- s1i --> Xi + Zi,
    - mRNA degradation, modelled by reaction Xi -- d0i --> empty set,
    - protein degradation, modelled by reaction Zi -- d1i --> empty set.
    Therefore, for each gene we have 6 reactions.
    Clearly, Xi and Zi are not conserved quantities, whereas Gi and AGi satisfy the conservation relation Gi + AGi = 1.
    The value of Z1, Z2, Z3 will impact on kon1, kon2, kon3, thus realising gene interaction.





## The properties we want to analyse