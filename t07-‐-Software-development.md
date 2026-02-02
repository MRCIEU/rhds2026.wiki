Goal: https://github.com/MRCIEU/rhds2026/tree/t7 and https://github.com/MRCIEU/rhds.rpackage

Video walkthrough: https://mediasite.bris.ac.uk/Mediasite/Play/df27ce571415433899afadbf47105eb91d

In this session we will 

- take the functions defined in the pipeline so far
- put them into a separate R package
- use that R package in our project

**Note that this is just for illustration, and the functions that we're putting into an R package don't really deserve a package of their own! Ideally you would design an R package to have a set of re-usable functions that fill a gap and serve an important purpose.**

## Initialise the R package

We'll use the devtools R package to develop our package. It takes a few minutes to install so to save time it's already installed for you, but you could install it by running the following in R:

```r
options(repos = c(CRAN = sprintf("https://packagemanager.posit.co/cran/2025-12-07/bin/linux/noble-%s/%s", R.version["arch"], substr(getRversion(), 1, 3))))
install.packages("devtools")
```

Create a new package :

```r
library(devtools)
create("~/repo/rhds.rpackage")
```

Now we're going to open up a new VSCode window for that newly created folder. In Terminal:

```
code ~/repo/rhds.rpackage
```

This should open up a new window with the skeleton of the R package setup. 

## Create a new repository for your R package

1. Go to GitHub, create an empty repository called `rhds.rpackage` or something similar. Make sure it is **public**.
2. Follow the instructions to add all the existing files in your new R package to this repository e.g.

```
git init
git add DESCRIPTION NAMESPACE
git commit -m "first commit"
git branch -M main
git remote add origin git@github.com:<USERNAME>/rhds.rpackage.git
git push -u origin main
```

## Identify the functions in the pipeline so far

We have two VS Code windows open - one for your project, and one for your R package. We want to copy the functions in the project over to the R package, then install the R package in the project environment, and use the functions from there.

1. Use the Search function to find `<- function(` in the **project** window
2. Copy them into a new file in your **package** window, e.g. create a file called `R/functions.r`
3. Check that there are no errors and that the functions are available. In R (in the **package** window):

```r
library(devtools)
load_all()
extract.participant
```

It should identify that the function is available.

## Add a README.md

A standard format README file can be created by running the command in R:

```r
use_readme_md()
```

This may open the `README.md` file in vim - just type `:wq` to save and exit. Then you can edit it in VS Code.

- Give it a title / description
- You may wish to change the installation instructions to just say remotes::install_github("<username>/<package name>")

## Write documentation for the functions

Documentation for R packages is generated automatically, you provide documentation in a specific format called `Roxygen2` format, like this:

```r
#' Extract participant ID from TCGA barcode
#' @param id TCGA barcode
#' @return participant ID
#' @export
extract.participant <- function(id) {
  sub("TCGA-[^-]+-([^-]+)-.*", "\\1", id)
}
```

- The first line is the name of the function
- The `@param` line describes the arguments passed to the function
- The `@return` line says what is being returned
- The `@export` line says that if a user loads this package, the function will be available in the namespace.

Do this for all the functions you've included. Now we can generate the documentation automatically in R using:

```r
devtools::document()
```

Notice that it creates a new folder called `man/` that has a file for each function - this means you can now get help for the functions using

```r
?extract.participant
```

## Validate the package

We can check that the R package adheres to strict R standards by running

```r
devtools::check()
```

It will give you a list of things to resolve, e.g. creating a license, and how the functions from the `utils` package are declared.

Run

```r
use_mit_license()
```

This creates LICENSE files for the package.

Now replace `untar` with `utils::untar` in the `R/functions.r` file (there are 2 instances across the 4 functions); and you will need to namespace qualify the other function call from the utils package, i.e., amend `write.table` to `utils::write.table`.

Now we can run `devtools::check()` again - hopefully you have no errors, warnings or notes remaining.

Commit and push your changes!

## Update the version

1. In the `DESCRIPTION` file change the version to `0.1.0`. Now commit that version and push.
2. Create a "tag" for that version, i.e. label your git commit with the version number: `git tag v0.1.0; git push origin v0.1.0`

## Installing the R package in our project

Now we can update our `install.r` script to install our new package. Navigate back to the **project** window and 

1. Run `remotes::install_github("<your_username>/rhds.rpackage@v0.1.0")` in R
2. Add this line to the `install.r` script

Though note that your username will be different.

Now we can update our project to use our new package `rhds.rpackage` and delete the function definitions from the project.

Add changes, commit and push changes!


