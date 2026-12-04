# Class 7: Machine Learning One
Jillian Wilson 200477724

## Background

Today we will explore some unsupervised machine laerning methods that
are very popular in bioinformatics, including clustering and
dimesnionality reduction methods.

## K-means clustering

The main function in “base R” for K-means is called `kmeans()`.

Before going too deep let’s makeup some data to cluster where we know
what the answer should be. For this we can use the `rnorm()` function.

``` r
hist(rnorm(10000))
```

![](Class07_files/figure-commonmark/unnamed-chunk-1-1.png)

> Q. Return 30 numbers centered at +3 and another 30 ceneted at -3:

``` r
x <- c(rnorm(30, mean=3),
       rnorm(30, mean= -3))
x
```

     [1]  2.79851794  3.33741108  4.38807710  3.07573795  2.19032244  2.72616160
     [7]  2.32659790  5.25164870  1.73198973  5.16406508  3.63221701  1.97820954
    [13]  2.37281005  2.48047007  3.50684271  2.00984262  2.66483120  1.84209768
    [19]  3.01475273  2.11996373  2.99671725  2.52749652  3.14657299  2.52781482
    [25]  3.92314728  4.04680124  3.00776777  1.81022763  4.02389802 -0.07347313
    [31] -3.14629094 -2.57285835 -1.78878606 -5.32769987 -3.33810481 -2.52504046
    [37] -5.55596298 -4.15160245 -2.64105006 -3.93448569 -3.48685162 -3.36498117
    [43] -2.67326877 -3.79825049 -3.45563057 -2.57269023 -1.61223598 -3.37111692
    [49] -3.34468964 -2.61453446 -4.04519725 -3.43699340 -3.61841910 -1.79345072
    [55] -3.00267854 -3.75985166 -1.77649587 -4.07110623 -3.65669626 -3.68271691

``` r
z <- cbind(x=x, y=rev(x))
z
```

                    x           y
     [1,]  2.79851794 -3.68271691
     [2,]  3.33741108 -3.65669626
     [3,]  4.38807710 -4.07110623
     [4,]  3.07573795 -1.77649587
     [5,]  2.19032244 -3.75985166
     [6,]  2.72616160 -3.00267854
     [7,]  2.32659790 -1.79345072
     [8,]  5.25164870 -3.61841910
     [9,]  1.73198973 -3.43699340
    [10,]  5.16406508 -4.04519725
    [11,]  3.63221701 -2.61453446
    [12,]  1.97820954 -3.34468964
    [13,]  2.37281005 -3.37111692
    [14,]  2.48047007 -1.61223598
    [15,]  3.50684271 -2.57269023
    [16,]  2.00984262 -3.45563057
    [17,]  2.66483120 -3.79825049
    [18,]  1.84209768 -2.67326877
    [19,]  3.01475273 -3.36498117
    [20,]  2.11996373 -3.48685162
    [21,]  2.99671725 -3.93448569
    [22,]  2.52749652 -2.64105006
    [23,]  3.14657299 -4.15160245
    [24,]  2.52781482 -5.55596298
    [25,]  3.92314728 -2.52504046
    [26,]  4.04680124 -3.33810481
    [27,]  3.00776777 -5.32769987
    [28,]  1.81022763 -1.78878606
    [29,]  4.02389802 -2.57285835
    [30,] -0.07347313 -3.14629094
    [31,] -3.14629094 -0.07347313
    [32,] -2.57285835  4.02389802
    [33,] -1.78878606  1.81022763
    [34,] -5.32769987  3.00776777
    [35,] -3.33810481  4.04680124
    [36,] -2.52504046  3.92314728
    [37,] -5.55596298  2.52781482
    [38,] -4.15160245  3.14657299
    [39,] -2.64105006  2.52749652
    [40,] -3.93448569  2.99671725
    [41,] -3.48685162  2.11996373
    [42,] -3.36498117  3.01475273
    [43,] -2.67326877  1.84209768
    [44,] -3.79825049  2.66483120
    [45,] -3.45563057  2.00984262
    [46,] -2.57269023  3.50684271
    [47,] -1.61223598  2.48047007
    [48,] -3.37111692  2.37281005
    [49,] -3.34468964  1.97820954
    [50,] -2.61453446  3.63221701
    [51,] -4.04519725  5.16406508
    [52,] -3.43699340  1.73198973
    [53,] -3.61841910  5.25164870
    [54,] -1.79345072  2.32659790
    [55,] -3.00267854  2.72616160
    [56,] -3.75985166  2.19032244
    [57,] -1.77649587  3.07573795
    [58,] -4.07110623  4.38807710
    [59,] -3.65669626  3.33741108
    [60,] -3.68271691  2.79851794

``` r
plot(z)
```

![](Class07_files/figure-commonmark/unnamed-chunk-3-1.png)

In Kmeans only two arguments are necessary.

