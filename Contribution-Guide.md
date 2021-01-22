# Contribution Guide

This guide gives information on how to contribute to the Eclipse Free BIRD Tools project.

We use GitHub for contributions.

To Contribute you should create a pull request on github for your change.

Contributors should sign the [Eclipse Contributor Agreement](https://www.eclipse.org/legal/ECA.php)


## Branching scheme

In our GIT Repositories, we are using the branching scheme described [here](https://nvie.com/posts/a-successful-git-branching-model/)

We have a master branch containing the last release. A development branch containing the current development state and (hopefully) some feature branches containing new feature developments.

So if you are a developer, please commit on the develop branch in the future. If you develop a new feature, please open a feature branch and merge it back to the develop branch when your feature is finished. Don’t commit on the master branch because it should only contain stable release versions merged there by the release engineer.

![bracnh_strategy](https://github.com/eclipse/efbt/blob/develop_efbt/org.eclipse.efbt.wiki_images/install_guide/branchStrategy.png)


