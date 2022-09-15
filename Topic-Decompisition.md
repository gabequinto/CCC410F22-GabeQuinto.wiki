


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