# 🔹 Top 20 Linux Scenario-Based Interview Questions (Fresher Level)
# Basic & Essential

## You are logged in as a normal user. How do you check which user you are logged in as, and how can you switch to another user (e.g., root)?
- ubuntu@ip-172-31-38-187:~/sohel$ whoami
- ubuntu
- ubuntu@ip-172-31-38-187:~/sohel$ sudo -i
- root@ip-172-31-38-187:~#

## A file named data.txt exists in your directory. How do you:
## View its contents,
ubuntu@ip-172-31-38-187:~$ cat data.txt
- This is line 1
- This is line 2
- This is line 3
- This is line 4
- This is line 5
- This is line 6
- This is line 7
- This is line 8
- This is line 9
- This is line 10
- This is line 11
- This is line 12
- This is line 13
- This is line 14
- This is line 15
- This is line 16
- This is line 17
- This is line 18
- This is line 19
- This is line 20
- This is line 21
- This is line 22
- This is line 23
- This is line 24
- This is line 25
- This is line 26
- This is line 27
- This is line 28
- This is line 29
- This is line 30

## Show the first 10 lines,
ubuntu@ip-172-31-38-187:~$ head -10 data.txt
- This is line 1
- This is line 2
- This is line 3
- This is line 4
- This is line 5
- This is line 6
- This is line 7
- This is line 8
- This is line 9
- This is line 10

## Show the last 10 lines?
ubuntu@ip-172-31-38-187:~$ tail -10 data.txt
- This is line 21
- This is line 22
- This is line 23
- This is line 24
- This is line 25
- This is line 26
- This is line 27
- This is line 28
- This is line 29
- This is line 30

## How can you find the absolute path of the current working directory?
ubuntu@ip-172-31-38-187:~$ pwd
- /home/ubuntu

## How do you check the disk space usage of your system and a particular directory?
- To find the space of of system

ubuntu@ip-172-31-38-187:~/sohel$ df -h
- Filesystem      Size  Used Avail Use% Mounted on
- /dev/root        20G  2.0G   18G  11% /
- tmpfs           2.0G     0  2.0G   0% /dev/shm
- tmpfs           783M  860K  782M   1% /run
- tmpfs           5.0M     0  5.0M   0% /run/lock
- /dev/xvda15     105M  6.1M   99M   6% /boot/efi
- tmpfs           392M  4.0K  392M   1% /run/user/1000

- To find the space of a particular directory
ubuntu@ip-172-31-38-187:~/sohel$ du -sh .
- 8.0K    .

## How do you check running processes and filter for a specific one (e.g., nginx)?
- To check all the running processes 
ubuntu@ip-172-31-38-187:/home$ ps -ef
- UID          PID    PPID  C STIME TTY          TIME CMD
- root           1       0  0 04:28 ?        00:00:01 /sbin/init
- root           2       0  0 04:28 ?        00:00:00 [kthreadd]
- root           3       2  0 04:28 ?        00:00:00 [pool_workqueue_release]
- root           4       2  0 04:28 ?        00:00:00 [kworker/R-rcu_g]
- root           5       2  0 04:28 ?        00:00:00 [kworker/R-rcu_p]
- root           6       2  0 04:28 ?        00:00:00 [kworker/R-slub_]
- root           7       2  0 04:28 ?        00:00:00 [kworker/R-netns]
- root          10       2  0 04:28 ?        00:00:00 [kworker/0:0H-events_highpri]
- root          11       2  0 04:28 ?        00:00:00 [kworker/u30:0-events_power_efficient]
- root          12       2  0 04:28 ?        00:00:00 [kworker/R-mm_pe]
- root          13       2  0 04:28 ?        00:00:00 [rcu_tasks_rude_kthread]
- root          14       2  0 04:28 ?        00:00:00 [rcu_tasks_trace_kthread]
- root          15       2  0 04:28 ?        00:00:00 [ksoftirqd/0]
- root          16       2  0 04:28 ?        00:00:00 [rcu_sched]
- root          17       2  0 04:28 ?        00:00:00 [migration/0]
- root          18       2  0 04:28 ?        00:00:00 [idle_inject/0]
- root          19       2  0 04:28 ?        00:00:00 [cpuhp/0]
- root          20       2  0 04:28 ?        00:00:00 [cpuhp/1]
- root          21       2  0 04:28 ?        00:00:00 [idle_inject/1]
- root          22       2  0 04:28 ?        00:00:00 [migration/1]
- root          23       2  0 04:28 ?        00:00:00 [ksoftirqd/1]
- root          24       2  0 04:28 ?        00:00:00 [kworker/1:0-cgroup_destroy]
- root          25       2  0 04:28 ?        00:00:00 [kworker/1:0H-kblockd]

