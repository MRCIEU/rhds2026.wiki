Goal: https://github.com/MRCIEU/rhds2026/tree/t3

In this session we will

* Describe the download task 
* Define required project paths 
* Specify local project paths
* Isolate scripts in dedicated directory
* Generalise the scripts to use the config paths
* Perform data download 

**Video walkthrough here:  https://mediasite.bris.ac.uk/Mediasite/Play/21195d0b1b22461196572ad2150f99a41d**

## Describe the download task 

So far our project has two main scripts, `download-data.sh` and `download-pan-cancer-clinical.r`, each of which functions to download specific remote data resources to a local machine.

### Script 1. `download-data.sh`

The `download-data.sh` downloads publicly available data from The Cancer Genome Atlas (TCGA) project from individuals with head and Neck squamous cell carcinoma (HNSC).

   Available TCGA data collection on HNSC is well summarized here:
   https://gdac.broadinstitute.org/runs/stddata__2016_01_28/samples_report/HNSC.html

Specifically, we're accessing clinical, DNA methyaltion, and protein abundance files selected from a list of available files available on the GDAC website:
http://gdac.broadinstitute.org/runs/stddata__2016_01_28/data/HNSC/20160128

The files that we'll be downloading have been listed in `files.csv` in this directory.

### Script 2. `download-pan-cancer-clinical.r`

