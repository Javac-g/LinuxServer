# Linux Server Engineering — Project & Training Log

> Canonical cumulative log for the Linux Server Engineering learning track.
>
> Repository: https://github.com/Javac-g/LinuxServer
>
> Started: 2026-11-29
>
> Primary lab target: Ubuntu 24.04 LTS on DigitalOcean
>
> Rule: this file is cumulative. Do not replace history with a short summary. New decisions, completed work, incidents, discoveries, and TODO changes should be appended or reconciled into the relevant sections.

---

## 1. Mission

Build practical, production-oriented Linux server administration skill from first principles through a real cloud lab.

The goal is not to memorize shell commands. The goal is to become capable of provisioning, securing, operating, observing, diagnosing, repairing, backing up, restoring, and deploying applications on Linux servers with confidence.

The learning track should connect directly to backend engineering and DevOps work, especially:

- Java 21
- Spring Boot
- PostgreSQL
- Nginx
- Docker
- Git/GitHub
- CI/CD
- Prometheus
- Grafana
- AWS/cloud concepts
- Kubernetes
- production security

The end state is the ability to operate production-like infrastructure rather than merely follow tutorials.

---

## 2. Core Learning Model

Each module is considered complete only when all five parts are done:

1. **Theory** — understand the mechanism and terminology.
2. **Hands-on task** — perform the operation manually.
3. **Server implementation** — apply it on the real DigitalOcean lab.
4. **Troubleshooting test** — diagnose a deliberately introduced fault.
5. **Review** — explain what happened, why, and how to verify it.

Learning loop:

```text
Understand
   ↓
Implement
   ↓
Inspect
   ↓
Break
   ↓
Diagnose
   ↓
Repair
   ↓
Document
```

No topic should be marked complete merely because a tutorial was read or a command was copied successfully.

---

## 3. Lab Philosophy

The training server is a disposable learning environment and must remain separate from Pines Digital production infrastructure.

### Initial lab

Recommended starting configuration:

```text
Provider:     DigitalOcean
OS:           Ubuntu 24.04 LTS
Role:         Linux laboratory
CPU:          2 vCPU
RAM:          2–4 GB
Administration: SSH
```

### Do not install initially

- cPanel
- Plesk
- Webmin
- other server-control panels
- Docker as the first abstraction layer

The early stages should expose the actual Linux primitives:

```text
process
user
group
filesystem
permissions
socket
port
systemd
log
network interface
route
firewall
service
```

Docker is introduced only after these concepts are understood directly on the host.

---

## 4. Operating Rules

### Safety

- Never perform destructive experiments on Pines Digital production.
- Keep at least one active SSH session open when testing SSH configuration changes.
- Validate configuration before reload where supported.
- Use DigitalOcean console/recovery access as a fallback when deliberately testing failures.
- Take snapshots before high-risk storage, boot, firewall, or recovery exercises when appropriate.
- Do not expose PostgreSQL publicly unless an exercise explicitly requires a controlled test.
- Never use `chmod 777` as a generic fix.
- Avoid routinely running application services as root.
- Prefer least privilege.

### Documentation

For every significant exercise, record:

- objective
- commands used
- relevant file paths
- expected result
- actual result
- verification command
- failure mode, if any
- root cause
- repair
- lesson learned

### Progress statuses

Use:

- **To verify**
- **Implemented**
- **Implementing next**
- **TODO**

---

## 5. Canonical Repository Structure

Planned structure:

```text
LinuxServer/
├── README.md
├── LINUX_SERVER_PROJECT_LOG.md
├── docs/
│   ├── theory/
│   ├── labs/
│   ├── incidents/
│   ├── commands/
│   └── architecture/
├── scripts/
├── systemd/
├── nginx/
├── monitoring/
├── docker/
├── postgres/
└── backups/
```

The project log remains the source of truth for cumulative progress and decisions.

---

# 6. Full Curriculum


## Level 0 — Absolute Linux Fundamentals (Mandatory Prerequisite)

This level assumes **zero prior Linux knowledge**. The learner has long-term Windows experience but should not be expected to know Linux terminal conventions, shell syntax, filesystem layout, editors, command options, pipes, redirection, or basic text-processing tools.

Do not proceed to Level 1 until the learner can independently perform the core tasks below.

### Windows-to-Linux orientation

Understand the conceptual differences and common mappings:

```text
Windows                         Linux
-------------------------------------------------
C:\Users\Name\...              /home/name/...
dir                             ls
cls                             clear
copy                            cp
move                            mv
del                             rm
type file.txt                   cat file.txt
Notepad                         nano
Task Manager                    ps / top / htop
Services                        systemctl
Event Viewer                    journalctl
ipconfig                        ip addr
netstat                         ss
Administrator                   root / sudo
```

Important differences:

- Linux paths use `/`, not `\`.
- Linux filenames are normally case-sensitive.
- `file.txt`, `File.txt`, and `FILE.txt` can be different files.
- There are no Windows-style drive letters in normal Linux filesystem navigation.
- The root of the filesystem is `/`.
- A user's home directory is commonly represented by `~`.

### Terminal and shell basics

Understand:

- terminal vs shell
- prompt
- command
- option
- argument
- exit status
- command history
- tab completion
- keyboard interruption with `Ctrl+C`
- difference between ordinary user and root
- what `sudo` does at a basic level

General command form:

```text
command [options] [arguments]
```

Example:

```bash
ls -lah /var/log
```

Breakdown:

```text
ls          command
-l          long listing
-a          include hidden entries
-h          human-readable sizes
/var/log    path argument
```

### Mandatory basic commands

Learn and use, not merely recognize:

```bash
pwd
ls
cd
clear
mkdir
rmdir
touch
cp
mv
rm
cat
less
nano
head
tail
grep
cut
find
file
stat
echo
printf
whoami
id
history
man
which
whereis
type
```

### Nano basics

The learner must be able to open, edit, save, search, and exit a file using Nano.

Required shortcuts:

```text
Ctrl+O   write/save
Enter    confirm filename
Ctrl+X   exit
Ctrl+W   search
Ctrl+K   cut line
Ctrl+U   paste line
Alt+U    undo
```

Understand Nano notation:

```text
^O = Ctrl+O
^X = Ctrl+X
```

### Paths and navigation

Understand and practice:

```text
/      filesystem root
~      current user's home
.      current directory
..     parent directory
-      previous directory in common cd usage
```

Required exercises:

- navigate using absolute paths
- navigate using relative paths
- move to parent directory
- return to home directory
- identify current directory with `pwd`
- inspect hidden files with `ls -a`

### Files and directories

Required tasks:

- create directories with `mkdir`
- create empty files with `touch`
- copy files and directories
- move files
- rename files using `mv`
- delete files
- delete directories safely
- inspect file type
- inspect file metadata

Safety rule:

Do not use destructive recursive commands such as `rm -rf` until their behavior is understood.

### Reading and editing text

Practice:

```bash
cat
less
head
tail
nano
```

The learner must understand when to use each rather than treating them as interchangeable.

### Search and simple text processing

Practice:

```bash
grep
cut
find
```

Example to understand rather than memorize:

```bash
cut -d: -f1 /etc/passwd
```

Breakdown:

```text
cut          extract fields/sections
-d:          use : as delimiter
-f1          select first field
/etc/passwd  input file
```

### Shell symbols

Understand these before more advanced lessons:

```text
.
..
~
/
*
?
|
>
>>
<
&
&&
;
$
```

Topics:

- globbing with `*` and `?`
- pipe `|`
- stdout redirection with `>`
- append with `>>`
- stdin redirection with `<`
- basic command chaining with `&&`
- background execution with `&`
- variable expansion with `# Linux Server Engineering — Project & Training Log

