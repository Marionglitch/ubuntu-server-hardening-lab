# Ubuntu Server Hardening Lab

Small hands-on lab where I hardened a fresh Ubuntu Server virtual machine running in VirtualBox.

## What I did
- Installed Ubuntu Server in VirtualBox
- Updated the system
- Enabled and configured the UFW firewall (allowed SSH only)
- Disabled root login over SSH
- Enabled automatic security updates
- Created a second user with sudo privileges

## Screenshots
![Installing the firewall and enabling it](screenshots/Intalling%20the%20firewall%20and%20enabling%20it.png)
![SSH disable root login](screenshots/o1-ssh-disable-root-login.png)
![Hardening SSH](screenshots/Hardening%20SSH.png)
![SSH service active and running](screenshots/04-SSH-service-active-and-running.png)
![Enable automatic updates](screenshots/05-enable-automatic-updates.png)
![Created second user](screenshots/06-created-second-user.png)
![Final hardening summary](screenshots/07-final-hardening-summary.png)

## Why this matters
Hardening a Linux server is one of the first real defensive skills in cybersecurity.  
Most attacks don’t start with advanced exploits — they start with open doors: default settings, unnecessary services, weak remote access, and missing updates.  

By locking down SSH, turning on a firewall, and making sure security patches install themselves, you’re practicing the same mindset used in real environments: reduce the attack surface before someone else finds it.  

This lab is a small but concrete step toward understanding how systems are actually secured in the field.
