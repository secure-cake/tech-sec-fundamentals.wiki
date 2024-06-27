### What follows are some useful bash/zsh commands for review and investigation of Linux OS settings, configuration, and artifacts, broken down categorically: 

NOTE: Stuff in [brackets] is just description/commentary, not part of the commands! 

**bash/zsh:**  
General syntax = “command --option argument”  
NOTE: $ = Standard User, #=root (UID 0, eg “super admin”)  

**Help:**  
$command --help  
$man command  
$echo $0  [what shell are you using?]  
$whoami [get user info]  
$id [get more verbose user info]  
$pwd [where are you in the file system?]  

**Running Processes:**  
$ps -aux  
$ps -aux | grep root | less  [pagenated output, searching for "root"]  
$ps -auxfww	[a=all, f=full w/cmd args, w=wide, ww=unlimited width, x=lift bsd tty restriction]  
$sudo lsof  [alternate view, "list open files"...processes, etc.]  
$top	[“q” to “quit”/exit][running processes by resources used]  

**Disk:**  
$sudo fdisk -l	[“lowercase L”]  
$df -Th  [info about file system, "T" show file system type, "h" human readable sizes]  

**File System:**  
$pwd  [show current directory]  
$cd .. 	[move up one directory]  
$cd	[return to “home” directory]  
$ls  [list current directory content]  
$ls -la	[l=long, a=all]  
$cd /home/kali		[absolute dir reference, starts with “/”]  
$cd kali		[relative reference, no leading “/”]  

**Files:**  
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