- To check a specific process
ubuntu@ip-172-31-38-187:~$ ps -ef | grep nginx
- ubuntu      1836    1370  0 04:56 pts/0    00:00:00 grep --color=auto nginx
-----------------------------------------------------------------------------------------------------------------------------------


# Files & Directories

## A directory contains 1,000+ files. How do you quickly count the number of files inside it?
- To check count of files in a dir:
- ubuntu@ip-172-31-38-187:~/sohel$ ls | wc -l
- 1000

- To check count of files in a dir along with hidden dirs:
- ubuntu@ip-172-31-38-187:~/sohel$ ls -al | wc -l
- 1003

## You created a file but another user cannot read it. How do you check and fix permissions?
- "If another user cannot read a file I created, I would first check the file's permissions using ls -l <filename>. Then, depending on the issue, I would fix it by using chmod to adjust the permission bits, or chown/chgrp if I need to change the ownership or group access. For example, to allow read access to others, I could use chmod o+r <filename>."

## How do you search for the word "error" in all .log files under /var/log directory?
- By using command "grep -i "error" /var/log/*.log"

## How do you find the 5 largest files under /home?
- For files: find /home -type f -exec du -h {} + | sort -rh | head -n 5
- For dir: du -h --max-depth=1 /home | sort -rh | head -n 5


## A file is very large. How can you monitor it live as new lines are added (like logs)?
- tail -f filename
- tail -n 20 -f filename

-----------------------------------------------------------------------------------------------------------------------------------


## Users, Permissions, Processes

## How do you find which user started a particular process?
- Use top commad to check task manager and then use U to search and find a particular user

## If a process is stuck, how do you terminate it? (Explain both soft kill and force kill).
- I will user ps aux/htop to list the process with id and
- I will use kill <pid> to kil normally 
- kill -9 <pid> to kill forcefully

## A script needs to run every day at 5 AM. How would you schedule it?
- I wil use crontab in this situation 
- The syntax would be 
- crontab -e then insert the path of script along with this * 5 * * * 
- Also ensure that the script have required sccess

## How do you check which users are currently logged in and what they are doing?
- I will use w command or who

## What is the difference between soft link and hard link? Show how you create both.
- A soft link is a shortcut that points to the path of another file or directory.
- A hard link is an additional name that points directly to the same inode as the original file.

-----------------------------------------------------------------------------------------------------------------------------------


## Networking & System:

## How do you check your system’s IP address and open network connections?
- By using command `ip addr show` we can get the ip and by using ss -tunlp we can find open network connections

## How do you check if a remote server (say 8.8.8.8) is reachable?
- We will use ping command `ping 8.8.8.8` if there is no packet loss we can say its reachable or we can use traceroute  <ip>

## A web service on port 8080 is not accessible. How would you troubleshoot step by step?
First check thet service is actively running or not for example let say we are running nginx so i will use this command `sudo systemctl status nginx` and if the service is running sucessfully, I will check port 8080 is open or not if not i will allow port 8080 as its default port of nginx and i will use this command `sudo netstat -tuln | grep 8080` and check is any process is running or not

## How do you check system uptime and load average? Explain what load average means.
- I will use command `uptime` and Load average represents the average number of processes that are:
Running on the CPU
Waiting to run (in the queue)


## How do you find which ports are listening on your server?
- ss -l by using this command
- These command `ss -ltu` also can be used or this `sudo ss -ltnp`
