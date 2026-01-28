Goal: https://github.com/MRCIEU/rhds2026/tree/t2

In this session we will
describe and demonstrate an approach for 
controlling the versions of R and R packages that we install and use. 

This will involve a few relatively simple steps:

* Installing conda/mamba
* Using conda/mamba to install R
* Using Posit package manager to install R packages

## R packages

With the current R installation, users can install packages in the usual way e.g.:

```
install.packages("ggplot2")
```

However if you do this same command a few months later, there is very likely to be a new version of R and a new version of the package. We will use Conda/Mamba to handle the R version (below) and Posit Package Manager to handle the R packages.

Posit package manager creates a pre-built binary of every package on CRAN and Bioconductor *every single day*. See here: for details: https://packagemanager.posit.co/client/#/repos/cran/setup

So you can set your project to use packages that were built for your machine on a specific day, and this goes some way towards guaranteeing that anybody else installing software using your method will be getting the same version. To do this we will create an installation script called `install.r` in our repository:

```r
# Set CRAN repository to Posit Package Manager with pre-built binaries from a specific date
options(repos = c(CRAN = sprintf("https://packagemanager.posit.co/cran/2025-12-07/bin/linux/noble-%s/%s", R.version["arch"], substr(getRversion(), 1, 3))))

# Install required packages from CRAN to user directory
install.packages(c(
    "remotes",
    "data.table",
    "R.utils",
    "ggplot2",
    "ggrepel",
    "readxl",
    "here",
    "rmarkdown"
))

# Install specific version of meffonym package from GitHub
remotes::install_github("perishky/meffonym@9faface")
```

Now when users run this script (**please do not run it yet!**), it will do the following:

- Set the URL from which to obtain the CRAN packages (posit package manager snapshots from the date 2025-12-07 for Linux machines in this case)
- Install packages as they were built on that day
- Also install from github the `meffonym` package. Note that the version is controlled by using the `@` symbol - specify a github tag or commit hash.
- Note that this is also really fast because it doesn't have to compile any of the CRAN packages

Using this approach to install packages is reproducible, but it is not isolated to the project. i.e. if you run this script it will install it for the user, meaning you'll be stuck with the same package versions across different projects that use that package. To handle this, we will use Conda/Mamba to create an isolated environment for software installations.

## Conda/Mamba approach

Conda and Mamba are widely used package management systems. Mamba is almost identical to Conda, but slightly faster, so we'll be using Mamba in this course.

Recently, official support for R and R packages has been discontinued by Conda's main channel, but the community maintained channel `conda-forge` will continue to include R and R packages. It is possible to use `conda-forge` to install R packages, but as this is community maintained it's less guaranteed that it will be stable and persist into the future. Therefore we'll be using a hybrid approach here:

- Use Mamba to install R into your environment
- Use Posit Package Manager to install R packages into that environment and therefore control the versioning.

We'll see later on in the Containers session that the same `install.r` script can be reused to install the same packages into containers, so this is a reasonable modular approach.

### Installing conda/mamba

Conda and Mamba are *package managers*. We will focus on Mamba because it is a faster implementation than Conda. A package manager is a tool for installing packages. Mamba can be installed via a *distribution*, which is a bundle including the package manager, some core packages, and a pre-configured set of channels from which to obtain new packages.

