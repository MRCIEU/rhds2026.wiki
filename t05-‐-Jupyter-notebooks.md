Goal: https://github.com/MRCIEU/rhds2026/tree/t5

In this session we will:

1. Setup jupyter to work with VSCode and our `rhds` mamba environment
2. Create a simple jupyter notebook 

**Video walkthrough: https://mediasite.bris.ac.uk/Mediasite/Play/a68f86c036b54160b4207c4b749d82b21d**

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

5. Run `Rscript install.r` to make these changes
6. **Now reload your VSCode window by pressing `ctrl+shift+p` or `cmd+shift+p` to open the command palette, and selecting `Developer: Reload window`**

## Creating a jupyter notebook

For illustration, we'll create a notebook that makes the first figure in `scripts/analysis.r`. 

1. Create a new file called `scripts/initial-analysis.ipynb` and open it in VSCode. You'll notice it opens a window that looks a bit different to a standard script window.
2. Select a kernel - in the top right click on `Select a kernel -> Select another kernel -> Jupyter kernels -> R (rhds)`
3. Now you can create a `code` cell and execute R commands.

## `config.env` variables.

We need to allow the notebook to read the variables in `config.sh`. We've previously been passing these variables as arguments to each R script, which is useful because it makes the scripts a bit more modular and easy to manage the variables. But now we're going to look at a different approach. In the `code` block add:

```r
library(here)
readRenviron(here("config.env"))
resultsdir <- Sys.getenv("resultsdir")
```

This will find the `config.env` file in the project's root directory, then read it in, and retrieve the variable it read in.

## Creating a figure

Add the first few lines in `scripts/analysis.r` up to the point that it creates the first plot. Notice that the plot is rendered directly within the notebook, which is ideal for exploration of datasets etc.

## Push to github

Add your `scripts/initial-analysis.ipynb` file to your github repo. When you go to your github page and click on that file, notice that it actually shows you the output from the code as well as the code itself. This makes it very easy to share analysis with others. However:

**Be very careful about what you are displaying in a jupyter notebook! You do not wish to display sensitive information by accident that could then be seen publicly on github!**

## Alternative outputs

You can create an html file from the executed notebook, for example add this line to the `run-all.sh` script:

```
jupyter nbconvert --execute --to html --output-dir $docsdir initial-analysis.ipynb
```

Alternatively, you can get jupyter to simply run a notebook with e.g. `jupyter execute scripts/initial-analysis.ipynb`
