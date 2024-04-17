# Introduction

The Eclipse IDE RegPlatform is a plugin for the popular Eclipse IDE, therefore it has lots of pre-existing functionality that comes with the Eclipse IDE and its vast set of mature extensions (plug-ins)

One such plugin is for using Git and GitHub with eclipse. When you start The Eclipse IDE RegPlatform , this extension for easy use of Git is automatically available.

# What is Git/GitHub

Git is a version control system for looking after  files, there is a specific technical interface for interacting with these files. Github is a  popular place to store these files and has a nice web-based user interface built on top of the Git interface. 

# GitHub repository types and access methods

A set of files on GitHub representing a project is called a ‘repository’. A repository can be public, so anyone can read it, or private so that access is limited and more controlled. Repositories have one or more owner. 

For public repositories anyone can read them, and anyone can propose changes to them via what is called a ’pull request’ containing changes. Only the authorised owners can agree to accept that request and merge the changes into the repository.

Access to repositories can be via https or ssl. https is quite simple to use,  and is often used for looking at public repositories, and doing local changes that are not to be ‘pushed’ back to change the repository so that others can see these changes. 

ssh access requires an extra step where the user to set up a ’key pair’ and  it is usually required if you want to make a change to a repository, in an organised way, for other people to see.

Repositories will have different ‘branches’ which stores different versions of the repository files.

# Using the Eclipse IDE GitHub plugin

First open the Git ‘perspective’ in Eclipse IDE by clicking on the perspective icon on the top left, and choosing the git perspective (later you can do this to change back to another perspective such as the default modelling perspective)

![perspectives](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/perspectives.png)

 

# ‘Cloning’ a read only repository to make only local changes.

The simplest and most common way to use GitHub with Eclipse is to make a local copy (a ‘clone’) of a repository and read it and maybe make some local changes that will not be available to anyone else.

Go to the GitHub repository in a web browser , usually you will be provided with a URL for a GitHub repository if someone asks you to look at it. Type the URL into the browser, for example for the public repository https://github.com/BirdSoftwareSolutions/Finrepherence 

![finrepherence_web_page](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/finrepherence_web_page.png)

 

Choose the branch (this repository only has one branch, called main, but otherwise you will see many in the dropdown)

Click on the ‘Code’ button and you will see the useful text to copy if you want to make a clone using https access, or ssl access, we will choose https access:

![https_github](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/https_github.png)

Click on  the  copy symbol (2 overlapping squares) to copy this text to the clipboard.

Go back to eclipse and click on ‘clone a git repository’….you will see that the  details about the repo are already filled in because you copied the text in GitHub. You do not need to put username and password because this is a public repository.

 ![eclipse_clone](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/eclipse_colen.png)


Click Next, click the branch you want (in this case it is ‘main’)

 ![branch_selection](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/branch_selection.png)


Click Next


 ![repo_location](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/repo_location.png)

Choose a local directory where you would like to stores the files locally, and click on ‘Import all existing Eclipse Projects after clone finishes’. So that the files are visible to edit in the eclipse IDE.

Click Finish

Change back to the modelling perspective, and you should see the files open in a project. You can open multiple projects in Eclipse, some repositories will have multiple projects. You can always right click on a projects root in Eclipse and choose ‘close project’ if you want to temporarily close one. Click on any file to open it.

![an_open_project](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/spec_images/an_open_project.png)
 


We will update this wiki with more details on using private repositories and using ssl instead of https.

