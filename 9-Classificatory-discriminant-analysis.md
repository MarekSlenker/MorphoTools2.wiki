Classificatory discriminant analysis (based on the packages `MASS` and `class`; Venables & Ripley, 2002) is used to classify observations (sample dataset) into known groups, using criteria (discriminant functions) based on other observations with known group membership (training dataset). Group membership should be defined using independent, non-morphological data of some sort, for example on ploidy levels, geographic origin or genetic groups, to avoid circular reasoning. If a morphological character has to be used to define groups, it should be excluded from further analyses. The results then indicate whether the retained characters are able to separate the groups in addition to the defining character. Often, however, we do not have two independent datasets (training and sample). We then opt for a cross validation procedure, in which part of the dataset is used to compute the criteria that are applied to the remaining observations, and the procedure is repeated until all observations are classified. The default is leave-one-out cross validation (the criterion is based on n – 1 individuals and applied to the individual left out), but it is also possible to use whole populations as leave-out units (as individuals from a population are not completely independent observations and may be morphologically closer to each other than to individuals from other populations). The cross-validation mode can be specified by the argument `crossval` as `"indiv"` or `"pop"` (the former, which is the default option, is applied in the example below). The resulting classification is then compared with the original (*a priori*) classification of individuals into groups. The result of classificatory DA is stored in an object of the class `classifdata`. The `classif.matrix()` function formats the results of the above functions as a summary classification table of taxa, populations or individuals. The results (classification tables) can be exported using the `exportRes()` function.  

As stated above, discriminant analyses have certain requirements: (1) No character may be a linear combination of any other character; (2) No pair of characters may be highly correlated; (3) No character may be invariant in any taxon (group); (4) For the number of taxa (g), characters (p) and total number of samples (n) the following should hold: 0 < p < (n - g); and (5) There must be at least two groups (taxa) and in each group there must be at least two objects. Violation of these requirements is reflected by warning or error messages (rank deficiency).  

To fulfil these requirements, only a subset of characters is used. Linearly independent characters can be identified by stepwise discriminant analysis and invariant characters within a taxon are revealed by the `descrTaxon()` function. If invariant characters are present, a more common practice is to add a small constant (e.g. 0.000001) to some value than to remove the character as a whole. The subset includes all characters identified as most suitable for taxonomic delimitation by PCA and CDA analyses.


