Principal component analysis (PCA) is another method without the requirement for the *a priori* specification of the samples' membership in taxa (groups). PCA transforms the measured variables into principal components (artificial variables). The first few of them extract most of the variance in the measured variables. Standardized PCA based on a correlation matrix is calculated by the `pca.calc()` function (based on the package `stats`; R Core Team, 2020); the result is an object of the class `pcadata`. Run `?pcadata` for the help page about the elements of this object. Note the limitation of PCA with regard to the number of analysed characters. It should be lower than the number of objects analysed.

```r
pca.centaurea = pca.calc(centaurea)
```

The summary statistics of the data are available through the function `summary()`. Eigenvalues indicate the proportion of variation of the original dataset expressed by individual axes. They are usually presented as a percentage of their total sum (eigenvalues as percentages). Eigenvectors express the direction of vectors characterizing the influence of the original characters on the principal component axes. The output of the `summary()` function is usually truncated. To get a full listing, execute the following commands: `pca.centaurea$eigenvalues`, `pca.centaurea$eigenvaluesAsPercentages`, `pca.centaurea$cumulativePercentageOfEigenvalues` and `pca.centaurea$eigenvectors` (values will be printed on the console).


```r
summary(pca.centaurea)
#> Object of class 'pcadata'; storing results of principal component analysis
#>
#> Variation explained by individual axes (listing of axes is truncated):
#>                                         PC1    PC2    PC3    PC4
#> Eigenvalues                          5.1628 3.5660 2.6634 1.7359
#> Eigenvalues as percentages           0.2065 0.1426 0.1065 0.0694
#> Cumulative percentage of eigenvalues 0.2065 0.3492 0.4557 0.5251
#>
#> Eigenvectors (listing of axes is truncated):
#>             PC1         PC2          PC3          PC4
#> SN   0.10771859  0.09373031  0.533139126  0.173265222
#> SF  -0.26900856  0.08099386  0.059673923 -0.462177220
#> ST  -0.02956541  0.12948462  0.538957839 -0.062077155
#> SFT -0.27145559  0.02321041 -0.244805653 -0.411793361
#> LL  -0.07372490  0.19206329  0.383723626 -0.232003396
#> LW  -0.20896559  0.21922418  0.152923297 -0.218305082
#> LLW  0.20543544 -0.11181134  0.188443414  0.037332596
#> LM  -0.07506076 -0.13142341  0.065759045 -0.102072769
#> LBA  0.27729432 -0.03899012 -0.004432443 -0.089885703
#> LBS -0.16210200  0.23562860 -0.130667743  0.042490929
#> LS   0.27249981 -0.04295413  0.111132394  0.048352730
#> IL  -0.19760433  0.22449890 -0.018527821  0.225092141
#> IW  -0.36011332  0.06964662  0.053343011  0.247319193
#> ILW  0.34334276  0.04623376 -0.072130258 -0.164859081
#> CG  -0.06830949  0.13736296  0.084854346 -0.328948291
#> ML   0.05725511  0.43511355 -0.160955641  0.110889828
#> [ reached getOption("max.print") -- omitted 9 rows ]
```

The result can be plotted using the `plotPoints()` function. The parameter `axes` define which principal components to plot (the 1st and 2nd being default), and the parameters `col` and `pch` control the colour and type of plotting character, respectively (the same for each point or specific for each taxon). The usual graphical parameters affect the axes, data point symbol size, etc., and several parameters define the appearance and position of the legend; see the documentation for `plotPoints()` for details.  

```r
plotPoints(pca.centaurea, col = c("blue","green","red","orange"), axes=c(1,2),
           pch = c(8,17,20,18), legend = T, ncol = 2, legend.pos="bottomright")
```
<p align="center">
<img src="https://github.com/MarekSlenker/MorphoTools2/blob/master/vignettes/figs/pca.centaurea1-1.png" width="580">
</p>


The coordinates of the individuals (populations) in the principal component space (sample scores) are stored in `pca.centaurea$objects$scores` and can be exported using the `exportRes()` function. The dollar sign (`$`) enables one to extract items from an object, as above.

```r
exportRes(pca.centaurea$objects$scores, file="scoresPCA.centaurea.txt")
```

The character loadings (eigenvectors) express the influence of the original characters on the main components. Eigenvectors are stored in `pca.centaurea$eigenvectors` and can be exported using the `exportRes()` function.
The function `plotCharacters()` draws character loadings as arrows. 


```r
plotCharacters(pca.centaurea)
```

<p align="center">
<img src="https://github.com/MarekSlenker/MorphoTools2/blob/master/vignettes/figs/plotCharacters.pca1-1.png" width="580">
</p>

```r
exportRes(pca.centaurea$eigenvectors, file="eigenvectors.centaurea.txt")
```

Ordination diagrams of PCA resulted in relatively compact groupings corresponding to taxa with partial overlaps. The first two components (axes) extracted 20.65% and 14.26% of the overall variability in the data. The characters ILW and IW are strongly correlated with the direction of the separation of the taxa *C. pseudophrygia* and *C. stenolepis* (“ps”, “st”) and their putative hybrid “hybr”. *Centaurea phrygia* s.str. ("ph") is separated in the diagonal direction, being highly correlated with the characters MW, ML, IV and MLW.

The `plotPoints()` and `plotCharacters()` are default plotting functions. Simple data point labels and a legend can be added using the arguments `labels = TRUE` and `legend = TRUE`, respectively. 


