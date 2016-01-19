## Introduction
Since the PROS plugins tie into the standard Eclipse installation process, it is possible to install the PROS plugins with a pre-existing installation of Eclipse. Installing the plugins will enable all development (including toolchains and CLI), but will not install the drivers or append the toolchain or CLI to the OS's PATH. You may wish to create a manual installation of the PROS IDE in order to take advantage of the shared plugin bundling that Eclipse will use or because a 1-click installation process has not yet been made for your operating system.

## Obtaining Eclipse
Eclipse can be downloaded from [eclipse.org/downloads](http://eclipse.org/downloads). Typically, the latest version of Eclipse is what is supported. However, shortly after a new release, we may not have tested or support the latest version. You can always check by investigating the [releases](https://github.com/purduesigbots/purdueros-eclipse/releases) page. You may download any distribution of Eclipse you wish, but Eclipse IDE for C/C++ Developers generally best overlaps with the dependencies for PROS for Eclipse. This tutorial will use the Eclipse IDE for C/C++ Developers, but the process is the same for any Eclipse distribution you choose. Once you have downloaded Eclipse, extract the contents of the archive to a permanent location and launch Eclipse.

## Installing the Purdue Robotics Operating System Feature
With Eclipse launched, you may install the plugins by opening the "Install New Software" dialog located under the Help menu.
![](https://raw.githubusercontent.com/purduesigbots/purdueros/wiki-resources/manual-installation/install-new-software.PNG)

Next, you will need to add the PROS update site to your available software sites. To do this, click the "Add" button. In the name field, enter "PROS". In the location, enter `https://raw.githubusercontent.com/purduesigbots/purdueros-eclipse/master/update-site/site.xml`
![](https://github.com/purduesigbots/purdueros/raw/wiki-resources/manual-installation/add-update-site.PNG)

Now, select the Purdue Robotics Operating System feature. If you do not see it listed, be sure that you are viewing All Available Software Sites.
![](https://github.com/purduesigbots/purdueros/raw/wiki-resources/manual-installation/select-feature.PNG)

Follow through the rest of the Wizard and accept the license agreements to install the feature. You will need to restart Eclipse to see the changes. A pop up will appear warning that the software you are attempting to install is unsigned. We are unable to sign our plugins with the Eclipse key (for obvious reasons) and you will need to click OK to continue with the installation process.
![](https://github.com/purduesigbots/purdueros/raw/wiki-resources/manual-installation/security-warning.PNG)

PROS is now successfully installed on this Eclipse installation.