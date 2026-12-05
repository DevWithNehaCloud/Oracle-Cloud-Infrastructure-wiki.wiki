# Linux Commands for OCI Cloud Administrator
## Complete Daily Operations & Interview Cheat Sheet

**Role:** OCI Cloud Administrator / OCI Cloud Engineer  
**OS:** Oracle Linux 8 / 9, RHEL-based Linux

---

# 1. USER MANAGEMENT COMMANDS

### 1.1 Check all users

```bash
cat /etc/passwd
```

**Explanation:** Displays all user accounts configured on the Linux server.

**Interview Answer:**

To check all users in Linux, I use the `cat /etc/passwd` command. It displays all user accounts configured on the server.

### 1.2 Display only usernames

```bash
cut -d: -f1 /etc/passwd
```

**Explanation:** Displays only usernames from the passwd file.

### 1.3 Check a specific user

```bash
id username
```

**Explanation:** Displays user ID (UID), group ID (GID), and group membership.

### 1.4 Check currently logged-in users

```bash
who
```

**Explanation:** Displays users currently logged into the server.

### 1.5 Check detailed user activity

```bash
w
```

**Explanation:** Displays logged-in users, login time, idle time, and currently running activities.

### 1.6 Check the current logged-in user

```bash
whoami
```

**Explanation:** Displays the username of the current session.

### 1.7 Check user login history

```bash
last
```

**Explanation:** Displays previous login sessions and logout information.

### 1.8 Check failed login attempts

```bash
sudo lastb
```

**Explanation:** Displays failed login attempts from the btmp log, if enabled and available.

### 1.9 Check password expiry

```bash
sudo chage -l username
```

**Explanation:** Displays password expiry date, last password change, and account expiry information.

### 1.10 Check user account details

```bash
getent passwd username
```

**Explanation:** Retrieves a specific user's account information from the configured user database.

---

# 2. SSH SESSION MANAGEMENT

### 2.1 Check active SSH sessions

```bash
who
```

**Explanation:** Shows currently logged-in users, including SSH users.

### 2.2 Check detailed SSH user activity

```bash
w
```

**Explanation:** Displays active users and their session details.

### 2.3 Check established SSH connections

```bash
sudo ss -tnp state established '( sport = :22 )'
```

**Explanation:** Displays established TCP connections where the local server's SSH port is 22.

### 2.4 Check SSH listening port

```bash
sudo ss -tlnp | grep ':22'
```

**Explanation:** Checks whether the SSH service is listening on port 22.

### 2.5 Check SSH service status

```bash
sudo systemctl status sshd
```

**Explanation:** Checks whether the SSH service is running.

### 2.6 Check SSH service logs

```bash
sudo journalctl -u sshd
```

**Explanation:** Displays SSH service logs for troubleshooting.

### 2.7 Check recent SSH login records

```bash
sudo journalctl -u sshd --since "1 hour ago"
```

**Explanation:** Displays SSH-related logs from the last hour.

**Interview Answer:**

To check active SSH sessions, I use `who` or `w`. To check established SSH network connections, I use `ss` with port 22. I also check SSH service status using systemctl.

---

# 3. CPU AND MEMORY MONITORING

### 3.1 Check CPU and memory utilization

```bash
top
```

**Explanation:** Displays real-time CPU utilization, memory usage, and running processes.

### 3.2 Check memory utilization

```bash
free -h
```

**Explanation:** Displays total, used, free, shared, and available memory in human-readable format.

### 3.3 Check CPU information

```bash
lscpu
```

**Explanation:** Displays CPU architecture, number of CPUs, cores, and threads.

### 3.4 Check memory information

```bash
cat /proc/meminfo
```

**Explanation:** Displays detailed memory statistics.

### 3.5 Check system uptime and load average

```bash
uptime
```

**Explanation:** Displays server uptime, logged-in users, and system load average.

### 3.6 Check processes consuming maximum CPU

```bash
ps aux --sort=-%cpu | head
```

**Explanation:** Displays the top processes consuming CPU.

### 3.7 Check processes consuming maximum memory

```bash
ps aux --sort=-%mem | head
```

