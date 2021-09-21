### Scripts used

https://github.com/ConnorMerchant/Sec335/blob/main/Nmap%20Scanner%202

https://github.com/ConnorMerchant/Sec335/blob/main/dns-resolver

### Commands used to parse a variation of files and outputs 

Both awk and grep were very help full for this lab.Bellow is an example of a command that used both to 

``` cat zt.txt | awk ' $4 ~ /^(A|PTR)$/ {print $1","$5} ' | grep -v ";" ```

Making sure to cancel out special characters when you need to parse things is also very important. 

Adjusting the time on certain commands was also very useful for saving time.

