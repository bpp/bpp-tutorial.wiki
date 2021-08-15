## Running BPP

Run two analyses in order to ensure 

```bash
mkdir -p A11/R1 A11/R2
cd A11/R1
bpp --cfile ../../lizards.bpp.A11.ctl
cd ../R2
bpp --cfile ../../lizards.bpp.A11.ctl
```



## Output screen

Output shown on screen is also logged in the file specified by the `outfile` option in the control file. 
See a sample [output file](https://raw.githubusercontent.com/bpp/bpp-tutorial/master/data/out.txt) for the Horned Lizards.

**The first part of the output summarizes the input data**. In particular there is a short description of the data for each locus, followed by the alignments in compressed form : i.e. sites that yield the same likelihood (e.g. identical data according to the substitution model) are collapsed into a single site and a weight (number of times observed) is set for each such cluster of sites.
```
Analysis started at: Fri Aug 13 18:49:24 2021
Using BPP version: 4.4.1
Command: /home/xflouris/GIT/bpp/src/bpp --cfile lizards.bpp.A11.ctl 


 Locus | Model | Sequences | Length | Ambiguous sites | Compressed | Base freqs 
-------+-------+-----------+--------+-----------------+------------+------------
     1 |  JC69 |       136 |   1054 |              65 |         40 |      Fixed 
     2 |  JC69 |       132 |    529 |              13 |         14 |      Fixed 

COMPRESSED ALIGNMENTS

136 40 P
BCN_10a^1        GCCGTGGCAC GGACGGGCAC TAAGGTACTG GAGCAGGGCA
BCN_10b^2        GCCGTGGCAC GGACGGGCAC TAAGGTACTG GAGCAGGGCG
BCN_11a^3        GCCGTGGCAC GGACGGGCAC TAAGGTACTG GAGCAGGGCA
.
.
VNTR_4a^135      GCCGTGGCAC GGACGGGCAC TAAGGTACTG GAGCAGGGCA
VNTR_4b^136      GCCGTGGCAC GGACGGGCAC TAAGGTACTG GAGCAGGGCA
947 1 1 1 1 1 1 2 1 2 1 1 1 1 1 2 1 1 1 1 2 64 1 1 1 1 1 1 1 1 2 1 1 1 1 1 1 1 1 1

132 14 P
BCN_10a^1        TGCTCGCGGC GCCT
BCN_10b^2        TGCTCGCGGC GCCT
BCN_11a^3        TGCTCGCGGC GCCT
.
.
VNTR_3b^134      TGCTTGCGGC GCCT
VNTR_4a^135      TGCTCGCGGC GCCT
VNTR_4b^136      TGCTCGCGGC GCCT
503 1 1 2 1 1 1 13 1 1 1 1 1 1


Per-locus sequences in data and 'species&tree' tag:
C.File | Data |                Status                | Population
-------+------+--------------------------------------+-----------
    18 |   18 | [OK]                                 | NCA       
    44 |   44 | [OK]                                 | SCA       
    20 |   20 | [OK]                                 | NBC       
    34 |   34 | [OK]                                 | CBC       
    20 |   20 | [OK]                                 | SBC       


Initial MSC density and log-likelihood of observing data:
log-PG0 = 1577.148316   log-L0 = -4193.942219

Distributing workload to threads:
 Thread 0 : loci [1 - 2), Patterns/Seqs/Load : 40 / 136 / 5440
 Thread 1 : loci [2 - 3), Patterns/Seqs/Load : 14 / 132 / 1848
0:00 taken to read and process data..
Restarting timer...
```


The next part provides a description of the values printed on screen during the MCMC run.
BPP prints many values on screen which we can cluster into three categories:
1. The first column is a progress indicator with the percentage of the the completed MCMC run. Negative progress means we are still in the burn-in.
2. The next columns show the acceptance proportions for each activated MCMC move. In our case we have 8 active proposals.
3. The remaining columns indicate information about the chain at that point in the run, e.g. most-likely delimitation, mean theta and tau for the root, log-likelihood etc.

If `finetune` was set to 1, BPP will optimize step-length values during burn-in, such that acceptance proportions (Pjump) are around 30%.

BPP typically does four rounds of optimization and prints on screen the *Current Pjump* (acceptance proportions for each enabled MCMC move at that step), *Current finetune* (step-length/tuning parameters at that step) and *New finetune* (the new optimized tuning parameter values).

```
-*- Terms index -*-

  Prgs: progress of MCMC run (negative progress means burnin)
  Gage: gene-tree age proposal
  Gspr: gene-tree SPR proposal
  thet: species tree theta proposal
   tau: species tree tau proposal
   mix: mixing proposal
  stree proposal:  0.2000 for Ssnl, 0.8000 for Sspr
    sp: number of delimited specices
    np: number of parameters
  mldp: most likelely delimitation and probability
mthet1: root node mean theta
 mtau1: root node mean tau
log-PG: log-probability of gene trees (MSC)
 log-L: mean log-L of observing data

     |            Acceptance proportions             |
Prgs | Gage Gspr thet  tau  mix   Sspr   Ssnl     rj | sp np        mldp mthet1   mtau1       log-PG        log-L
----------------------------------------------------------------------------------------------------------------

                      Gage    Gspr    thet     tau     mix lrht  phi   pi qmat alfa mubr nubr mu_i nu_i brte
Current Pjump:     0.71001 0.28696 0.09492 0.08138 0.44000   -    -    -    -    -    -    -    -    -    - 
Current finetune:  0.01000 0.00010 0.00500 0.00050 0.20000   -    -    -    -    -    -    -    -    -    - 
New finetune:      0.04006 0.00009 0.00147 0.00013 0.32472   -    -    -    -    -    -    -    -    -    - 


                      Gage    Gspr    thet     tau     mix lrht  phi   pi qmat alfa mubr nubr mu_i nu_i brte
Current Pjump:     0.72211 0.30886 0.25701 0.19683 0.19350   -    -    -    -    -    -    -    -    -    - 
Current finetune:  0.04006 0.00009 0.00147 0.00013 0.32472   -    -    -    -    -    -    -    -    -    - 
New finetune:      0.16854 0.00010 0.00124 0.00008 0.19990   -    -    -    -    -    -    -    -    -    - 


                      Gage    Gspr    thet     tau     mix lrht  phi   pi qmat alfa mubr nubr mu_i nu_i brte
Current Pjump:     0.72092 0.31396 0.28981 0.29454 0.39850   -    -    -    -    -    -    -    -    -    - 
Current finetune:  0.16854 0.00010 0.00124 0.00008 0.19990   -    -    -    -    -    -    -    -    -    - 
New finetune:      0.70560 0.00010 0.00119 0.00008 0.28363   -    -    -    -    -    -    -    -    -    - 

   0%  0.72 0.31 0.29 0.33 0.24 0.0044 0.0024 0.0000    4 10 P[4]=0.9090 0.0016  0.0013   1462.50922  -2855.53192  0:25

                      Gage    Gspr    thet     tau     mix lrht  phi   pi qmat alfa mubr nubr mu_i nu_i brte
Current Pjump:     0.72287 0.31379 0.28731 0.32608 0.24450   -    -    -    -    -    -    -    -    -    - 
Current finetune:  0.70560 0.00010 0.00119 0.00008 0.28363   -    -    -    -    -    -    -    -    -    - 
New finetune:      2.97762 0.00011 0.00113 0.00009 0.22496   -    -    -    -    -    -    -    -    -    - 

   5%  0.72 0.31 0.30 0.30 0.36 0.0207 0.0025 0.0000    4 10 P[4]=0.9072 0.0016  0.0013   1447.65751  -2857.30373  0:57
  10%  0.72 0.31 0.30 0.29 0.35 0.0173 0.0018 0.0000    5 13 P[4]=0.7128 0.0016  0.0013   1552.26624  -2858.15405  1:30
  15%  0.72 0.31 0.30 0.28 0.35 0.0261 0.0050 0.0000    5 13 P[4]=0.5700 0.0016  0.0012   1467.39972  -2858.33867  2:02
  20%  0.72 0.30 0.30 0.27 0.35 0.0255 0.0048 0.0000    4 10 P[4]=0.5140 0.0016  0.0012   1443.01764  -2858.71544  2:35
  25%  0.72 0.30 0.30 0.27 0.35 0.0282 0.0057 0.0000    5 13 P[5]=0.5518 0.0016  0.0012   1478.04476  -2858.83956  3:09
  30%  0.72 0.30 0.30 0.27 0.36 0.0301 0.0062 0.0000    5 13 P[5]=0.6265 0.0016  0.0012   1486.83709  -2859.09850  3:42
  35%  0.72 0.31 0.30 0.27 0.36 0.0322 0.0066 0.0000    5 13 P[5]=0.6798 0.0016  0.0012   1536.00111  -2859.31949  4:16
  40%  0.72 0.31 0.30 0.26 0.36 0.0320 0.0065 0.0000    5 13 P[5]=0.7199 0.0016  0.0012   1487.52643  -2859.47845  4:50
  45%  0.72 0.31 0.30 0.26 0.36 0.0309 0.0059 0.0000    5 13 P[5]=0.7510 0.0016  0.0012   1524.70005  -2859.50810  5:24
  50%  0.72 0.31 0.30 0.26 0.35 0.0308 0.0057 0.0000    5 13 P[5]=0.7759 0.0016  0.0012   1511.92658  -2859.58191  5:58
  55%  0.72 0.31 0.30 0.26 0.36 0.0309 0.0058 0.0000    5 13 P[5]=0.7908 0.0016  0.0012   1501.02998  -2859.69310  6:32
  60%  0.72 0.31 0.30 0.26 0.36 0.0319 0.0063 0.0000    5 13 P[5]=0.8082 0.0016  0.0012   1524.57471  -2859.82505  7:06
  65%  0.72 0.31 0.30 0.26 0.36 0.0323 0.0063 0.0000    5 13 P[5]=0.7607 0.0016  0.0012   1421.96987  -2859.70385  7:42
  70%  0.72 0.31 0.30 0.26 0.35 0.0323 0.0065 0.0000    5 13 P[5]=0.7778 0.0016  0.0012   1417.46816  -2859.77070  8:16
  75%  0.72 0.30 0.30 0.26 0.36 0.0326 0.0066 0.0000    5 13 P[5]=0.7903 0.0016  0.0012   1488.55521  -2859.81523  8:50
  80%  0.72 0.30 0.30 0.26 0.35 0.0328 0.0066 0.0000    5 13 P[5]=0.7967 0.0016  0.0012   1553.17332  -2859.82289  9:24
  85%  0.72 0.30 0.30 0.26 0.35 0.0329 0.0066 0.0000    5 13 P[5]=0.8087 0.0016  0.0012   1470.63589  -2859.80622  9:58
  90%  0.72 0.30 0.30 0.25 0.35 0.0331 0.0066 0.0000    5 13 P[5]=0.8193 0.0016  0.0012   1530.72395  -2859.86338  10:31
  95%  0.72 0.30 0.30 0.25 0.35 0.0329 0.0067 0.0000    5 13 P[5]=0.8288 0.0016  0.0012   1530.40031  -2859.86881  11:06
 100%  0.72 0.30 0.30 0.25 0.35 0.0328 0.0067 0.0000    5 13 P[5]=0.8374 0.0016  0.0012   1494.00950  -2859.91589  11:38

11:38 spent in MCMC
```

In the last part of the output, BPP summarizes the MCMC sample. There are four sections:

```
(A) List of best models (count postP #species SpeciesTree)
53739 0.537390 0.537390 5  (CBC NBC NCA SBC SCA)  ((CBC, ((NBC, SCA), NCA)), SBC);
16742 0.167420 0.704810 5  (CBC NBC NCA SBC SCA)  (((CBC, (NBC, SCA)), NCA), SBC);
12862 0.128620 0.833430 4  (CBC NBCSCA NCA SBC)  ((CBC, (NBCSCA, NCA)), SBC);
10046 0.100460 0.933890 5  (CBC NBC NCA SBC SCA)  (((CBC, NCA), (NBC, SCA)), SBC);
 1844 0.018440 0.952330 4  (CBC NBCSCA NCA SBC)  (((CBC, NCA), NBCSCA), SBC);
 1537 0.015370 0.967700 4  (CBC NBCSCA NCA SBC)  (((CBC, NBCSCA), NCA), SBC);
 1251 0.012510 0.980210 5  (CBC NBC NCA SBC SCA)  ((CBC, (NBC, (NCA, SCA))), SBC);
 1247 0.012470 0.992680 5  (CBC NBC NCA SBC SCA)  ((CBC, ((NBC, NCA), SCA)), SBC);
  459 0.004590 0.997270 5  (CBC NBC NCA SBC SCA)  (((CBC, (NBC, SCA)), SBC), NCA);
   89 0.000890 0.998160 5  (CBC NBC NCA SBC SCA)  (CBC, (((NBC, SCA), NCA), SBC));
   50 0.000500 0.998660 5  (CBC NBC NCA SBC SCA)  ((CBC, (NBC, SCA)), (NCA, SBC));
   37 0.000370 0.999030 5  (CBC NBC NCA SBC SCA)  ((CBC, SBC), ((NBC, SCA), NCA));
   23 0.000230 0.999260 5  (CBC NBC NCA SBC SCA)  ((CBC, NCA), ((NBC, SCA), SBC));
   22 0.000220 0.999480 5  (CBC NBC NCA SBC SCA)  (((CBC, NCA), SBC), (NBC, SCA));
   20 0.000200 0.999680 5  (CBC NBC NCA SBC SCA)  (CBC, ((NBC, (NCA, SCA)), SBC));
   11 0.000110 0.999790 4  (CBC NBCSCA NCA SBC)  ((CBC, SBC), (NBCSCA, NCA));
    7 0.000070 0.999860 4  (CBC NBCSCA NCA SBC)  (CBC, ((NBCSCA, NCA), SBC));
    5 0.000050 0.999910 5  (CBC NBC NCA SBC SCA)  (CBC, ((NBC, SCA), (NCA, SBC)));
    4 0.000040 0.999950 5  (CBC NBC NCA SBC SCA)  (CBC, (((NBC, SCA), SBC), NCA));
    2 0.000020 0.999970 4  (CBC NBCSCA NCA SBC)  ((CBC, NBCSCA), (NCA, SBC));
    2 0.000020 0.999990 5  (CBC NBC NCA SBC SCA)  ((CBC, SBC), (NBC, (NCA, SCA)));
    1 0.000010 1.000000 4  (CBC NBCSCA NCA SBC)  (((CBC, NBCSCA), SBC), NCA);

(B) 2 species delimitations & their posterior probabilities
83736 0.837360   5 (CBC NBC NCA SBC SCA)
16264 0.162640   4 (CBC NBCSCA NCA SBC)

(C) 6 delimited species & their posterior probabilities
100000 1.000000 SBC
100000 1.000000 NCA
100000 1.000000 CBC
 83736 0.837360 SCA
 83736 0.837360 NBC
 16264 0.162640 NBCSCA

(D) Posterior probability for # of species
P[1] = 0.000000  prior[1] = 0.175000
P[2] = 0.000000  prior[2] = 0.175000
P[3] = 0.000000  prior[3] = 0.225000
P[4] = 0.162640  prior[4] = 0.250000
P[5] = 0.837360  prior[5] = 0.175000
```

**Part (A) lists the best fitting models** (species tree + species delimitation) sorted in descending order of their posterior probabilities. There are six columns:
1. The number of times (frequency) the model appeared in the MCMC sample
2. The posterior probability of the model, i.e. its frequency over the number of samples in the MCMC file. (`nsample` control file variable)
3. The cumulative posterior probability of all previous (better) models including the current one, i.e. the sum of posteriors upto that line
4. Number of delimited species that the model represents
5. List of delimited species
6. Species tree

**Part (B) shows the different species delimitations** along with their posterior probabilities. There are four columns:
1. The number of times (frequency) the delimitation appeared in the MCMC sample. Corresponds to the sum of Part A column 1 entries with the same delimitation.
2. The posterior probability for the delimitation (sum of corresponding Part A column 2 entries)
3. Number of delimited species
4. Delimited species

**Part (C) presents the delimited species and their posterior probabilities**. Three columns:
1. Number of times the delimited species appears in the MCMC sample
2. Proportion of times (posterior probability) it appears in the MCMC sample
3. Delimited species

**Part (D) shows the prior and posterior probability for the number of delimited species**. Two columns:
1. Shows the posterior probability for each i=1,2,...,s possible species. Corresponds to the sum of posterior probabilities of entries in Part A with column 4 (number of delimited species) equal to i.
2. Shows the prior probability for the number of delimited species i=1,2,...,s and which is defined by the value of `speciesmodelprior`.