> Canonical cumulative log for the Linux Server Engineering learning track.
>
> Repository: https://github.com/Javac-g/LinuxServer
>
> Started: 2026-11-29
>
> Primary lab target: Ubuntu 24.04 LTS on DigitalOcean
>
> Rule: this file is cumulative. Do not replace history with a short summary. New decisions, completed work, incidents, discoveries, and TODO changes should be appended or reconciled into the relevant sections.

---

## 1. Mission

Build practical, production-oriented Linux server administration skill from first principles through a real cloud lab.

The goal is not to memorize shell commands. The goal is to become capable of provisioning, securing, operating, observing, diagnosing, repairing, backing up, restoring, and deploying applications on Linux servers with confidence.

The learning track should connect directly to backend engineering and DevOps work, especially:

- Java 21
- Spring Boot
- PostgreSQL
- Nginx
- Docker
- Git/GitHub
- CI/CD
- Prometheus
- Grafana
- AWS/cloud concepts
- Kubernetes
- production security

The end state is the ability to operate production-like infrastructure rather than merely follow tutorials.

---

## 2. Core Learning Model

Each module is considered complete only when all five parts are done:

1. **Theory** — understand the mechanism and terminology.
2. **Hands-on task** — perform the operation manually.
3. **Server implementation** — apply it on the real DigitalOcean lab.
4. **Troubleshooting test** — diagnose a deliberately introduced fault.
5. **Review** — explain what happened, why, and how to verify it.

Learning loop:

```text
Understand
   ↓
Implement
   ↓
Inspect
   ↓
Break
   ↓
Diagnose
   ↓
Repair
   ↓
Document
```

No topic should be marked complete merely because a tutorial was read or a command was copied successfully.

---

## 3. Lab Philosophy

The training server is a disposable learning environment and must remain separate from Pines Digital production infrastructure.

### Initial lab

Recommended starting configuration:

```text
Provider:     DigitalOcean
OS:           Ubuntu 24.04 LTS
Role:         Linux laboratory
CPU:          2 vCPU
RAM:          2–4 GB
Administration: SSH
```

### Do not install initially

- cPanel
- Plesk
- Webmin
- other server-control panels
- Docker as the first abstraction layer

The early stages should expose the actual Linux primitives:

```text
process
user
group
filesystem
permissions
socket
port
systemd
log
network interface
route
firewall
service
```

Docker is introduced only after these concepts are understood directly on the host.

---

## 4. Operating Rules

### Safety

- Never perform destructive experiments on Pines Digital production.
- Keep at least one active SSH session open when testing SSH configuration changes.
- Validate configuration before reload where supported.
- Use DigitalOcean console/recovery access as a fallback when deliberately testing failures.
- Take snapshots before high-risk storage, boot, firewall, or recovery exercises when appropriate.
- Do not expose PostgreSQL publicly unless an exercise explicitly requires a controlled test.
- Never use `chmod 777` as a generic fix.
- Avoid routinely running application services as root.
- Prefer least privilege.

### Documentation

For every significant exercise, record:

- objective
- commands used
- relevant file paths
- expected result
- actual result
- verification command
- failure mode, if any
- root cause
- repair
- lesson learned

### Progress statuses

Use:

- **To verify**
- **Implemented**
- **Implementing next**
- **TODO**

---

## 5. Canonical Repository Structure

Planned structure:

```text
LinuxServer/
├── README.md
├── LINUX_SERVER_PROJECT_LOG.md
├── docs/
│   ├── theory/
│   ├── labs/
│   ├── incidents/
│   ├── commands/
│   └── architecture/
├── scripts/
├── systemd/
├── nginx/
├── monitoring/
├── docker/
├── postgres/
└── backups/
```

The project log remains the source of truth for cumulative progress and decisions.

---



### Help and self-sufficiency

The learner must become comfortable using:

```bash
man <command>
<command> --help
type <command>
which <command>
```

The goal is not memorizing every flag. The goal is knowing how to discover syntax independently.

### Required practice workspace

Create and use:

```text
~/linux-training/
├── documents/
├── logs/
└── test/
```

Use this workspace to practice:

- navigation
- file creation
- copying
- moving
- renaming
- deletion
- editing
- searching
- filtering text
- redirection
- piping

### Completion criteria

Level 0 is complete only when the learner can, without being given every command:

1. Navigate to a requested directory.
2. Create a directory tree.
3. Create and edit a text file in Nano.
4. Save and exit Nano correctly.
5. Copy, rename, move, and delete files.
6. Read a file using both `cat` and `less`.
7. Display the first or last lines of a file.
8. Search for text with `grep`.
9. Extract a simple field with `cut`.
10. Find a file with `find`.
11. Use `man` or `--help` to discover a command option.
12. Explain what `|`, `>`, and `>>` do.
13. Explain the difference between an absolute and relative path.
14. Explain `/`, `~`, `.`, and `..`.
15. Recognize a dangerous destructive command and stop before executing it blindly.

