Welcome to the dar-backup wiki

# links:
[logger method, with colored level names](https://www.ludovicocaldara.net/dba/bash-tips-4-use-logging-levels/)

# grep "dar -l"

## Find files only:

 dar -l  ~/mnt/dar/TEST/pj-homedir_FULL_2021-07-04  -ay -g "dba/Computer" -T normal|egrep " [-][r-][w-][x-][r-][w-][x-][r-][w-][x-]\s+\w+\s+\w+\s+([0-9]+)" -o

## egrep, sed, cut...

dar -l  ~/mnt/dar/TEST/pj-homedir_FULL_2021-07-04  -ay -g "dba/Computer" |egrep -v "d[-rw][-rw]"| sed '1,2d'|cut -c45-|cut -f 3,5|tail -n 100

