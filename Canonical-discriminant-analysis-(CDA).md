The canonical discriminant analysis finds linear combinations of the original variables that provide maximum separation among *a priori* defined groups (by the `Taxon` column in the input data). Group membership should be defined using some independent, non-morphological data (e.g. on ploidy levels, geographic origin or genetic groups) to avoid circular reasoning.  


Discriminant analyses (in general) have requirements concerning the number, correlation and variability of characters: (1) No character may be a linear combination of any other character; (2) No pair of characters may be highly correlated; (3) No character may be invariant in any taxon (group); (4) For the number of taxa (g), characters (p) and the total number of samples (n), the following should hold: 0 < p < (n - g); and (5) There must be at least two groups (taxa) and in each group there must be at least two objects.  

The CDA analysis is used to ascertain the extent to which the predefined groups of objects can be distinguished based on available characters and to identify characters which contribute the most to this differentiation. Note that canonical discriminant analysis finds n-1 meaningful canonical axes, where n is the number of groups (taxa). If two groups are analysed, only a single axis is computed and the sample scores are displayed as a histogram.  

CDA can be applied by invoking the `cda.calc()` function (using the `candisc` package; Friendly & Fox, 2020). The result is an object of the class `cdadata`, and among other elements (run `?cdadata` for details) it stores total canonical structure coefficients, specifically total-sample correlations between the original variables and the canonical variates. Thus, these coefficients are used to interpret the contribution of different characters to the separation of groups. The function `summary()` prints summaries of the results of the `cda.calc()` function (variation explained by individual axes, total canonical structure coefficients).

```r
cda.centaurea = cda.calc(centaurea)

summary(cda.centaurea)
#> Object of class 'cdadata'; storing results of canonical discriminant analysis
#>
#> Variation explained by individual axes:
#>                                        Can1   Can2   Can3
#> Eigenvalues                          4.4194 2.0049 0.3647
#> Eigenvalues as percentages           0.6510 0.2953 0.0537
#> Cumulative percentage of eigenvalues 0.6510 0.9463 1.0000
#>
#> Total canonical structure coefficients:
#>             Can1         Can2         Can3
#> SN  -0.145905291 -0.143820071  0.187446717
#> SF   0.226719447  0.288948819 -0.088309973
#> ST  -0.027765120  0.004883579  0.135653239
#> SFT  0.233159338  0.331672879 -0.213795111
#> LL  -0.067843561  0.057468347 -0.252875809
#> LW   0.007404962  0.296609347 -0.354584342
#> LLW -0.051697329 -0.350145429  0.279507573
#> LM   0.297463454 -0.045009362 -0.047078365
#> LBA -0.318778094 -0.539202777 -0.294264249
#> LBS -0.163214379  0.469973590  0.277373927
#> LS  -0.251889023 -0.640679116  0.197855575
#> [ reached getOption("max.print") -- omitted 14 rows ]
```

```r
plotPoints(cda.centaurea, col = c("blue","green","red","orange"), axes = c(1, 2),
           pch = c(8,17,20,18), legend = T, ncol = 2, legend.pos="bottomright")
```
<p align="center">
<img src="https://github.com/MarekSlenker/MorphoTools2/blob/master/vignettes/figs/cda.points1-1.png" width="580">
</p>

```r
plotPoints(cda.centaurea, col = c(NA, "green", NA, NA), cex = 0.8)
plotAddSpiders(cda.centaurea, col = c(rgb(0,0,255,max=255,alpha=130), # blue
                                      NA, # green
                                      rgb(255,0,0,max=255,alpha=130), # red
                                      rgb(255,102,0,max=255,alpha=130))) # orange
```
<p align="center">
<img src="https://github.com/MarekSlenker/MorphoTools2/blob/master/vignettes/figs/cda.points.spiders-1.png" width="580">
</p>