Additional clinical outcome data for TCGA has been cleaned up as part of the
PanCancer Atlas project
(https://gdc.cancer.gov/about-data/publications/pancanatlas), as described in:

> Liu J, Lichtenberg T, Hoadley KA, et al. An Integrated TCGA Pan-Cancer
> Clinical Data Resource to Drive High-Quality Survival Outcome
> Analytics. Cell. 2018;173(2):400-416.e11. doi:10.1016/j.cell.2018.02.052

The study authors caution against using overall survival as an outcome in this dataset
because the follow-up isn't long enough. They recommend using progression-free interval (PFI) or
disease-free interval (DFI).

PFI and DFI are available in Supplementary Table 1
(https://api.gdc.cancer.gov/data/1b5f413e-a8d1-4d10-92eb-7c4ae739ed81).

`download-pan-cancer-clinical.r` downloads Supplementary Table 1.  

## Define required project paths

To keep the data we download seperate from our scripts, we'll make a dedicated `data` directory. While we're at it, let's also plan to make a seperate `results` and `docs` directories for any outputs we generate. 

Let's start by identifying these project-specific folders in a `config` template environment file that will tell users which directories need to be specified to run the project. We'll refer to this as the `config-template.env` file:

```
code config-template.env
```

Since we know we'll need dedicated directories for data and results, we'll define these here but leave pseudo-paths as placeholders so that users will know that they need to replace these paths when working on their specific local environment:

```
datadir=/PATH/TO/DATA/DIR
resultsdir=/PATH/TO/RESULTS/DIR
docsdir=/PATH/TO/RESULTS/DIR
```

Add your saved file to the git repository:

```
git add config-template.env
git commit -m "added config template"
```

## Specify local project paths

Now that we have a `config-template.env` file to work from, let's go about defining our environment-specific paths in a copy of this file we'll call `config.env`:

```
cp config-template.env config.env
```

So far, we've been working in:

```
~/repo/rhds
```

But you can check the directory using the `pwd` command:

```
pwd
```

**It's a very good idea to keep data, results and scripts separate**. 

- Data and results may need much larger storage space
- We want to be able to backup data and results 
- Data might be a shared space if we're using a common data resource
- Scripts will all be backed up to github, and won't need much space.
- One user might have a different data location relative to their scripts compared to another user.

Let's say that we'll make our `data`, `results` and `docs` directories at the below locations, respectively:

```
/data/<username>/rhds/data
/data/<username>/rhds/results
/data/<username>/rhds/results/docs
```

To do so, open `config.env` and replace the placeholder paths with those specific paths:

```
datadir="/data/<username>/rhds/data"
resultsdir="/data/<username>/rhds/results"
docsdir="/data/<username>/rhds/results/docs"
```

As `config.env` now has information about our local system that we don't want broadcast on github, add the name of this this file to a new line in your `.gitignore` file.

Commit your changes to the `.gitignore` file

```
git add .gitignore
git commit -m "ignore locals"
```

Now add instructions in the `README.md` on how to setup the `config.env` file so that you or anyone else wanting to use this repo will know how to set up their system.

# Isolate scripts in dedicated directory

Before we go about downloading the data to the `datadir` and adding a lot of new files to our working environment, let's take a second to organize our existing repository files.

To avoid any later confusion, let's proactively partition our code into a dedicated directory that we'll call `scripts`:

````
mkdir ~/repo/rhds/scripts
````

Now we can move our script files to this folder. **However**, because we want to keep our git repository aware of the updates, we need to use `git mv` or 'git move' command to make these changes:

```
cd scripts
git mv ~/repo/rhds/download-data.sh .
git mv ~/repo/rhds/download-pan-cancer-clinical.r .
git mv ~/repo/rhds/files.csv .
```

Commit these changes:

```
git commit -m "added scripts dir"
```

Also, go ahead and move your `config.env` file to `scripts/` as well. Because we aren't tracking this on git, you can just use the `mv` command itself:

```
mv ~/repo/rhds/config.env .
```

# Generalise the scripts to use the config paths

Now that we've specified the `data` and `results` directories in `config.env`, we need to update our data download scripts to use this information.

## Generalize `scripts/download-data.sh`

Let's start with the `scripts/download-data.sh`

````
code download-data.sh
````

Edit the beginning of this file so that it looks as below:

```
#!/bin/bash

set -e

source config.env

mkdir -p $datadir
mkdir -p $resultsdir
```

Here, the `source config.env` is reading in the `config.env` and storing the paths we defined there as environmental variables that are retrievable by using a `$` followed by the variable name e.g. `$datadir`

This becomes a bit clearer on the following lines, starting with `mkdir` where we make the `data` and `results` directories we'd defined in the `config.env`. 

Now we also need to update the download function so that it's sending it's output to the `$datadir` location:

```
curl -L $url/$filename -o $datadir/$filename
```


## Generalize `scripts/download-pan-cancer-clinical.r`

Add the following lines to the beginning of 
`scripts/download-pan-cancer-clincal.r` 
to retrieve the data directory from `config.env`

```
args <- commandArgs(T)
datadir <- args[1]
resultsdir <- args[2]
```

Edit the remainder of the script to save 
the downloaded file to the data directory specified by `datadir`
and to read the file from that directory.


## Check data integrity by comparing MD5 checksums

Rather than doing this manually, 
we can automate this step updating `scripts/download-data.sh`. 

First we need to make sure we're downloading the relevant md5 files and 
saving them to our data directory. We can do that by adding a couple of lines to our 
download loop:

```
echo "Downloading $filename.md5 from $url"
curl -L $url/${filename}.md5 -o $datadir/${filename}.md5
```

That is, the download bit of `scripts/download-data.sh` should now look as shown below:
```
{
    read
    while IFS=, read -r url filename date time size
    do
        if [ ! -f $datadir/$filename ]; then
            echo "Downloading $filename from $url"
            curl -L $url/$filename -o $datadir/$filename

            echo "Downloading $filename.md5 from $url"
            curl -L $url/${filename}.md5 -o $datadir/${filename}.md5
        fi
    done
} < files.csv
```

Now that `scripts/download-data.sh` is downloading our md5 files, go ahead and add the following code snippet to the end the file. 
This code runs `md5sum` to calculate the MD5 checksum 
of each data file in `scripts/files.csv`
and compares it the downloaded MD5 checksum for that file.

```
# Navigate to the data directory
workdir=$(pwd)
cd $datadir

# Check md5sums
echo "" > ${resultsdir}/md5sums.txt
{
    read
    while IFS=, read -r url filename date time size
    do
        echo "Verifying md5sum for $filename"
        md5sum -c ${filename}.md5 >> ${resultsdir}/md5sums.txt
    done
} < $workdir/files.csv
```

## Download the data 

We are finally ready to download data. 
Do this by running the following commands 
from the `scripts` directory of the repository. 

```
source config.env
bash download-data.sh ${datadir} ${resultsdir}
Rscript download-pan-cancer-clinical.r ${datadir} ${resultsdir}
```

*Once the downloads have fully completed without error, commit all changes.*

```
cd ~/repo/rhds
git add scripts/download-data.sh
git add scripts/download-pan-cancer-clinical.r
git commit -m "modify scripts to use config.env"
```

**Finally, push all changes to the GitHub repository.**

## (Optional) Using the `here` R package

An alternative way to get R to read the config variables is to read that `config.env` file directly:

```r
library(here)
readRenviron(here("config.env"))
datadir <- Sys.getenv("datadir")
resultsdir <- Sys.getenv("resultsdir")
```

> The use of the 'here' package is not essential. 
> Those same lines could have been written as follows:

```
readRenviron("config.env")
datadir <- Sys.getenv("datadir")
resultsdir <- Sys.getenv("resultsdir")
```

> We have chosen to use 'here' because it simplifies
> directory handling in a project. 
> Because we are running our code within a cloned GitHub
> repository, running `here()` will always return 
> the base directory of the repository. 
> Applying the `here` function to a file path 
> will always complete that directory relative to the 
> repository base directory, e.g. 
> if the base directory of your repository is
> "`~/repo/rhds/`", then
> `here("config.env")` returns "`~/repo/rhds/config.env`"
> and `here("scripts/download-pan-cancer-clincal.r")`
> returns "`~/repos/rhds/scripts/download-pan-cancer-clincal.r`". 
> 
> More information about this package: https://here.r-lib.org/
