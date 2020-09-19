Eclipse Free BIRD Tools can run as a plugin for the popular Eclipse IDE.

To get started we can install a basic install of Eclipse IDE like this:

## Install basic Eclipse IDE

Go to the website https://www.eclipse.org/downloads/

Choose "Download 64-bit"

Choose Download which will download the Eclipse Installer.

run the installer. You might need admin privileges for this.

Click on the 3 bars on the top right hand corner of the installer, and choose "Advanced Mode"

You will be asked if you want to keep the installer in one place, it is up to you.

 the product "Eclipse Platform", Choose "Latest Release",  Select a JRE  as shown below:

Click Next, Then Next again, and then choose an installation folder name, by default ide-latest-released is chosen.

if you select a bundle pool then future installations will be quicker.

Click Next , Then Finish.

The Eclipse IDE will start, and ask you to choose a directory as your workspace, choose any empty directory.

You can click Finish on the installer.

Then you need to install the Eclipse Free BIRD Tools features, It is also useful to Install a feature called the Sirius Specifier Environment, which gives us access to nice visualizations and navigation.

## Install the Eclipse Free BIRD Tools features

There are 2 ways to install the Eclipse Free BIRD Tools Features into the Eclipse IDE.

for both, the first step is to choose help->install software on the Eclipse IDE menu bar.

Then you need to find the location of the features. If you built the app from source code, then the features are in the produced zip file. you can install the produced zip file (  .zip) by clicking "add" as below.

Then clicking Archive.

For the location box, fhen find the location of the zip file. It is best to have first copied the zip file from its original location to a locationwhere it wont keep getting over-written if you rebuild the application. for the name you can set it to EFBT_archive like so:


Then click add.

Then Click "Select All" to select all the features:

Then click Next

Then click Next again

Then accept the licenses, and then click Finish.

You may see  warning because the features are not in a signed with a certificate, you can click "install anyway"

When prompted you can then choose "Restart Now" which will restart the application.








