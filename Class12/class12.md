# Class 12
Jillian Wilson

\##Background

The data for this hands on session comes from a published RNA-seq
experiment where airway smooth mucle cells were treated with
dexamethasone, a synthetic glucocorticoid steriod with anti-inflammatory
effects.

## Data Import

``` r
counts <- read.csv("airway_scaledcounts.csv", row.names=1)
metadata <- read.csv("airway_metadata.csv")
```

> Q1. How many genes are in this dataset?

``` r
nrow(counts)
```

    [1] 38694

> Q2. How many total samples (experments) and of those how many “control
> are there?

``` r
nrow(metadata)
```

    [1] 8

``` r
ncol(counts)
```

    [1] 8

``` r
table(metadata$dex)
```

    control treated 
          4       4 

``` r
sum(metadata$dex== "control")
```

    [1] 4

8 total samples and 4 control.

## Analysis

Let’s extract out just the “control” samples and then a seperate
data.frame with the “treated” samples.

``` r
control.inds <- metadata$dex== "control"
control.counts <- counts[ , control.inds ]
```

``` r
head(control.counts)
```

                    SRR1039508 SRR1039512 SRR1039516 SRR1039520
    ENSG00000000003        723        904       1170        806
    ENSG00000000005          0          0          0          0
    ENSG00000000419        467        616        582        417
    ENSG00000000457        347        364        318        330
    ENSG00000000460         96         73        118        102
    ENSG00000000938          0          1          2          0

``` r
treated.counts <- counts[ , metadata$dex == "treated"]
```

``` r
control.means <- rowMeans(control.counts)
treated.means <- rowMeans(treated.counts)

meancounts <- data.frame(control.means, treated.means)
head(meancounts)
```

                    control.means treated.means
    ENSG00000000003        900.75        658.00
    ENSG00000000005          0.00          0.00
    ENSG00000000419        520.50        546.00
    ENSG00000000457        339.75        316.50
    ENSG00000000460         97.25         78.75
    ENSG00000000938          0.75          0.00

``` r
plot(meancounts)
```

![](class12_files/figure-commonmark/unnamed-chunk-8-1.png)

``` r
plot(meancounts, log= "xy")
```

    Warning in xy.coords(x, y, xlabel, ylabel, log): 15032 x values <= 0 omitted
    from logarithmic plot

    Warning in xy.coords(x, y, xlabel, ylabel, log): 15281 y values <= 0 omitted
    from logarithmic plot

![](class12_files/figure-commonmark/unnamed-chunk-9-1.png)

``` r
library(ggplot2)

ggplot(meancounts) +
  aes(control.means, treated.means) +
  geom_point(alpha =.2)
```

![](class12_files/figure-commonmark/unnamed-chunk-10-1.png)

``` r
ggplot(meancounts)+
  aes(log(control.means), log(treated.means)) +
  geom_point(alpha=.2)
```

![](class12_files/figure-commonmark/unnamed-chunk-11-1.png)

We often use the concept of “fold-change” this is just the log fraction
of treated/control

``` r
log2(20/20)
```

    [1] 0

``` r
log2(40/20)
```

    [1] 1

``` r
log2(10/20)
```

    [1] -1

``` r
meancounts$log2fc <- log2(meancounts$treated.means/meancounts$control.means)
head(meancounts)
```

                    control.means treated.means      log2fc
    ENSG00000000003        900.75        658.00 -0.45303916
    ENSG00000000005          0.00          0.00         NaN
    ENSG00000000419        520.50        546.00  0.06900279
    ENSG00000000457        339.75        316.50 -0.10226805
    ENSG00000000460         97.25         78.75 -0.30441833
    ENSG00000000938          0.75          0.00        -Inf

The odd NaN and -Inf values in here are all due to the zero count genes
that we need to remove before doing any real analysis - as we can’t say
anything about them anyway (we have no data for them!)

``` r
to.keep <- rowSums(meancounts[,1:2]) > 10
#to.keep
mycounts <- meancounts[to.keep, ]
#mycounts
```

> How many genes do we have left after this filter?

``` r
nrow(mycounts)
```

    [1] 16490

> How many genes are “upregulated” with a log2fc \>= +2? and
> downregulated

``` r
sum(mycounts$log2fc >= 2)
```

    [1] 127

\##DESeq analysis

Ok lets do this properly and put some stats behind these numbers…

``` r
library(DESeq2)
```

For DESeq we need to supply 3 things in a very specific data structure:

-countData (our counts) - colData (our metadata) - design (setup of our
experiments)

``` r
dds <- DESeqDataSetFromMatrix(countData= counts, 
                              colData =metadata,
                              design = ~dex)
```

    converting counts to integer mode

    Warning in DESeqDataSet(se, design = design, ignoreRank): some variables in
    design formula are characters, converting to factors

``` r
dds <- DESeq(dds)
```

    estimating size factors

    estimating dispersions

    gene-wise dispersion estimates

    mean-dispersion relationship

    final dispersion estimates

    fitting model and testing