```r
plotPoints(cda.centaurea, col = c(NA, "green", NA, NA), cex = 0.8)
plotAddEllipses(cda.centaurea, col = c("blue", NA, "red", "orange"), lwd = 2)
```
<p align="center">
<img src="https://github.com/MarekSlenker/MorphoTools2/blob/master/vignettes/figs/cda.points.ellipses-1.png" width="580">
</p>


```r
plotPoints(cda.centaurea, col = c("blue","green","red","orange"), cex = 0.4)
plotAddEllipses(cda.centaurea, col = c("blue","green","red","orange"), lwd = 2)
plotAddSpiders(cda.centaurea, col = c(rgb(0,0,255,max=255,alpha=130), # blue
                                      rgb(0,255,0,max=255,alpha=130), # green
                                      rgb(255,0,0,max=255,alpha=130), # red
                                      rgb(255,102,0,max=255,alpha=130))) # orange
```
<p align="center">
<img src="https://github.com/MarekSlenker/MorphoTools2/blob/master/vignettes/figs/cda.points.ellipses2-1.png" width="580">
</p>


This CDA ordination diagram unequivocally supports the morphological differentiation of *C. phrygia* s.str. ("ph") along the first axis.  

```r
plotCharacters(cda.centaurea, cex = 1.2)
```
<p align="center">
<img src="https://github.com/MarekSlenker/MorphoTools2/blob/master/vignettes/figs/cad.characters-1.png" width="580">
</p>

The function `plotCharacters()`, called with an object of the class `cdadata` as an argument, visualizes total canonical structure coefficients as arrows. The direction and length of the arrows indicate the characters' contribution to the separation of groups. The characters ML, MLW, IV and MW are oriented in the direction of the separation of *C. phrygia* s.str. ("ph"), so they contributed the most significantly, which is in accordance with the results of PCA. 

The total canonical structure coefficients are elements of an object of the class `cdadata` and can be accessed using the `$` notation. The above-mentioned characters (ML, MLW, IV and MW) received the highest absolute scores along the first canonical axis (regardless of sign). The results can be exported using the `exportRes()` function. 

```r
exportRes(cda.centaurea$totalCanonicalStructure, file = "centaurea_TCS.txt")
```

```r
# For demonstration purposes only. Only a subset of data is displayed.
cda.centaurea$totalCanonicalStructure
#>             Can1         Can2         Can3
#> SN  -0.145905291 -0.143820071  0.187446717
#> SF   0.226719447  0.288948819 -0.088309973
#> ST  -0.027765120  0.004883579  0.135653239
#> LW   0.007404962  0.296609347 -0.354584342
#> LS  -0.251889023 -0.640679116  0.197855575
#> IW   0.389239321  0.685339935  0.239991480
#> ILW -0.525181687 -0.611784805 -0.002541299
#> ML  -0.831038839  0.379514738  0.079785332
#> MW   0.735479254  0.267972743 -0.012135822
#> MLW -0.867777425 -0.282448838  0.009070526
#> IV  -0.735244321  0.270554318 -0.229699765
#> ALW -0.183216081  0.102614196 -0.134701510
#> AP   0.117451381  0.528786582 -0.006020908
```

A 3D scatterplot can be produced using the `plot3Dpoints()` function. The viewing direction and slope (co-latitude) can be set using the `theta` and `phi` arguments, respectively.


```r
plot3Dpoints(cda.centaurea, col = c("blue","green","red","orange"), 
                            phi = 12, theta = 25)
```
<p align="center">
<img src="https://github.com/MarekSlenker/MorphoTools2/blob/master/vignettes/figs/cda.3D-1.png" width="580">
</p>


***

To gain better insight into the differentiation among the remaining taxa (*C. pseudophrygia*, *C. stenolepis* and their putative hybrid), these taxa will be analysed separately. A new subdataset (stPsHybr) will be created by removing *C. phrygia* from the original dataset. 


