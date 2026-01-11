Goal: https://github.com/MRCIEU/rhds2026/tree/t5

In this session we will:

1. Setup jupyter to work with VSCode and our `rhds` mamba environment
2. Create a simple jupyter notebook 

## Setup jupyter

Jupyter lab is already installed but if you need to install it in other environments then it can be installed using mamba e.g. `mamba install anaconda::jupyter`

Normally Jupyter runs by creating a server which you then connect to with your browser. But VSCode can run Jupyter notebooks natively which is much more convenient. 

We also need Jupyter to figure out how to use R instead of python to execute the code.

1. Install the Jupyter extension in VS Code
2. Make sure you're in the `rhds` mamba environment (`mamba activate rhds`)
3. Install the IRkernel R package - add it to your list of packages in the `install.r` script.
4. Register the mamba R environment - add this to the bottom of the `install.r` script: 

```r
# Register R kernel with Jupyter
IRkernel::installspec(name = "rhds_r", displayname = "R (rhds)")
```

