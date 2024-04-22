
The **repressilator** network consists in several genes forming a directed cycle of _negative interactions_.

# General setting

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

Then we have the following reactions:

* activation of the promoter, modelled by reaction $G_i$ -- $kon_{i}$ --> $AG_i$
* deactivation of the promoter, modelled by reaction $AG_i$ -- $koff_{i}$ --> $G_i$ 
* transcritpion, modelled by reaction $AG_i$ -- $s_{0,i}$ --> $X_i$ + $AG_i$
* translation, modelled by reaction $X_i$ -- $s_{1,i}$ --> Xi + $Z_i$
* mRNA degradation, modelled by reaction $X_i$ -- $d_{0,i}$ --> $\emptyset$
* protein degradation, modelled by reaction $Z_i$ -- $d_{1,i}$ --> $\emptyset$.

Clearly, $X_i$ and $Z_i$ are not conserved quantities, whereas $G_i$ and $AG_i$ satisfy the conservation relation $G_i$ + $AG_i$ = 1.
    
The value of $Z_1$, $Z_2$, $Z_3$ will impact on $kon_{1}$, $kon_{2}$, $kon_{3}$, thus realising gene interaction.
    
It holds that $koff_{i}$ >> $kon_{i}$ and $koff_{i}$ >> $d_{0,i}$, so that mRNA is transcribed in "burst".

    

   
    





## The properties we want to analyse