**Explanation:** Displays the top processes consuming memory.

### 3.8 Check a specific process

```bash
ps -ef | grep process_name
```

**Explanation:** Searches for a specific running process.

**Interview Answer:**

I use `top` to monitor real-time CPU and memory utilization. I use `free -h` for memory details and `uptime` to check system load.

---

# 4. DISK AND FILESYSTEM MANAGEMENT

### 4.1 Check disk utilization

```bash
df -h
```

**Explanation:** Displays filesystem disk space usage in human-readable format.

### 4.2 Check disk utilization including filesystem type

```bash
df -hT
```

**Explanation:** Displays disk utilization along with filesystem type.

### 4.3 Check directory size

```bash
du -sh /directory_name
```

**Explanation:** Displays the total size of a specific directory.

### 4.4 Check largest directories

```bash
sudo du -ah /var | sort -rh | head -10
```

**Explanation:** Displays the 10 largest files and directories under /var.

### 4.5 Check attached disks

```bash
lsblk
```

**Explanation:** Displays block devices, disk partitions, and mount points.

### 4.6 Check disk partition details

```bash
sudo fdisk -l
```

**Explanation:** Displays disk partition information.

### 4.7 Check mounted filesystems

```bash
mount
```

**Explanation:** Displays currently mounted filesystems.

### 4.8 Check inode utilization

```bash
df -i
```

**Explanation:** Checks inode usage. A filesystem may run out of inodes even when disk space is available.

**Interview Answer:**

I use `df -h` to check disk utilization, `du -sh` to check directory size, and `lsblk` to identify attached block volumes and partitions.

---

# 5. SERVICE MANAGEMENT

### 5.1 Check service status

```bash
sudo systemctl status service_name
```

**Explanation:** Checks whether a particular service is running, stopped, or failed.

### 5.2 Start a service

```bash
sudo systemctl start service_name
```

**Explanation:** Starts a service.

### 5.3 Stop a service

```bash
sudo systemctl stop service_name
```

**Explanation:** Stops a service.

### 5.4 Restart a service

```bash
sudo systemctl restart service_name
```

**Explanation:** Restarts a service.

### 5.5 Enable a service at boot

```bash
sudo systemctl enable service_name
```

**Explanation:** Configures a service to start automatically during system boot.

### 5.6 Check failed services

```bash
systemctl --failed
```

**Explanation:** Displays services that have failed.

### 5.7 Check all running services

```bash
systemctl list-units --type=service --state=running
```

**Explanation:** Lists currently running services.

**Interview Answer:**

I use systemctl to manage Linux services. I can check service status, start, stop, restart, and enable services during server administration and troubleshooting.

---

# 6. NETWORKING COMMANDS

### 6.1 Check IP address

```bash
ip addr
```

**Explanation:** Displays network interfaces and assigned IP addresses.

### 6.2 Check routing table

```bash
ip route
```

**Explanation:** Displays the server's routing table and default gateway.

### 6.3 Check network interfaces

```bash
ip link show
```

**Explanation:** Displays available network interfaces and their status.

### 6.4 Test network connectivity

```bash
ping -c 4 8.8.8.8
```

**Explanation:** Checks network reachability using ICMP packets.

### 6.5 Check DNS resolution

```bash
nslookup google.com
```

**Explanation:** Checks whether DNS can resolve a domain name.

### 6.6 Alternative DNS check

```bash
dig google.com
```

**Explanation:** Provides detailed DNS query information.

### 6.7 Check listening ports

```bash
sudo ss -tulnp
```

**Explanation:** Displays listening TCP and UDP ports and associated processes.

### 6.8 Check connectivity to a specific port

```bash
nc -zv 10.0.1.30 22
```

**Explanation:** Tests whether TCP port 22 is reachable on the target server. Netcat must be installed.

### 6.9 Check network connections

```bash
ss -ant
```

**Explanation:** Displays TCP socket connections.

### 6.10 Check network interface statistics

```bash
ip -s link
```

**Explanation:** Displays network interface packet and error statistics.

### 6.11 Check network route using traceroute

```bash
traceroute 8.8.8.8
```

