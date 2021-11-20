In some analyses, the number of characters must not exceed the number of samples. If it does, in many cases only a subset of the "best" characters contributing the most to the differentiation of taxa (predefined groups) have to be selected. Another common requirement is the linear independence of characters. No character should not be a linear combination of any other character(s). The way to eliminate such unnecessary or redundant characters is to use stepwise discriminant analysis.  

The most useful characters are identified and added to the selection step by step. After adding a new character, the significance of all the characters in the model is tested, and those whose unique contribution is no more significant (bellow the `FToStay` threshold) are excluded before the addition of the next most useful character. When none of the unselected variables meets the entry criterion (the significance of their unique contribution is bellow the `FToEnter` threshold) or the maximum number of characters (depending on the number of individuals and defined groups) is reached, the selection process stops. After the final step, the selected characters are printed to the console, ordered according their importance for the separation of the predefined groups.  

Stepwise discriminant analysis is calculated by the `stepdisc.calc()` function.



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
```