``` r
k <- kmeans(z, centers =2)
k
```

    K-means clustering with 2 clusters of sizes 30, 30

    Cluster means:
              x         y
    1  2.884985 -3.270658
    2 -3.270658  2.884985

    Clustering vector:
     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

    Within cluster sum of squares by cluster:
    [1] 59.3016 59.3016
     (between_SS / total_SS =  90.6 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

> Q. how do. you get at the main clustering result (i.e. the “clustering
> vector” aka “membership vector” or “cluster)

``` r
k$cluster
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

> Q. Make a results figure showing our data colored by cluster
> membership and bonus points add the cluster centers in a different
> color.

``` r
plot(z, col=k$cluster)
points(k$centers, col="blue", pch=2, cex=2)
```

![](Class07_files/figure-commonmark/unnamed-chunk-6-1.png)

> Q. Run k-means and cluster into 4 groups and show the results figure
> as above.

``` r
k4 <- kmeans(z, 4)
plot(z, col=k4$cluster)
points(k4$centers, col="blue", pch=2, cex=2)
```

![](Class07_files/figure-commonmark/unnamed-chunk-7-1.png)

> Q. Run kmeans with different values of `centers` between 1 and 10

``` r
ans <- NULL

for(i in 1:10) {
  #cat(i, "\n")
  k <- kmeans(z, centers=i)
  ans <- c(ans, k$tot.withinss)
}
```

``` r
plot(ans, type="o")
```

![](Class07_files/figure-commonmark/unnamed-chunk-9-1.png)

\##Hierarchiacal Clustering

The main function for hierarchical clustering in base R is called
`hclust()`.

This function does not take our “raw” data for clustering rather you
must provide it with a “distance matrix” computed from your data.

``` r
d <- dist(z)
hc <- hclust(d)
hc
```

    Call:
    hclust(d = d)

    Cluster method   : complete 
    Distance         : euclidean 
    Number of objects: 60 

There is a specific plot method for hclust results

``` r
plot(hc)
abline(h=8, col="red")
```

![](Class07_files/figure-commonmark/unnamed-chunk-11-1.png)

We can “cut” our tree at a given height to yield gorupings
(i.e. clusters). In R we do this with the `cutree()`

``` r
cutree(hc, h=8)
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 3 3 3 3 3 3 3
    [39] 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3 3

We can also run `cutree()` with `k=2` instead of a give `h=` height
value.

``` r
grps <- cutree(hc, k=2)
grps
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

> Q. Make a results figure of our data `z` colored by our Hierarchical
> Clustering results:

``` r
plot(z, col=grps)
```

![](Class07_files/figure-commonmark/unnamed-chunk-14-1.png)

## Principal Componenet Analysis (PCA)

Here we play with some silly data on the unhealthy eating habits of
folks from the UK.

### Data import

``` r
url <- "https://tinyurl.com/UK-foods"
x <- read.csv(url, row.names= 1)
x
```

                        England Wales Scotland N.Ireland
    Cheese                  105   103      103        66
    Carcass_meat            245   227      242       267
    Other_meat              685   803      750       586
    Fish                    147   160      122        93
    Fats_and_oils           193   235      184       209
    Sugars                  156   175      147       139
    Fresh_potatoes          720   874      566      1033
    Fresh_Veg               253   265      171       143
    Other_Veg               488   570      418       355
    Processed_potatoes      198   203      220       187
    Processed_Veg           360   365      337       334
    Fresh_fruit            1102  1137      957       674
    Cereals                1472  1582     1462      1494
    Beverages                57    73       53        47
    Soft_drinks            1374  1256     1572      1506
    Alcoholic_drinks        375   475      458       135
    Confectionery            54    64       62        41

``` r
rownames(x) <- x[,1]
#x <- x[,-1]
#x
```

``` r
barplot(as.matrix(x), beside=T, col=rainbow(nrow(x)))
```

![](Class07_files/figure-commonmark/unnamed-chunk-17-1.png)

A plot that is useful is the pairs plot:

``` r
pairs(x, col=rainbow(nrow(x)), pch=16)
```

![](Class07_files/figure-commonmark/unnamed-chunk-18-1.png)

``` r
library(pheatmap)

pheatmap( as.matrix(x) )
```

![](Class07_files/figure-commonmark/unnamed-chunk-19-1.png)

## PCA to the rescue

The main function in “base R” for PCA is called `prcomp()`

For this function we will want to take the transpose of our data so we
analyze the foods.

``` r
pca <- prcomp(t(x))
```

We can see how well our PCs are doing:

``` r
summary(pca)
```

    Importance of components:
                                PC1      PC2      PC3       PC4
    Standard deviation     324.1502 212.7478 73.87622 3.176e-14
    Proportion of Variance   0.6744   0.2905  0.03503 0.000e+00
    Cumulative Proportion    0.6744   0.9650  1.00000 1.000e+00

``` r
library(ggplot2)
```

Let’s make our main PC plot results figure

``` r
pca$x
```

                     PC1         PC2        PC3           PC4
    England   -144.99315   -2.532999 105.768945 -4.894696e-14
    Wales     -240.52915 -224.646925 -56.475555  5.700024e-13
    Scotland   -91.86934  286.081786 -44.415495 -7.460785e-13
    N.Ireland  477.39164  -58.901862  -4.877895  2.321303e-13

``` r
ggplot(pca$x) +
  aes(PC1, PC2) +
  geom_point(col = c("orange", "red", "blue", "darkgreen"))
```

![](Class07_files/figure-commonmark/unnamed-chunk-24-1.png)

``` r
#col=c("orange", "red", "blue", "darkgreen")
```

Finally, let’s plot the variable “loadings” i.e. how the orignal
variables contributs to the PC1.

``` r
ggplot(pca$rotation) +
  aes(PC1, row.names(pca$rotation)) +
  geom_col()
```

![](Class07_files/figure-commonmark/unnamed-chunk-25-1.png)
