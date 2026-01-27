Goal: https://github.com/MRCIEU/rhds2026/tree/t1

In this session we will

- Setup SSH authentication for GitHub access on `rhds-server`
- Create a new GitHub repository
- Clone the repository on `rhds-server`
- Add files to the repository
- Modify files in the repository
- Create a .gitignore file to avoid accidentally including data in our repository
- Embed git into your workflow

**Video walkthrough here: https://mediasite.bris.ac.uk/Mediasite/Play/f88edc5d3cb54ceb93982ffebe00e4a11d**

## Setting up SSH authentication from your laptop

> [!NOTE]
> You can skip this section if you successfully worked through the 
> [pre-course requirements](https://github.com/MRCIEU/rhds2026/wiki/Pre%E2%80%90course-requirements) and generated SSH key pairs.
> 
> Make sure you have your **public** key available e.g. `<keyname>.pub`. It will look a bit like this: 
> 
> ```
> ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQC7VkNqI32eopUYDWZVx... <email address>
> ```
> 
> In the 'Settings' section of your GitHub account, go to 'SSH and GPG keys', and add your public key.
> 
> To test that you are able to authenticate from `rhds-server`, type this command:

## Setting up SSH authentication from `rhds-server`

Ideally, this should just work because, in the previous session, 
we requested SSH agent forwarding in our SSH config file. 
This means that your **private** key (which acts a bit like a password) 
is being used in the background to authenticate any ssh activities.

To test this, run the following command on `rhds-server`:

```
ssh -T git@github.com
```

This performs a 'test' ssh login to github using your ssh keys. 
If the command works you will see something like:

```
Hi <username>! You've successfully authenticated, but GitHub does not provide shell access.
```

> [!NOTE]
> If this fails, then a quick but less ideal solution is to 
> manually provide a copy of your **private** SSH key to `rhds-server`.  
> This key can be found in the same `.ssh` folder on your laptop/computer as the **public** SSH key 
> that you copied to GitHub 
> (Windows: `C:\Users\<your local username>\.ssh`; Mac: `/Users/<your local username>/.ssh`).
> If your public key file is named `<keyname>.pub`, then your private key will be in the file `<keyname>`.
> It will look a bit like this:
> 
> ```
> -----BEGIN OPENSSH PRIVATE KEY-----
> klakjdnzNdfkdka1kdkAAAABGakkdlaAAEbmu9uZAAAAAAAAAAABAAAAMwAAAAAAtcc2gt
> ...
> ...
> ...
> ...
> -----END OPENSSH PRIVATE KEY-----
> ```
>
> Copy the contents of this file
> and then paste the contents into the file `~/.ssh/<keyname>` on `rhds-server`.
>
> It is good practice to keep private key files private, 
> so we will prevent any other users on `rhds-server` from opening it.
> 
> ```
> chmod go-rwx ~/.ssh/<keyname>
> ```

## Setting up git

It's useful to set global options for how git will operate:

```
git config --global user.name "YOUR NAME"
git config --global user.email YOUR_EMAIL@DOMAIN.COM
```

Now every time you make a commit it will list your information alongside it.

## Creating a github repository for your project

1. On https://github.com/ click the `+` icon and select `Create new repository`
2. Give it a name e.g `rhds`
3. Give it a Description
 e.g. "Example project from the Reproducible Health Data Science course"
4. Make it `Public`
5. There are some options for how to initialize it but we’ll come back to those later, for now leave blank and click "Create repository"


## Creating a repository on `rhds-server`

We are going to clone the repository on `rhds-server`. This is where we'll be developing and running our code. It's likely that you will eventually have many projects on your servers, each with its own github repository. One idea for how to organise this is to create a folder in an appropriate area to keep all your project repositories e.g.

```
mkdir -p ~/repo
```

Now let's setup the new repository in the `repo` directory:

```
mkdir -p ~/repo/rhds
cd ~/repo/rhds
```

Now, let's get the code suggested by GitHub to turn our new directory into a git directory that is tracked by GitHub:

```
echo "# rhds" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin git@github.com:<YOUR GITHUB USERNAME>/rhds.git
git push -u origin main
```

Line by line:

- `echo "# rhds" >> README.md` - this is creating a new `README.md` file. It will be the first file that is tracked in the repository
- `git init` - This creates a `.git/` directory in the `repo/rhds` directory. This is what defines it as a git project. Avoid doing anything to the `.git/` directory directly! It is managed by `git` commands
- `git add README.md` - this **stages** the untracked `README.md` file
- `git commit -m "first commit"` - this creates the first commit / snapshot / timepoint in the project's timeline
- `git branch -M main` - this names the branch that we're in to be called the `main` branch. This only needs to be done at initialisation.
- `git remote add origin git@github.com:<YOUR GITHUB USERNAME>/rhds.git` - Here we tell the git repository where its online GitHub synchronisation location is
- `git push -u origin main` - Now we push the commit that we just created to GitHub. Next time you push a commit you won't need to specify the branch, i.e. just `git push` will do.

If we go back to the GitHub page and refresh, you'll see that the repository has been initialised with a single file - a nearly empty `README.md`. 

## Cloning the repository

Notice that our git repository is stored in the home directory on `rhds-server` - note that this is not backed up. This is ok, because git does the backing up for us. If we manage our git project directories well, they can be deleted with minimal issue because

- All the code in the repository is backed up on GitHub
- As we'll see later today, we'll try to keep non-git files e.g. data and results in separate directories that can be backed up.

To illustrate, we'll now delete our github directory and then re-instate it:

```
cd ~
rm -rf repo/rhds
```

Ok it's gone!

Now we're going to get it back. On the GitHub repository page click on the green "Code" button, and copy the SSH URL. Now we can use that to **clone** the repository:

```
cd repo
git clone git@github.com:<YOUR GITHUB USERNAME>/rhds.git
```

We have the exact same repository back.

As long as you keep your GitHub repository in a tidy state, i.e. committing your critical changes and pushing them to GitHub, you can feel quite confident about being able to lose your local directories because they are easy to clone again.

Finally, let's open the repo as a project in VSCode:

```
code ~/repo/rhds
```

This should create a new remote VS Code window on `rhds-server`, but now the working directory in Terminal is `~/repo/rhds`, and the sidebar shows the files in this directory also.

## Adding files to the repository

Let's add our files to the repository now. On Blackboard you should be able to download the `code1.zip` file (Day 1 / Version control). We will now download it to our local computers, copy it over to `rhds-server`, unzip it, and add the files in there to our github repository.

### Using SFTP to copy files to `rhds-server`

You could use something like WinSCP (Windows) or Cyberduck (Mac), which are GUI based SFTP clients. Or open a new local VSCode window and in the Terminal panel use the command line:

```
sftp rhds-server
put code1.zip
```

### Adding the files to the repo locally

Navigate to the git project if not there already

```
cd ~/repo/rhds
```

Copy the file over

```
cp ~/code1.zip .
```

Unzip

```
unzip code1.zip
```

Now we're in our git workflow. "Add", "Commit", "Push". Let's look at the status of our project:

```
git status
```

It tells us that there are some untracked files. 

### Adding the files to the repo on GitHub

First stage the files:

```
git add download-data.sh download-pan-cancer-clinical.r files.csv
```

Look at the status again `git status`. It tells us these files are new files to be committed. Now Commit:

```
git commit -m "added files"
```

We've performed the commit, providing a message about what this snapshot represents. `git status` shows that we're ahead of the main branch on Github by 1 commit. So now we have to push

```
git push
```

Now `git status` tells us that we're up to date with the remote branch on Github. 

## Undoing changes

A daunting aspect of git is the fear of making mistakes. Let's make some mistakes and try to rectify them:

### Unintended staging

Let's 'accidentally' add the `code1.zip` file

```
git add code1.zip
```

`git status` shows that it's been staged. But we don't want to stage it! Let's unstage it:

```
git reset HEAD code1.zip
```

`HEAD` represents the most recent commit of the `main` branch. We're saying - reset the status of `code1.zip` to how it was in the last commit, i.e. it wasn't staged. `git status` shows is that it's now an untracked file again.

### Unintended staging and committing

```
git add code1.zip
git commit -m code1.zip
```

Ok now `git status` says that we're ahead of the remote branch on Github. Two options to undo our changes.

#### Just delete the file

```
git rm --cached code1.zip
```

the `--cached` flag means that `code1.zip` won't be deleted locally, just staged for removal from git's tracking. `git status` shows that it has been staged for removal.

```
git commit -m "removing erroneous file"
```

`git status` shows that that's done now, but we're actually 2 commits ahead of the remote branch.

#### Reverting to a previous commit 

Let's make an accidental change to a file

```
echo "accidental change" >> README.md
cat README.md
```

Look at the `git status` - it shows that `README.md` has been modified. Let's add and commit the change

```
git add README.md
git commit -a -m "another erroneous change"
```

We can use the `revert` method to return to a previous state. First, find the commit ID that you want to go back to. We can use 

```
git log
```

to see all the commits that have been made. The commit with the message `removing erroneous file` is the state that I want to return to. On my computer it has the hash `36116608eb11cb596bae516689031e03c8c246ec`, but this is a randomly generated string so it will be different on yours. Let's revert to that commit:

```
git revert 36116608eb11cb596bae516689031e03c8c246ec
```

It will prompt you to provide a message for this, because it's treated a bit like a commit. Provide a message, then to save it type: `Esc`, `:wq`, `Enter`. Now when you look at the README.md file the change should be gone.

Let's now push our commits

```
git push
```

### Unintended staging, committing and pushing

Let's say we've added a file that we shouldn't have and it's been pushed to the GitHub remote branch, i.e. it's now public. Notice that if we use `git rm` or `git revert`, that file will still be in the git history. You can click on the `Commits` button on your GitHub page and it will allow you to browse to previous time points, meaning that deleting a sensitive file isn't enough. We need to **re-write history**.

We'll add the `code1.zip` file again

```
git add code1.zip
git commit -m "accidentally added code1.zip"
git push
```

Now we want to remove any evidence of this commit from the public repository. Find the commit ID that we want to revert to using `git log` (e.g. get the one before last). Now using that commit ID:

```
git reset c28996c73c19a1ac8fb89e6203eec30a71f31db0
```

Locally, this has now deleted that commit, it's as if that snapshot never happened, e.g. see `git status` - `code1.zip` is now untracked again; and `git log` shows no evidence of the last commit with the message "accidentally added code1.zip". Try pushing:

```
git push
```

Oops we get an error - it says rejected because the tip of our branch is behind the remote. We need to re-write history by forcing the push:

```
git push --force
```

Now it works. Check on GitHub that it's done as you've expected.

## `.gitignore` files

One way to reduce the risk of adding files accidentally is to use a `.gitignore` file. This is a simple text file that lists filenames or filename patterns that should be ignored by git. Let's make one

```
code .gitignore
```

This should open up a new file in VS Code called `.gitignore`. Let's ignore data files, add the following lines:

```
*.zip
*.tar.gz
*.xlsx
```

Save the file. Notice what happens in the Folder view - the `code1.zip` file was previously marked as `U` (untracked). Now it's greyed out. If you try adding the file:


```
git add code1.zip
```

We get an error and the file is not staged for the next commit. It says if you really want to add this file you'll have to force it by running `git add -f code1.zip`. 

Let's add the `.gitignore` file to our repo and push it.

```
git add .gitignore
git commit -m "added gitignore"
git push
```

## Embedding git into your workflow

- Mostly you will need `git status`, `git add`, `git commit` and `git push`.
- While it seems a bit manual to be doing this, try to think about it as a way to demarcate checkpoints in your work process. 
- Organise your commits to relate to a particular task, such that you have a coherent timeline of activities in your git log. 
- Use meaningful commit messages.
- A nice side effect of embedding git into your workflow is that you can use it as a way to pause, reflect, compartmentalise complex activities into meaningful, discrete blocks.

I use `git status` a lot, so I created a shortcut / alias in my `~/.bash_profile` to make it a bit more convenient:

```
alias g='git status | less'
```

## Wrapping up

Edit your README.md file to be a bit more informative e.g.

```
code README.md
```

...make edits...

Check what git thinks has been modified

```
git status
```

If all the modifications are ready for committing then you can actually do the staging and committing in one step

```
git commit -a -m "updated readme"
git push
```