``` r
res <- results(dds)
head(res)
```

    log2 fold change (MLE): dex treated vs control 
    Wald test p-value: dex treated vs control 
    DataFrame with 6 rows and 6 columns
                      baseMean log2FoldChange     lfcSE      stat    pvalue
                     <numeric>      <numeric> <numeric> <numeric> <numeric>
    ENSG00000000003 747.194195     -0.3507030  0.168246 -2.084470 0.0371175
    ENSG00000000005   0.000000             NA        NA        NA        NA
    ENSG00000000419 520.134160      0.2061078  0.101059  2.039475 0.0414026
    ENSG00000000457 322.664844      0.0245269  0.145145  0.168982 0.8658106
    ENSG00000000460  87.682625     -0.1471420  0.257007 -0.572521 0.5669691
    ENSG00000000938   0.319167     -1.7322890  3.493601 -0.495846 0.6200029
                         padj
                    <numeric>
    ENSG00000000003  0.163035
    ENSG00000000005        NA
    ENSG00000000419  0.176032
    ENSG00000000457  0.961694
    ENSG00000000460  0.815849
    ENSG00000000938        NA

``` r
20000 * .05
```

    [1] 1000

``` r
write.csv(res, file= "my_results.csv")
```

## Summary results figure

A common summary figure combines log2 fold changes with adjusted
P-values and is called a Volcano plot:

``` r
my_cols <- rep("gray", nrow(res))
my_cols[ res$log2FoldChange >= 2] <- "pink"
my_cols[ res$log2FoldChange <= -2] <- "lightblue"
my_cols[ res$padj > 0.05] <- "gray"

ggplot(res) +
  aes(log2FoldChange, -log(padj)) +
  geom_point(col=my_cols) +
  geom_vline(xintercept= c(+2, -2), col="red") +
  geom_hline(yintercept = -log(.05), col="red")
```

    Warning: Removed 23549 rows containing missing values or values outside the scale range
    (`geom_point()`).

![](class12_files/figure-commonmark/unnamed-chunk-24-1.png)

``` r
x <- c(5,1, NA, NA, NA)
mean(x, na.rm=T)
```

    [1] 3

``` r
library(AnnotationDbi)
library(org.Hs.eg.db)
```

``` r
columns(org.Hs.eg.db)
```

     [1] "ACCNUM"       "ALIAS"        "ENSEMBL"      "ENSEMBLPROT"  "ENSEMBLTRANS"
     [6] "ENTREZID"     "ENZYME"       "EVIDENCE"     "EVIDENCEALL"  "GENENAME"    
    [11] "GENETYPE"     "GO"           "GOALL"        "IPI"          "MAP"         
    [16] "OMIM"         "ONTOLOGY"     "ONTOLOGYALL"  "PATH"         "PFAM"        
    [21] "PMID"         "PROSITE"      "REFSEQ"       "SYMBOL"       "UCSCKG"      
    [26] "UNIPROT"     

``` r
res$symbol <- mapIds(org.Hs.eg.db,
                     keys=rownames(res), #current Ids
                     keytype= "ENSEMBL", #current ID format
                    column= "SYMBOL",
                    multiVals="first") #format to map to 
res$genename <- mapIds(org.Hs.eg.db,
                     keys=rownames(res), #current Ids
                     keytype= "ENSEMBL", #current ID format
                    column= "GENENAME",
                    multiVals="first")# "GENENAME"
res$entrez <- mapIds(org.Hs.eg.db,
                     keys=rownames(res), #current Ids
                     keytype= "ENSEMBL", #current ID format
                    column= "ENTREZID",
                    multiVals="first")
```

``` r
head(res)
```

    log2 fold change (MLE): dex treated vs control 
    Wald test p-value: dex treated vs control 
    DataFrame with 6 rows and 9 columns
                      baseMean log2FoldChange     lfcSE      stat    pvalue
                     <numeric>      <numeric> <numeric> <numeric> <numeric>
    ENSG00000000003 747.194195     -0.3507030  0.168246 -2.084470 0.0371175
    ENSG00000000005   0.000000             NA        NA        NA        NA
    ENSG00000000419 520.134160      0.2061078  0.101059  2.039475 0.0414026
    ENSG00000000457 322.664844      0.0245269  0.145145  0.168982 0.8658106
    ENSG00000000460  87.682625     -0.1471420  0.257007 -0.572521 0.5669691
    ENSG00000000938   0.319167     -1.7322890  3.493601 -0.495846 0.6200029
                         padj      symbol               genename      entrez
                    <numeric> <character>            <character> <character>
    ENSG00000000003  0.163035      TSPAN6          tetraspanin 6        7105
    ENSG00000000005        NA        TNMD            tenomodulin       64102
    ENSG00000000419  0.176032        DPM1 dolichyl-phosphate m..        8813
    ENSG00000000457  0.961694       SCYL3 SCY1 like pseudokina..       57147
    ENSG00000000460  0.815849       FIRRM FIGNL1 interacting r..       55732
    ENSG00000000938        NA         FGR FGR proto-oncogene, ..        2268

``` r
write.csv(res,file= "my_results_annotated.csv")
```
