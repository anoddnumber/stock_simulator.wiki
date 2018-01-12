# Kali Linux
Kali Linux is based on Debian.
* Uses apt-get as a package manager.
  * Use apt-cache to search for packages.
  * NEW: you can just use apt now instead. It's a mix of apt-get and apt-cache and is supposed to be more user friendly.

## I am trying to install Kali Linux on a 64 bit Windows 10 machine, here were the steps I took:
* Made a live USB: https://docs.kali.org/downloading/kali-linux-live-usb-install
  * Downloaded Kali 64 bit with SHA256sum 395bc0af107806e5bf06edc6ac4af1f96caaf04f465831abf2f33ce51b73968d https://www.kali.org/downloads/
  * Downloaded Win32 Disk Imager: https://launchpad.net/win32-image-writer
  * Wrote the image to my USB
* Get to the boot menu by pressing F12 after starting your computer
* Tried booting up my computer with Kali Linux - ran into a problem saying "Invalid signature detected". This was because of Secure Boot - I disabled Secure Boot in the BIOS settings and I was able to get to the Kali Linux boot menu
* I tried booting Kali Linux with Live but ran into an infinite loop. I followed the instructions here: https://www.reddit.com/r/linuxquestions/comments/78vml9/never_ending_a_start_job_is_running_for/
  * Specifically, do this: "You need to add nouveau.modeset=0 after this line "linux /live/vmlinuz-4.12.0-kali1-amd64 boot=live components splash username=root hostname=kali" So, it would look like this: linux /live/vmlinuz-4.12.0-kali1-amd64 boot=live components splash username=root hostname=kali nouveau.modeset=0 Then press F10 and you should be in."
* Now I'm able to boot in successfully
* I used GParted to shrink my Windows Partition by 200 GB and rebooted.
* I pressed install for Kali Linux
  * Following this: https://docs.kali.org/installation/kali-linux-hard-disk-install
  * Getting an issue with Configuring my network during the installation. "Failure of key exchange and association" ... "The exchange of keys and association with the access point failed. Please check the WPA/WPA2 parameters you provided"
* Skipping network configuration for now
* Setting up users and passwords
  * Just set up user "root" first with a password
* Configure the clock requires you to have configured your network already, so skipping that.
* Detected Disks
  * Chose "Guided - use the largest continuous free space"
  * Chose "All files in one partition (recommended for new users)"
  * Installed Kali Linux on the correct partition (the 200 GB space one)
* I rebooted and was able to select Kali
  * When booting, the OS was stuck with "Flat Panel Table Invalid"
    * This helped fix the issue: https://wiki.archlinux.org/index.php/nouveau#Flat_Panel_Table_Invalid
    * I just added modprobe.blacklist=nouveau to the kernel options. I did this by pressing "e" on the menu and the line beginning with "linux" I added modprobe.blacklist=nouveau to the end.
    * I followed the instructions here https://wiki.archlinux.org/index.php/Kernel_parameters#GRUB to make modprobe.blacklist=nouveau permanent