We will use the [miniforge](https://github.com/conda-forge/miniforge) distribution to install mamba. To install:

```
curl -L -O "https://github.com/conda-forge/miniforge/releases/latest/download/Miniforge3-$(uname)-$(uname -m).sh"
bash Miniforge3-$(uname)-$(uname -m).sh -p ${HOME}/miniforge3
```

- Suggest installing it in this location: `/home/<your username>/miniforge3`
- Suggest choosing `yes` when it asks if you want conda to be initialised

After it's installed, close the current terminal and open a new one.

Now you should be able to activate mamba with:

```
mamba activate
```

You will now see that `(base)` appears at the start of your command prompt, indicating that you are in the base mamba environment. Check that mamba works with:

```
mamba --version
```

The packages mamba supports are available from different channels. I tend to configure mamba by adding the community-maintained conda-forge as a source for packages, since it has the latest versions of R:

```
conda config --add channels conda-forge
conda config --set channel_priority strict
```

### Create mamba environment with R and Bioconductor

Which versions of R are available on conda-forge?
```
mamba search r-base
```

Create the environment, activate it and install our chosen version of R:
```
mamba env create --name rhds
mamba activate rhds
mamba install r-base=4.5.2
```

Check that mamba has installed R in the current environment:
```
mamba list
```

Now you have a version of R installed which is within your environment and separate from the base environment. You can see this by typing

```
which R
```

It should show that the R binary is located somewhere within the `miniforge` directory.

Now we can install our R packages to this location, so that whenever we activate the mamba environment we'll get those specific R package versions as well:

```
Rscript install.r
```

> [!NOTE]
> Because we just installed R packages using a version of R installed in a mamba environment, 
> all R packages will be installed in the mamba directory (typically `miniforge3`)
> in our home directory. If for some reason we were forced to work outside mamba
> using R installed by a system administrator, 
> then running the `install.r` script would likely attempt to install 
> the packages in directories that require privileged access.
> To prevent this error, we would need to tell R to install packages
> in our home directory using an `.Renviron` file:
> 
> 1. Create the directory for the packages:
> ```
> mkdir -p ~/R/rhds
> ```
> 2. Create the `.Renviron` file.
> ```
> code ~/.Renviron
> ```
> 
> 3. In the file, tell R to install packages in the directory we just created by 
> adding the following line to `.Renviron`.
> 
> ```
> R_LIBS_USER="${HOME}/R/rhds"
> ```

### Save the conda environment so that it can be regenerated

```
mamba env export --from-history > environment.yml
```

Note that this has no knowledge about the R packages, as they were installed not through conda/mamba. This `environment.yml` file would now be added to your git repository e.g.

```
git add environment.yml
git commit -m "Added conda environment"
git push
```

This means that if someone else wants to recreate the same environment they would run:

```
git clone <github URL>
cd rhds
mamba env create -f environment.yml
mamba activate rhds
Rscript install.r
```

Make sure to include this information in your README documentation!


## (Optional) Using `renv` for package management

`renv` is a good solution if all your dependencies for your project are R packages. It can also handle R packages installed directly from GitHub. However it can be challenging to incorporate alongside conda or docker/apptainer containers, so we are not using it in this course.

### Initial setup

1. Open a remote VSCode window. It should automatically load R because we added it to our `~/.bashrc` file, however if R is not available run this command or add it to `~/.bashrc`

2. In R, install the `renv` R package using `install.packages("renv")`
3. Initialise the `renv` environment using `renv::init(bioconductor="3.20")` 
   (*Here we've optionally specified the most recent bioconductor version in case we later want to install bioconductor packages*)
4. As instructed, restart R and then install the required packages using `renv::install()` 
   (*This will take about 5 minutes*)
5. Record these package versions in your lockfile using `renv::snapshot()`
6. Note that it creates `.Rprofile` and `renv.lock` files and a `renv/` directory. The `renv/` directory contains a lot of very large library files, so we don't want to accidentally add these to our github repository. Handily, renv automatically creates a `renv/.gitignore` file, so we should add that to our github repository alonside the other relevant files e.g.

    ```
    git add renv.lock .Rprofile renv/.gitignore renv/*
    git commit -m "added renv configuration"
    git push
    ```

### Documenting the use of `renv`

Importantly, now update your `README.md` to explain how the environment should be created by others e.g. you could add this to your README.md:

```
## Setup

To install the relevant packages use renv.

1. Install renv using `install.packages("renv")`
2. Install the relevant packages using `renv::restore()`
```

Commit and push your changes to github.

### Adding more packages over the course of the project

If you ever require additional packages for this project, install them, and then repeat steps 5-7 above to make sure that those requirements are recorded.
<i>Note that the new packages will need to appear in your code for renv to notice the additions</i>, e.g. by having `library(new_package)` in one of your files.


