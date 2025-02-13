### What follows are some useful PowerShell and CMD commands for review and investigation of Windows OS settings, configuration, and artifacts, broken down categorically, with roughly equivalent commands for both PowerShell and CMD: 

NOTE: Stuff in [brackets] is just description/commentary, not part of the commands! I also use the ">" symbol just to differentiate Windows CLI from Linux CLI "$"

## PowerShell: “general” ##  
Get help with PowerShell commands in general:
```
get-help
```
Get help with a specific command:
```
get-help get-childitem
```
Get help with a specific command, showing example commands:
```
get-help get-childitem -examples
```
Get commands by specifying a complete or partial verb or noun:
```
get-command -verb get
```
```
get-command -noun *tcp*
```
Count (measure) the output of a command: 
```
get-command | measure
```
Show PowerShell version information: 
```
$psversiontable
```
***
## cmd: “general”
Get help with cmd:
```
help
```  
Get help, searching the output ("|" = pipe output from first command to the next command) for a case-insensitive ("/i") string, eg "task":
```
help | findstr /i task  
```
Get help for a specific cmd command:
```
help tasklist 
```
***
## cmd: “running processes”
Show running processes:
```
tasklist  
```
Show running processes, paginate output: 
``` 
takslist | more  
```
Show running processes with greater detail ("/v" = verbose):
```
tasklist /v | more  
```
Show running processes and search ("/fi" = filter) output looking for processes associated with the user named "security":
```
tasklist /v /fi “username eq security” 
```
Write output to file: [up arrow to repeat last command!]  
\> hostname [check hostname]  
\>tasklist /v >> tasklist-host123-06052024.txt	[/fo csv >> tasklist.csv]  

**PowerShell: “running processes”**  
\>get-help  
\>update-help  
\>get-command *process  
\>get-help get-process  
\>get-help get-process -examples [NOTE: ps=alias for get-process]  
\>get-process  
\>get-help get-process -full | more [see “Handles”]  
”Ctrl + L” = clear screen!  
\>ps | more  
\>ps | get-member  [Object-Oriented Pipeline!][Properties!]  
\>ps | get-member | where membertype -eq “Property”  
\>ps | select-object processname,sessionid,id  
Write output to file? [up arrow!]  
\>$hostname=hostname [check hostname]
\>ps | select-object processname,sessionid,id | export-csv c:\users\security\desktop\ps-$hostname-06052024.csv -NoTypeInformation [use hostname as variable to name file output]  

**cmd: “network info”**  
\>ipconfig /?  
\>ipconfig /all	[view IP configuration for interfaces]  
\>ipconfig /displaydns	[shows cached DNS entries]  
\>netstat /?	[display tcp/ip connection info]  
\>netstat -abo	[a = all; b = executable; o = owning process]  
\>netstat -abo -p tcp 	[a=all; b=executable; o=owning process; -p tcp = tcp protocol only]  
\>netstat -q | findstr /i LISTEN	[filter and show all “LISTENING” ports]  
\>ping cisco.com -4	[test connectivity to cisco.com using IPv4]  
\>ping cisco.com -6 -t	[test connectivity to cisco.com using IPv6 “continuously”, “Ctrl+C” to cancel]  
\>tracert cisco.com	[trace route from your host to cisco.com, default 30 hops]  

**PowerShell: “network info”**  
\>get-command -noun *tcp*
\>get-command -noun *netip*  
\>get-nettcpconnection [show tcp connection info]  
\>get-nettcpconnection | select *  
\>get-nettcpsetting [show tcp settings]  
\>get-netipaddress [show ip addresses]  
\>test-netconnection cisco.com	[“ping” cisco.com]  
\>test-netconnection -traceroute cisco.com	[trace route from your host to cisco.com]  

**cmd: “file system navigation”**  
\>help | findstr /i file  
\>cls [clear screen!]  
\>help dir   
\>cd..	[move up one directory][“..” up one level][“.\” current directory]  
\>cd	[show current directory]  
\>cd c:\users\administrator	[change to specified directory]  
\>cd %userprofile%		[change to your user profile directory]  
\>dir /ah /s ntuser.dat		[find “hidden” files named ntuser.dat in current dir and subdirectories]  
\>attrib c:\users\administrator\ntuser.dat	[view file attributes]  

**PowerShell: “file system navigation”**  
\>dir		[alias for “get-childitem”]  
\>get-alias dir  
\>get-help get-childitem	[dir, ls, gci]  
\>dir c:\users\security\ntuser.dat -force  
\>dir c:\users\security\ntuser.dat -force | select *  
\>get-childitem -attributes h  

**cmd: “services”**  
\>help | findstr /i service		[find “help” entries including the word “service”]  
\>help sc	[examples!]  
\>sc query  

**PowerShell: “services”**  
\>get-command -noun *service*  
\>get-help get-service  
\>get-service win*  
\>get-service winrm | select *  

**cmd: “tasks”**  
\>help | findstr /i task  
\>help schtasks  
\>schtasks /query /? 	[context-specific help!]  
\>schtasks /query /v  
\>schtasks /query /tn “taskname”  
\>schtasks /query /v /fo csv | more	[“ctrl+c” to stop/interrupt output]  

**PowerShell: “tasks”**  
\>get-command -noun *task*  
\>get-help get-scheduledtask  
\>get-scheduledtask  
\>get-scheduledtask -taskname *defend*  
\>get-scheduledtask -taskname “*defender sched*” | select *  

**cmd: “User Accounts” [identity]**  
\>cmdkey /?	[Stored credentials!]  
\>cmdkey /list  
\>cmdkey /delete:targetname  
\>net user /?  
\>net user  
\>net user bsmith P@ssw0rd! /ADD  
\>net localgroup /?  
\>net localgroup administrators  
\>net accounts		[show account settings, password requirements, etc.]  

**PowerShell: “User Accounts” [identity]**  
\>get-command -noun *user  
\>get-command -noun local*  
\>get-localuser -name Administrator | select *	[see all properties of the Administrator account]  
\>get-localgroup 	[show all local groups]  
\>get-localgroupmember -name Administrators | select sid	[show sid of Administrators local group]  

**PowerShell: “Active Directory”**  
\>get-aduser –filter *  
\>get-adgroupmember “domain admins”  
\>get-adcomputer –filter * | select name  

...TO BE CONTINUED...
