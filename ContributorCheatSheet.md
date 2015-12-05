# Cheatsheet for contributing

This page provides a brief recipe-like overview of how to develop features.

## Forking and cloning

This only needs to be done once. At the top-right of the repo on GitHub, there's a "Fork" button. Press it. Congratulations, you now have your own copy of the repo you can play in. Moving forward I'll assume your username is ``joebloggs``.

The easiest way to proceed is to clone a fresh copy of your repository:

```console
$ git clone git@github.com:joebloggs/firefish.git
$ cd m3cfd
```

This will set up a git [remote](https://git-scm.com/book/en/v2/Git-Basics-Working-with-Remotes) called ``origin`` which points to your fork. We'll also add a a remote called ``upstream`` which points to the cuspaceflight fork:

```console
$ git remote add upstream https://github.com/cuspaceflight/firefish
```

Now go to https://travis-ci.org/, log in with GitHub and enable Travis for your new repo. (Click the "+" next to "My repositories" to begin.) Now whenever you push to your local fork, the test suite will be run.

## Starting a new feature

### Make sure your local copy of master is up to date:

Switch to the master branch and pull in any changes from "upstream".

```console
$ git checkout master # switches to the "master" branch
$ git pull upstream master # pulls in changes
```

### Start a new branch

Create a new branch from master. Choose a better name than ``my-new-feature``.

```console
$ git branch my-new-feature master # creates the branch
$ git checkout my-new-feature # switches to it
```

## Writing the new feature

Commit early. Commit often. Periodically push it:

```console
$ git checkout my-new-feature # Make sure you're on the right branch
$ git push origin my-new-feature # Push it to your fork
```

> Pro-tip: using the ``--set-upstream`` flag to ``git push`` the first time will remember the branch and remote to push to. Next time you'll be able to just type ``git push``.

Remember you can always post the URL to your branch on slack for early review(!)

## Submitting the new feature

On the GitHub web interface, navigate to your fork. (In our example, this is: https://github.com/joebloggs/m3cfd.) Select your new feature branch from the branch drop-down menu and click "New pull request". Fill in the PR with some details and submit.

Congratulations.

## Responding to the review

If you add more commits to the ``my-new-feature`` branch and ``git push`` them, they'll automatically be added to the pull request. In this way you can add commits which address people's concerns and comments.

## More information

* [Using pull requests](https://help.github.com/articles/using-pull-requests/) (GitHub documentation)