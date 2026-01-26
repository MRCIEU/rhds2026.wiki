Goal: https://github.com/MRCIEU/rhds2026/tree/t6

In this session we will:

1. Migrate the `scripts/analysis.r` file to a quarto document `scripts/analysis.qmd`
2. Render your file to a `html` document in a new folder `docs/`
3. Modify `README.md` to reflect these changes   
4. Push all changes and new files to GitHub
5. Enable your GitHub repository to serve the html documents in the `docs/` folder

Optional: Migrate the `scripts/clean-clinical.r` file to quarto document `scripts/clean-clinical.qmd`

**Video walkthrough:** https://mediasite.bris.ac.uk/Mediasite/Play/008f337fc6d9418b8feb956521945e3d1d

## Setting up Quarto in VSCode

**Working in a VS Code window from within your git repository:**

1. Install the R extension in VSCode
2. Install the Quarto extension in VSCode
3. We need to tell Quarto to look for R within the mamba environment. Create a file called `.vscode/settings.json` in the project root directory, and then add the following lines:
   ```
   {
     "r.rpath.linux": "/users/home/<username>/miniforge3/envs/rhds/lib/R/bin/R"
   }
   ```

Note - update the `<username>` appropriately in the line above

## Create a new Quarto document

**1. Open** `scripts/analysis.r` **from the file explorer panel on the left**

**2. Create a new .qmd document by navigating to the toolbar File > New File > Quarto Document**\
_You can use the split editor button on the top right to view these two files side by side_

**3. Add some document options to the YAML header (also known as YAML frontmatter), e.g.:**
```r
---
title: "Analysis of predicted protein levels in tumour samples"
author: <your name>
date: "`r format(Sys.time(), '%d %B %Y')`"
format: 
  html:
    toc: true
    toc-location: left
---
```
**4. Migrate the library loading and file path setting steps from** `analysis.R` **into a "setup" chunk with option** `include: false`:\
_Remember a chunk is defined by typing \```{r} [your code here] \```_

```r
#| label: setup
#| include: false

library(ggplot2)
library(ggrepel)
library(meffonym)
library(here)

# Read environment file
readRenviron(here("config.env"))

datadir <- Sys.getenv("datadir")
resultsdir <- Sys.getenv("resultsdir")
```
**5. Try running the chunk using the 'run cell' option that appears above it, what happens?**

**6. Add another chunk to load the required data and label it appropriately, e.g.:**

```r
#| label: load data
#| include: false

filename <- file.path(resultsdir, "combined-clin-pred-proteins.txt")
# Load data
data <- read.table(filename, header = T, sep = "\t", stringsAsFactors = F)

# Protein names
protein.names <- subset(meffonym::meffonym.models(full = T),
    grepl("^episcores", filename))$name
protein.names <- make.names(protein.names)
```
**7. Add four more chunks (labelling them appropriately), copying across the code from** `analysis.R` **that does the following:**
- Runs the glm testing for an association between protein levels and tissue type
- Plots figures to visualise the results 
- Runs the glm testing for associations between protein levels and progression free interval
- Plots the figures to visualise the results

Hint: While you are iterating through writing a quarto document you can cache the execution of previous steps by adding this to the yaml frontmatter:

```
execute:
  cache: true
```

You can also make sure that the html file is self contained, meaning that it will include all the libraries and figures within the single html file, allowing you to share that document with others and it rendering correctly, add this to the yaml frontmatter:

```
format:
  html:
    embed-resources: true
```

**8. Save the file with the name** `analysis.qmd`

**9. Try rendering the document by clicking the "preview" button on the top right of your** `.qmd` **file window**

**10. Try modifying some of the code chunk options to see what happens (you will need to re-render the document to see these changes), e.g.:**
- add `#| echo: false` to code chunks to hide the code in the output
- add some headers and markdown text to your document (syntax guidelines: <https://quarto.org/docs/authoring/markdown-basics.html>)
- add a figure captions to your figure chunks like so:
```r
#| label: fig-1
#| fig-subcap: 
#|  - "Predicted proteins significantly associated with tissue type following multiple testing correction. Bonferroni threshold for significance is indicated by the dashed line."
#|  - "Volcano plot of model effect estimates. Bonferroni threshold for significance is indicated by the dashed line, points in are scaled by absolute effect size."
```

## Rendering the document

You can render the document with

```
quarto render scripts/analysis.qmd --output-dir $docsdir
```

This will save the output into the `$docsdir` directory

## Wrapping up
Update your `README.txt` to reflect the changes you have made to the repo.

Once you have rendered your .qmd document (which will be automatically saved), remember to commit your changes (`analysis.qmd` and the associated `docs/analysis.html` file, alongside the `README.txt` changes) and push them to your repository on github:
- Run `git status` to see changes
- `git add .` to track the new files
- `git commit -m "new quarto analysis script"`
- `git push`



## OPTIONAL: Adding HTML features to your analysis document

Try creating a chunk like this underneath the ```#| label: load data``` chunk in `analysis.qmd` to get a summary table of the dataset using the `gt_summary` package (you will need to add `library(gtsummary)` and `library(gt)` to the start of your script first, and adding to the `install.r` script):\
_`gt_summary` produces beautifully formatted and customisable html tables of summary statistics from raw R data frames_

```r
#| label: tbl-summary

library(gt)
library(gtsummary)

# Summary table
t1 <- tbl_summary(select(data, 
                         c(female, 
                           histology, 
                           age.at.diagnosis,
                           ethnicity,
                           race,
                           stage,
                           tumor.or.normal)), 
                  missing = "no",
                  label = list(
                    female = "Female",
                    histology = "Histology",
                    age.at.diagnosis = "Age at diagnosis",
                    ethnicity = "Ethnicity",
                    race = "Race",
                    stage = "Stage"), 
                  by = tumor.or.normal) |> 
  modify_caption("**Table 1: Cohort Characteristics**") |>
  bold_labels() |>
  as_gt() |>
  gt::cols_width(
    label ~ gt::px(250),    # Set first column to 250px
    everything() ~ gt::px(150))  # Set other columns to 150px

t1
```

