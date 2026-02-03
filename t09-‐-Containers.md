Goal: https://github.com/MRCIEU/rhds2026/tree/t9

In this session, we will:

1. Define a container image for running scripts
2. Create the container image according the definition
3. Try running a command within a container
4. Provide instructions for running scripts within containers

**Video walkthrough:**

- either open the attached webm file for the session on blackboard
- or use https://mediasite.bris.ac.uk/Mediasite/Play/423ba347aa4140f28d606225a65dd8651d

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

## 3. Try running a command within a container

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

If this command was successful, you should see an updated report `analysis.html` in `${docsdir}`. 
Check the modification date/time like this:

```
ls -l ${docsdir}/analysis.html
```

> [!NOTE] 
> On some systems `--fakeroot` may generate an
> error. The error message would say something like
> "FATAL:   --fakeroot used without sandbox image or user namespaces".
> This can be resolved by omitting the `--fakeroot` option.

## 4. Provide instructions for running scripts within containers

This is called 'containerization'. 
There are three different ways to do this:

### Option 1-instructions for individual commands

Add instructions to `README.md` for running each command in `run-all.sh` 
individually within a container.  

e.g. add the apptainer/quarto command given above to `README.md`

### Option 2-update `run-all.sh`

Instead of adding a load of instructions in `README.md`, 
modify `run-all.sh` so that each individual command is run within a container. 

e.g. replace the line `quarto render analysis.qmd --output-dir $docsdir` in `run-all.sh` 
with the apptainer/quarto command given above.

### Option 3-execute `run-all.sh` entirely within a container

This is probably the easiest option because `run-all.sh`
does not need to be changed and only the following instruction 
needs to be added to `README.md`:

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

> [!NOTE]
> Once outputs have been regenerated successfully, **don't forget to push
> the new file `rhds-tcga-r.def` and `README.md` to GitHub.**

## Troubleshooting

### `ERROR : Failed to create mount namespace`

This might happen if you installed `apptainer` in your mamba environment. You can run:

```
mamba uninstall apptainer
apptainer --version
```

It should say you are at version 1.4.5

### `FATAL:   While performing build: unable to copy files from host to container fs`

You may be running in the wrong directory. Make sure your `rhds-tcga-r.def` file is in the project root directory (e.g. not the `scripts` directory), and that you are running from within the root directory


