12/16/2017
* Download the debian-live-9.3.0-amd64-gnome.iso file
  * curl -C - -L -O https://cdimage.debian.org/debian-cd/current-live/amd64/iso-hybrid/debian-live-9.3.0-amd64-gnome.iso
* Used gparted to create free up space on my harddrive for debian
* checked the checksum with the sha256sum command
* I plugged in the USB and found that it was mounted on /dev/sdb. I unmounted it, copied over the iso, and synced
  * umount /dev/sdb
  * sudo cp debian-live-9.3.0-amd64-gnome.iso /dev/sdb
  * sync
* started the debian graphical installer
* formatted the free space with the ext4 filesystem
* I'm having problems getting my wifi interface working. I got "Failed to start Raise network interfaces" as an error while booting. I edited /etc/network/interfaces to not source /etc/network/interfaces.d/setup which got rid of the error. However, wifi doesn't work (can't even look for wireless networks). I think the problem is something about missing firmware.
  * I followed this guide to fix the firmware problem: https://www.linux.com/learn/how-install-firmware-debian-enable-wireless-video-or-sound
  * I went back to the installer to check what firmware I was missing and then googled the firmware name, downloaded the file and moved it to my debian machine to install it. Rebooted and I was able to set up my wifi.
* I added myself to the sudoer's group (done as root) and rebooted.
  * adduser samswong sudo
* I had to install zsh since it didn't come with Debian
  * First, updated apt-get
    * sudo apt-get update
  * Install zsh
    * sudo apt-get install zsh
* Changed shell to zsh and rebooted
  * chsh -s /usr/bin/zsh
* Added .zshrc file (see Kali Linux wiki for the file)
* Changed the terminal theme to dark in preferences
* I installed git (/usr/bin/git, version 2.11.0)
  * sudo apt-get install git
* I created a workspace at /home/samswong/workspace
* I cloned my vim repository there
  * git clone https://github.com/anoddnumber/vim
* I created a symbolic link of ~/.vimrc to my .vimrc in my local vim repo
  * ln -s workspace/vim/.vimrc ~/.vimrc
* I got this error when trying to use vim
  * E319: Sorry, the command is not available in this version: syntax on " Turn on syntax highlighting
* I installed vim-gui-common to fix this
  * sudo apt-get install vim-gui-common
  * I got this information from here: https://askubuntu.com/questions/284957/vi-getting-multiple-sorry-the-command-is-not-available-in-this-version-af
* I installed the java jdk (1.8)
  * sudo apt install default-jdk
* I set up my git email
  * git config --global user.email "suchanoddnumber@gmail.com"
* I installed curl
  * sudo apt install curl
* I installed nodejs by following these instructions: https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions
  * curl -sL https://deb.nodesource.com/setup_9.x | sudo -E bash -
  * sudo apt-get install -y nodejs