Welcome to the dar-backup wiki

# dar links:
[bash wrapper](https://github.com/razoumov/sharedSnippets/)
# links:
[logger method, with colored level names](https://www.ludovicocaldara.net/dba/bash-tips-4-use-logging-levels/)


# list archive names

  ls -v |grep -Po ".*?_\d{4}-\d{2}-\d{2}"|uniq

# list files only from "dar -l":

 dar -l  ~/mnt/dar/TEST/pj-homedir_FULL_2021-07-04  -ay -g "dba/Computer" -T normal|egrep " [-][r-][w-][x-][r-][w-][x-][r-][w-][x-]\s+\w+\s+\w+\s+([0-9]+)" -o

