# Intro
 This week we did a password guessing lab. We used a number of tools to scan websites and then create passwords base off of those scans that we then used to brute force logins. We used Nmap to scan for potential vulnerabilities before attacking as well. The scans were very similar to the ones in previous labs.

## Cewl

Cewl was used to pull nouns from the bios of the staff on the target site. The depth was set to 0 so that it only scanned that page -m 5 was specifically making it so it only listed words with 5 or more letters, The -w was to write the outcome to the file we specified. The man pages for Cewl can be found [here](https://digi.ninja/projects/cewl.php) and are pretty helpful. Once the output file was created I pulled unique words to put into rsmangler to attempt to guess the passwords.

```
cewl -d 0 -m 5 -w output.txt http://10.0.5.21/bios/joe/
```

## rsmangler

We used rs mangler to generate passwords based on our findings using cewl. This was pretty nifty. You plug the words into a text file and then give rsmangler parameters and it makes passwords based off those things. When guessing I was easy to just create new password lists because you can just load another file using new words and it saves a lot of time. The command bellow is what I ran to generate the passwords. The parameters can all be found [here](https://tools.kali.org/password-attacks/rsmangler) however this was the only configuration that seemed to work for me.

'''
Rsmangler --file filename.txt -m -x 12 -l -s -p -u -a  > output.txt
'''

## Hydra

We used hydra in this lab in the same was we did in the cupcake lab. The command I ran for this lab is bellow. We used hydra for SSH.

```
hydra -l devin.paden -P devinssh.txt 10.0.5.20 ssh
```
![](https://github.com/ConnorMerchant/Sec335/blob/main/hydra.PNG)

## Ncrack 

Ncrack was used in place of hydra for http login attemps. It was much faster than Hydra. The following command is an example of what was ran.

```
ncrack --user agoldstein -P adampass.txt http://10.0.5.20
```

![](https://github.com/ConnorMerchant/Sec335/blob/main/ncrack.PNG)

## Issues

Rsmangler was really finicky with the choices you could make and have it successfully run.
