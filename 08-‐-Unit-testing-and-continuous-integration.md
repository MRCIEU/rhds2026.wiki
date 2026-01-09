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

This creates a new folder called `tests/testthat`, create a new file in there called `test_extract.r` and add some tests for the function, for example:

```r
library(testthat)

test_that("extract.participant extracts participant ID correctly", {
  # Test basic TCGA ID format
  expect_equal(extract.participant("TCGA-AB-1234-01A"), "1234")
  
  # Test with different project code
  expect_equal(extract.participant("TCGA-XY-5678-11B"), "5678")
  
  # Test with longer suffix
  expect_equal(extract.participant("TCGA-CD-9999-01A-01D-1234-08"), "9999")
  
  # Test with minimal valid format
  expect_equal(extract.participant("TCGA-AB-123-01"), "123")
  
  # Test that non-matching format returns original string
  expect_equal(extract.participant("invalid-id"), "invalid-id")
})
```

In R you should now be able to run those tests, for example:

```r
library(devtools)
test()
```


