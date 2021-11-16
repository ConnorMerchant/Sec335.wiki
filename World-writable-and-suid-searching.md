## Searh to to find suid and world writable files


The command bellow will let you search for suid programs 

```
find / -perm -u=s -type f 2>/dev/null
```

This command will let you search for world writable programs and the second command shows how to do it while filtering it

```
find / -perm -o+w -type f 2>/dev/null

find / -perm -o+w -type f -not -path "/sys/*" -not -path "/proc/*" 2>/dev/null
```

You can filter paths for both version

# Sources
More documentation can be found [here](https://www.hackingarticles.in/linux-privilege-escalation-using-suid-binaries/) it also talks about how to escalate users.