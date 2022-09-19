# TOPIC DECOMPOSITION
This document represents my current topic decomposition, however this is subject to change.

# MINDMAP
![image](https://user-images.githubusercontent.com/78443183/191067894-e394e3c0-e160-4865-a6b9-25711acc5f96.png)

# SSH 
This program will be able to ssh into remote systems in order to check compliance or triage remotely. 
# Triage 
The triage section of this project will be able to get all relevant information needed after an attack to perform a forensics investigation. 

### Files/Records to export

* /var/log/
  * auth.log: Auth.log records all of the authentications and connections made to the machine
  * btmp : btmp records failed login attempts
  * deamon.log: deamon.log records information about application and system daemons running. 
  * syslog : syslog records general logs but can still offer value to an investigation

* /etc/
  * passwd : passwd contains information about all users on the system. 
  * groups : groups contains user groups on the system and the permissions each group has. 
  * crontab : This will show all scheduled crontab jobs
  
* Use the 'find' command to find files that were recently accessed or modified by a specific user. 

* Bash history : the ~/.bash_history file stores all bash commands run by a specific user including root. 

# Compliance Checker
The compliance checker (benchmark) is meant to make sure that the system being examined complies with important CIS benchmark standards to ensure that the system is secure. 

### Permissions
* /etc/passwd*: ensure that uid and gid are 0/root and access is 644
* /etc/group* : ensure that uid and gid are 0/root and access is 644
* /etc/shadow* :  ensure that uid and gid are 0/root and access is 644
* /etc/crontab :  ensure that uid and gid are 0/root and access is 644
* /etc/cron.* :  ensure that uid and gid are 0/root and access is 644

### Account Permissions
Ensure that root is the only account with UID 0

### Networking Permissions
* Ensure that IP forwarding is disabled
* Ensure that ICMP redirects are disabled

# Exfil relevant data
I will exfil all of the relevant data from either the compliance checker or triage back to the base machine. 

# Parsing data
All of the data being exfiltrated will be appended to a text file. I want to parse this information in a way that is very easy to read.   
 