### Learning rule

Do not accelerate past this level merely because a later server task is more interesting.

The learner must first become comfortable enough with the terminal that later lessons in permissions, systemd, networking, Nginx, PostgreSQL, Docker, and troubleshooting are understandable rather than copied mechanically.

---

## Level 1 — CLI and Filesystem Fundamentals

### Theory

Understand:

- shell vs terminal
- current working directory
- absolute vs relative paths
- filesystem hierarchy
- files vs directories
- hidden files
- symbolic links vs hard links
- file metadata
- globbing
- standard input/output/error
- pipes
- redirection

Core filesystem areas:

```text
/
├── /etc
├── /var
├── /usr
├── /home
├── /tmp
├── /proc
├── /sys
├── /dev
├── /run
├── /opt
└── /srv
```

### Commands

```bash
pwd
ls
cd
cp
mv
rm
mkdir
rmdir
touch
cat
less
head
tail
file
stat
find
locate
which
whereis
readlink
ln
tree
du
df
```

### Required exercises

- Navigate the server without a GUI.
- Create a controlled directory tree under `/opt/linux-lab`.
- Create, copy, move, rename, and remove files.
- Create symbolic and hard links and inspect their behavior.
- Find files by name, owner, type, modification time, and size.
- Find all `.log` files larger than a chosen threshold and modified within a chosen period.
- Compare `du` and `df` and understand why results may differ.

### Completion test

Explain what each major root directory is for without relying on a memorized list alone.

---

## Level 2 — Users, Groups, Permissions, ACLs

### Theory

Understand:

- UID
- GID
- root
- sudo
- primary and supplementary groups
- ownership
- rwx permissions
- numeric and symbolic modes
- umask
- setuid
- setgid
- sticky bit
- ACLs
- least privilege

### Commands

```bash
id
who
w
whoami
getent
useradd
adduser
usermod
userdel
groupadd
groupdel
passwd
sudo
su
chmod
chown
chgrp
umask
getfacl
setfacl
```

### Required lab

Create:

```text
group: developers
users:
  alice
  bob
  deploy

directory:
/opt/pines-lab
```

Requirements:

- developers can read shared project content
- deploy can write deployment artifacts
- unrelated users cannot access sensitive content
- new files inherit the intended group behavior
- routine work does not require root

### Troubleshooting

Create an intentional permission-denied condition and diagnose it using ownership, groups, mode bits, and ACLs.

---

## Level 3 — Processes, Signals, Jobs, Priorities

### Theory

Understand:

- process
- PID
- PPID
- process tree
- foreground/background
- signals
- process states
- threads
- nice value
- zombie
- orphan
- daemon

### Commands

```bash
ps
pstree
pgrep
pkill
kill
killall
top
htop
nice
renice
jobs
fg
bg
nohup
```

### Required exercises

- Start foreground and background processes.
- Identify parent/child relationships.
- Stop processes gracefully and forcefully.
- Change scheduling priority.
- Generate controlled CPU pressure.
- Generate controlled memory pressure.
- Identify a sleeping process.
- Create or inspect a zombie process in a safe lab.

### Completion test

Given only process data, explain what is consuming resources and what action is safe.

---

## Level 4 — systemd and Service Management

This is a major module.

### Theory

Understand:

- PID 1
- unit files
- service units
- targets
- dependencies
- ordering
- enable vs start
- restart policies
- environment variables
- service users
- journald

### Commands

```bash
systemctl
journalctl
systemd-analyze
```

### Required lab

Deploy a Java/Spring Boot demo JAR as a systemd service.

Create a unit such as:

```text
/etc/systemd/system/pines-demo.service
```

Study and configure:

```ini
[Unit]
Description=
After=
Wants=

[Service]
User=
Group=
WorkingDirectory=
ExecStart=
Environment=
Restart=
RestartSec=

[Install]
WantedBy=
```

### Troubleshooting exercises

- invalid executable path
- missing working directory
- wrong service user
- port already in use
- missing environment variable
- repeated restart loop

### Verification

Use both:

```bash
systemctl status pines-demo
journalctl -u pines-demo
```

---

## Level 5 — Storage, Filesystems, Mounts, Swap

### Theory

Understand:

- block device
- partition
- filesystem
- inode
- mount point
- UUID
- swap
- filesystem capacity
- LVM concepts
- persistent mounts

### Commands

```bash
lsblk
blkid
df
du
findmnt
mount
umount
fdisk
parted
mkfs
fsck
swapon
swapoff
free
```

### Files

Study:

```text
/etc/fstab
```

### Required labs

- Inspect the root disk.
- Add a DigitalOcean volume.
- Create a filesystem.
- Mount it manually.
- Configure persistent mounting.
- Verify after reboot.
- Configure and inspect swap.

### Failure exercise

Introduce an incorrect but recoverable mount configuration and diagnose boot/mount failure.

---

## Level 6 — Linux Networking

### Theory

Understand:

- network interface
- MAC address
- IPv4
- IPv6
- subnet
- CIDR
- default gateway
- route
- DNS
- neighbor/ARP concepts
- port
- socket
- TCP
- UDP
- loopback
- listening vs established connection
- bind address

### Commands

```bash
ip
ss
ping
traceroute
tracepath
dig
host
nslookup
curl
wget
nc
tcpdump
```

### Critical distinction

Understand the operational difference between:

```text
127.0.0.1:8080
```

and:

```text
0.0.0.0:8080
```

### Required exercises

- inspect interfaces and routes
- inspect DNS resolution
- inspect listening ports
- bind a service locally
- bind a service globally
- prove the difference
- capture a TCP connection with tcpdump
- diagnose DNS failure separately from network failure

---

## Level 7 — SSH

### Theory

Understand:

- SSH protocol purpose
- client/server model
- public/private key authentication
- `authorized_keys`
- `known_hosts`
- host fingerprints
- SSH agent
- client configuration
- server configuration
- SCP/SFTP
- tunneling
- local and remote port forwarding

### Commands

```bash
ssh
ssh-keygen
ssh-keyscan
ssh-add
scp
sftp
rsync
sshd -t
```

### Files

