As with any statistical software, the first task is to import raw data. However, raw data may contain errors (e.g. typos in numbers or decimal points) and missing values which should be corrected or removed. One should also consider removing very highly correlated characters that could distort the results of some multivariate analyses. Moreover, an assessment of the normality of distribution of data is a prerequisite for some statistical tests. If this assumption is not met, the distribution of data can be improved by transformation, or non-parametric methods that do not require normality of distribution of data can be preferred. The following chapters go through these issues and end up with a cleaned-up dataset ready for exploring the morphological differentiation among taxa (or any defined groups).


## Data import

Data can be imported from plain text files (tab-, comma-, or space-delimited, see below) or from spreadsheet files. The following structure of input data is required:

* the first row containing variable names;
* rows each containing values for a single individual sample or any other kind of sampling unit;
* the first three columns containing unique identifiers of individuals, populations and taxa/groups (named “ID”, “Population” and “Taxon”)[<sup>1</sup>](#Notes); and
* the fourth and next columns holding values of morphological characters[<sup>2</sup>](#Notes).  

&nbsp;  

<p align="center">

| ID      	| Population 	| Taxon 	| SN   	| SF   	| ST   	| SFT  	| LL   	| LW  	| LLW  	|
|---------	|------------	|-------	|------	|------	|------	|------	|------	|-----	|------	|
| RTE1    	| RTE        	| hybr  	| 35.2 	| 23.6 	| 58.8 	| 0.4  	| 11.2 	| 3.9 	| 2.87 	|
| RTE2    	| RTE        	| hybr  	| 39   	| 11.8 	| 50.8 	| 0.23 	| 7.2  	| 2.6 	| 2.77 	|
| RUS112  	| RUS        	| hybr  	| 24.8 	| 23.4 	| 48.2 	| 0.49 	| 7.1  	| 2.8 	| 2.54 	|
| RUS113  	| RUS        	| hybr  	| 30   	| 25.5 	| 55.5 	| 0.46 	| 10.2 	| 3.7 	| 2.76 	|
| OLE1272 	| OLE1       	| ps    	| 48.6 	| 6.3  	| 54.9 	| 0.11 	| 8.6  	| 3.8 	| 2.26 	|
| OLE1273 	| OLE1       	| ps    	| 58.1 	| 10   	| 68.1 	| 0.15 	| 11.2 	| 3.7 	| 3.03 	|
| OLE1274 	| OLE1       	| ps    	| 30.7 	| 26.6 	| 57.3 	| 0.46 	| 7.9  	| 3.1 	| 2.55 	|
| STGH309 	| STGH       	| ps    	| 77.1 	| 15.5 	| 92.6 	| 0.17 	| 11.6 	| 3.9 	| 2.97 	|
| STGH310 	| STGH       	| ps    	| 35.6 	| 19.2 	| 54.8 	| 0.35 	| 9.5  	|     	| *NA* 	|

</p>

Use underscores (`_`) instead of spaces, and avoid special characters (e.g. punctuation marks). Missing values have to be represented as empty cells or by the text `NA`.  

In this tutorial, we will use the centaurea dataset, containing measurements of 25 morphological characters of three diploid species of the *Centaurea phrygia* complex: *C. phrygia* s.str. (abbreviated "ph"), *C. pseudophrygia* ("ps") and *C. stenolepis* ("st") and the putative hybrid of the last two species abbreviated as "hybr" (for details, see [Koutecký, 2015](https://link.springer.com/article/10.1007/s00606-014-1153-2)). The centaurea dataset is included with this package. Execute the command `data(centaurea)` to load this data to the R workspace.

```r
data(centaurea)
```

In general, morphological data can be imported using the `read.morphodata()` function, providing a path to the data[<sup>3</sup>](#Notes). The argument `dec` stands for the character used in the file for the decimal separator, and `sep` is the column delimiter character, usually a blank space `""`, comma `","` or tab `"\t"`. The default values are a dot and a tab (`"\t"`), respectively, and these may be omitted from the function call. To read data from clipboard (select cells in the spreadsheet, press Ctrl+C ), set `file = "clipboard"`.


```r
centaurea = read.morphodata(file = "<PATH TO centaurea.txt>", dec = ".", sep = "\t")
centaurea = read.morphodata(file = "clipboard")
```

The dataset now exists as a `morphodata` object in R. The `morphodata` object, like other objects used later, is defined as a `list`. In R, lists act as containers for data. Elements stored in the `morphodata` object can be referenced by the `$` notation. Type `centaurea$` and press the tab key to see the contained elements. The command `centaurea$Taxon` prints the values to the R console. Run `?morphodata` to see the structure of a `morphodata` object. Alternatively, the following commands display basic information about the dataset or show data in the data viewer.

```r
summary(centaurea)
#> Object of class 'morphodata'
#> - contains 33 populations
#> - contains 4 taxa (defined groups)
#>
#> Populations: BABL, BABU, BOL, BRT, BUK, CERM, CERV, CZLE, DEB, DOM, DUB, HVLT, KASH,
#> KOT, KOZH, KRO, LES, LIP, MIL, NEJ, NSED, OLE1, OLE2, PREL, PRIS, PROS, RTE, RUS,
#> SOK, STCV, STGH, VIT, VOL
#> Taxa (defined groups): hybr, ph, ps, st


samples(centaurea)
#> [1] "BABL1146" "BABL1147" "BABL1148" "BABL1149" "BABL1150" "BABL1151"
#> [7] "BABL1152" "BABL1153" "BABL1154" "BABL1155" "BABL1156" "BABL1157"
#> [13] "BABL1158" "BABL1159" "BABL1164" "BABL1165" "BABL1166" "BABL1170"
#> [19] "BABL1171" "BABL1174" "BABU834" "BABU835" "BABU836" "BABU837"
#> [25] "BABU838" "BABU839" "BABU840" "BABU841" "BABU842" "BABU843"
#> [31] "BABU845" "BABU848" "BABU851" "BABU852" "BABU854" "BABU855"
#> [37] "BABU856" "BABU857" "BABU859" "BABU860" "BOL1176" "BOL1177"
#> [43] "BOL1178" "BOL1179" "BOL1180" "BOL1181" "BOL1182" "BOL1183"
#> [49] "BOL1184" "BOL1185" "BOL1186" "BOL1187" "BOL1188" "BOL1189"
#> [55] "BOL1190" "BOL1191" "BOL1192" "BOL1193" "BOL1194" "BOL1200"
#> [61] "BRT1773" "BRT1774" "BRT1775" "BRT1778" "BRT1779" "BRT1780"
#> [67] "BRT1781" "BRT1782" "BRT1783" "BRT1784" "BRT1785" "BRT1788"
#> [73] "BRT1792" "BRT1794" "BRT1795" "BRT1797" "BRT1798" "BRT1799"
#> [ reached getOption("max.print") -- omitted 574 entries ]


populations(centaurea)
#> [1] "BABL" "BABU" "BOL" "BRT" "BUK" "CERM" "CERV" "CZLE" "DEB" "DOM"
#> [11] "DUB" "HVLT" "KASH" "KOT" "KOZH" "KRO" "LES" "LIP" "MIL" "NEJ"
#> [21] "NSED" "OLE1" "OLE2" "PREL" "PRIS" "PROS" "RTE" "RUS" "SOK" "STCV"
#> [31] "STGH" "VIT" "VOL"


taxa(centaurea)
#> [1] "hybr" "ph" "ps" "st"


characters(centaurea)
#> [1] "SN" "SF" "ST" "SFT" "LL" "LW" "LLW" "LM" "LBA" "LBS" "LS" "IL"
#> [13] "IW" "ILW" "CG" "ML" "MW" "MLW" "MF" "IS" "IV" "AL" "AW" "ALW"
#> [25] "AP"


viewMorphodata(centaurea)
```
-------
#### Notes:  
1: If the **population level is missing or inapplicable** (e.g. more than one individual only in some populations and/or very low number of individuals per population), copy the values from the "ID" column to the "Population" column. This will allow analysing such data by most methods except analyses considering the population level.

2: **The morphological characters** can be quantitative, binary (coded as 0/1), or multi-state ordered categorical (semiquantitative, rank-ordered) characters (e.g. 1 = small, 2 = medium, 3 = large, where change from state 1 to 3 is more costly than change from 1 to 2). By contrast, unordered categorical (qualitative, nominal) characters (e.g. describing colour: 1 = red, 2 = green, 3 = blue) are not applicable in most analyses (e.g. principal component or discriminant analyses). If there is a reason to include such unordered multistate characters, these characters either have to be coded as binary characters as follows: redFlowers (0/1), greenFlowers (0/1), blueFlowers (0/1), or, in some cases, coefficients for mixed data (e.g. the Gower coefficient) should be used.

3: **Example dataset** in txt and xlsx formats are stored in the "extdata" directory of the MorphoTools2 package installation directory. To find the path to the package location run `system.file("extdata", package = "MorphoTools2")`.

## Assessing normality of data

An assessment whether the data are approximately normally distributed is a prerequisite for many statistical tests, even though many analyses are quite robust to moderate deviations from normality. Out of the analyses used here, normality of distribution is required by Pearson’s correlation coefficient and discriminant analysis (both canonical and linear or quadratic classificatory analysis). The normality of distribution of data is not an inevitable assumption of hierarchical clustering, principal component analysis, principal coordinates analysis or non-metric multidimensional scaling.  
There are two main approaches to assessing normality: numerical and graphical. Please note that, although all methods available in the `MorphoTools2` package are presented here, there is no need to use all these methods at once.    

### Shapiro-Wilk test of normality  

The normality of distribution of each character at the level of a taxon can be tested using the Shapiro-Wilk statistic. If the calculated p-value of a certain character is below a set threshold (0.05 is the default, but this can be changed using the `p.value` argument), we can reject the null hypothesis that characters are normally distributed. The default behaviour is to print only *`normally distributed`* or *`NOT normally distributed`* as the result, but setting the `p.value` to `NA` displays the exact p-values.

```r
shapiroWilkTest(centaurea)
#> hybr                          ph
#> SN NOT normally distributed   NOT normally distributed 
#> SF NOT normally distributed   NOT normally distributed 
#> ST NOT normally distributed   NOT normally distributed 
#> SFT NOT normally distributed  NOT normally distributed 
#> LL normally distributed       normally distributed 
#> LW normally distributed       normally distributed 
#> LLW normally distributed      NOT normally distributed 
#> st                            ps
#> SN normally distributed       NOT normally distributed
#> SF NOT normally distributed   NOT normally distributed
#> ST NOT normally distributed   NOT normally distributed
#> SFT NOT normally distributed  NOT normally distributed
#> LL NOT normally distributed   NOT normally distributed
#> LW NOT normally distributed   normally distributed
#> LLW NOT normally distributed  NOT normally distributed
#> [ reached 'max' / getOption("max.print") -- omitted 18 rows ]

```

Because the results are rather extensive (depending on the number of groups and characters), they can be assigned to an object and exported to the clipboard or a file using the `exportRes()` function. This function is designed to export the results in a spreadsheet-like form. If needed, the default decimal separator (`dec`) and column delimiter character (`sep`) can be changed using the respective arguments; see the `exportRes()` function’s documentation for details.  

```r
swTest = shapiroWilkTest(centaurea)
exportRes(swTest, file = "clipboard")
exportRes(swTest, file = "D:/Projects/Centaurea/morpho/shapiroWilkTest.txt")
```

### Histograms  

Histograms are a traditional way of displaying the shape of the distribution of data. The function `histCharacter()` displays the within-group distribution of values of a particular character for each taxon. The density curve smoothing of the histogram (black) and the normal distribution curve (red) are drawn as default but can be removed by setting the `densityLine` and `normDistLine` arguments to `FALSE`. Missing data are omitted.  

```r
histCharacter(centaurea, character = "SF")
```
<p align="center">
<img src="https://github.com/MarekSlenker/MorphoTools2/blob/master/vignettes/figs/histCharacter-1.png" width="580">
</p>

To save histograms for all characters with default settings to a new folder (in the working directory), use the `histAll()` function.

```r
histAll(centaurea, folderName = "histograms")
```

### Normal Q-Q plot  

The normal Q-Q plot is another graphical method of assessing normality. The points should lie as close to the line as possible, with no obvious pattern of deviation from the line. Deviations from this line correspond to various types of non-normality.

The function `qqnormCharacter()` draws a Q-Q plot for each taxon and a particular character. The function `qqnormAll()` does the same for all characters (and save images to a new folder). Missing data are omitted. 



```r
qqnormCharacter(centaurea, character = "SF")
```

<p align="center">
<img src="https://github.com/MarekSlenker/MorphoTools2/blob/master/vignettes/figs/qqnormCharacter-1.png" width="580">
</p>

```{r echo = TRUE, eval=FALSE}
qqnormAll(centaurea, folderName = "qqnormPlots")
```


***

Most of the characters in the centaurea dataset do not have normal distribution. In general, there are two options: 
The distribution of data can be improved by transformation to make it more like normal, or non-parametric methods that do not require normality of distribution (Spearman's correlation coefficient instead of Pearson's and k nearest neighbours classificatory discriminant analysis instead of linear or quadratic DA) may be preferred.  

The transformation of data is addressed in the following section. However, in all following analyses, the original data are used and non-parametric methods preferred.  

## Data transformation

The characters that deviate the most from the normal distribution can be transformed to improve their distribution (to make them normally distributed or at least to achieve lower deviation from normality). From the wide palette of applicable transformations (e.g. logarithmic, square root, cube root, arcsine), the one which improves the distribution of a particular character the most should be chosen. Note that, when using a log transformation, a constant should be added to all values to make them all positive before transformation if there are zero values in the data, because the argument of the logarithm can only take positive numbers. The arcsine transformation is often used for proportions and percentages (for values ranging from 0 to 1).  

Transformation can be done using the `transformCharacter()` function, which, in addition to the data object, the name of the character to be transformed (`character`) and a new name for the transformed character (`newName`; not required), takes as argument an anonymous function (`FUN`), also known as a lambda expression. Without long explanation, this is where to place the function that will transform the data. Transformed values will replace original values of the character, under the old or new name, if the `newName` argument is set.  
  
As the `transformCharacter()` takes another function as an argument (`FUN`), there is an inexhaustible amount of potential transformations:  

For a right-skewed (positive) distribution, the following can be used:  
* logarithmic transformation (natural): `FUN = function(x) log(100*x+1)`  
* logarithmic transformation (common): `FUN = function(x) log10(100*x+1)`  
* square root transformation: `FUN = function(x) sqrt(x)`   
* cube root transformation: `FUN = function(x) x^(1/3)`   
* arcsine transformation: `FUN = function(x) asin(sqrt(x))`  

For a left-skewed (negative) distribution, the following can be used:   
* logarithmic transformation (natural): `FUN = function(x) log((100*max(x)+1)-x)`  
* logarithmic transformation (common): `FUN = function(x) log10((100*max(x)+1)-x)`  
* square root transformation: `FUN = function(x) sqrt((max(x)+1)-x)`    
* cube root transformation: `FUN = function(x) ((max(x)+1)-x)^(1/3)`    
* arcsine transformation: `FUN = function(x) asin(sqrt((max(x))-x))`  


As stated above, when applying a log transformation, a constant should be added to all values to make them all positive before transformation. However, log transformation (besides changing the shape of the distribution) also changes multiplication to sum (the values differ x-times vs differ by x). For small values of x, adding 1 significantly alters the original ratios, so when log-transforming small numbers, it is recommended to first multiply x by some constant (e.g. 100) and then add 1, as is shown in the examples above.  

The following figure depicts the effects of different types of transformation on the same data. 

<p align="center">
<img src="https://github.com/MarekSlenker/MorphoTools2/blob/master/vignettes/figs/transformations-1.png" width="580">
</p>


So finally, to apply a square root transformation to character `SF`, the following code can be used.


```r
centaurea = transformCharacter(centaurea, character = "SF", newName = "SF.sqrt", 
                               FUN = function(x) sqrt(x))
```


## Box Plots

Boxplots are a handy tool for detecting outlier values (potential typos, missing decimal points, etc.), between-species dissimilarities and critical morphological values discriminating among species.  

Boxplots can be produced for a particular character using the `boxplotCharacter()` function or for all characters at once by invoking the `boxplotAll()` function, which saves all boxplots to a new folder in the working directory or other location. A box is drawn from the first to the third quartile (25th-75th percentiles), a horizontal line drawn inside denotes the median (50th percentile). The whiskers can be extended to the desired percentiles using the arguments `lowerWhisker` and `upperWhisker`. Missing data are omitted. Many graphic parameters can be set; run `?boxplotCharacter` for details. 

```r
boxplotCharacter(centaurea, character="AL", col=c("blue","green","red","orange"))
```

<p align="center">
<img src="https://github.com/MarekSlenker/MorphoTools2/blob/master/vignettes/figs/boxplotCharacter1-1.png" width="580">
</p>


```r
boxplotCharacter(centaurea, character = "AL", pch = 1,
                 lowerWhisker = 0.1, upperWhisker = 1)
```

<p align="center">
<img src="https://github.com/MarekSlenker/MorphoTools2/blob/master/vignettes/figs/boxplotCharacter2-1.png" width="580">
</p>



```r
boxplotCharacter(centaurea, character = "AL", outliers = FALSE,
                 frame = FALSE, horizontal = T, notch = TRUE)
```

<p align="center">
<img src="https://github.com/MarekSlenker/MorphoTools2/blob/master/vignettes/figs/boxplotCharacter3-1.png" width="580">
</p>

The default behaviour is to plot outliers (as asterisks be default, but this can be changed in the `pch` argument; `outliers = FALSE` will suppress the plotting of outliers) and to show the trimmed range (omitting 10% of the most extreme values) using whiskers.  

Boxplots for all characters with the default settings can be saved to a new folder (in the working directory) using the following command:

```r
boxplotAll(centaurea, folderName = "boxplots")
```



## Descriptive statistics

The table of descriptive statistics is a less comfortable way of detecting outlier values. However, it can be used for reporting descriptive statistics for morphological characters. These statistics can be calculated at the levels of populations, taxa/groups or for the whole dataset, using the functions `descrPopulation()`, `descrTaxon()` or `descrAll()`, respectively. 


Using the argument `format`, the desired output format can be specified. The keywords `$MEAN`, `$SD`, `$MIN`, `$5%`, `$25%`, `$MEDIAN`, `$75%`, `$95%` and `$MAX` are then replaced by actual values. The default behaviour (`format = NULL`) is to produce a table with all values. Run `?descrTaxon` for more details.

```r
descrTaxon(centaurea, format = "($MEAN ± $SD)", decimalPlaces = 2)
#>   group hybr ph ps st
#> 1 format (MEAN ± SD) (MEAN ± SD) (MEAN ± SD) (MEAN ± SD)
#> 2      N             120               160              240              132
#> 3     SN  (48.32 ± 23.07)  (45.22 ± 17.03)  (49.07 ± 19.13)   (55.47 ± 14.8)
#> 4     SF   (16.33 ± 9.83)  (20.12 ± 10.21)   (18.85 ± 9.08)    (9.64 ± 7.96)
#> 5     ST  (64.65 ± 23.13)  (65.34 ± 17.63)  (67.93 ± 20.93)  (65.11 ± 17.17)
#> 6    SFT    (0.27 ± 0.16)    (0.31 ± 0.14)    (0.29 ± 0.14)     (0.14 ± 0.1)
#> 7     LL   (10.78 ± 2.56)    (9.92 ± 2.41)   (10.01 ± 2.17)    (8.96 ± 2.32)
#> [ reached 'max' / getOption("max.print") -- omitted 20 rows ]

```

The results can be assigned to an object and copied to the clipboard (this fails with extensive datasets) or exported to file, both using the `exportRes()` function.

```r
descrTax = descrTaxon(centaurea, format = "($MEAN ± $SD)", decimalPlaces = 2)

exportRes(descrTax, file = "clipboard")
exportRes(descrTax, file = "descrTax.txt")
```

Please note that some of the following statistical analyses require that no character is invariant in any taxon or group. If it is, a more common practice is to add a small constant (e.g. 0.000001) to some value instead of removing the whole character.  

## 3.6 Correlations of characters

Highly correlated characters (r > |0.95|) should not be used in discriminant analysis, as this can distort the results. The function `cormat()` calculates the correlation coefficients of the characters, be it Pearson’s (default) or Spearman’s (does not require normally distributed data). The results can be exported with the `exportRes()` function. One of the pair of highly correlated characters can be removed from the dataset using the `deleteCharacter()` function, see below.

```r
correlations.s = cormat(centaurea, method = "spearman")
exportRes(correlations.s, file = "correlations.spearman.txt")
```

Significance tests are usually unnecessary for morphometric analysis. Anyway, if tests are needed, they can be performed using the `cormatSignifTest()` function.

```{r echo = TRUE, eval=FALSE}
correlations.s.signifTest = cormatSignifTest(centaurea, method = "spearman")
```

## Populations as operational taxonomic units

To simplify the overall structure, especially with large datasets, using populations instead of individuals can be considered. This means that each population will be represented by averages of the individuals' values. Missing values will be ignored.

```r
pops = populOTU(centaurea)
#> Warning: Unable to calculate the means of characters AL AW ALW AP in
#> populations LIP PREL. Values are NA.
```

There is a warning that the values of some characters are NA. How to deal with missing data is discussed in the following section.


## Missing data

Missing values are not accepted in the majority of morphological analyses. The decision what to do with missing values is on the user. There are two options: remove or replace. However, before doing anything else, let us have a look at the descriptive statistic about missing data, using the `missingCharactersTable()` and `missingSamplesTable()` functions. The amount of missing data can be summarized at various levels, namely `"taxon"`, populations (`"pop"`), or individuals (`"indiv"`). 

```r
# For demonstration only. Not all populations are displayed.
missingCharactersTable(centaurea, level = "pop")
#>    Population Taxon  N missing.percentage missing.values
#> 1        BABU  hybr 20               0.03             16
#> 2         BOL    ps 20               0.12             60
#> 3         BUK    ph 20               0.00              0
#> 4        CZLE    ps 20               0.08             40
#> 5         DEB  hybr 20               0.00              0
#> 6         DOM    st 12               0.07             20
#> 7         DUB    st 20               0.08             40
#> 8         KOT    ph 20               0.00              0
#> 9        KOZH  hybr 20               0.15             76
#> 10        LES    st 20               0.00              0
#> 11        LIP    st 20               0.16             80
#> 12        NEJ    ph 20               0.01              4
#> 13       PREL    st 20               0.16             80
#> 14        RTE  hybr 20               0.09             47
#> 15        RUS  hybr 20               0.00              0
#> 16       STCV    ph 20               0.11             56
#> 17        VIT  hybr 20               0.05             24
#> 18        VOL    st 20               0.02              8
```

```r
# For demonstration purposes only. Only a subset of data is displayed.
missingSamplesTable(centaurea, level = "pop")
#>    Population  N SN LS CG ML MF IS IV   AP  missing.percentage  missing.values
#> 1        BABU 20  0  0  0  0  0  0  0 0.20                0.03               4
#> 2         BOL 20  0  0  0  0  0  0  0 0.75                0.09              15
#> 3         BUK 20  0  0  0  0  0  0  0 0.00                0.00               0
#> 4        CZLE 20  0  0  0  0  0  0  0 0.50                0.06              10
#> 5         DEB 20  0  0  0  0  0  0  0 0.00                0.00               0
#> 6         DOM 12  0  0  0  0  0  0  0 0.42                0.05               5
#> 7         DUB 20  0  0  0  0  0  0  0 0.50                0.06              10
#> 8         KOT 20  0  0  0  0  0  0  0 0.00                0.00               0
#> 9        KOZH 20  0  0  0  0  0  0  0 0.95                0.12              19
#> 10        LES 20  0  0  0  0  0  0  0 0.00                0.00               0
#> 11        LIP 20  0  0  0  0  0  0  0 1.00                0.12              20
#> 12        NEJ 20  0  0  0  0  0  0  0 0.05                0.01               1
#> 13       PREL 20  0  0  0  0  0  0  0 1.00                0.12              20
#> 14        RTE 20  0  0  0  0  0  0  0 0.60                0.07              12
#> 15        RUS 20  0  0  0  0  0  0  0 0.00                0.00               0
#> 16       STCV 20  0  0  0  0  0  0  0 0.70                0.09              14
#> 17        VIT 20  0  0  0  0  0  0  0 0.30                0.04               6
#> 18        VOL 20  0  0  0  0  0  0  0 0.10                0.01               2
```

As indicated by the warnings above, populations LIP and PREL have the highest percentages of missing values in morphological characters (16%; 80 values per population are missing). The latter table shows that the characters AL, AW, ALW and AP are completely missing in these populations and 95% samples of population KOZH lack values of these characters.

### Removing items

The descriptive tables above show that four characters in two populations are completely missing. The user should decide between deleting the characters, using the `deleteCharacter()` function, or the populations, using the `deletePopulation()` function. As the character AP looks promising for the delimitation of *C. pseudophrygia* and *C. stenolepis*, characters will be retained and the populations removed.

```{r echo = TRUE, eval=TRUE}
centaurea = deletePopulation(centaurea, populationName = c("LIP", "PREL"))
pops = deletePopulation(pops, populationName = c("LIP", "PREL"))
```

Another available option is to delete samples with a high portion of missing data using the `deleteSample()` function. The command `deleteSample(centaurea, missingPercentage = 0.1)` returns a new `morphodata` object (dataset), retaining only samples having no more than 10% of missing data. To remove specific samples, enumerate them in the 'sampleName' argument in these functions.  

Here is the right place to mention also `deleteTaxon()` and another four functions with reversed logic, which will return only mentioned samples, populations, taxa or characters: `keepSample()`, `keepPopulation()`, `keepTaxon()` and `keepCharacter()`.

### Replacing missing values    

Missing values can be substituted by the average value of the respective character in the respective population. However, substitution by the mean introduces values that are not present in the original dataset. This approach is acceptable only if the following conditions are met: There are relatively few missing values; these missing values are scattered across characters (each character including only a few missing values); and removing all individuals or all characters with missing data would unacceptably reduce the dataset. To substitute remaining missing values by an average value, use the function `naMeanSubst()`.

```{r echo = TRUE, eval=TRUE}
centaurea = naMeanSubst(centaurea)
```

&nbsp;  
&nbsp;  

***
After examining the normality of distribution of each character, confirming that the data do not contain highly correlated characters, replacing missing values by average values and removing remaining NAs, the centaurea dataset is prepared for further analyses. It is not a bad idea to save a copy of it using the `exportRes()` function. 





















