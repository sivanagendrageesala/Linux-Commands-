🐧 LINUX COMPLETE PRACTICAL NOTES (With Examples)

📌 WHAT IS LINUX?



Linux is a free and open-source, multi-user operating system known for high security and stability.



📌 OPERATING SYSTEM (OS)



An Operating System is software that acts as an interface between hardware and user applications.



Examples of applications:



Browser



MS Office



Games



Notepad



Without OS → Applications cannot run.



📌 CORE COMPONENTS OF LINUX

🔹 KERNEL



Manages:



CPU



Memory



Hardware devices



Check kernel version:



uname -r

🔹 SHELL



Interface between user and OS.



Example:



bash

🔹 DAEMONS



Background services (printing, scheduling, sound).



Check running processes:



ps -ef

🔹 TERMINAL



Text-based interface to execute commands.



📌 ROOT USER



Login as root:



sudo -i



Logout:



exit

📌 SYSTEM COMMANDS

uname

uname

uname -r

uname -a

clear

clear



Shortcut: Ctrl + L



uptime

uptime

uptime -p

hostname

hostname

hostname -i

hostnamectl set-hostname swiggy

IP Commands

ip addr

ip route

ifconfig

Date Commands

date

date +"%d"

date +"%m"

date +"%y"

date +"%H"

date +"%M"

date +"%S"

date +"%D"

date +"%F"

date +"%A"

date +"%B"

Timezone

timedatectl

timedatectl set-timezone Asia/Kolkata

Users Logged In

who

whoami

Process Commands

ps

kill -9 PID

📌 HARDWARE COMMANDS

lscpu

cat /proc/cpuinfo

lsblk -a

free

free -m

cat /proc/meminfo

df -h

📌 FILE COMMANDS

Create Files

touch file1

touch aws azure gcp

touch linux{1..5}

Remove Files

rm filename

rm -f filename

rm -f aws azure gcp

rm -f linux{1..5}

rm -f \*

rm -f \*.txt

rm -f a\*

📌 FOLDER COMMANDS

Create Folder

mkdir folder

mkdir git maven jenkins

mkdir docker{1..5}

mkdir -p aws/azure/gcp/devops

Remove Folder

rmdir folder

rmdir git maven jenkins

rmdir docker{1..5}

rmdir \*

rm -rf \*

📌 LIST FILES

ls

ll

ll -t

ll -r

ll -a



Difference:



ls → Only names



ll → Full details



📌 CHANGE DIRECTORY

cd foldername

cd

cd -

cd ../

cd ../../

📌 COPY COMMANDS

cp file1 file2



Append without overwrite:



cat file1 >> file2

📌 MOVE / RENAME

mv file1 file2

📌 CAT COMMAND

cat filename

cat > filename

cat >> filename

📌 VIM EDITOR



Open:



vim filename

Command Mode

gg

G

M

4gg

:set number

yy

4yy

p

dd

5dd

u

Ctrl + r

/word

:%s/old/new/

Insert Mode

i

A

I

O

o

Save \& Quit

:w

:q

:q!

:wq

:wq!

📌 GREP COMMAND

grep "word" filename

grep -n "word" filename

grep -c "word" filename

grep -i "word" filename

📌 USER COMMANDS

cat /etc/passwd

getent passwd

useradd username

useradd -M username

userdel username

userdel -r username

passwd username

su - username

📌 GROUP COMMANDS

cat /etc/group

groupadd groupname

groupdel groupname

usermod -a -G group user

📌 PERMISSION COMMANDS

chown username filename

chgrp groupname filename

chown username:groupname filename

chown -R username:groupname folder

chmod 777 filename

📌 SEARCH COMMANDS

FIND

find . -name file

find /proc -name filename

find . -type d -name folder

find . -type f -name file1.txt

find . -type f -perm 777

find . -type f ! -perm 777

find / -user username

find / -group groupname

LOCATE



Before using locate:



updatedb



Search:



locate filename



Difference:



find → Searches in given path



locate → Searches entire database



🔥 THIS FILE NOW INCLUDES



✔ System Commands

✔ Hardware Commands

✔ File Commands

✔ Folder Commands

✔ Vim Editor

✔ Users \& Groups

✔ Permissions

✔ Search Commands

✔ Date Formatting

✔ Root Usage

