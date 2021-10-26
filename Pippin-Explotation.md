## Intro

This lab used a number of skills and concepts that have been covered already but in particular this lab tied all of the skills together at once. The hardest part of this lab was knowing where to look for the information that was placed throughout the machine. 


### Recon

I used nmap to do recon on the machine and learned that it was running a few services. the bit one being FTP. 

### Gaining access
FTP was used to establish a foothold by uploading the php backdoor script. Once the script was in place we could start to look around.

### FTP

FTP was used to put the backdoor but also to download the Localsettings.php file. This file contained a password that belonged to peregrin.took

### PHP 
We used php to cat out /etc/passwd and found the user peregrin.took that the password belonged to.

### SSH as Peregrin

Using this information we were able to log into the box using ssh and from there we navigated into mariaDB and found the admin accounts password hashed/

### Cracking

Hashcat was used to crack this file. I did this on my desktop and it saved a ton of time. The hash needed to be trimmed a bit removing the first two elements and the 5th. Now we have the root password and can cat the flag.

## Reflections

The commands were not much of an issue at all simply knowing where to look for important data was the key. The biggest mistakes pippins sys admins made was allowing uploads with FTP by anyone and having it be executable. The second big mistake was passwords being used over and over again and being saved in plaintext. 