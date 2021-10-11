## Grabbing Hashed from a shadow file

This command will show you the contents of the shadow file. you can pump the content wherever you want to from here.
```
Cat /etc/shadow 
```

## Hash format

Hash formatting in the shadow file is broken into 8 fields separated by : 
* 1 Username
* 2 Password this is then broken into more fields using $
  * ID of hash 
  * Salt
  * Hashed password
* 3 Last password change
* 4 Minimum days left before a mandatory change
* 5 Max amount of days the password is valid
* 6 Warning day to remind user to change passwords
* 7 Amount of days until the account is disabled due to passwords being expired
* 8 Expiration of the account

## Unshadow 

Using John the Ripper you can use the following command to unshadow a file.
```
unshadow passwd shadow > unshadowed.txt
```
to do this using python use the following command

```
python -c 'import crypt; print crypt.crypt ("password","$6$ergdf$dfg2345d")' 
```
in this example password would be the plain text password and the two dollar sign values are the hash id and then salt value in the shadow file. 

##John the Ripper

the following is an example of what needs to be passed to run john the ripper 

```
john --wordlist=/usr/share/john/password.lst --rules unshadowed.txt 
```

Using a wordlist (–wordlist=/usr/share/john/password.lst), apply mangling rules (–rules) and attempt to crack the password hashes in the given file (unshadowed.txt):

## Hashcat

The following is an example hashcat command 

```
hashcat -m 0 -a 0 -o cracked.txt target_hashes.txt /usr/share/wordlists/rockyou.txt
```
   * -m 0 designates the type of hash we are cracking (MD5)
   * -a 0 designates a dictionary attack
   * -o cracked.txt is the output file for the cracked passwords
   *  target_hashes.txt is our input file of hashes
   * /usr/share/wordlists/rockyou.txt is the absolute path to the wordlist file for this dictionary attack