```text
~/.ssh/config
~/.ssh/authorized_keys
~/.ssh/known_hosts
/etc/ssh/sshd_config
/etc/ssh/sshd_config.d/
```

### Hardening goals

- SSH key authentication
- disable unnecessary password authentication
- disable routine root login
- restrict users where appropriate

### Failure exercise

Deliberately introduce an SSH configuration error while keeping a second working session and recovery console available.

Validate before reload:

```bash
sudo sshd -t
```

---

## Level 8 — Firewalls and Packet Filtering

### Theory

Understand the layers:

```text
DigitalOcean Cloud Firewall
        ↓
Linux firewall
        ↓
UFW
        ↓
nftables/netfilter
```

Understand:

- inbound/outbound rules
- source
- destination
- protocol
- port
- stateful firewalling
- default deny
- defense in depth

### Commands

```bash
ufw status
ufw status verbose
ufw allow
ufw deny
ufw delete
nft list ruleset
```

### Required lab

Allow only the minimum required public services.

Typical example:

- SSH
- HTTP
- HTTPS

Keep internal-only services inaccessible publicly.

### Troubleshooting

Diagnose whether a blocked connection is caused by:

- application bind address
- Linux firewall
- DigitalOcean firewall
- routing
- DNS
- service not running

---

## Level 9 — Nginx

### Theory

Understand:

- web server
- reverse proxy
- server block
- location matching
- upstream
- proxy headers
- static files
- access log
- error log
- timeout
- client limits

### Target architecture

```text
Internet
   ↓
Nginx :443
   ↓
127.0.0.1:8080
   ↓
Spring Boot
```

### Required labs

- install Nginx directly on Ubuntu
- serve static content
- create a server block
- configure reverse proxy
- proxy to Spring Boot
- inspect access/error logs
- test configuration before reload

### Commands

```bash
nginx -t
systemctl reload nginx
curl
```

### Failure incidents

- 404
- 403
- 502 Bad Gateway
- wrong upstream port
- service listening only on an unexpected interface

---

## Level 10 — TLS/HTTPS

### Theory

Understand:

- certificate
- private key
- CA
- certificate chain
- SAN
- SNI
- TLS handshake
- expiration
- trust
- HTTPS termination

### Tools

```bash
openssl
curl -v
```

### Required lab

- configure HTTPS
- use Let's Encrypt/Certbot
- inspect the issued certificate
- verify chain and expiration
- verify automated renewal behavior

### Important rule

Do not treat Certbot as a black box. Inspect what it changed and understand where certificates and keys live.

---

## Level 11 — Logs and Troubleshooting

This module is continuous throughout the entire project.

### Tools

```bash
journalctl
dmesg
tail
grep
awk
sed
less
cut
sort
uniq
wc
xargs
```

### Important locations

```text
/var/log/
/var/log/nginx/
systemd journal
application logs
PostgreSQL logs
```

### Required incidents

Diagnose:

- Nginx 502
- application crash loop
- PostgreSQL connection failure
- disk full
- permission denied
- DNS resolution failure
- connection refused
- connection timeout
- certificate problem
- service starts manually but fails under systemd

### Goal

Move from guessing to evidence-driven diagnosis.

---

## Level 12 — Resource Management and Performance

### Theory

Understand:

- CPU utilization
- load average
- RAM
- virtual memory
- swap
- page cache
- disk I/O
- I/O wait
- file descriptors
- process limits

### Commands

```bash
uptime
top
htop
free
vmstat
iostat
mpstat
pidstat
ulimit
lsof
```

### Required labs

- create controlled CPU load
- create memory pressure
- inspect swap behavior
- inspect disk I/O
- inspect open files
- identify port owner
- interpret load average relative to CPU count

---

## Level 13 — PostgreSQL Administration on Linux

This is infrastructure administration, not SQL-programming training.

### Theory

Understand:

- PostgreSQL service account
- cluster/data directory
- configuration files
- bind/listen behavior
- authentication
- database roles
- logs
- backups
- restores

### Files/concepts

Study:

- `postgresql.conf`
- `pg_hba.conf`
- data directory
- service configuration

### Commands

```bash
psql
pg_dump
pg_restore
createdb
dropdb
```

### Mandatory exercise

1. Create a test database.
2. Populate it.
3. Back it up.
4. Delete it.
5. Restore it.
6. Verify data integrity.

A backup is not considered proven until restore has been tested.

---

## Level 14 — Security Hardening

### Topics

- least privilege
- SSH hardening
- firewall policy
- automatic security updates
- Fail2ban
- service isolation
- secrets
- file permissions
- TLS
- attack surface reduction
- log/audit review
- patching strategy
- exposed ports
- dependency/update policy

### Anti-patterns to recognize immediately

```bash
chmod -R 777 /
```

```bash
sudo java -jar app.jar
```

```text
PostgreSQL :5432 open to the world
```

```text
root SSH password authentication enabled unnecessarily
```

### Required exercise

Perform a security review of the lab and justify every publicly reachable port.

---

## Level 15 — Bash Scripting

### Theory

Understand:

- variables
- quoting
- arrays
- exit codes
- conditions
- loops
- functions
- pipes
- redirection
- command substitution
- traps
- signals
- defensive scripting

### Recommended baseline

```bash
set -euo pipefail
```

Understand what each option does before using it.

### Scripts to build

- health check
- backup script
- deployment script
- log-cleanup/report script
- service verification script
- simple incident data collector

---

## Level 16 — Scheduling and Automation

### Learn both

- cron
- systemd timers

### Required exercises

- schedule a health check
- schedule a backup
- log execution results
- demonstrate failure visibility
- compare cron with systemd timers

### Completion goal

Explain when a systemd timer is preferable and when cron is sufficient.

---

## Level 17 — Docker

Docker is introduced only after host-level concepts are established.

### Theory

Understand:

- image
- container
- namespace
- cgroup
- container filesystem
- volume
- bind mount
- network
- port publishing
- environment variables
- health checks
- restart policy

### Required architecture

Recreate:

```text
Nginx
Spring Boot
PostgreSQL
Redis
```

using containers.

### Required comparison

Explain what Docker abstracts compared with the manually installed host-based stack.

---

## Level 18 — Monitoring and Observability

### Stack

```text
node_exporter
   ↓
Prometheus
   ↓
Grafana
```

