Goal: https://github.com/MRCIEU/rhds-tcga/tree/t4

In this session we will

* Get a new raw script for analyzing our data
* Begin working: integrate the new code into our existing workflow
* Refactor the raw script into seperate scripts
* Document our updates

**Video walkthrough here https://mediasite.bris.ac.uk/Mediasite/Play/1097bd6df07040a2949da9203d1137081d**

## Get a new raw script for analyzing our data

Like you did in the `01-‐-Version-control` session, we'll again be downloading a script and adding it to our project.

At https://github.com/MRCIEU/rhds2026/blob/main/run-analysis.r you should see an initial analysis file, called `run-analysis.r`. Download the file to your local computer by clicking the 'Download raw file' button at the top of the page. As before, use sftp to transfer the file to the `rhds-server`.

Reminder, to transfer the R file once it's downloaded to your machine, open a new local VSCode window and in the Terminal panel use the command line:

```
sftp rhds-server
put run-analysis.r
```

Now back on rhds-server, you should now see the `run-analysis.r` in your home directory:

```
cd ~
ls -l
``` 

Now, go ahead and copy the new script to the `scripts` folder:
```
cd repo/rhds/scripts
cp ~/run-analysis.r .
```

## Begin working: integrate the new code into our existing workflow

Now is the time to start putting several of the tools you've been learning into practice for yourself.

For the rest of this session you'll work to integrate this new analysis script into your project setup and refactor the shared script into sensible separate scripts.

To help you direct your efforts, we'll give you a rough itemized to do list:

1. Add the script to the GitHub repository so that you can track your progress making updates to the file later (and view/revert to previous versions if necessary)

2. Check the software requirements of the new analysis script. Update your software /install any additional necessary packages

## The grind: refactor the raw script into separate scripts

3. Have a look through the `run-analysis.r` script and try to get an impression of the separate tasks it's preforming. Are there sections of the script performing distinct operations that might be better implemented in separate scripts? Have a go at refactoring this initial single script by splitting it into multiple scripts, where each dedicated to a single sensible task. 

4. For your newly refactored set of scripts, make sure that absolute paths aren't being used, e.g. use `config.env` 

5. But does it work?? (Cross your fingers and toes) and verify that the separate scripts reproduce the analyses correctly

## Document our updates

6. Describe the scripts in `README.md` and explain how to reproduce the analyses 
7. Push all changes to GitHub

## (Optional) Use linting to improve the readability and style of your coding

One important aspect of code review is to ensure readability. There now exist many pre-defined style guides for different programming languages. Linters are pieces of software that detect when your code deviates from the style guide. The `styler` package in R will actually edit your code to make it adhere to the style guide you select.

Create a branch called `linting`, run `styler` on the code below, check that it hasn't caused any issues, and then commit the changes and make a pull request to merge it into the main branch.

1. Lint your code to ensure consistent readability and styling: 
    - Install the `lintr` package
    - Run `lintr::use_lintr()`. This will create a `.lintr` file in the root directory, which you can add/commit to github.
    - Run `lintr::lint_dir()`. This will show a list of suggested changes.
2. Automatically update your code to consistent styling
    - Create a new branch for these changes
    - Install the `styler` package
    - Run `styler::style_dir("scripts")`
    - Check the changes to the files and commit them in the new branch. Push the branch to Github
    - In Github make a Pull request to merge the branch to the `main` branch.