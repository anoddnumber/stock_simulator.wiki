# Kali Linux
> Debian Based.
* Uses apt-get as a package manager.
  * Use apt-cache to search for packages.

> A user can't login unless you create the new user and the user's home directory (/home/{username})

> You can see all users on the system in /etc/passwd - here are some sample lines:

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

> Login shells are shells you need to enter a password for. This includes using su and ssh-ing. Logging into your user account already and then opening a terminal gives you a non-login shell because logging into your account already authenticates you.
  * Login shells execute .bash_profile, .bash_login, and .profile
  * Non-login shells execute .bashrc
  * Most setups make .bash_profile a symlink to .bashrc nowadays
> I changed my shell to zsh by doing:
    
    chsh -s /usr/bin/zsh

