# Install the application as an Eclipse Plugin

Eclipse Free BIRD Tools can run as a plugin for the popular Eclipse IDE.

To get started we can complete a basic install of Eclipse IDE like this:

## Install basic Eclipse IDE

Go to the website https://www.eclipse.org/downloads/

Choose "Download 64-bit"

Choose Download which will download the Eclipse Installer.

Run the installer. You might need admin privileges for this.

Click on the 3 bars on the top right-hand corner of the installer, and choose "Advanced Mode" 

![advanced_mode](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/install_guide/advanced_mode.PNG)

You will be asked if you want to keep the installer in one place, it is up to you.

Choose the product "Eclipse Platform", Choose "Latest Release",  Select a JRE (Java  Runtime Environment) note that 2 JRE's come with the installer, these choices are shown in the image below:

![installer_choices](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/install_guide/InstallerChoices.PNG)

Click Next, Then Next again, and then choose an installation folder name, by default ide-latest-released is chosen, this is assumed to be under your home directory (e.g. C:\Users\Neil) or root directory (e.g. C:\)

If you select a bundle pool then future installations will be quicker.

Click Next, Then click Finish.

The Eclipse IDE will start, and ask you to choose a directory as your workspace, choose any empty directory as below:

![working_directory](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/install_guide/WorkingDirectory.PNG)

You can click Finish on the installer.

Then you need to install the Eclipse Free BIRD Tools features, It is also useful to install a feature called the Sirius Specifier Environment, which gives us access to nice visualizations and navigation.

## Install the Eclipse Free BIRD Tools features

There are 2 ways to install the Eclipse Free BIRD Tools Features into the Eclipse IDE.

for both, the first step is to choose help->install software on the Eclipse IDE menu bar.


Then you need to find the location of the features. If you built the app from source code, then the features are in the produced zip file. If you want to use pre-built features, you can use the 'update site' https://download.eclipse.org/efbt/snapshots/ 

### install zip created by building the application from source

You can install the produced zip file (  .zip) by clicking "Add".

Then clicking Archive, to find the zip file for the location field.

It is best to have first copied the zip file from its original location to a location where it won't keep getting over-written if you rebuild the application. For the name you can set it to EFBT_archive like so:

![installing_software](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/install_guide/installing_software.PNG)

### Install from the update site

You can install the produced zip file (  .zip) by clicking "add" as below.
Set the location field to be https://download.eclipse.org/efbt/snapshots/ 
You can set the  name field to be EFBT_site, like this:

![install_update_site](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/install_guide/install_update_site.PNG)

Then click Add.

Then click "Select All" to select all the features:

![feature_list](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/install_guide/feature_list.PNG)

Then click Next.

Then click Next again.

Then accept the licenses, and then click Finish.

You may see  warning because the features are not in a signed with a certificate like this, you can click "install anyway" 

![security](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/install_guide/security.PNG)

When prompted you can then choose "Restart Now" which will restart the application.


## Install the Sirius Specifier Environment

To make use of special visual features and navigations we should install another set of features that come with Eclipse called the Sirius Specifier Environment.

Again, on the right of the Eclipse menu bar Choose help -> install software. Then we choose the location as eclipse site for the current release of Eclipse, it will already exist in the list, for example as of September 2020 this is  http://download.eclipse.org/releases/2020-09 .

This will give a list of features. Search for Sirius, then find the specifier environment and select it. like this:

![sirius](https://github.com/eclipse/efbt/blob/develop/org.eclipse.efbt.wiki_images/install_guide/sirius.PNG)

Then install it by clicking thought the screens with default choices and accepting the license.

Restart the application when requested.

## Install the XText SDK

To make use of special scoping features for tests we should install another set of features that come with Eclipse called the XText SDK.

Again, on the right of the Eclipse menu bar Choose help -> install software. Then we choose the location as eclipse site for the current release of Eclipse, it will already exist in the list, for example as of September 2020 this is  http://download.eclipse.org/releases/2020-09 .

This will give a list of features. Search for XText, then find the 'XText Complete SDK' and select it. like this:

Then install it by clicking thought the screens with default choices and accepting the license.

Restart the application when requested.


This is the install complete.









