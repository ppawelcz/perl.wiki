Create symbolic link
@ln -s source_file symbolic_link@

Check if file exists
@if [[ -f "/etc/passwd" ]]
then
    echo "This file exists on your filesystem."
fi@

@[ -f <file> ] && echo "This file exists!"@

@[ ! -f <file> ] && echo "This file does not exist!"@


Check if directory exists
@if [[ -d "$DIRECTORY" ]]
then
    echo "$DIRECTORY exists on your filesystem."
fi@

From <https://devconnected.com/how-to-check-if-file-or-directory-exists-in-bash/> 

@[ -d <directory> ] && echo "This directory exists!"@


Get part of filepath
pilot6@Pilot6:~$ catfilelist.txt
./first/example1/path
./second/example1/path
./third/example2/path
pilot6@Pilot6:~$ awk -F "/"'{print $2}'filelist.txt
first
second
third
pilot6@Pilot6:~$ awk -F "/"'{print $3}'filelist.txt
example1
example1
example2

From <https://askubuntu.com/questions/749640/get-one-element-of-path-string-using-bash> 

Change font color
RED='\033[0;31m'NC='\033[0m'# No Colorecho-e "I ${RED}love${NC}Stack Overflow"

From <https://stackoverflow.com/questions/5947742/how-to-change-the-output-color-of-echo-in-linux> 


Loop over files
forf in/path/to/*.pdf
do 
	echo"Removing password for pdf file - $f"# always "double quote" $f to avoid problems/path/to/command--option"$f"done

From <https://www.cyberciti.biz/faq/bash-loop-over-file/> 


View tar content
tar -tf [file_name.tar]

From <https://linuxhint.com/view-tar-file-content/> 

Grep all file in directory
grep -r simple .


Logging levels
VERBOSITY=5
COLBLK='\033[0;30m'#Black
COLRED='\033[0;31m'#Red
COLGRN='\033[0;32m'#Green
COLYLW='\033[0;33m'#Yellow
COLPUR='\033[0;35m'#Purple
COLNC='\033[0m'#Nocolor

###verbositylevels
CRT_LVL=1
ERR_LVL=2
WRN_LVL=3
INF_LVL=4
DBG_LVL=5

functionewarn(){
verb_lvl=$WRN_LVL
elog"${COLYLW}WARNING${COLNC}-$@";
}

functioneinfo(){
verb_lvl=$INF_LVL
elog"${colwht}INFO${COLNC}----$@";
}

functionedebug(){
verb_lvl=$DBG_LVL
elog"${COLGRN}DEBUG${COLNC}---$@";
}

functioneerror(){
verb_lvl=$ERR_LVL
elog"${COLRED}ERROR${COLNC}---$@";
}

functionecrit(){
verb_lvl=$CRT_LVL
elog"${COLPUR}FATAL${COLNC}---$@";
}

functionelog(){
if[$VERBOSITY-ge$verb_lvl];then
datestring=`date+"%Y-%m-%d%H:%M:%S"`
echo-e"$datestring-$@"
fi
}


Remove extension from filename
rename .old ""*

Search remotely
ssh -q xxxapps.testbbh.com "grep -i -R -m 1  --include=\*.conf "MUTU" /opt/apps/splunk/etc/apps/*"

 
scp user@qcxxxds1.testbbh.com:/opt/apps/splunk/tmp/a046525/splunk-add-on-for-unix-and-linux_830.tgz .
scp user@qcxxxds1:/opt/apps/splunk/tmp/a046525/upgrade.sh .

curl --connect-timeout 30 --max-time 120 -sk ${SD_DEPLOY_HTTP_URL}${SD_DEPLOY_APP}

SD_DEPLOY_HTTP_URL="http://$(hostname -f):${SD_DEPLOY_HTTP_PORT}/"

curl --connect-timeout 30 --max-time 120 -sk http://qcsplds1.testbbh.com:40999${SD_DEPLOY_APP}

[ -f ${INSTALLED_APPS_LOG} ] && rm $INSTALLED_APPS_LOG


Backup apps
 for app in $(ls /opt/apps/splunk/etc/shcluster/apps/ | grep DA-ITSI); do echo "$app"; tar -czf ./backup-apps/${app}_shcluster_$(date +%Y-%m-%d).tgz -C /opt/apps/splunk/etc/shcluster/apps/ ${app}; done;

SSh authorized_keys

[splunk@njxxxcm1 .ssh]$ ssh-copy-id -i id_ecdsa.pub splunk@prdxxxsh1.bbh.com
/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "id_ecdsa.pub"
/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys

BBH Notice.

BBH reserves the right to monitor and record all use of BBH computers
(including its electronic communications systems such as email and instant
messaging), phones and other resources, including through mobile or remote
access, in accordance with applicable laws and BBH policies

splunk@prdxxxsh1.bbh.com's password:
Received disconnect from 10.112.14.19 port 22:2: Too many authentication failures
Authentication failed.

Copy id_rsa to authorized_keys
700 .ssh 600 authorized_keys

kopiowanie apps
DS:
 cd bbh-upgrade-apps
tar -czvf downloaded-apps.tgz downloaded-apps/
python -m SimpleHTTPServer 9999

@curl -s http://qcxxxds1.testbbh.com:9999/downloaded-apps.tgz | tar -zvx -C /opt/apps/splunk/tmp/bbh-upgrade-apps@


Kopiowanie apps 
scp a046525@qcxxxds1.testbbh.com:/opt/apps/splunk/tmp/bbh-upgrade-apps/downloaded-apps.tgz .
tar -xvf downloaded-apps.tgz