**Explanation:** Displays the network hops between the Linux server and the destination IP. It helps identify where network connectivity may be failing.

### 6.12 Alternative traceroute command

```bash
tracepath 8.8.8.8
```

**Explanation:** Traces the network path without requiring root privileges in typical configurations.

### 6.13 Check traceroute availability

```bash
which traceroute
```

**Explanation:** Checks whether traceroute is installed on the server.

**Interview Answer:**

I use traceroute to identify the network path between the source and destination. It helps me troubleshoot network latency and connectivity issues by identifying intermediate hops.

---

# 7. LOG MONITORING AND TROUBLESHOOTING

### 7.1 Check system logs

```bash
sudo journalctl -xe
```

**Explanation:** Displays detailed system journal logs, useful for troubleshooting.

### 7.2 Check recent system logs

```bash
sudo journalctl -n 100
```

**Explanation:** Displays the last 100 journal log entries.

### 7.3 Monitor logs continuously

```bash
sudo journalctl -f
```

**Explanation:** Displays new log entries in real time.

### 7.4 Check messages log

```bash
sudo tail -100 /var/log/messages
```

**Explanation:** Displays the last 100 lines of the system messages log, if configured.

### 7.5 Monitor a log file continuously

```bash
sudo tail -f /var/log/messages
```

**Explanation:** Continuously monitors new log entries.

### 7.6 Search for errors in logs

```bash
sudo grep -i error /var/log/messages
```

**Explanation:** Searches for error-related messages.

### 7.7 Check boot-related logs

```bash
sudo journalctl -b
```

**Explanation:** Displays logs from the current boot.

### 7.8 Check previous boot logs

```bash
sudo journalctl -b -1
```

**Explanation:** Displays logs from the previous boot, if retained.

**Interview Answer:**

I use journalctl and /var/log/messages to troubleshoot Linux issues. I check system errors, service failures, and boot-related logs.

---

# 8. FILE AND DIRECTORY MANAGEMENT

### 8.1 List files and directories

```bash
ls -l
```

**Explanation:** Displays files with permissions, ownership, size, and modification date.

### 8.2 List hidden files

```bash
ls -la
```

**Explanation:** Displays all files, including hidden files.

### 8.3 Change directory

```bash
cd /directory_name
```

**Explanation:** Changes the current working directory.

### 8.4 Print current directory

```bash
pwd
```

**Explanation:** Displays the current working directory.

### 8.5 Create a directory

```bash
mkdir directory_name
```

**Explanation:** Creates a new directory.

### 8.6 Create a file

```bash
touch file.txt
```

**Explanation:** Creates an empty file if it does not exist.

### 8.7 Copy a file

```bash
cp source.txt destination.txt
```

**Explanation:** Copies a file.

### 8.8 Move or rename a file

```bash
mv old.txt new.txt
```

**Explanation:** Moves or renames a file.

### 8.9 Find a file

```bash
find / -name "filename"
```

**Explanation:** Searches for a file by name. May require sudo for restricted directories.

### 8.10 Search text inside a file

```bash
grep "text" filename
```

**Explanation:** Searches for a specific string inside a file.

---

# 9. PERMISSION AND OWNERSHIP MANAGEMENT

### 9.1 Check file permissions

```bash
ls -l filename
```

**Explanation:** Displays file permissions and ownership.

### 9.2 Change file permissions

```bash
chmod 755 filename
```

**Explanation:** Gives the owner read, write, execute permissions and gives group and others read and execute permissions.

### 9.3 Change file ownership

```bash
sudo chown username:groupname filename
```

**Explanation:** Changes the owner and group of a file.

### 9.4 Check current groups

```bash
groups
```

**Explanation:** Displays groups associated with the current user.

### 9.5 Check a specific user's groups

```bash
groups username
```

**Explanation:** Displays group membership of a particular user.

**Interview Answer:**

I use chmod to modify file permissions and chown to change file ownership. I use ls -l to verify permissions.

---

# 10. PROCESS MANAGEMENT

### 10.1 Check all running processes

```bash
ps -ef
```

**Explanation:** Displays all running processes.

### 10.2 Search for a process

```bash
ps -ef | grep process_name
```