* I got the wifi working (after installing Kali, there was no problem entering the WiFi password)
* Next steps - create a normal user with password, set up zsh and its startup files
* Created a user with adduser --shell /bin/zsh {username}
* Logged into my new user
* Added in customized shell prompt (see Shell Prompt section below)
* Added in customized .zshrc (see .zshrc section below
* Added myself to the sudoers list (command must be done by root)

    adduser samswong sudo

* I downloaded youtube-dl

    sudo curl -L https://yt-dl.org/downloads/latest/youtube-dl -o /usr/local/bin/youtube-dl
    
    sudo chmod a+rx /usr/local/bin/youtube-dl

  * Instructions here: https://rg3.github.io/youtube-dl/download.html
* Some reason my /etc/apt/sources.list file just contains commented lines with no repositories - what repositories should I use? Note: I'm able to still search for packages - but all of them are already installed locally!

# /etc/passwd
You can see all users on the system in /etc/passwd - here are some sample lines:

    root:x:0:0:Superuser:/root:/bin/sh
    daemon:*:1:1:daemon:/usr/sbin:/bin/sh
    juser:x:3119:1000:J. Random User:/home/juser:/bin/bash

* It's delimited by colons. Here are the meanings of each field:
  1. The user's login name
  2. The user's encrypted password - if it says "x", the encrypted password is stored in the shadow file (no read access to normal users). A "*" means the user cannot log in. If it is blank, the user requires no password (bad!).
  3. The user ID (UID)
  4. The user's primary group ID (GID) - it should correspond to a number in /etc/group
  5. The user's real name / information. This is also referred to as the Gecos field. It's just a string.
  6. The user's home directory
  7. The user's default shell

![](http://www.thetechnicalstuff.com/wp-content/uploads/2012/02/passwd-file.png)

The /etc/passwd, by default, contains a bunch of users (i.e. root, daemon, bin, games, etc). These are all users used by Linux to run processes. Linux does this so it does not have to run the processes as the root user (since running as root for processes that don't need it is a security risk). The idea is to have an account set up for each individual purpose. Some of the accounts probably aren't needed but there isn't much reason to get rid of them. The convention is to have system accounts with UIDs from 0 to 999 (except the "nobody" user). Regular users have UIDs 1000 and above.

Notable special users include root (always has UID 0) and nobody (designed to have the least amount of privileges).

## /etc/shadow
Contains encrypted user passwords. Example:

    smithj:Ep6mckrOLChF.:10063:0:99999:7:::

* It's delimited by colons. Here are the meanings of each field:
  1. The user's login name
  2. The user's encrypted password
  3. The number of days (since January 1, 1970) since the password was last changed.
  4. The number of days before the password is allowed to change (0 means anytime)
  5. The number of days until the password must be changed
  6. The number of days to warn a user of an expiring password
  7. The number of days before the account is disabled after the password expires
  8. The number of days since January 1, 1970 that an account has been disabled
  9. Reserved field, possibly for future use.

Resources:
* http://www.tldp.org/LDP/lame/LAME/linux-admin-made-easy/shadow-file-formats.html

## Adding, Removing, and Modifying users

To modify a user, you will need to modify the /etc/passwd file. You probably don't want to edit it manually, so use tools given to you by linux instead.

These include the following (located in /usr/sbin):
* adduser - adds a user
* useradd - adds a user, this is a lower level function. You most likely want to use adduser instead
* userdel - removes a user
* usermod - change home directory, probably does other things too
* chsh - change default shell
* passwd - change login password

# /etc/group

The /etc/group file contains all the groups on the system. Here are some example lines:

    root:*:0:juser
    disk:*:6:juser,beazley
    user:*:1000:

* It's delimited by colons. Here are the meanings of each field:
  1. The group name
  2. The group password (hardly used. "x" indicates that the password is in the /etc/gshadow file)
  3. The group ID
  4. An optional list of users that belong to the group. (note that it does not necessarily contain all the users of the group as the user can have the group specified as their primary group in /etc/passwd but won't show up in /etc/group).

![](http://images.slideplayer.com/33/10133874/slides/slide_6.jpg)

## /etc/gshadow

Stores passwords for groups (most groups don't have passwords though). Example:

    root:*::
    daemon:*::

* It's delimited by colons. Here are the meanings of each field:
  1. The group name
  2. The group password. Special passwords include a leading "!" (Password is locked) and "*" (the group cannot be logged into by non-members).
  3. An optional list of group administrators
  4. An optional list of users that belong to the group. (same as in /etc/group)

Resources:
* http://teaching.idallen.com/cst8207/12f/notes/600_users_and_groups.html#groups-the-group-file---etcgroup

## Adding, Removing, and Modifying Groups

To modify a group, you will need to modify the /etc/group file. You probably don't want to edit it manually, so use tools given to you by linux instead.

These include the following (located in /usr/sbin):
* groupadd - adds a group
* groupdel - removes a group
* groupmod - modify the group ID or name of the group
* gpasswd - add and delete group members, set group administrators
* groups - show all groups a user is in

# Shell Prompt

I added the following to my ~/.zshrc file to make the prompt show up on the left and right sides with colors.

    autoload -U colors && colors
    # Find the meanings here: https://www-s.acm.illinois.edu/workshops/zsh/prompt/escapes.html
    export PS1="%{$fg[yellow]%}%n@%{$fg[cyan]%}%m %{$fg[red]%}~ %{$reset_color%}%" # left hand side prompt
    export RPROMPT="%{$fg[cyan]%}%d%{$reset_color%}%" # right hand side prompt


# ls
Located in /bin - colors are off by default. I created an alias for it (alias ls='ls --color').
The default colors are pretty good, however you can change them by modifying the LS_COLORS environment variable.

# Other
> Login shells are shells you need to enter a password for. This includes using su and ssh-ing. Logging into your user account already and then opening a terminal gives you a non-login shell because logging into your account already authenticates you.
  * Login shells execute .bash_profile, .bash_login, and .profile
  * Non-login shells execute .bashrc
  * Most setups make .bash_profile a symlink to .bashrc nowadays
> I changed my shell to zsh by doing:
    
    chsh -s /usr/bin/zsh

* files ending with a dash (i.e. /etc/passwd- are backups of the file)
* A user can't login unless you create the new user and the user's home directory (/home/{username}).
> .zshrc

    autoload -U colors && colors
    # Find the meanings here: https://www-s.acm.illinois.edu/workshops/zsh/prompt/escapes.html
    export PS1="%{$fg[yellow]%}%n@%{$fg[cyan]%}%m %{$fg[red]%}~ %{$reset_color%}%" # left hand side prompt
    export RPROMPT="%{$fg[cyan]%}%d%{$reset_color%}%" # right hand side prompt
    
    
    bindkey '^[[3~' delete-char #make the delete button work
    bindkey '^[[1;5D' backward-word #make control + left = move back a word
    bindkey "^[[1;5C" forward-word #make control + right = move forward a word
    
    #git aliases
    alias gb='git branch'
    alias gd='git diff'
    alias gs='git status'
    alias rebase='git pull --rebase'
    alias notpushed='git log origin..HEAD'
    alias discardUnstaged='git checkout -- .'
    alias diffc='git diff --cached'
    alias undoCommit='git reset HEAD~1'
    alias discardChanges='git checkout --' #give filename at the end
    alias graph='git log --all --graph --decorate --oneline'
    alias gitShow='git show' #shows a diff of a commit (add the commit hash at the end)

    alias ll='ls -ltra'
    alias ls='ls --color'
    alias ..='cd ..'                            # Go back 1 directory level
    alias ...='cd ../..'                        # Go back 2 directory levels
    alias .3='cd ../../../'                     # Go back 3 directory levels
    alias .4='cd ../../../../'                  # Go back 4 directory levels
    alias .5='cd ../../../../../'               # Go back 5 directory levels
    alias .6='cd ../../../../../../'            # Go back 6 directory levels
    alias ws='cd /home/samswong/workspace'

    function cd() { builtin cd "$@" && ls -ah; }
    function pwd() { builtin pwd -P;}
    function squash() { git rebase -i HEAD~$1; }
