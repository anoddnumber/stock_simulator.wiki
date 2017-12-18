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