**Explanation:** Searches for a specific process.

### 10.3 Check process ID

```bash
pgrep process_name
```

**Explanation:** Displays the PID of a running process.

### 10.4 Stop a process

```bash
kill PID
```

**Explanation:** Sends the default termination signal (SIGTERM) to a process.

### 10.5 Forcefully terminate a process

```bash
kill -9 PID
```

**Explanation:** Sends SIGKILL to forcefully terminate a process. Use only when normal termination fails.

### 10.6 Check running processes interactively

```bash
top
```

**Explanation:** Displays real-time process information.

---

# 11. LINUX BOOT PROCESS AND SYSTEM INFORMATION

### 11.1 Check system uptime

```bash
uptime
```

**Explanation:** Displays how long the server has been running.

### 11.2 Check OS version

```bash
cat /etc/os-release
```

**Explanation:** Displays Linux distribution and version.

### 11.3 Check kernel version

```bash
uname -r
```

**Explanation:** Displays the currently running Linux kernel version.

### 11.4 Check complete system information

```bash
uname -a
```

**Explanation:** Displays kernel, hostname, architecture, and other system details.

### 11.5 Check boot time

```bash
who -b
```

**Explanation:** Displays the last system boot time.

### 11.6 Check current boot logs

```bash
sudo journalctl -b
```

**Explanation:** Displays logs related to the current boot process.

### 11.7 Check previous boot logs

```bash
sudo journalctl -b -1
```

**Explanation:** Displays logs from the previous boot, if retained.

### 11.8 Check default system target

```bash
systemctl get-default
```

**Explanation:** Displays the default systemd target, such as multi-user.target or graphical.target.

**Interview Answer:**

The Linux boot process starts with BIOS or UEFI, followed by GRUB, kernel initialization, initramfs, systemd, and finally the login prompt.

---

# 12. PACKAGE MANAGEMENT – ORACLE LINUX

### 12.1 Check installed packages

```bash
rpm -qa
```

**Explanation:** Lists all installed RPM packages.

### 12.2 Check a specific installed package

```bash
rpm -q package_name
```

**Explanation:** Checks whether a particular RPM package is installed.

### 12.3 Install a package

```bash
sudo dnf install package_name -y
```

**Explanation:** Installs a package using the DNF package manager.

### 12.4 Update installed packages

```bash
sudo dnf update -y
```

**Explanation:** Updates installed packages from configured repositories. Review change impact before production updates.

### 12.5 Check available updates

```bash
sudo dnf check-update
```

**Explanation:** Checks whether package updates are available.

### 12.6 Remove a package

```bash
sudo dnf remove package_name
```

**Explanation:** Removes a package. Check dependencies before removal.

---

# 13. FIREWALL MANAGEMENT

### 13.1 Check firewall status

```bash
sudo systemctl status firewalld
```

**Explanation:** Checks whether firewalld is running.

### 13.2 Check firewall rules

```bash
sudo firewall-cmd --list-all
```

**Explanation:** Displays active firewall configuration.

### 13.3 Check allowed ports

```bash
sudo firewall-cmd --list-ports
```

**Explanation:** Displays explicitly allowed firewall ports.

### 13.4 Check firewall zones

```bash
sudo firewall-cmd --get-active-zones
```

**Explanation:** Displays active firewall zones and their interfaces.

---

# 14. IPTABLES – LINUX FIREWALL MANAGEMENT

**What is iptables?**

iptables is a Linux command-line utility used to manage firewall rules. It controls incoming, outgoing, and forwarded network traffic.

### 14.1 Check all iptables rules

```bash
sudo iptables -L -n -v
```

**Explanation:** Displays firewall rules, packet counters, and traffic details.

### 14.2 Check iptables rules with line numbers

```bash
sudo iptables -L -n --line-numbers
```

**Explanation:** Displays firewall rules with line numbers. Useful when deleting a specific rule.

### 14.3 Check INPUT chain rules

```bash
sudo iptables -L INPUT -n -v
```

**Explanation:** Displays rules controlling incoming network traffic.

### 14.4 Check OUTPUT chain rules

```bash
sudo iptables -L OUTPUT -n -v
```