### Monitor

- CPU
- RAM
- swap
- disk
- filesystem capacity
- network
- process/service health
- Spring Boot metrics
- PostgreSQL metrics

### Add

- alerts
- dashboards
- service-health checks
- basic capacity baselines

### Goal

Detect failures before a user reports them.

---

## Level 19 — Production Deployment

Build a production-like delivery flow:

```text
GitHub
   ↓
CI
   ↓
build/test
   ↓
artifact
   ↓
Linux server
   ↓
systemd or Docker
   ↓
Nginx
   ↓
Spring Boot
   ↓
PostgreSQL
```

### Required capabilities

- deployment
- health verification
- restart
- rollback
- database migration awareness
- backup before risky migration
- environment/secrets handling
- version identification

---

## Level 20 — Disaster Recovery and Incident Drills

This stage converts knowledge into operational competence.

### Incident 1 — 502

Given:

```text
502 Bad Gateway
```

Diagnose without being told the cause.

Possible domains:

- Nginx
- upstream service
- port
- bind address
- firewall
- process crash

### Incident 2 — SSH timeout

Given:

```text
ssh: connect to host <server> port 22: Connection timed out
```

Determine whether the cause is:

- cloud firewall
- UFW
- routing
- sshd down
- wrong IP
- network problem

### Incident 3 — No space left

Given:

```text
No space left on device
```

But obvious directory sizes do not explain usage.

Investigate possibilities such as:

- deleted but still-open files
- logs
- container layers
- inode exhaustion
- mount confusion

### Incident 4 — Works manually, fails under systemd

Given:

```bash
java -jar app.jar
```

works interactively but systemd fails.

Investigate:

- user
- permissions
- working directory
- environment variables
- PATH
- executable path
- file ownership
- port
- service sandboxing

### Incident 5 — PostgreSQL local-only problem

Application cannot connect remotely while local access works.

Investigate:

- `listen_addresses`
- `pg_hba.conf`
- Linux firewall
- cloud firewall
- routing
- DNS
- TLS
- credentials

### Incident 6 — TLS failure

Diagnose:

- expired certificate
- wrong hostname
- incomplete chain
- wrong virtual host
- DNS pointing to wrong origin

### Incident 7 — Memory pressure

Diagnose:

- runaway process
- JVM memory configuration
- swap behavior
- OOM killer
- cache vs actually unavailable RAM

---

## Level 21 — Advanced Linux Internals

After the core server track is strong, deepen understanding of:

- Linux boot sequence
- kernel/user space
- `/proc`
- `/sys`
- devices
- udev
- namespaces
- cgroups
- capabilities
- signals
- sockets
- virtual memory
- page cache
- system calls
- `strace`
- process/file descriptors
- advanced nftables
- performance tracing
- AppArmor
- SELinux concepts
- LVM
- RAID concepts
- containers from first principles

---


## Remote Access Mastery — Permanent Requirement

When the course reaches server-side Linux and SSH, the learner must become comfortable connecting to and managing Linux systems through **multiple legitimate access methods**, not just one terminal command.

The goal is operational flexibility: if one access path fails or a different workstation/device is used, the learner should still know how to connect, transfer files, troubleshoot authentication, and recover access safely.

### Required access methods

#### Native command-line clients

Learn and practice:

- Linux OpenSSH client
- macOS OpenSSH client
- Windows OpenSSH client
- WSL SSH
- PowerShell SSH

Core commands:

```bash
ssh
scp
sftp
rsync
ssh-keygen
ssh-add
ssh-agent
ssh-keyscan
```

### GUI and desktop clients

Practice at least representative tools from these categories:

- PuTTY
- MobaXterm
- Termius
- WinSCP
- VS Code Remote - SSH
- JetBrains Gateway / remote development where appropriate

The goal is not dependency on a particular application. The learner should understand what protocol and credentials the application is using underneath.

### Mobile access

Learn safe mobile access concepts and practice with a reputable SSH client where useful.

Topics:

- importing or generating SSH keys safely
- passphrase-protected keys
- avoiding insecure key sharing
- mobile clipboard risks
- session management
- emergency administration vs routine administration

### File transfer methods

Understand and practice:

- SCP
- SFTP
- rsync over SSH
- WinSCP/SFTP GUI workflows

The learner must understand when each is appropriate.

### SSH configuration

Learn:

```text
~/.ssh/config
```

Including:

- Host aliases
- HostName
- User
- Port
- IdentityFile
- IdentitiesOnly
- ServerAliveInterval
- ProxyJump

Example concept:

```text
ssh linux-lab
```

instead of repeatedly typing a long command.

### SSH agent and keys

Understand:

- private key
- public key
- passphrase
- ssh-agent
- ssh-add
- multiple keys
- selecting the correct identity
- key permissions
- authorized_keys
- known_hosts
- host fingerprints
- key rotation
- revocation/removal

### Jump hosts and bastions

Learn authorized infrastructure patterns:

```text
local machine
    ↓
bastion / jump host
    ↓
private server
```

Practice:

```bash
ssh -J
```

and `ProxyJump` in SSH config.

### SSH tunneling

Understand and practice legitimate administrative use of:

- local port forwarding
- remote port forwarding
- dynamic SOCKS forwarding

Core forms:

```bash
ssh -L
ssh -R
ssh -D
```

Training must emphasize what traffic is being forwarded, which side listens, and the security implications.

### Persistent terminal sessions

Learn:

- tmux
- screen concepts

Goal:

- survive disconnects;
- resume work safely;
- keep long-running administrative sessions manageable.

### Alternative/recovery access

Understand provider-side recovery paths such as:

- DigitalOcean web console
- recovery console
- rescue/recovery mode where available
- resetting/replacing SSH keys through authorized provider controls
- snapshot/restore workflows

The learner should know how to recover when ordinary SSH is unavailable.

### SSH troubleshooting

Be able to diagnose:

```text
Connection timed out
Connection refused
Permission denied (publickey)
Host key verification failed
Too many authentication failures
No route to host
REMOTE HOST IDENTIFICATION HAS CHANGED
```

Use tools such as:

```bash
ssh -v
ssh -vv
ssh -vvv
ss
journalctl
systemctl
ufw
ip
ping
traceroute
nc
```

### Security standard

