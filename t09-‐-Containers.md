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
    quarto render scripts/analysis.qmd --output-dir ${docsdir}
```

What is this doing:

- We're telling apptainer to run the quarto script using the software within the `rhds-tcga-r.sif` container. 
- Thus, all software packages used are those installed in the container.
- The only things accessed outside the container are the scripts because they are in the present working directory (`-B $(pwd)`)
  and any files in the data, results or docs directories (`-B ${datadir} -B ${resultsdir} -B ${docsdir}`). 
- The `--fakeroot` argument tells apptainer to run as root within the container.

> [!NOTE] 
> on some systems `--fakeroot` may generate an
> error. The error message would say something like
> "FATAL:   --fakeroot used without sandbox image or user namespaces".
> This can be resolved by omitting the `--fakeroot` option.

## 4. Provide instructions for running scripts within containers

### Option 1--provide instructions for running each command

For example, "run the following to predict proteins within the container":

```
apptainer run \
    --fakeroot \
    -B $(pwd) \
    -B ${datadir} -B ${resultsdir} -B ${docsdir} \
    rhds-tcga-r.sif \
    Rscript scripts/predict-proteins.r $datadir $resultsdir
```

### Option 2--update `run-all.sh` so that each command runs within the container

For example, replace the line `Rscript predict-proteins.r $datadir $resultsdir` with 
```
apptainer run \
    --fakeroot \
    -B $(pwd) \
    -B ${datadir} -B ${resultsdir} -B ${docsdir} \
    rhds-tcga-r.sif \
    Rscript scripts/predict-proteins.r $datadir $resultsdir
```

### Option 3--show how to run `run-all.sh` within the container

Add the following to `README.md`:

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

This is almost certainly the easiest option because only one command 
needs to be documented in `README.md` and nothing needs to change in `run-all.sh`!

> [!NOTE]
> Once outputs have been regenerated successfully, **don't forget to push
> the new file `rhds-tcga-r.def` and `README.md` to GitHub.**
