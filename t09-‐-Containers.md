Goal: https://github.com/MRCIEU/rhds2026/tree/t9

In this session, we will:

1. Define a container image for running scripts
2. Create the container image according the definition
3. Provide instructions for running scripts within containers
4. Regenerate outputs by following these instructions

## 1. Define a container image 

Create an image definition file `rhds-tcga-r.def` and add it to your respository, e.g.

```
Bootstrap: docker
From: rocker/r-ver:4.5.2

%files
    install.r

%post    
    # install curl and python
    apt-get update && \
    apt-get install -y libcurl4-openssl-dev curl python3 python3-pip libzmq3-dev

    # install quarto
    QUARTO_VERSION=1.6.42
    QUARTO_URL=https://github.com/quarto-dev/quarto-cli/releases/download/v${QUARTO_VERSION}/quarto-${QUARTO_VERSION}-linux-amd64.deb
    curl -o quarto-linux-amd64.deb -L ${QUARTO_URL} && \
        DEBIAN_FRONTEND=noninteractive apt-get install -f -y ./quarto-linux-amd64.deb && \
        rm quarto-linux-amd64.deb

    # install jupyter
    pip3 install --break-system-packages --no-cache-dir jupyter jupyterlab

    # install R packages (including IRkernel) and register kernel
    mkdir -p /opt/jupyter
    JUPYTER_DATA_DIR=/opt/jupyter Rscript install.r

%environment
    export LC_ALL=C
    export JUPYTER_DATA_DIR=/opt/jupyter

%runscript
    echo "Arguments received: $*"
    exec "$@"
    
%help
    Runs R scripts in the rhds-tcga analysis.
```

This definition file creates an apptainer image with:

* R v4.5.2 pre-installed (in the original docker image 'rocker/r-ver:4.5.2')
* the 'runscript' option defined to run user-specified commands (see how it is used below)
* Install Quarto
* Install R packages from the `install.r` script
* Installs Jupyter lab along with registering the R kernel using the `install.r` script.
* Note that the `JUPYTER_DATA_DIR` lines are required to ensure that Jupyter looks for the kernel within the container and not in the base system

## 2. Create the container image

```
apptainer build rhds-tcga-r.sif rhds-tcga-r.def
```

If apptainer wasn't already installed, it could have been installed using mamba/conda, e.g. 
`mamba install conda-forge::apptainer=1.4.4`.

## 3. Try running a command using apptainer

So now you should be able to run the scripts in your directory within the container, using the software installed and isolated within the container. e.g:

```
source config.env
mkdir -p ${datadir} ${resultsdir} ${docsdir}
apptainer run \
    --fakeroot \
    -B $(pwd) \
    -B ${datadir} -B ${resultsdir} -B ${docsdir} \
    rhds-tcga-r.sif \
    quarto render scripts/analysis.qmd
```

## 4. Provide instructions for running scripts within containers

Revise `README.md` to include instructions for running scripts using the container,
   e.g. run the following to predict proteins within the container.


Alternatively, you could update the `run-all.sh` script to run everything within the container.

What is this doing:

- We're telling apptainer to run the quarto script using the software within the `rhds-tcga-r.sif` image
- It's using the scripts and files outside the container, which we specify with the `-B` flags - telling apptainer which directories to make available for the run command
- The `--fakeroot` tells apptainer to run as root within the container.

> **Note:** on some systems `--fakeroot` may generate an
> error. The error message would say something like
> "FATAL:   --fakeroot used without sandbox image or user namespaces".
> This can be resolved by omitting the `--fakeroot` option.

## 5. Regenerate outputs by following these instructions

You can update the README.md to give an option for running the scripts using the container e.g.

```
source config.env
mkdir -p ${datadir} ${resultsdir} ${docsdir}
apptainer run \
    --fakeroot \
    -B $(pwd) \
    -B ${datadir} -B ${resultsdir} -B ${docsdir} \
    rhds-tcga-r.sif \
    bash run-all.sh
```

Once outputs have been regenerated successfully, **don't forget to push
the new file `rhds-tcga-r.def` and `README.md` to GitHub.**
