Goal: https://github.com/MRCIEU/rhds.rpackage

In this session we will

- Integrate unit testing into the R package
- Automate R package checks every time you push to GitHub


## Unit testing

Unit testing is a fundamental part of software engineering, and increasingly common in scientific code repositories. It involves writing tests with expected outcomes, and then checking that the code execution results in those expected outcomes.

We'll write a unit test in our R package for the function:

```r
extract.participant <- function(id) {
  sub("TCGA-[^-]+-([^-]+)-.*", "\\1", id)
}
```

Use the devtools library to use the `testthat` unit testing system in R (in the **package** directory:

```r
library(devtools)
use_testthat()
```

This creates a new folder called `tests/testthat`, create a new file in there called `test_extract.r`.

We will 