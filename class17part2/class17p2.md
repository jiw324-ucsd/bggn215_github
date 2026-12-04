# class 17 part 2
jillian wilson

``` r
data <- read.table("https://bioboot.github.io/bggn213_W19/class-material/rs8067378_ENSG00000172057.6.txt")
```

``` r
head(data)
```

       sample geno      exp
    1 HG00367  A/G 28.96038
    2 NA20768  A/G 20.24449
    3 HG00361  A/A 31.32628
    4 HG00135  A/A 34.11169
    5 NA18870  G/G 18.25141
    6 NA11993  A/A 32.89721

``` r
table(data$geno)
```

    A/A A/G G/G 
    108 233 121 

``` r
summary(data)
```

           sample           geno          exp        
     Length   :462   Length   :462   Min.   : 6.675  
     N.unique :462   N.unique :  3   1st Qu.:20.004  
     N.blank  :  0   N.blank  :  0   Median :25.116  
     Min.nchar:  7   Min.nchar:  3   Mean   :25.640  
     Max.nchar:  7   Max.nchar:  3   3rd Qu.:30.779  
                                     Max.   :51.518  

``` r
tapply(data$exp, data$geno, median)
```

         A/A      A/G      G/G 
    31.24847 25.06486 20.07363 

> Q13: Read this file into R and determine the sample size for each
> genotype and their corresponding median expression levels for each of
> these genotypes. Hint: The read.table(), summary() and boxplot()
> functions will likely be useful here. There is an example R script
> online to be used ONLY if you are struggling in vein. Note that you
> can find the medium value from saving the output of the boxplot()
> function to an R object and examining this object. There is also the
> medium() and summary() function that you can use to check your
> understanding.

The A/A genotype has 108 samples with a median ORMDL3 expression of
31.25. The A/G genotype has 233 samples with a median expression of
25.06. The G/G genotype has 121 samples with a median expression of
20.07. ORMDL3 expression was highest in A/A and lowest in G/G.

``` r
boxplot(exp ~ geno, data = data,
        xlab = "Genotype",
        ylab = "ORMDL3 Expression",
        main = "ORMDL3 Expression by Genotype")
```

![](class17p2_files/figure-commonmark/unnamed-chunk-6-1.png)

> Q14: Generate a boxplot with a box per genotype, what could you infer
> from the relative expression value between A/A and G/G displayed in
> this plot? Does the SNP effect the expression of ORMDL3? Hint: An
> example boxplot is provided overleaf – yours does not need to be as
> polished as this one.

The boxplot shows that individuals with the A/A genotype have the
highest ORMDL3 expression, but individuals with the G/G genotype have
the lowest. Individuals with the A/G genotype have intermediate
expression levels. This might mean that the rs8067378 SNP is associated
with ORMDL3 expression, and the G allele associated with lower
expression. Association does not always mean the SNP directly causes the
difference in expression though.
