## Command 

### Ping sweep 
Line to pull online up addresses on the range 10.0.5.2-50 and push them to a file

```for i in {2..50} ;do (ping -c 1 -W .5  10.0.5.$i> /dev/null && echo "10.0.5.$i" &) ;done > sweep.txt
```

### NMAP ping sweep
Line to pull online up addresses on the range 10.0.5.2-50 and push them to a file

```nmap -T3  -sP  10.0.5.2-50 -oG -| awk '/Up$/{print $2}' |tee sweep.txt```

### Fping
Line to pull online up addresses on the range 10.0.5.2-50 and push them to a file
 
```fping -g -a -q 10.0.5.2 10.0.5.50 >sweepfping.txt```