```r
stepdisc.calc(centaurea)
#>    Entered Removed Partial R-square    F-value Pr > F
#> 1      MLW              0.667335064 406.554939 7.890234e-145
#> 2       ML              0.506437108 207.611046  1.192547e-92
#> 3       IW              0.200252478  50.579714  3.483830e-29
#> 4       LS              0.157685396  37.752982  2.249101e-22
#> 5       IV              0.146472637  34.550532  1.281334e-20
#> 6       MW              0.115246110  26.181821  6.249414e-16
#> 7       MF              0.091473201  20.203721  1.736040e-12
#> 8       AP              0.070455039  15.184304  1.550026e-09
#> 9       IS              0.056738406  12.030259  1.174018e-07
#> 10     LBA              0.056209421  11.891566  1.422384e-07
#> 11      LW              0.054420588  11.472159  2.538006e-07
#> 12      AL              0.047197814   9.857623  2.364358e-06
#> 13     ILW              0.038600447   7.976519  3.205143e-05
#> 14     LBS              0.033553832   6.885891  1.454076e-04
#> 15     SFT              0.026130580   5.312678  1.281299e-03
#> 16      CG              0.028448848   5.788052  6.647989e-04
#> 17      IL              0.020554879   4.141286  6.406217e-03
#> 18      LM              0.012787149   2.551697  5.474060e-02
#> 19     ALW              0.011851686   2.358787  7.062704e-02
#> 20      AW              0.013462436   2.679193  4.621888e-02
#> 21              AL      0.005503766   1.086553  3.541773e-01
#> 22      SF              0.011227184   2.229299  8.371473e-02
#>
#> Selected characters:
#> MLW, ML, IW, LS, IV, MW, MF, AP, IS, LBA, LW, AL, ILW, LBS, SFT, CG, IL, LM, ALW, AW, SF

partialCent = keepCharacter(centaurea, c("MLW", "ML", "IW", "LS", "IV", "MW", "MF", "AP", "IS",
                 "LBA", "LW", "AL", "ILW", "LBS","SFT", "CG", "IL", "LM", "ALW", "AW", "SF"))

descrTaxon(partialCent, format = "$SD")
#>     group  hybr     ph    ps    st
#> 1  format    SD     SD    SD    SD
#> 2       N   120    160   240    92
#> 3     MLW 3.912  1.962 4.522 5.531
#> 4      ML  1.66  1.255 1.548 1.269
#> 5      IW 0.234  0.175 0.192 0.208
#> 6      LS 0.359  0.243 0.111 0.491
#> 7      IV 0.129      0 0.459 0.501
#> 8      MW 0.123  0.394 0.251  0.11
#> 9      MF 2.069  2.066 2.054 1.801
#> 10     AP 0.194  0.256 0.243 0.204
#> 11     IS 0.341  0.454 0.429 0.435
#> 12    LBA 0.501  0.332   0.2 0.479
#> 13     LW  0.78  1.049  0.86 0.783
#> 14     AL 0.295  0.237  0.24 0.281
#> 15    ILW 0.147  0.078 0.117 0.217
#> 16    LBS 0.374  0.191 0.493     0
#> 17    SFT 0.164  0.139 0.142 0.106
#> 18     CG 0.435  0.283 0.443  0.35
#> 19     IL 0.152  0.133 0.135 0.119
#> 20     LM     0  0.352 0.143 0.104
#> 21    ALW 0.195  0.176 0.228 0.246
#> 22     AW 0.098  0.115 0.104 0.094
#> 23     SF 9.827 10.211 9.084 8.944


partialCent$data[ partialCent$Taxon == "hybr", "LM" ][1] =
             partialCent$data[partialCent$Taxon=="hybr","LM"][1] + 0.000001
partialCent$data[ partialCent$Taxon == "ph", "IV" ][1] =
             partialCent$data[partialCent$Taxon=="ph","IV"][1] + 0.000001
partialCent$data[ partialCent$Taxon == "st", "LBS"][1] =
             partialCent$data[partialCent$Taxon=="st","LBS"][1] + 0.000001
```