For more precise control of labels and the legend, or adding elements to the plot, the following functions can be used:  \vspace{-0.3cm}

* `plotAddLabels.points()`, `plotAddLabels.characters()` allows to include or exclude specified labels (`include`), specify the label's position (`pos`), offset (`offset`), colours (`col`), magnification (`cex`), etc.
* `plotAddLegend()` allows to specify the position using a keyword (`x`; one from: `"topleft"`, `"topright"`, `"bottomleft"`, `"bottomright"`, `"top"`, `"left"`, `"bottom"`, `"right"` and `"center"`.), the number of columns (`ncol`), expansion and interspacing factors (`cex`, `pt.cex`, `x.intersp`, `y.intersp`), line width (`lwd`), borders parameters (e.g., `box.type`, `box.lty`, `box.lwd`), etc.
* `plotAddEllipses()` draws prediction ellipses around taxa. Ellipses with a given probability (`probability`) define regions where any new independent observation belonging to the respective taxa will fall.
* `plotAddSpiders()` connects points with their group centroid, thus forming a "spider" diagram.


```r
pca.pops = pca.calc(pops)
plotPoints(pca.pops, col = c("blue","green","red","orange"), pch=c(8,17,20,18), legend = FALSE, labels = FALSE)
plotAddLabels.points(pca.pops, labels=c("PROS","SOK","KASH","BOL","KRO","DUB", "MIL","CERM","DOM","KOZH","KOT"), 
                                                                     include=FALSE, pos=4, cex=0.7)
plotAddLabels.points(pca.pops, labels=c("PROS","SOK","KASH","BOL","CERM","DOM"), pos = 2, cex = 0.7)
```

<p align="center">
<img src="https://github.com/MarekSlenker/MorphoTools2/blob/master/vignettes/figs/pca.pops1-1.png" width="580">
</p>


```r
plotCharacters(pca.pops, labels = FALSE)
plotAddLabels.characters(pca.pops,labels=c("ILW","MLW","LBA"),pos=4,cex=0.75)
plotAddLabels.characters(pca.pops,labels=c("IW","SFT"),pos=2,offset=0.7)
```
<p align="center">
<img src="https://github.com/MarekSlenker/MorphoTools2/blob/master/vignettes/figs/pca.pops.characters-1.png" width="580">
</p>


```r
plotPoints(pca.centaurea, col = c("blue","green","red","orange"), cex = 0.5)
plotAddLegend(pca.centaurea, col = c("blue","green","red","orange"), x = "bottomright", cex = 0.8, 
                                                                    box.type = "n", ncol = 2)

# Semi-transparent spiders
plotAddSpiders(pca.centaurea, col=c(rgb(0,0,255, max=255, alpha=50), # blue
                                    rgb(0,255,0, max=255, alpha=50), # green
                                    rgb(255,0,0, max=255, alpha=50), # red
                                    rgb(255,102,0, max=255, alpha=50))) # orange
```

<p align="center">
<img src="https://github.com/MarekSlenker/MorphoTools2/blob/master/vignettes/figs/pca.spiders1-1.png" width="580">
</p>



To highlight only some groups in colour, set the colour values of groups not to be highlighted to `NA`.


```{r echo = TRUE, eval=FALSE}
plotPoints(pca.centaurea, col = c("blue","green","red","orange"), cex = 0.5)

plotAddSpiders(pca.centaurea, col=c(NA,NA,NA,rgb(255,102,0,max=255,alpha=100)))
```

<p align="center">
<img src="https://github.com/MarekSlenker/MorphoTools2/blob/master/vignettes/figs/pca.spiders2-1.png" width="580">
</p>


```r
plotPoints(pca.centaurea, col = c("blue","green","red","orange"), cex = 0.7)
plotAddLegend(pca.centaurea, col = c("blue","green","red","orange"), x = "bottomright", pt.cex = 1.3,
                                                                       box.type = "n", ncol = 2)

plotAddEllipses(pca.centaurea, col = c("blue","green","red","orange"), lwd = 2)
```
<p align="center">
<img src="https://github.com/MarekSlenker/MorphoTools2/blob/master/vignettes/figs/pca.ellipses-1.png" width="580">
</p>

```r
plotPoints(pca.centaurea, type = "n", xlim = c(-5,7.5), ylim = c(-5,4))

plotAddEllipses(pca.centaurea, col = c("blue","green","red","orange"), lwd = 2)

plotAddLegend(pca.centaurea, col = c("blue","green","red","orange"), x = "bottomright", box.type = "n", ncol = 2)
```
<p align="center">
<img src="https://github.com/MarekSlenker/MorphoTools2/blob/master/vignettes/figs/pca.legend-1.png" width="580">
</p>


To draw a 3D scatterplot, the `plot3Dpoints()` function can be used. The `theta` and `phi` arguments define the viewing direction (azimuthal direction and co-latitude, respectively).

```{r echo = TRUE, eval=FALSE}
plot3Dpoints(pca.centaurea, col = c("blue","green","red","orange"), phi = 20, theta = 30)
```
<p align="center">
<img src="https://github.com/MarekSlenker/MorphoTools2/blob/master/vignettes/figs/pca.3D-1.png" width="580">
</p>


```{r echo = TRUE, eval=FALSE}
plot3Dpoints(pca.pops, col = c("blue","green","red","orange"), labels = T)
```
<p align="center">
<img src="https://github.com/MarekSlenker/MorphoTools2/blob/master/vignettes/figs/pca.3D2-1.png" width="580">
</p>