**Explanation:** Displays rules controlling outgoing network traffic.

### 14.5 Check FORWARD chain rules

```bash
sudo iptables -L FORWARD -n -v
```

**Explanation:** Displays rules controlling forwarded network traffic.

### 14.6 Allow SSH traffic on port 22

```bash
sudo iptables -A INPUT -p tcp --dport 22 -j ACCEPT
```

**Explanation:** Adds a rule to allow incoming TCP traffic on SSH port 22.

### 14.7 Allow HTTP traffic on port 80

```bash
sudo iptables -A INPUT -p tcp --dport 80 -j ACCEPT
```

**Explanation:** Allows incoming HTTP traffic on port 80.

### 14.8 Allow HTTPS traffic on port 443

```bash
sudo iptables -A INPUT -p tcp --dport 443 -j ACCEPT
```

**Explanation:** Allows incoming HTTPS traffic on port 443.

### 14.9 Delete a specific firewall rule

```bash
sudo iptables -D INPUT 1
```

**Explanation:** Deletes rule number 1 from the INPUT chain. Verify the rule number before executing.

### 14.10 Save iptables rules

```bash
sudo iptables-save
```

**Explanation:** Displays the current iptables rules in a restorable format. Persistent saving depends on the installed firewall management service.

**Important:** Oracle Linux may use firewalld and nftables depending on configuration. Check the active firewall manager before changing rules. Avoid applying firewall changes remotely without a tested rollback plan, especially for SSH port 22.

**Interview Answer:**

I use iptables to manage Linux firewall rules. I can check existing rules, allow or restrict specific ports, and troubleshoot incoming and outgoing traffic. In OCI, I also verify NSGs and Security Lists because Linux firewall rules and OCI network security rules work at different layers.

---

# 15. TIME AND SCHEDULER MANAGEMENT

### 15.1 Check system date and time

```bash
date
```

**Explanation:** Displays the current system date and time.

### 15.2 Check timezone

```bash
timedatectl
```

**Explanation:** Displays timezone, clock synchronization, and NTP status.

### 15.3 Check scheduled cron jobs

```bash
crontab -l
```

**Explanation:** Displays scheduled cron jobs for the current user.

### 15.4 Check root cron jobs

```bash
sudo crontab -l
```

**Explanation:** Displays scheduled cron jobs configured for root.

---

# 16. OCI CLOUD ADMINISTRATOR – PRACTICAL TROUBLESHOOTING

### Scenario 1: VM is not reachable through SSH

Commands:

```bash
ping -c 4 SERVER_IP
```

```bash
nc -zv SERVER_IP 22
```

```bash
sudo systemctl status sshd
```

```bash
sudo ss -tlnp | grep ':22'
```

**Explanation:**

I check network reachability, port 22 connectivity, SSH service status, and whether the SSH service is listening.

Also verify OCI Security Lists, NSGs, route tables, Internet Gateway or DRG routes, and network ACL/firewall settings where applicable.

### Scenario 2: Server disk utilization is high

```bash
df -h
```

```bash
sudo du -ah /var | sort -rh | head -10
```

**Explanation:**

I check filesystem utilization and identify large files and directories before deciding on cleanup.

### Scenario 3: Server CPU utilization is high

```bash
top
```

```bash
ps aux --sort=-%cpu | head
```

**Explanation:**

I identify processes consuming high CPU and investigate the root cause.

### Scenario 4: Server memory utilization is high

```bash
free -h
```

```bash
ps aux --sort=-%mem | head
```

**Explanation:**

I check available memory and identify processes consuming maximum memory.

### Scenario 5: Application service is down

```bash
sudo systemctl status service_name
```

```bash
sudo journalctl -u service_name -n 100
```

**Explanation:**

I check service status and review recent service logs to identify the failure.

### Scenario 6: Check server network configuration

```bash
ip addr
```

```bash
ip route
```

```bash
cat /etc/resolv.conf
```

**Explanation:**

I verify IP configuration, routing table, and DNS resolver configuration.

### Scenario 7: Check server reboot history

```bash
last reboot
```

**Explanation:**

I check previous reboot records and correlate them with system logs.

