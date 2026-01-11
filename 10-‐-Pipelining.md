Goal: https://github.com/MRCIEU/rhds-tcga/tree/t10

In this session, we will create a snakemake pipeline.

Although the pipeline could be run without containers,
to simplify things we will focus on running it within containers.

## Create `config.env`

Ensure that you have `config.env` file in the base directory 
formatted like this:

```
datadir="PATH/TO/DATA"
resultsdir="PATH/TO/RESULTS"
docsdir="PATH/TO/DOCS"
```

## Install snakemake and dotenv

```
mamba install bioconda::snakemake
mamba install conda-forge::python-dotenv
```

Update your environment file:

```
mamba env export --from-history | grep -v "^prefix:" > environment.yml
```

You should see that Snakemake is available with version 9.14.5 or greater:

```
snakemake --version
```

## Create a `Snakefile`

Add a `Snakefile` to the base directory of the repository that will
run all analysis steps as described in the lecture. 

Here's what it would look like to create a rule for just the `download-data.sh` step:

```snakemake
from dotenv import dotenv_values

myconfig = dotenv_values("config.env")

datadir = myconfig["datadir"]
resultsdir = myconfig["resultsdir"]
docsdir = myconfig["docsdir"]

onstart:
    print("running analysis pipeline")
    print(myconfig)

rule all:
    input:
        f"{resultsdir}/md5sums.txt"

rule download_data:
    "Download the omic data"
    input:
        "scripts/files.csv"
    output:
        f"{resultsdir}/md5sums.txt"
    container:
        "rhds-tcga-r.sif"
    log:
        f"{resultsdir}/logs/download-data.log"
    shell:
        """
        cd scripts
        bash download-data.sh {datadir} {resultsdir} > {log}
        """
```


## Specify the container image for each rule

For each rule to be executed in a container,
add a `container:` attribute to the rule
along with the name of the `.sif` image file.

You can use the same image file as in the previous session on containers.


## Run snakemake with apptainer

```
source config.env
mkdir -p ${docsdir} ${resultsdir} ${datadir}
snakemake \
    --use-apptainer \
    --apptainer-args "--fakeroot -B ${datadir} -B ${resultsdir} -B ${docsdir} -B $(pwd)"
```

## Run snakemake with apptainer *using a script*

Running snakemake could be simplified by moving some of the command-line
information to `config.env`
and creating a `run-pipeline.sh` script, i.e.

Add the following to `config.env`.

```
snakemake_args=(--use-apptainer --apptainer-args "--fakeroot -B ${datadir} -B ${resultsdir} -B ${docsdir} -B $(pwd)")
```

## Create `run-pipeline.sh`

```
#!/bin/bash

source config.env

mkdir -p ${datadir} ${resultsdir} ${docsdir}

set -x ## print all commands as they are executed
snakemake "${snakemake_args[@]}"
set +x
```

## Run snakemake using `run-pipeline.sh`

```
bash run-pipeline.sh 
```

## Provide instructions for pipeline users

Add instructions for installing and
running the pipeline to the `readme.md` file.