Remote access training is strictly for systems the learner owns or is authorized to administer.

The professional objective is:

> Be capable of administering and troubleshooting Linux systems from almost any normal client environment while understanding the underlying SSH protocol, authentication model, network path, and security controls.

The target is not merely "I can SSH into my server."

The target is:

> **I understand remote Linux access deeply enough to connect, transfer, tunnel, recover, and troubleshoot safely across terminal, GUI, desktop, mobile, and cloud-console workflows.**

---

# 7. Cloud Learning Progression

The recommended progression is:

```text
DigitalOcean
Linux administration
        ↓
DigitalOcean
networking / security / monitoring
        ↓
production-like Spring deployment
        ↓
AWS EC2
        ↓
VPC / IAM / RDS / ALB / S3 / CloudWatch
        ↓
Kubernetes
```

DigitalOcean is the first platform because it exposes enough infrastructure to learn real administration without front-loading the full complexity of AWS.

AWS comes later to learn enterprise cloud architecture rather than to learn basic Linux.

---

# 8. Relationship to Pines Digital

The LinuxServer lab is separate from Pines Digital production.

The lab exists to safely learn the skills eventually used to improve Pines Digital:

```text
Cloudflare
   ↓
hardened Linux host
   ↓
Nginx
   ↓
Spring Boot
   ↓
PostgreSQL
   ↓
backups / monitoring / alerts
```

Potential knowledge transfer:

- SSH hardening
- least privilege
- systemd
- Nginx
- TLS
- firewalling
- PostgreSQL administration
- backup/restore
- monitoring
- CI/CD
- incident response
- Docker
- cloud networking

No destructive training experiment should ever be performed directly on Pines Digital production.

---

# 9. Recommended Primary Resources

## Main theory book

**How Linux Works, 3rd Edition — Brian Ward**

Use it to understand mechanisms rather than simply collect commands.

Recommended workflow:

```text
Read concept
   ↓
perform it on the Droplet
   ↓
inspect state
   ↓
break it safely
   ↓
repair it
   ↓
document result
```

## Practical references

Use:

- DigitalOcean Community tutorials
- DigitalOcean product documentation
- Ubuntu official documentation
- Linux man pages
- upstream project documentation
- Red Hat System Administration curriculum as a professional cross-reference

### Distribution differences to learn eventually

```text
Ubuntu/Debian          RHEL-family
---------------------------------------
apt                    dnf
UFW                    firewalld
AppArmor               SELinux
```

Do not treat distribution differences as entirely different operating systems; identify which concepts transfer and which implementation details differ.

---

# 10. Verification Standard

Every completed lab should include concrete verification.

Examples:

### Service

```bash
systemctl status <service>
journalctl -u <service>
```

### Port

```bash
ss -lntp
```

### HTTP

```bash
curl -v http://127.0.0.1:8080
```

### Nginx

```bash
sudo nginx -t
```

### SSH

```bash
sudo sshd -t
```

### Disk

```bash
lsblk
findmnt
df -h
```

### Memory

```bash
free -h
vmstat
```

### DNS

```bash
dig example.com
```

### TLS

```bash
openssl s_client -connect example.com:443 -servername example.com
```

A successful command is not enough. The trainee must understand what output proves success.

---

# 11. Lab Report Template

Use this for each meaningful exercise:

```markdown
# Lab XX — Title

## Objective

## Theory

## Environment

## Commands

## Files changed

## Expected result

## Actual result

## Verification

## Failure introduced

## Symptoms

## Investigation

## Root cause

## Fix

## Why the fix works

## Lessons learned

## Status
To verify / Implemented / Implementing next / TODO
```

---

# 12. Incident Report Template

```markdown
# Incident XX — Title

## Symptoms

## User-visible impact

## Initial hypotheses

## Evidence collected

## Commands used

## Root cause

## Remediation

## Verification

## Prevention

## Lessons learned
```

The emphasis is on evidence, not guesswork.

---

# 13. Initial Practical Sequence

The first real implementation sequence should be:

1. Create Ubuntu 24.04 DigitalOcean lab Droplet.
2. Configure SSH key access.
3. Create a non-root sudo user.
4. Update packages.
5. Inspect filesystem and system identity.
6. Configure host-level firewall.
7. Inspect DigitalOcean cloud firewall separately.
8. Learn process inspection.
9. Learn systemd.
10. Install Nginx manually.
11. Install Java 21.
12. Deploy a simple Spring Boot JAR as a systemd service.
13. Reverse proxy Nginx to Spring Boot.
14. Add TLS.
15. Install PostgreSQL manually.
16. Connect Spring Boot to PostgreSQL.
17. Implement backup/restore exercise.
18. Add monitoring.
19. Introduce controlled incidents.
20. Repeat architecture with Docker.
21. Add CI/CD.
22. Move into AWS/cloud architecture.
23. Later add Kubernetes.

---

# 14. Global To-Do

## To verify

- [ ] DigitalOcean account/project ready for dedicated Linux lab.
- [ ] SSH key pair available and backed up safely.
- [ ] Confirm chosen Droplet region.
- [ ] Confirm initial Droplet size.
- [ ] Confirm Ubuntu 24.04 LTS image.

## Implementing next

- [ ] Create first DigitalOcean Ubuntu 24.04 lab Droplet.
- [ ] Record initial server metadata.
- [ ] Complete initial SSH login.
- [ ] Create non-root sudo user.
- [ ] Apply package updates.
- [ ] Capture initial open ports with `ss -lntp`.
- [ ] Capture initial storage state with `lsblk`, `df -h`, and `findmnt`.
- [ ] Capture initial memory/CPU state.
- [ ] Create first lab report.

## Core curriculum TODO

- [ ] Level 0 — absolute Linux fundamentals (mandatory prerequisite)
- [ ] Level 1 — CLI and filesystem
- [ ] Level 2 — users/groups/permissions/ACLs
- [ ] Level 3 — processes/signals/jobs
- [ ] Level 4 — systemd
- [ ] Level 5 — storage/filesystems/mounts
- [ ] Level 6 — networking
- [ ] Level 7 — SSH (full remote-access mastery: CLI, GUI, mobile, transfer, config, agents, tunnels, jump hosts, recovery)
- [ ] Level 8 — firewalling
- [ ] Level 9 — Nginx
- [ ] Level 10 — TLS
- [ ] Level 11 — logs/troubleshooting
- [ ] Level 12 — resource management
- [ ] Level 13 — PostgreSQL administration
- [ ] Level 14 — security hardening
- [ ] Level 15 — Bash
- [ ] Level 16 — scheduling/automation
- [ ] Level 17 — Docker
- [ ] Level 18 — monitoring/observability
- [ ] Level 19 — production deployment
- [ ] Level 20 — disaster recovery/incidents
- [ ] Level 21 — advanced Linux internals