### Scenario 8: Check whether the server is under resource pressure

```bash
uptime
```

```bash
free -h
```

```bash
df -h
```

```bash
top
```

**Explanation:**

I check system load, memory, disk, and CPU utilization to identify resource-related issues.

### Scenario 9: Network connectivity is failing between two servers

```bash
ping -c 4 DESTINATION_IP
```

```bash
traceroute DESTINATION_IP
```

```bash
ip route
```

```bash
nc -zv DESTINATION_IP PORT
```

**Explanation:**

I verify basic connectivity, inspect the network path, check routing, and test the destination port. I also verify OCI DRG route tables, VCN route tables, NSGs, and Security Lists.

---

# 17. MOST IMPORTANT COMMANDS – QUICK REVISION

**1. Check all users**

```bash
cat /etc/passwd
```

**2. Check usernames only**

```bash
cut -d: -f1 /etc/passwd
```

**3. Check current user**

```bash
whoami
```

**4. Check logged-in users**

```bash
who
```

**5. Check user activity**

```bash
w
```

**6. Check login history**

```bash
last
```

**7. Check failed logins**

```bash
sudo lastb
```

**8. Check active SSH connections**

```bash
sudo ss -tnp state established '( sport = :22 )'
```

**9. Check SSH service**

```bash
sudo systemctl status sshd
```

**10. Check CPU and memory**

```bash
top
```

**11. Check RAM**

```bash
free -h
```

**12. Check disk utilization**

```bash
df -h
```

**13. Check directory size**

```bash
du -sh /directory_name
```

**14. Check attached disks**

```bash
lsblk
```

**15. Check IP address**

```bash
ip addr
```

**16. Check routing table**

```bash
ip route
```

**17. Check listening ports**

```bash
sudo ss -tulnp
```

**18. Check connectivity**

```bash
ping -c 4 IP
```

**19. Check DNS**

```bash
nslookup domain
```

**20. Check running processes**

```bash
ps -ef
```

**21. Check processes consuming maximum CPU**

```bash
ps aux --sort=-%cpu | head
```

**22. Check service status**

```bash
systemctl status service_name
```

**23. Check failed services**

```bash
systemctl --failed
```

**24. Check system logs**

```bash
sudo journalctl -xe
```

**25. Check OS version**

```bash
cat /etc/os-release
```

**26. Check kernel version**

```bash
uname -r
```

**27. Check boot time**

```bash
who -b
```

**28. Check firewall status**

```bash
sudo systemctl status firewalld
```

**29. Check iptables rules**

```bash
sudo iptables -L -n -v
```

**30. Check network path**

```bash
traceroute DESTINATION_IP
```

**31. Alternative network path check**

```bash
tracepath DESTINATION_IP
```

**32. Check cron jobs**

```bash
crontab -l
```

---

# 18. IMPORTANT INTERVIEW TIPS

1. Always explain what the command does before giving the output.
2. For OCI VM troubleshooting, check both Linux OS configuration and OCI networking configuration.
3. Never terminate a production process without understanding its impact.
4. Never delete logs or files without checking their purpose and retention requirements.
5. Before restarting a production service, check the impact and take appropriate approval.
6. For SSH issues, check NSG, Security Lists, route tables, firewall, and SSH service.
7. For disk issues, check both disk space (`df -h`) and inode usage (`df -i`).
8. For network issues, use ping, traceroute, tracepath, ip route, and nc.
9. For firewall troubleshooting, check both Linux iptables/firewalld and OCI NSG/Security Lists.
10. Before modifying firewall rules, verify existing rules and ensure remote SSH access is not accidentally blocked.

**My Interview Introduction:**

"As an OCI Cloud Administrator, I regularly monitor Linux servers for CPU, memory, disk utilization, network connectivity, SSH access, running services, and system logs. I use Linux commands such as top, free, df, lsblk, ip, ss, systemctl, journalctl, and ps for daily monitoring and troubleshooting. I also validate OCI-level networking components such as VCN, NSG, Security Lists, route tables, DRG, and gateways when troubleshooting connectivity issues."

---

**End of Linux Commands Cheat Sheet**