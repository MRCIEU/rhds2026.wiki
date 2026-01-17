Goal: https://github.com/MRCIEU/rhds2026/tree/t10

In this session, we will create a snakemake pipeline.

- Install required packages
- Define our pipeline using a Snakefile
- Execute the Snakefile within a mamba environment
- Execute Snakefile commands within a container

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

- The start of the script specifies how Snakemake gets the environment variables - this is using basic Python code
- The `all` rule has one input - the `md5sums.txt` file. This means the Snakemake pipeline will be satisfied once that file has been created.
- The `download_data` rule takes the `files.csv` file as an input and expects to produce the `md5sums.txt` file and a log file.
- We've specified which container to use, though see later for how to ensure that parameter is used.

You could perform a dry-run to see what it would do:

```
snakemake -n
```

You likely still have the data that was downloaded in a previous session in this course.  
If so, then the snakemake output will indicate that nothing more is to be done:
```
Building DAG of jobs...
Nothing to be done (all requested files are present and up to date).
1 jobs have missing provenance/metadata so that it in part cannot be used to trigger re-runs.
Rules with missing metadata: download_data
```

If you see this, then delete `md5sums.txt` and run it again to see what happens 
when snakemake sees something that needs to be done: 

```
rm /data/<username>/rhds/results/md5sums.txt
snakemake -n 
```

Now, the snakemake output should indicate that two rules need to be run - the `download_data` and `all` rules.

Now try running it:

```
snakemake --cores 1
```

This will run it with a single core. 

After it is finished, you should see that `md5sums.txt` has been regenerated:

```
ls -l /data/<username>/rhds/results/md5sums.txt
```

## Run snakemake using containers

We can specify how snakemake should run the containers by adding arguments for the execution command:

```
source config.env
mkdir -p ${docsdir} ${resultsdir} ${datadir}
snakemake \
    --cores 1 \
    --use-apptainer \
    --apptainer-args "--fakeroot -B ${datadir} -B ${resultsdir} -B ${docsdir} -B $(pwd)"
```

This will do the same thing as before again, but this time notice that in the stdout it will have a line:

```
Activating singularity image rhds-tcga-r.sif
```

So it's actually running this within our container now.

**To actually see if it runs properly, you will have to delete the existing results in `$resultsdir` in order for snakemake to identify rules that haven't already been resolved!**

## Update the README.md and the Snakemake files

- Add instructions for installing and running the pipeline to the `readme.md` file.
- Update the Snakefile to have a different rule for each step of the pipeline. The main `input` into the `all` rule will be the `$docsdir/analysis.html` file.

Add your `Snakefile` and `README.md` changes to github.

## (Optional) Organise your rules

For larger projects you might want to have different snakefiles for different parts of the pipeline. See how this can be achieved with the `include:` parameter here: https://github.com/MRCIEU/rhds2026/tree/t10