## Repository TODO

- [ ] Create `docs/theory/`.
- [ ] Create `docs/labs/`.
- [ ] Create `docs/incidents/`.
- [ ] Create `docs/commands/`.
- [ ] Create `docs/architecture/`.
- [ ] Create `scripts/`.
- [ ] Create `systemd/`.
- [ ] Create `nginx/`.
- [ ] Create `postgres/`.
- [ ] Create `monitoring/`.
- [ ] Create `docker/`.
- [ ] Create `backups/`.
- [ ] Add reusable lab-report template.
- [ ] Add reusable incident-report template.
- [ ] Add command reference as knowledge accumulates.

## Future integration TODO

- [ ] Recreate a Pines-style Spring Boot deployment in the lab.
- [ ] Add PostgreSQL backup and tested restore.
- [ ] Add Prometheus/node_exporter/Grafana.
- [ ] Add GitHub-based CI/CD.
- [ ] Practice rollback.
- [ ] Add staging-style environment.
- [ ] Build equivalent architecture in AWS.
- [ ] Learn VPC/IAM/RDS/ALB/S3/CloudWatch.
- [ ] Introduce Kubernetes only after host/container fundamentals are solid.

---

# 15. Progress Log

## 2026-11-30 — Remote access mastery requirement added

### Implemented

- Added a permanent Remote Access Mastery requirement for the server-side Linux track.
- Curriculum now requires OpenSSH from Linux, macOS, Windows, WSL, and PowerShell.
- Added GUI/desktop client coverage including PuTTY, MobaXterm, Termius, WinSCP, VS Code Remote SSH, and remote-development concepts.
- Added mobile SSH access and key-safety topics.
- Added SCP, SFTP, and rsync-over-SSH practice.
- Added `~/.ssh/config`, host aliases, multiple identities, `ssh-agent`, fingerprints, and key lifecycle management.
- Added bastion/jump-host patterns with `ProxyJump` / `ssh -J`.
- Added local, remote, and dynamic SSH forwarding.
- Added tmux/screen for resilient remote sessions.
- Added DigitalOcean console/recovery access as a required fallback path.
- Added detailed SSH failure diagnosis using verbose SSH, networking tools, firewall inspection, and service logs.
- Explicitly scoped security training to owned/authorized environments.

### Goal

Reach professional Linux/security administration competence: understand not only how to connect, but why a connection works or fails, how authentication is selected, how traffic is forwarded, and how to recover safely when normal SSH access is unavailable.

---

## 2026-11-29 — First Level 0 lessons and labs created

### Implemented

- Added `docs/theory/00-01-terminal-shell-paths.md`.
- Added `docs/labs/00-01-navigation.md`.
- Added `docs/theory/00-02-files-nano.md`.
- Added `docs/labs/00-02-files-nano.md`.
- Lesson 00-01 teaches terminal vs shell, prompt anatomy, command/options/arguments, Windows-to-Linux paths, absolute/relative paths, `/`, `~`, `.`, `..`, `pwd`, `ls`, `cd`, Tab completion, history, `man`, and `--help`.
- Lab 00-01 creates the first `~/linux-training/` workspace and verifies navigation skills through an independent challenge.
- Lesson 00-02 teaches files/directories, extensions, `touch`, `mkdir`, `cat`, `less`, Nano, `cp`, `mv`, `rm`, `file`, and `stat`.
- Lab 00-02 provides safe file-management and Nano exercises with a final verification challenge.
- Course entry points are linked from README.

### Implementing next

Finish Lesson/Lab 00-01 first. Only then proceed to Lesson/Lab 00-02.

---

## 2026-11-29 — Curriculum updated for absolute beginner starting point

### Implemented

- Added mandatory **Level 0 — Absolute Linux Fundamentals**.
- Training now explicitly assumes zero prior Linux knowledge.
- Added Windows-to-Linux orientation for a learner with long-term Windows experience.
- Added terminal/shell syntax fundamentals before server administration.
- Added required beginner commands including `nano`, `cut`, `touch`, `grep`, `find`, `less`, `head`, `tail`, `file`, `stat`, and help tools.
- Added Nano editing shortcuts and notation.
- Added shell-symbol training for pipes, redirection, globbing, chaining, background execution, and variables.
- Added a dedicated `~/linux-training/` practice workspace.
- Added explicit Level 0 completion criteria.
- Level 1 and all later server-engineering modules are now gated behind Level 0 proficiency.

### Implementing next

Complete the newly created Level 0 course modules in order:

1. `docs/theory/00-01-terminal-shell-paths.md`
2. `docs/labs/00-01-navigation.md`
3. `docs/theory/00-02-files-nano.md`
4. `docs/labs/00-02-files-nano.md`

Do not proceed to later Linux administration until the verification challenges can be completed with minimal help.

---

## 2026-11-29 — Repository initialization

### Implemented

- GitHub repository selected: `Javac-g/LinuxServer`.
- Canonical Linux Server Engineering project/training log created.
- DigitalOcean + Ubuntu 24.04 established as the primary practical lab direction.
- Full 21-level curriculum documented.
- Hands-on completion model defined.
- Incident-driven troubleshooting model defined.
- Safety boundary established between the learning lab and Pines Digital production.
- Global To-Do initialized.

### Implementing next

Create the actual DigitalOcean lab server and begin Level 1 with baseline system inspection before modifying the machine.

### TODO

Maintain this file cumulatively after every meaningful project/training change.

---

# 16. Definition of Success

The Linux Server Engineering track is successful when the learner can independently:

