#Install VirtualBox
[Setup Virtual box, Ubuntu 16.04](https://www.lifewire.com/install-ubuntu-linux-windows-10-steps-2202108) make sore to follow all the steps, including the guest addition.

<Check if this is needed, looks like the chown fixes> Install Anaconda with Python 3.6, once the installation is done - install another environment with python 2.7. Download anaconda 3.6 from the website, open terminal:
> cd Download

> sudo bash Anaconda....sh

If there are permission issues:
> sudo chown -R username /home/username/anaconda2/

Update conda:
> conda update conda
Proceed with the installation using the default settings, no need to install the Microsoft VSCode.

install exifRead
> conda install -c conda-forge exifread

Uninstall Scikit-Learn (This has to be done *AFTER* the installation of openCV:
> conda remove scikit-learn

Install older version of Scikit-learn (allow conda to downgrade it's dependencies)
> conda install scikit-learn=0.16.1

Install OpenCV
> conda install -c conda-forge opencv
### Setup a shared folder
> from [unix.stackexchange.com](https://unix.stackexchange.com/questions/16199/how-to-transfer-files-from-windows-to-ubuntu-on-virtualbox)
> Follow the following steps:
> Thank you for Alvin Sim's answer. Though it is clear, I still spend some time to do everything correct. OK, here are my detailed steps using Alvin Sim's Option 1.

> Before starting your Guest
> Go to VirtualBox Manager
> Select your interested Guest
> Go to Guest Settings
> In Guest Settings, scroll the left side-menu, and go to Shared Folders
> In Shared Folders, add your interested folder in the Host machine
> After adding your Host folder path, you will see an updated Folders List in Shared Folders. Remember your newly folder Name shown in this list. Say it is HOST_SHARE.
> Click OK and save your changes.
> Start your Guest machine
> In Guest machine, create a new folder, e.g. GUEST_SHARE
> In Guest terminal, type

> sudo mount -t vboxsf HOST_SHARE GUEST_SHARE

> You shall find your stuffs in this GUEST_SHARE folder.

