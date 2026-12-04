# class06: R functions
Jillian Wilson 200477724

- [A first function](#a-first-function)
- [A DNA sequence generator](#a-dna-sequence-generator)
  - [Optional format switch](#optional-format-switch)

\##Background

All functions in R have at least 3 things:

- a *name* (we pick this and use it to call the function)
- an input *arguments* (one or more comma separated inputs)
- the *body* (the lines of R code that do the work of the function)

## A first function

Let’s write a function to add some numbers:

``` r
add <- function(x, y=0) {
  x + y
}
```

We can test it out

``` r
add(x=1,y=100)
```

    [1] 101

``` r
add(c(1,2,10), 100)
```

    [1] 101 102 110

``` r
add(100)
```

    [1] 100

Function arguments can be *required* or *optional*. This just means they
have a default fall back value that is used if the user does not supply
one (like our `y` input above).

What if I wanted to run our `add()` function on three inputs?

``` r
add <- function(x, y=0, z=0) {
  x + y + z
}
```

``` r
add(1, 100, 10)
```

    [1] 111

**Side note**: R has the ability to take any number of inputs that you
don’t have to spell out like `x`, `y`, `z` via `...` called “dots” or
“elipses” input argument.

We can explicitly output or **return** a value from a function with the
special function `return()`. It is often a good idea to use this even
though we might not need it.

## A DNA sequence generator

Write a wee function to generate random nucleotide sequences of a user
specified length.

A useful function to get us tstarted here is the base R `sample()`
function.

``` r
sample(x=1:10, size=1)
```

    [1] 7

Let’s make a random di-nucleotide sequence

``` r
sample(c("A", "C", "G", "T"), size=5, replace=TRUE)
```

    [1] "G" "T" "G" "G" "A"

This is our working “snipet” of code that does what we want so lets make
it a function.

``` r
generate_dna <- function(seqlength=25) {
  sample(c("A", "C", "G", "T"), size=seqlength, replace=TRUE)
}
```

``` r
generate_dna(6)
```

    [1] "T" "A" "T" "A" "T" "T"

Now we can call teh function using the default settings where size is
set to 25

``` r
generate_dna()
```

     [1] "T" "C" "C" "A" "C" "G" "A" "A" "T" "T" "G" "G" "G" "C" "C" "T" "T" "G" "C"
    [20] "C" "C" "C" "C" "G" "G"

### Optional format switch

At the minute our lovely function returns sequences like this: “T” “G”
“T” “T” “G” “G” i.e. a multi element character vector with one
nucleotide per element of the vector.

We may want it to look like this “GGTGGT”, which will likely be more
useful.

A base R function that might help us here is `paste()`

``` r
paste(c("A", "G", "T"), collapse = "")
```

    [1] "AGT"

``` r
generate_dna <- function(seqlength=25) {
  n <- sample(c("A", "C", "G", "T"), size=seqlength, replace=TRUE) 
  paste(n, collapse= "")
}
```

``` r
generate_dna()
```

    [1] "TTTTACAGGTGCATGTCATTAGTAG"

We want to allow the user to pick the format, for this we can use a
TRUE/FALSE kind of input argument…

``` r
generate_dna <- function(seqlength=25, fasta=TRUE) {
  n <- sample(c("A", "C", "G", "T"), size=seqlength, replace=TRUE) 
  cat("Hello...")
  
  if(fasta) { 
    cat("...is it me your looking for")
    n <- paste(n, collapse= "")
  }
  return(n)
}
```

``` r
x <- generate_dna(6, fasta=TRUE)
```

    Hello......is it me your looking for

``` r
x <- generate_dna(6, fasta=FALSE)
```

    Hello...

We want FASTA format like the rest of the world uses

> len6 AGTCAT

``` r
generate_dna <- function(seqlength=25, fasta=TRUE) {
  
  n <- sample(c("A", "C", "G", "T"), size=seqlength, replace=TRUE) 
  
  if(fasta) { 
   id <- paste(">len", seqlength, sep="")
    n <- paste(n, collapse= "")
    
    cat(id,n, sep = "\n")
  }
  return(n)
}
```

``` r
x <- generate_dna(6)
```

    >len6
    CTCCTT

> Q. Write a function called `genrate_protein()` that makes random
> peptide sequences of a user specified length in FASTA format?

``` r
generate_protein <- function(seqlength=25, fasta=TRUE) {
  
  aa <- c("A", "R", "N", "D", "C", "Q", "E", "G", "H", "I", 
                   "L", "K", "M", "F", "P", "S", "T", "W", "Y", "V")
  
  n <- sample(aa, size=seqlength, replace=TRUE) 
  
  if(fasta) { 
   id <- paste(">len", seqlength, sep="")
    n <- paste(n, collapse= "")
    
    cat(id,n, sep = "\n")
  }
  return(n)
}
```

``` r
generate_protein()
```

    >len25
    REVTNWRNLEGPGPCRDYFPDKAWS

    [1] "REVTNWRNLEGPGPCRDYFPDKAWS"

> . Q. Use our new `generate_protein` function to make a series of
> random protein sequencing ranging from 6 to 13 amino acids in length

``` r
x <- generate_protein(6)
```

    >len6
    EGTPNF

``` r
x <- generate_protein(7)
```

    >len7
    SWRYQTG

``` r
x <- generate_protein(8)
```

    >len8
    NHRLTRAI

``` r
for(i in 6:13) {
  x <- generate_protein(i)
}
```

    >len6
    FKHHSH
    >len7
    WSTECVA
    >len8
    NFFAHQDN
    >len9
    PGYGIYFQY
    >len10
    MLDLHWLRWL
    >len11
    WRMITYWWLEN
    >len12
    QNHWHGSEADAW
    >len13
    PSLVVCPRLNQKL

Another very R specific way to do this is with the `sapply()` function:

``` r
sapply(6:13, generate_protein)
```

    >len6
    TGIEPW
    >len7
    YYMHCES
    >len8
    MESIRLLI
    >len9
    YFTFCEHFT
    >len10
    CFHWQKCDQN
    >len11
    DPWHRIGPMTS
    >len12
    NAPRVEYHWRSI
    >len13
    QFAWYQQQISDTI

    [1] "TGIEPW"        "YYMHCES"       "MESIRLLI"      "YFTFCEHFT"    
    [5] "CFHWQKCDQN"    "DPWHRIGPMTS"   "NAPRVEYHWRSI"  "QFAWYQQQISDTI"

> Q. Are these sequences quique in Nature. To test this we will use
> BLASTp all of them against the NR database.
>
> | Length | %Cov | %Ide | Unique |
> |--------|------|------|--------|
> | 6      | 100  | 100  | No     |
> | 7      | 100  | 100  | No     |
> | 8      | 100  | 100  | No     |
> | 9      | 100  | 88.9 | Yes    |
> | 10     | 90   | 88.9 | Yes    |
> | 11     | 100  | 76.9 | Yes    |

Q6. Connection to immunlogy?

Your immune cells recognize amino acid sequences that are 8-9 seq long
because this is the number where you can see that they are unqiue. That
is what we found with this table. If they recongized shorter seq they
wouldn’t be able to tell if the sequence was actually formed.