- provision a Linux server
- secure SSH
- manage users/groups/permissions
- diagnose process failures
- build and troubleshoot systemd services
- configure storage
- understand networking and sockets
- operate firewalls
- configure Nginx
- deploy TLS correctly
- read logs systematically
- diagnose CPU/RAM/disk/I/O issues
- administer PostgreSQL at the server level
- create and prove backups through restore
- write safe automation scripts
- schedule jobs
- deploy and troubleshoot Docker workloads
- build monitoring/alerts
- perform production deployments and rollbacks
- recover from realistic failures
- explain the Linux mechanisms underneath the tools

The final goal is not "I know Linux commands."

The final goal is:

> **I can operate, diagnose, secure, and recover a Linux server that runs real backend systems.**


---

# 17. 2026-11-30 — Advanced Linux Networking & Traffic Routing Expansion

This entry is appended intentionally. Previous curriculum/history remains unchanged.

## New permanent objective

The LinuxServer program is expanded beyond Linux administration into deep Linux networking proficiency.

The learner's target is professional-level systems/networking fluency: understanding and controlling packet paths, routing, forwarding, NAT, proxies, tunnels, VPNs, bastions, cloud networking, container networking, and multi-server traffic flows in owned or authorized environments.

This explicitly includes the ability to understand and safely build lab architectures such as:

```text
Client
  ↓
Server A
  ↓
reverse proxy / route / tunnel
  ↓
Server B
  ↓
Application
```

and:

```text
Internet
   ↓
Cloudflare / Load Balancer
   ↓
Server A ───── Server B
      \         /
       \       /
      PostgreSQL
```

## Added advanced networking scope

Permanent curriculum additions now include:

- `ip addr`
- `ip link`
- `ip route`
- `ip rule`
- `ss`
- `tcpdump`
- Wireshark
- `traceroute`
- `tracepath`
- `dig`
- `nc`
- `nft`
- `sysctl`
- Linux IP forwarding
- static routes
- route metrics
- longest-prefix match
- multiple interfaces
- multiple gateways
- asymmetric routing concepts
- policy routing
- source-based routing
- SNAT
- DNAT
- MASQUERADE
- port forwarding
- connection tracking
- nftables forwarding/filtering/NAT
- reverse proxies
- forward proxies
- SOCKS
- SSH local forwarding
- SSH remote forwarding
- SSH dynamic forwarding
- bastion/jump hosts
- WireGuard
- split tunnel vs full tunnel
- network namespaces
- veth pairs
- Linux bridges
- routed vs bridged topologies
- DNS traffic steering concepts
- L4 vs L7 load balancing
- DigitalOcean VPC/cloud networking
- AWS VPC networking later
- Docker networking
- Kubernetes networking later

## Multi-server rerouting labs

Future labs must include safe, authorized traffic-routing scenarios:

1. Reverse proxy from Server A to Server B.
2. Linux host acting as a router between two networks.
3. Bastion/jump host to a private server.
4. WireGuard gateway into a private network.
5. DNAT/port-forwarding through a gateway.
6. Load balancing between multiple backends.
7. Network namespace labs simulating multi-host environments locally.

For each scenario, the learner must document:

- source;
- destination;
- interfaces;
- routes;
- gateway;
- listening sockets;
- firewall behavior;
- NAT behavior;
- proxy/tunnel behavior;
- return path;
- verification evidence.

## Troubleshooting standard

The learner should become able to systematically answer:

- Why is traffic reaching one server but not another?
- Which interface is being used?
- Which route wins?
- Is NAT involved?
- Is the application bound to loopback or all interfaces?
- Is a firewall dropping the traffic?
- Is DNS pointing to the wrong endpoint?
- Is a reverse proxy forwarding correctly?
- Is an SSH tunnel listening on the expected side?
- Does the return route exist?
- What does packet capture show?

The expected troubleshooting approach is evidence-driven, not random configuration changes.

## Repository artifact

A dedicated curriculum document is added at:

`docs/theory/advanced-networking-routing-track.md`

This becomes the canonical expansion plan for advanced Linux networking and traffic routing.

## Security boundary

All traffic manipulation, rerouting, tunneling, VPN, NAT, packet capture, and network experimentation is scoped to:

- systems owned by the learner;
- the DigitalOcean training environment;
- local network namespaces/VMs/containers;
- explicitly authorized systems and networks.

The goal is deep professional infrastructure and security-engineering competence.

## Updated definition of success

In addition to the existing Linux Server Engineering definition of success, the learner should eventually be able to:

> Inspect a Linux host and network path, determine exactly how packets are expected to travel, identify why the actual path differs, safely modify routing/forwarding/proxy/tunnel behavior in an authorized environment, and prove the result through routing tables, socket state, logs, and packet capture.



---

# 2026-12-24 — Local Servers, Application Runtimes & Service Hosting

Permanent curriculum expansion; prior content retained verbatim. After Level 0, learn how to launch, inspect, stop, troubleshoot and deploy local and remote application servers across Python, Node.js/npm, Java/Spring, PHP, .NET, Go, Rust, Ruby, Deno, Bun, Elixir, C/C++, static generators, Nginx, Apache and Docker. Include ports, binding, HTTP, project startup discovery, development vs production, process management and safe SSH forwarding. Dedicated roadmap: [Local Servers & Application Runtimes](docs/theory/local-servers-application-runtimes-track.md). Status: planned; labs not yet completed. Global TODO addition: complete this track after beginner prerequisites and revisit during service deployment.


---

# 2026-12-24 — Level 0 Lesson/Lab 00-03 added

Appended only; prior content retained. Added [theory](docs/theory/00-03-text-processing.md) and [lab](docs/labs/00-03-text-processing.md) covering echo, printf, head, tail, grep, cut, sort, uniq, wc, find, tee, standard streams, pipes, redirection and basic exit status. Eleven safe exercises use a synthetic log, including live monitoring and an independent verification challenge. README entry appended. Status: materials ready; learner completion not verified. Next action: finish 00-01 and 00-02 before 00-03.


---

# 2026-12-24 — Level 0 Lesson/Lab 00-04 added

Append-only update. Added [Bash fundamentals theory](docs/theory/00-04-bash-fundamentals.md) and [lab](docs/labs/00-04-bash-fundamentals.md): command discovery, PATH, variables, quoting, globbing, exit status, chaining, exported environment, child shells, command substitution and first Bash script. Ten exercises and independent challenge; README link appended. Materials ready; learner completion not verified. Next proposed module: Linux filesystem architecture.
