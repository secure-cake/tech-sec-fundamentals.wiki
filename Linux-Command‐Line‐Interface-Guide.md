What follows are some useful bash/zsh commands for review and investigation of Linux OS settings, configuration, and artifacts, broken down categorically: 

NOTE: Stuff in [brackets] is just description/commentary, not part of the commands! 

**bash/zsh:**  
General syntax = “command --option argument”  
NOTE: $ = Standard User, #=root (UID 0, eg “super admin”)  

## General/Misc:

Help (replace "command" with a command!):
```
$command --help
```
Get "detailed" help (replace "command" with a command!):
```
$man command 
```
What shell are you using?:
```
$echo $0
```
Info about the currently-logged in user:
```
$whoami
```
More verbose info about the currently-logged-in user:
```
$id
```
Print working directory (where are you "on the file system?"):
```
$pwd
```
## Running Processes:
Get info about running processes as standard user (-a = all; -f=full; -w=wide, -x=remove bsd tty restriction:
```
$ps -aux
```
Get info about running processes as elevated user ("sudo") and search for "root," pagenating output:
```
$sudo ps -aux | grep root | less
```
View details...(a=all, f=full w/cmd args, w=wide, ww=unlimited width, x=lift bsd tty restriction):
```
$ps -auxfww
```
Alternate way to view info about running processes ("list open files"):
```
$sudo lsof
```
View processes by resource utilization (type "q" to quit): 
```
$top
```
## Disk:
View disk partitions (that's a lowercase "-L" below):
```
$sudo fdisk -l
```
View disk utilization (-T= show type, -h = human-readable sizes):
```
$df -Th
```

## File System:
Show current directory:
```
$pwd
```
Change directory by moving "up" one dir in the file system:
```
$cd ..
```
Return to the currently-logged-in user home directory:
```
$cd
```
List directory contents:
```
$ls
```
List directory contents (-l=long, -a=all):
```
$ls -la
```
Change to a specific directory ("absolute" dir references begin with a "/"):
```
$cd /home/kali
```
Change to a specific "relative" directory (no leading "/", relative to your current location): 
```
$cd kali
```

## Files:

$echo text >>test.txt [output "text" to a file]  
$cat test.txt [display contents of "test"]  
$grep text test.txt [search contents of "test" for "text"]  
$sudo find /etc -iname ssh*	[iname=case insensitive][search for "ssh," case-insensitive, starting at "/etc"]  

**Networking:**  
$ifconfig	[show network interface config]  
$ip -br a	[show ip addresses]  
$sudo netstat -antup	[show all network socket info w/o name resolution, with PID and program]  
$sudo lsof -i :22		[show all tcp/udp connections for port 22]  
$cat /etc/resolv.conf	[show configured name servers - dns]  
$nslookup cisco.com	[lookup the A record for cisco.com using default DNS server]  
$nslookup -type=mx cisco.com 8.8.8.8	[lookup MX record for cisco.com using Google DNS]  
$ping cisco.com -c 2 -4		[test connectivity to cisco.com using IPv4, sending two echo requests]  
$traceroute cisco.com	[trace network path from your host to cisco.com, default = 30 hops]  

**Misc:**  
$cat test.txt | wc -l	[counts lines]  
$cat test.txt | sort -u	[sorts output, omitting duplicate values]  
$cp test.txt test2.txt	[copies test.txt to test2.txt]  
$cat test.txt | cut -d “ “ -f3-5	[“cuts” output based on a space delimiter, outputting columns 3-5]  
$grep string filename.txt	[search a file for a keyword/string]  
$grep -i -r string ./	[case-insensitive, recursive search for “string” in current directory and subdirs]  
$shutdown -h now	[shutdown…now!]  
$reboot		[reboot!]  

**Services:**  
$systemctl --type=service --state=running	[show all running services]  
$systemctl --type=service --state=failed		[show all failed services]  
$systemctl status polkit		[shows details of a specific service, “polkit” in this example]  

**Scheduled Tasks/Jobs:**  
$ps aux | grep cron	[make sure cron is running]  
$cat /etc/crontab	[view default/example cron job template]  
$crontab -e		[create/edit a cron job associated with your user profile]  
$sudo crontab -u root -i		[review cron jobs for another user, eg “root”]  

**Nano:**  
$nano filename.txt	[creates a file in current directory named filename.txt]  
“Ctrl + G” = Help  
“Ctrl + K” = Cut  
“Ctrl + U” = Paste  
“Ctrl + /” = Go To Line  
“Alt + U” = Undo  
“Alt + E” = Redo  
“Alt + M” = Enable Mouse  

**SSH:**  
$sudo apt list *ssh-server*	[is an ssh-server installed?]  
$systemctl --type=service --state=running | grep -i ssh	[see if any “ssh” services are running]  
$ps aux | grep ssh	[view all running process with “ssh” keyword]  
$who		[tty = native terminal; pts = “pseudo” terminal, ssh, etc.]  
SSH from Windows example command:
\>ssh username@192.168.1.1	[start an “ssh” session, replace username and IP address!]  
[type “exit” or “logout” to end an SSH session]  

**Users:**  
$users		[displays user accounts]  
$useradd --help		[get help for the useradd command]  
$sudo useradd test	[add a user named “test,” no pw set]  
$sudo userdel test	[delete the “test” user account]  
$sudo passwd test	[set a password for the “test” account]  
$groups	[displays all groups]  
$sudo groupadd testgroup	[add a group named “testgroup”]  
$sudo groupdel testgroup	[delete the “testgroup”]  
$sudo groupmems -g users -l	[list all members of the “users” group]  

...TO BE CONTINUED...

