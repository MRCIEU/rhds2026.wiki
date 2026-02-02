Goal: https://github.com/MRCIEU/rhds.rpackage

Video walkthrough: https://mediasite.bris.ac.uk/Mediasite/Play/56aea4190bd74af5a8307c16472d47101d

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

The testthat package should have been installed when you installed devtools - if for some reason you don't have it (check with `library(testthat)`) you can install it with

```r
options(repos = c(CRAN = sprintf("https://packagemanager.posit.co/cran/2025-12-07/bin/linux/noble-%s/%s", R.version["arch"], substr(getRversion(), 1, 3))))
install.packages("testthat")
```

Then in the **package** directory run the following to setup the framework of files for testthat within the package:

```r
library(devtools)
use_testthat()
```

This creates a new folder called `tests/testthat`, a new testthat control file `tests/testthat.R`, and creates a new file in there called `test_extract.r` and add some tests for the function, for example:

```r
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
devtools::test()
```

Now whenever you run `devtools::check()` it will also run the tests to check that everything is passing.

## Continuous integration

An advantage of hosting your code on GitHub is that the platform has a number of features that allow you to run automatic actions on the GitHub servers whenever something changes in the repository. This is orchestrated through 'GitHub Actions'. For example, a common use case is to get GitHub to check the validity of the R package every time a commit is pushed, and to display whether or not the checks have passed on the repository.

To setup automated package checking:

```r
usethis::use_github_action("check-standard")
```

This has

- Created a new file called `.github/workflows/R-CMD-check.yaml` - this configures how the tests will be run on GitHub
- Updated the README.md file to have a badge at the top - this will display whether the R CMD CHECK has passed are not

Add these changes to your repository, commit, and push. Now whenever you push your changes to github it will run `check()` and display whether or not it passes in the `README.md`
