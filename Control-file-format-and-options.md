## Imap file

The imap file consists of **two-columns and is used to assign the samples to species** (surjective mapping). In the first column of the file are the names of the samples followed by the species name they correspond to. Each sample name needs to be the same across loci. 

The **Imap file format** is as follows:
```
SampleName1  SpeciesName
SampleName2  SpeciesName
SampleName3  SpeciesName
SampleName4  SpeciesName
SampleName5  SpeciesName
.
.
```
The delimiter between `SampleName` and `SpeciesName` may be space(s), tab(s) or a mixture of the two characters. 

See the [Imap file](https://raw.githubusercontent.com/bpp/bpp-tutorial/master/data/phryno5s.Imap.txt) for the Horned Lizards.


## Sequence file

BPP takes as input a **single file containing all aligned loci of a dataset**. In this file, the alignments are arranged one after the other, in contrast to other phylogenetic software that usually concatenate them one next to the other.

The **sequence file format** is as follows:

```
[#SEQUENCES_LOCUS1] [#ALIGNMENT_SITES_LOCUS1]

SequenceNameA^SampleName1     GGAGCCAACAGAGTTTAACGTTCT...
SequenceNameB^SampleName2     GGAGCCAACAGAGTTTAACATTCT...
SequenceNameC^SampleName3     GGAGCCAACAGAGTTTAACGTTCT...
SequenceNameD^SampleName4     GGAGCCAACAGAGTTTAACGTTCT...
SequenceNameE^SampleName5     GGAGCCAACAGAGTTTAACGTTCT...
.
.

[#SEQUENCES_LOCUS2] [#ALIGNMENT_SITES_LOCUS2]

SequenceNameA^SampleName1     TCCCTTTCTCGGGCATTG...
SequenceNameB^SampleName2     TCCCTTTCTCGGGCATTG...
SequenceNameB^SampleName3     TCCCTTTCTCRGGCATTG...
SequenceNameC^SampleName4     TCCCTTTCTCGGGCATTG...
SequenceNameD^SampleName5     TCCCTTTCTCGGGCATTG...
.
.
```
The `SampleNameX` tags refer to the particular individual animals sequenced for this locus and correspond to the `SampleNameX` in the Imap file. The `SequenceNameX` labels may be codes for the particular sequence and are ignored by the program. 

Omitting sequence labels also constitutes a valid format:
```
[#SEQUENCES_LOCUS1] [#ALIGNMENT_SITES_LOCUS1]

^SampleName1     GGAGCCAACAGAGTTTAACGTTCT...
^SampleName2     GGAGCCAACAGAGTTTAACATTCT...
^SampleName3     GGAGCCAACAGAGTTTAACGTTCT...
^SampleName4     GGAGCCAACAGAGTTTAACGTTCT...
^SampleName5     GGAGCCAACAGAGTTTAACGTTCT...
.
.
```

## Control file

```bash
# Seed for the random number generator (-1 selects a random seed)
seed =  -1

# input and output files
seqfile  = ../phryno.txt           # sequence file (per-locus alignments)
Imapfile = ../phryno5s.Imap.txt    # assignments of samples to species
outfile  = out.txt                 # output log file
mcmcfile = mcmc.txt                # file to log mcmc samples

# Selection of analysis type by setting options "speciesdelimitation" and "speciestree"
# A00 - estimation of parameters on fixed phylogeny
# A10 - species delimitation using a guide tree
# A01 - species tree inference
# A11 - joint species tree inference and species delimitation

# enable species delimitation (two available algorithms):
# speciesdelimitation = 0          # species delimitation disabled (default)
# speciesdelimitation = 1 0 2      # species delimitation algorithm 0 finetune (e)
speciesdelimitation = 1 1 2 0.5    # species delimitation algorithm 1 finetune (a m)

# enable species tree inference
speciestree = 1

# specification of: # of species, whitespace-separated list of species
# followed by max number of sequences for each species at a locus,
# and a starting (fixed for A00 and A10) species tree
species&tree = 5  NCA SCA NBC CBC SBC
                  18  44  20  34  20
                 (((NCA,(SCA,NBC)),CBC),SBC);
#                ((NCA, ((SCA, NBC), CBC)), SBC);
#                (((NCA, SCA), (NBC, CBC)), SBC);


usedata = 1      #  0: do no use data (prior); 1: use sequence data
nloci = 2        # number of data sets (alignments) in seqfile

cleandata = 0    # remove sites with ambiguity data (1:yes, 0:no)?

# species model prior (four potential priors: 0,1,2,3)
# Method A01 (species tree inference) uses speciesmodelprior = 1
# Method A10 (species delimitation with a fixed guide tree) uses either speciesmodelprior=0,1
# Method A11 (joint species delimitation and species tree inference) uses either speciesmodelprior=0,1,2,3
speciesmodelprior = 1         * 0: uniform labeled histories; 1:uniform rooted trees

# theta and gamma priors
#thetaprior = 3 0.004 e       # Inverse-Gamma(a, b) for theta
#tauprior   = 3 0.004         # Inverse-Gamma(a, b) for root tau
thetaprior = gamma 2 1000     # Gamma(a,b) for theta
tauprior   = gamma 2 1000     # Gamma(a,b) for root tau

# auto-tune step-length parameters during burnin (1: yes, 0: no)
# Potentially, followed by a colon and starting values (otherwise defaults are used)
finetune = 1
# finetune = 1: .01 .0001 .005 .0005 .2 .01 .01 .01  # GBtj, GBspr, theta, tau, mix, locusrate, ...

# binary flags on what to log
print = 1 0 0 0    # MCMC samples, locusrate, heredity scalars, Gene trees

# MCMC chain information
# Total chain length is: burnin + sampfreq*nsample
# First burnin samples are discarded, then we log every sampfreq-th sample
burnin = 8000       # discard first 8000 steps
sampfreq = 2        # log sample every 2nd step (after burnin)
nsample = 100000    # number of samples to log in mcmcfile

# threads
# threads = 2          # threads = threads
threads = 2 1 1        # threads = threads starting_core step
```

### Species delimitation algorithms

We have two rj-MCMC algorithms for species delimitations which can be activated using the `speciesdelimitation` option.

![](https://github.com/bpp/bpp-tutorial/blob/master/figs/delimitations.png)

Both use split and join functions of collpasing or splitting populations. 

```
speciesdelimitation = 1 0 2       # species delimitation algorithm 0 finetune (e)
speciesdelimitation = 1 1 2 0.5   # species delimitation algorithm 1 finetune (a m)
```

The two algorithms differ in the way the "Split" move is carried out. A *joined* (or *collapsed*) can be split if either
it is the root, or its mother node is already split.
Suppose a node i is selected for splitting. The split move changes the current species-delimitation model which includes parameter &theta;<sub>i</sub> into a new delimitation model with parameter &theta;<sub>i</sub> <sup>&ast;</sup> and the additional parameters &tau;<sub>i</sub><sup>&ast;</sup>, &theta;<sub>j</sub><sup>&ast;</sup> and &theta;<sub>k</sub><sup>&ast;</sup>

<img src="https://raw.githubusercontent.com/bpp/bpp-tutorial/master/figs/thetaSplit.png" alt="drawing" width="480"/>

The parameters of the two algorithms affect how the values for &theta;<sub>j</sub><sup>&ast;</sup> and &theta;<sub>k</sub><sup>&ast;</sup> are proposed. The algorithms make use of three random variables *u<sub>1</sub>*, *u<sub>2</sub>* and *u<sub>3</sub>* to achieve dimension matching from parameters (&theta;<sub>i</sub>, u<sub>1</sub>, u<sub>2</sub>, u<sub>3</sub>) to (&theta;<sub>i</sub><sup>&ast;</sup>, &tau;<sub>i</sub><sup>&ast;</sup>,&theta;<sub>j</sub><sup>&ast;</sup>,&theta;<sub>k</sub><sup>&ast;</sup>). The table below shows how &theta; values are mapped:

| #               |  <img src="https://latex.codecogs.com/svg.latex?\Large&space;\theta_j^*" title="\Large \theta_j^*" />          | <img src="https://latex.codecogs.com/svg.latex?\Large&space;\theta_k^*" title="\Large \theta_k^*" />           |  Typical values  |
| :-------------: | :-------------------: | :-------------------: | :----------------: |
| **Algorithm 0** | <img src="https://latex.codecogs.com/svg.latex?\Large&space;\theta_j^* = \theta_i e^{\epsilon(u_2-0.5)}" title="\Large \theta_j^* = \theta_i e^{\epsilon(u_2-0.5)}" />  |  <img src="https://latex.codecogs.com/svg.latex?\Large&space;\theta_k^* = \theta_i e^{\epsilon(u_2-0.5)}" title="\Large \theta_k^* = \theta_i e^{\epsilon(u_3-0.5)}" />                |  &epsilon; = 1,2,5,10,20 |
| **Algorithm 1** | <img src="https://latex.codecogs.com/svg.latex?\Large&space;\theta_j^* \sim \Gamma(\alpha, \alpha / (m\theta_i))" title="\Large \theta_j^* \sim \Gamma(\alpha, \alpha / (m\theta_i))" />  |  <img src="https://latex.codecogs.com/svg.latex?\Large&space;\theta_k^* \sim \Gamma(\alpha, \alpha / (m\theta_i))" title="\Large \theta_k^* \sim \Gamma(\alpha, \alpha / (m\theta_i))" /> | &alpha;=1,1.5,2 and m=0.5,1,2 |


**It is advisable to run the same analysis at least twice using both algorithms.**


### Species model prior

BPP uses a Bayesian model-selection framework to evaluate different models of species phylogenies and species delimitations. Therefore, we specify prior probabilities for the models (species trees) to be compared. The four priors for the `speciesmodelprior` are:
* **0** : Assigns **equal probabilities to labeled histories** (rooted trees with internal nodes ordered by age)
* **1** : Assigns **equal probabilities to rooted species trees**
* **2** : Assings **equal probabilities for the number of delimited species** (that is, 1/s each for
1, 2, . . . , s delimited species given s populations) and divides up the probability for any
specific number of species among the compatible models of species delimitation and species
phylogeny in proportion to the number of compatible label histories.
* **3** : Same as Prior 2 but instead divides the probability among the compatible models uniformly.

**Note: Priors 0 and 1 can be used in three analyses types (A01,A10,A11) while Priors 2 and 3 may be used only for A11 (joint species tree estimation and species delimitation).**

The figure below shows all 18 labelled histories for four taxa. Note that in the coalescent process, symmetric (balanced) rooted trees have roughly twice the probability of appearance compared to the remaining trees. For example, the balanced tree `((a,b),(c,d));` may appear twice: with (a,b) coalescing before (c,d) or after.

![](https://github.com/bpp/bpp-tutorial/blob/master/figs/fig-trees4s.jpg)

The table below enumerates the number of possible species, delimitations, trees and guide trees, given four populations.

| # Species | # Delimitations | # Trees  | # Guide trees | Product  |
| :-------: | :-------------: | :------: | :-----------: | :------: |
|     1     |    1  (ABCD)    |    1     |      15       |    15    |
|     2     |    4  (A-BCD)   |    1     |       3       |    12    |
|           |    3  (AB-CD)   |    1     |       1       |     3    |
|     3     |    6  (A-B-CD)  |    3     |       1       |    18    |
|     4     |    1  (A-B-C-D) | 15 or 18 |       1       | 15 or 18 |

The **# Delimitations** column indicates the number and format of delimitations. For example, for three species we have 6 delimitations: A-B-CD, A-C-BD, A-D-BC, B-C-AD, B-D-AC, C-D-AB.

Priors on the number of species:
| # Species | Prior 0               | Prior 1               | Prior 2        | Prior 3        |
| :-------: | --------------------: | --------------------: | -------------: | -------------: |
|     1     | 15/66 = **0.227**     | 15/63 = **0.238**     | 1/4 = **0.25** | 1/4 = **0.25** |
|     2     | (12+3)/66 = **0.227** | (12+3)/63 = **0.238** | 1/4 = **0.25** | 1/4 = **0.25** |
|     3     | (6*3)/66 = **0.273**  | (6*3)/63 = **0.286**  | 1/4 = **0.25** | 1/4 = **0.25** |
|     4     | 18/66 = **0.273**     |  15/63 = **0.238**    | 1/4 = **0.25** | 1/4 = **0.25** |

We then use these probabilities to calculate the prior probabilities on delimitations. For example, considering Prior 2. We have a probability of 0.25 for 2 species. There are 15 delimitation models in total for 2 species. The probability for a delimitation model of the form (A-BCD) is thus `0.25*3/15=0.05`, while the probability for the form (AB-CD) is `0.25*1/15 = 0.0167`.

### Priors on theta and tau

All &theta; parameters (both modern and extinct ancestral species) in the MSC model are assigned one of the following four available priors:

```
thetaprior = gamma a b          # Gamma(a,b) 
thetaprior = invgamma a b e     # Inverse-Gamma(a,b) with estimation of theta
thetaprior = invgamma a b       # Inverse-Gamma(a,b) with integrated-out theta
thetaprior = beta p q min max   # Beta(p,q,min,max)
```

The prior for the the root node &tau; is:
```
tauaprior = gamma a b           # Gamma(a,b)
tauprior  = invgamma a b        # Inverse-Gamma(a,b)
```
In our demo, we use a diffuse prior by setting the shape a=2, and we adjust the rate parameter (b) to reflect the mean (a/b).

![](https://github.com/bpp/bpp-tutorial/blob/master/figs/plot-prior.png)

You can use for example R to visualize the distributions:


```R
# For gamma distribution
a <- 2; b <- 2000
curve(dgamma(x,a,b), from=0, to=0.01)
qgamma(c(0.025, 0.975), a, b)      # calculates the 95% interval

# For inverse gamma distribution

# install invgamma packages if not installed yet
install.packages("invgamma")
library("invgamma")
a <- 3; b <- 0.002;
curve(dinvgamma(x,a,b), from=0, to=0.01)
qinvgamma(c(0.025, 0.975), a, b)   # calculates the 95% interval

```
#### Next: [Demo](https://github.com/bpp/bpp-tutorial/wiki/Running-BPP-and-inspecting-the-output)