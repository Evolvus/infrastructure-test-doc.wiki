# MongoDB Installation Steps for Production Environment on Redhat Linux 


### Prerequisite:
MongoDB <a href="https://docs.mongodb.org/manual/release-notes/3.0-compatibility/#compatibility-platform-support"> no longer supports</a> 32-bit x86 platforms.

Before installation we need to make changes in OS level.

### Step 1. Transparent Huge Pages
### Step 2. Linux Ulimit
### Step 3. Virtual Memory
### Step 4. Swappiness
### Step 5. Network Stack
### Step 6. Security Enhanced Linux

## 1. Transparent Huge Pages:
Disable THP by saving the following file to /etc/init.d/disable-transparent-hugepages.
Transparent Huge Pages (THP) is a Linux memory management system that reduces the overhead of Translation Lookaside Buffer (TLB) lookups on machines with large amounts of memory by using larger memory pages.
```console
#vim  /etc/init.d/disable-transparent-hugepages
```
```console
#!/bin/bash
### BEGIN INIT INFO
# Provides:          disable-transparent-hugepages
# Required-Start:    $local_fs
# Required-Stop:
# X-Start-Before:    mongod mongodb-mms-automation-agent
# Default-Start:     2 3 4 5
# Default-Stop:      0 1 6
# Short-Description: Disable Linux transparent huge pages
# Description:       Disable Linux transparent huge pages, to improve
#                    database performance.
### END INIT INFO
```
```shell
case $1 in
  start)
    if [ -d /sys/kernel/mm/transparent_hugepage ]; then
      thp_path=/sys/kernel/mm/transparent_hugepage
    elif [ -d /sys/kernel/mm/redhat_transparent_hugepage ]; then
      thp_path=/sys/kernel/mm/redhat_transparent_hugepage
    else
      return 0
    fi
  
    echo 'never' > ${thp_path}/enabled
    echo 'never' > ${thp_path}/defrag
  
    re='^[0-1]+$'
    if [[ $(cat ${thp_path}/khugepaged/defrag) =~ $re ]]
    then
      # RHEL 7
      echo 0  > ${thp_path}/khugepaged/defrag
    else
      # RHEL 6
      echo 'no' > ${thp_path}/khugepaged/defrag
    fi
  
    unset re
    unset thp_path
    ;;
esac
```
Copy and paste it in the above path “**/etc/init.d/disable-transparent-hugepages**”.

```console
#chmod 755 /etc/init.d/disable-transparent-hugepages
#update-rc.d disable-transparent-hugepages defaults
```
**Note**: Repeat on each node with above steps and reboot to enable the changes.

## 2. Linux Ulimit:
The value of ulimit is one of the mechanisms used by Unix OSs such as Linux to prevent a single user from using too many system resources, such as files, threads, network connections, etc.
```console
#vim /etc/security/limits.conf
```
![Picture1](https://storage.googleapis.com/slt12/Picture1.png)
**Note:** This change only applies to new shells, meaning you must restart mongodb.

Recommended values for MongoDB:
* -f (file size): unlimited
* -t (cpu time): unlimited
* -v (virtual memory): unlimited [1]
* -l (locked-in-memory size): unlimited
* -n (open files): 64000
* -m (memory size): unlimited [1] [2]
* -u (processes/threads): 64000

## 3. Virtual Memory:
  Make the changes in sysctl configuration file for Virtual memory.
```console
#vim /etc/sysctl.conf

vm.dirty_ratio=15
vm.dirty_background_ratio=5
```

## 4. Swapping Memory:
   Below configuration file with valid parameter values.
```console
#vim /etc/sysctl.conf

vm.swappiness=1
```
**Note:** you must run the command “/sbin/sysctl -p” as root/sudo (or reboot) to apply the changes.

## 5. Network Stack:
Please make sure do  the network changes in the below configuration file.
```console
#vim /etc/sysctl.conf
```
* net.core.somaxconn=4096
* net.ipv4.tcp_fin_timeout=30
* net.ipv4.tcp_keepalive_intvl=30
* net.ipv4.tcp_keepalive_time=120
* net.ipv4.tcp_max_syn_backlog=4096

After making the changes please save it and run the command from root user:
```sh
# /sbin/sysctl -p
```
## 6.Security Enhanced Linux:
```console
#vim /etc/sysconfig/selinux
```
SELINUX=disabled