```r
stPsHybr = deleteTaxon(centaurea, taxonName = "ph")
cda.stPsHybr = cda.calc(stPsHybr)
```
```r
plotPoints(cda.stPsHybr, col = c("blue","red","orange"), pch = c(8,20,18), 
            legend = T, ncol = 2, legend.pos="bottomright")
```
<p align="center">
<img src="https://github.com/MarekSlenker/MorphoTools2/blob/master/vignettes/figs/cda.stPsHybr1-1.png" width="580">
</p>


```r
cda.stPsHybr$totalCanonicalStructure
#>             Can1         Can2
#> SN  -0.184060229  0.140729352
#> SF   0.380685926 -0.045311134
#> ST   0.001661422  0.112106806
#> SFT  0.413332646 -0.162634321
#> LL   0.038953631 -0.265634161
#> LW   0.332488605 -0.380540862
#> LLW -0.379824050  0.278389296
#> LM   0.048811155  0.103057725
#> LBA -0.644983671 -0.296127557
#> LBS  0.437841099  0.138703090
#> LS  -0.705219959  0.166523413
#> IL   0.515834335  0.238410156
#> IW   0.797627723  0.248437287
#> ILW -0.759008837 -0.091588297
#> CG   0.129352318 -0.050925559
#> ML   0.311426180 -0.358590686
#> MW   0.699934603  0.275940062
#> MLW -0.659822961 -0.289017875
#> MF   0.499559997 -0.005854128
#> IS  -0.007715440 -0.188181984
#> IV   0.113766105 -0.544282887
#> AL   0.340820227 -0.048742382
#> AW   0.272345410  0.079949564
#> ALW  0.058836906 -0.187449402
#> AP   0.604687608 -0.030108718
```
The first axis captures most of the variation. Characters correlated with this axis (IW, ILW, LS, MW and MLW) are the most suitable for the taxonomic delimitation of *C. pseudophrygia* (“ps”) and *C. stenolepis* (“st”), while their hybrid exhibits intermediate values of these particular characters. The characters correlated with the second axis (IV, ML and LW) contribute to the separation of the hybrid from the parental species.

### Passive prediction of samples. 

Sometimes it is desirable to passively display (predict) the position of certain samples in the canonical space formed by other samples. This approach is useful for displaying the position of hybrids, type specimens, "atypical" populations (that could not be assigned reliably to any of the predefined groups), etc. Passive samples can be specified using the `passiveSamples` argument (accepting both populations and taxa). These samples are excluded from the computation of the discriminant function and only passively predicted in the multidimensional space. 

Note that in the following example, in which hybrids are passively projected into the analysis of parental species, only two "active" groups are present, "ps" and "st". In such a case, there is only one canonical axis and the sample scores are displayed as a histogram instead of a scatterplot by the `plotPoints()` function. The additional parameter `breaks` allows to define the width of intervals (histogram columns). Also note the use of semi-transparent colours to show the overlap of the groups. The colours are defined using the `rgb()` function, in which the argument `alpha` defines opacity, in the example below on a scale 0 (fully transparent) to 255 (solid).


```r
cda.stPs_passiveHybr = cda.calc(stPsHybr, passiveSamples = "hybr")

plotPoints(cda.stPs_passiveHybr, legend = T, breaks = 0.2,
                col = c(rgb(0,0,255, alpha=255, max=255), # blue
                        rgb(255,0,0, alpha=160, max=255), # red
                        rgb(255,102,0, alpha=160, max=255))) # orange, 
```
<p align="center">
<img src="https://github.com/MarekSlenker/MorphoTools2/blob/master/vignettes/figs/cda.stPsHybr2-1.png" width="580">
</p>


```r
plotPoints(cda.stPs_passiveHybr, breaks = 0.2,
                col = c(rgb(0,0,0, alpha=255, max=255), # hybr - black
                        rgb(255,255,255, alpha=80, max=255), # ps - white
                        rgb(255,255,255, alpha=80, max=255))) # st - white 
```
<p align="center">
<img src="https://github.com/MarekSlenker/MorphoTools2/blob/master/vignettes/figs/cda.stPsHybr3-1.png" width="580">
</p>