If the data have an approximately normal distribution, linear (LDA; `classif.lda()`) or quadratic (QDA; `classif.qda()`) discriminant function can be used. The decision what analysis to use should be based on the homogeneity of the within-group covariance matrices (tested by Box's M-test; `BoxMTest()`). LDA assumes equality of covariances among the characters (the predictor variables). This assumption is relaxed with QDA.  
The non-parametric k nearest neighbours method (`classif.knn()`) can be used without making any assumptions about data distributions. 

```r
boxMTest(partialCent)
#> Box's M-test for homogeneity of covariance matrices
#> Chi-Sq (approx.) = 14628, df = 693, p-value < 2.2e-16
```

The Box’s M test indicates that there is a significant difference in the covariance matrices among taxa (p-value < 0.001), so quadratic DA is recommended.



## Linear discriminant analysis (LDA)


Linear discriminant analysis can be performed by invoking the `classif.lda()` function. If collinear variables are present, a warning message is returned. The problem of multicollinearity is not covered in this tutorial, but note that if the classification itself is the only thing that matters, the warning can be ignored.


```r
classifRes.lda = classif.lda(partialCent)
```

```r
classif.matrix(classifRes.lda, level = "taxon")
#>   Taxon   N as.hybr as.ph as.ps as.st correct correct[%]
#> 1  hybr 120      92     0    23     5      92      76.67
#> 2    ph 160       0   154     6     0     154      96.25
#> 3    ps 240      36     8   195     1     195      81.25
#> 4    st  92      12     0     3    77      77      83.70
#> 5 Total 612     140   162   227    83     518      84.64

classif.matrix(classifRes.lda, level = "pop")
#>    Population Taxon   N as.hybr as.ph as.ps as.st correct correct[%]
#> 1        BABL    ps  20      10     0     9     1       9      45.00
#> 2        BABU  hybr  20      18     0     0     2      18      90.00
#> 3         BOL    ps  20       3     0    17     0      17      85.00
#> 4         BRT    ph  20       0    20     0     0      20     100.00
#> 5         BUK    ph  20       0    15     5     0      15      75.00
#> 6        CERM    ps  20      14     0     6     0       6      30.00
#> 7        CERV    ph  20       0    20     0     0      20     100.00
#> 8        CZLE    ps  20       0     1    19     0      19      95.00
#> 9         DEB  hybr  20      15     0     4     1      15      75.00
#> 10        DOM    st  12       0     0     0    12      12     100.00
#> 11        DUB    st  20       4     0     0    16      16      80.00
#> 12       HVLT    ps  20       1     0    19     0      19      95.00
#> 13       KASH    ps  20       0     1    19     0      19      95.00
#> 14        KOT    ph  20       0    20     0     0      20     100.00
#> 15       KOZH    ps  20       0     0    20     0      20     100.00
#> 16        KRO    ph  20       0    20     0     0      20     100.00
#> 17        LES    st  20       5     0     3    12      12      60.00
#> 18        MIL    st  20       2     0     0    18      18      90.00
#> 19        NEJ    ph  20       0    20     0     0      20     100.00
#> 20       NSED    ph  20       0    19     1     0      19      95.00
#> 21       OLE1    ps  20       1     0    19     0      19      95.00
#> 22       OLE2    ps  20       1     6    13     0      13      65.00
#> 23       PRIS    ps  20       3     0    17     0      17      85.00
#> 24       PROS  hybr  20       8     0    12     0       8      40.00
#> 25        RTE  hybr  20      20     0     0     0      20     100.00
#> 26        RUS  hybr  20      17     0     2     1      17      85.00
#> 27        SOK    ps  20       1     0    19     0      19      95.00
#> 28       STCV    ph  20       0    20     0     0      20     100.00
#> 29       STGH    ps  20       2     0    18     0      18      90.00
#> 30        VIT  hybr  20      14     0     5     1      14      70.00
#> 31        VOL    st  20       1     0     0    19      19      95.00
#> 32      Total       612     140   162   227    83     518      84.64
```

A detailed classification of populations is very useful, as it can reveal atypical or incorrectly assigned populations. Most of the populations from the sample data were classified successfully (generally over 70% of correct classifications and often 100%), but some populations (BABL, CERM, LES, OLE2, PROS) yielded a maximum of 65% of correct classifications. Moreover, almost all of them were “incorrectly” clustered by hierarchical classification, and the positions of these populations in the PCA ordination plot are within clusters of different taxa. Such populations require further attention. For example, these results may indicate previously unrecognized hybridization.  


The results can be exported to the clipboard or a file using the `exportRes()` function. In the example below, posterior probabilities of classification of an individual into each group are exported. 

```r
classif_lda = classif.matrix(classifRes.lda, level = "indiv")
exportRes(object = classif_lda, file = "lda_classifMatrix.txt")
```



## Quadratic discriminant analysis (LDA)


Quadratic DA does not assume equal covariance matrices among groups and can be calculated by the `classif.qda()` function.


```r
classifRes.qda = classif.qda(partialCent)

classif.matrix(classifRes.qda, level = "taxon")
#>   Taxon   N as.hybr as.ph as.ps as.st correct correct[%]
#> 1  hybr 120     105     0     3    12     105      87.50
#> 2    ph 160       0   158     2     0     158      98.75
#> 3    ps 240     118    31    74    17      74      30.83
#> 4    st  92       8     0     2    82      82      89.13
#> 5 Total 612     231   189    81   111     419      68.46
```



## K nearest neighbour classificatory DA

The **k nearest neighbour** method classifies each individual according to the *a priori* classification of its k neighbours (by Euclidean distance) using a majority vote. As this method uses Euclidean distance, the characters are standardized to a zero mean and a unit variance. The cross-validation mode can be set as `"indiv"` or `"pop"`, in the same manner as above.

The optimum number of neighbours to consider is unknown, but it is estimated empirically from the data. The `knn.select()` function searches for the optimal k for the given dataset. The function can use two cross-validation methods (by individuals and populations) in a similar way as with classificatory discriminant analysis functions (the latter is used in the example below). The function computes the number of correctly classified individuals for k values from 1 to 30 and highlights the value with the greatest success rate. Ties (i.e. when there are the same numbers of votes for two or more groups) are broken at random, so subsequent iterations may yield different results. Therefore, the functions compute ten iterations, and the average success rates for each k are used; the minimum and maximum success rates for each k are also displayed as error bars. Note that several k values may have nearly the same success rates; if this is the case, the similarity of iterations may also be considered. 



```r
knn.select(partialCent, crossval = "pop")
#> Tested 10 % of Ks
#> Tested 20 % of Ks
#> Tested 30 % of Ks
#> Tested 40 % of Ks
#> Tested 50 % of Ks
#> Tested 60 % of Ks
#> Tested 70 % of Ks
#> Tested 80 % of Ks
#> Tested 90 % of Ks
#> Tested 100 % of Ks
#>
#> The highest number of correct classifications is at k = 15.

```
<p align="center">
<img src="https://github.com/MarekSlenker/MorphoTools2/blob/master/vignettes/figs/knn-1.png" width="580">
</p>



The highest number of correct classifications is at k = 15, so we set `k` to equal 15 in the `classif.knn()` function (to classify each individual according its 15 nearest neighbours).

```r
classifRes.knn = classif.knn(partialCent, crossval = "pop", k = 15)

classif.matrix(classifRes.knn, level = "taxon")
#>   Taxon   N as.hybr as.ph as.ps as.st correct correct[%]
#> 1  hybr 120      55     0    53    12      55      45.83
#> 2    ph 160       0   152     5     3     152      95.00
#> 3    ps 240      14    14   212     0     212      88.33
#> 4    st  92      30     3    12    47      47      51.09
#> 5 Total 612      99   169   282    62     466      76.14
```

The results can be exported with the `exportRes()` function.

```r
popClassifMatrix = classif.matrix(classifRes.knn, level = "taxon")

exportRes(popClassifMatrix, file = "clipboard")
```


## Classification of sample individuals based on an independent training set.

The functions `classifSample.lda()`, `classifSample.qda()` and `classifSample.knn()` are designed to classify hybrid populations, type herbarium specimens, atypical samples, entirely new data, etc. A discriminant criterion is devised from the original (training) dataset and applied to the specific sample(s).  

Let us remove population LES, and pretend that sample LES1116 is a type herbarium specimen of *Centaurea stenolepis* and that we want to quantify its similarity with other populations of the species. To classify LES1116, run the following code:

```r
trainingSet = removePopulation(partialCent, populationName = "LES")
typeSpecimen = keepSample(partialCent, "LES1116")

classifSample.lda(typeSpecimen, trainingSet)
#>       ID Population Taxon classification as.hybr  as.ph  as.ps  as.st
#> 1 LES1116       LES    st             st  0.0105 0.0143 0.0029 0.9723

classifSample.qda(typeSpecimen, trainingSet)
#>        ID Population Taxon classification as.hybr as.ph as.ps as.st
#> 1 LES1116        LES    st             st       0     0     0     1

classifSample.knn(typeSpecimen, trainingSet, k = 4)
#>        ID Population Taxon classification Proportion.of.the.votes.for.the.winning.class
#> 1 LES1116        LES    st             st                                             1
```

The probability that sample LES1116 is of *C. stenolepis* is over 90%. 


