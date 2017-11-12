# Kali Linux
> Debian Based.
* Uses apt-get as a package manager.
  * Use apt-cache to search for packages.

> A user can't login unless you create the new user and the user's home directory (/home/{username})

> You can see all users on the system in /etc/passwd

> Login shells are shells you need to enter a password for. This includes using su and ssh-ing. Logging into your user account already and then opening a terminal gives you a non-login shell because logging into your account already authenticates you.
  * Login shells execute .bash_profile, .bash_login, and .profile
  * Non-login shells execute .bashrc
  * Most setups make .bash_profile a symlink to .bashrc nowadays
> I changed my shell to zsh by doing:
    
    chsh -s /usr/bin/zsh

