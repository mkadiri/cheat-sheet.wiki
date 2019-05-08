```
# make read-only folder editable
sudo chmod -R 777 [folder_name]

# create symbolic link
# creates link to bin (application) folder
ln -s ~/.git/kubenv /usr/local/bin/kubenv

# display hidden files
ls -a

# display details of files
ls -l

# grab container name and save it to env var
MKADIRI_MASTER_CONTAINER=$(kubenv pods mkadiri.aws1-test | grep quidco-web-app | awk '{print $1}')

# Run bash script in background 
nohup bash run-all.sh &

# view bash script background logs
tail -f nohup.out

# find files
find . -name *.php

# nano
# open file with line numbers 
nano -l /web/file.php

# remove complete line
go to line and press ctrl + k

# jump to a line
ctrl + _

# check currently logged in user
whoami

```