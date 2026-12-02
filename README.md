http://localhost:5173/

# daily-dairy--TR102


# Daily Training Diary

## Cyber Security Training — Linux & Networking Fundamentals

**Training Log:** 22 Days (of a 30-day training program)

---

## Training Details

| Field | Details |
|---|---|
| Course | B.Tech – Computer Science & Engineering (Cyber Security) |
| Training Area | Cybersecurity Fundamentals, Linux Administration & Network Reconnaissance |
| Duration | 22 Days (of a 30-day training program) |
| Tools Used | UTM, Kali Linux, Metasploitable 2, Nmap, Netcat |

---

## Training Overview

| Days | Phase | Focus Area |
|---|---|---|
| 1–2 | Environment Setup | Installing UTM on Mac and setting up Kali Linux |
| 3–10 | Linux Fundamentals | Commands, permissions, users, packages, shell and networking commands |
| 11–14 | Lab Network Setup | Installing Metasploitable and configuring a shared virtual network |
| 15–16 | Connectivity Testing | Ping testing between Kali Linux and Metasploitable |
| 17–21 | Network Reconnaissance | Nmap scanning, service detection and Netcat basics |
| 22 | Review | Consolidation, documentation and report preparation |

---

# Daily Training Log

## Day 1 – Introduction to Virtualization & UTM Installation

### What I Studied
- Studied the basics of virtualization and why virtual machines are used for cybersecurity training.
- Learned about isolated, safe and disposable environments.
- Downloaded UTM, a virtualization tool for Mac based on QEMU.
- Installed UTM on macOS and explored its interface.
- Learned how to create virtual machines and allocate CPU, RAM and storage.
- Understood the difference between emulation and virtualization.

### Outcome
Understood the basics of virtualization and the UTM environment.

---

## Day 2 – Installing Kali Linux on UTM

### What I Studied
- Downloaded the Kali Linux ARM64/QEMU image suitable for UTM on Mac.
- Created a virtual machine and mounted the Kali Linux ISO.
- Configured VM settings:
  - RAM: 4 GB
  - Storage: 40 GB
  - Network: Shared/Bridged
- Completed the Kali Linux installation.
- Verified the installation by booting into Kali Linux.

### Outcome
Successfully installed and configured Kali Linux in UTM.

---

## Day 3 – Basic Linux Commands – I

### Commands Practised
```bash
pwd
ls
cd
mkdir
touch
rm
rmdir
```

### What I Studied
- Practised Linux directory navigation.
- Learned to create and remove files and directories.
- Explored the Linux file system hierarchy.
- Studied directories such as `/bin`, `/etc`, `/home`, `/var` and `/usr`.

### Outcome
Learned basic Linux navigation and file management.

---

## Day 4 – Basic Linux Commands – II

### Commands Practised
```bash
cat
less
more
head
tail
nano
vim
cp
mv
```

### What I Studied
- Practised viewing and editing files.
- Learned file copying and moving operations.
- Explored manual pages using `man`.
- Used `--help` to understand command options.

### Outcome
Improved command-line file handling and editing skills.

---

## Day 5 – File Permissions & Ownership

### Commands Practised
```bash
chmod
chown
chgrp
sudo
```

### What I Studied
- Learned Linux permissions: read, write and execute.
- Studied permissions for owners, groups and others.
- Practised symbolic and numeric permission methods.
- Learned file ownership management.
- Understood root privileges and the use of sudo.

### Outcome
Understood Linux permissions, ownership and access control.

---

## Day 6 – Users, Groups & Process Management

### Commands Practised
```bash
useradd
usermod
passwd
groupadd
ps
top
htop
kill
jobs
bg
fg
```

### What I Studied
- Learned user and group management.
- Practised process monitoring and management.
- Understood foreground and background processes.

### Outcome
Learned basic user administration and process management.

---

## Day 7 – Linux Package Management

### Commands Practised
```bash
sudo apt update
sudo apt upgrade
sudo apt install
sudo apt remove
apt list
dpkg
```

### What I Studied
- Explored the APT package manager.
- Learned how to update and upgrade Linux packages.
- Practised installing and removing packages.
- Learned how to verify installed software.

### Outcome
Understood package management in Debian-based Linux systems.

---

## Day 8 – Shell Basics & Redirection

### Concepts Practised
```bash
>
>>
<
|
```

### What I Studied
- Learned standard input, output and error streams.
- Practised redirection operators.
- Explored pipes for combining commands.
- Introduced basic shell scripting.
- Created and executed simple shell scripts.

### Outcome
Understood shell redirection, piping and basic scripting.

---

## Day 9 – Linux Networking Commands

### Commands Practised
```bash
ifconfig
ip a
ping
netstat
ss
```

### What I Studied
- Learned Linux networking commands.
- Checked network interfaces and IP configuration.
- Studied NAT, Bridged and Host-only networking modes in UTM.

### Outcome
Learned how to inspect Linux network configuration.

---

## Day 10 – Linux Review & Practice

### What I Studied
- Revised Linux commands.
- Practised navigation, permissions and process management.
- Combined multiple commands in practical exercises.
- Reviewed the Linux fundamentals phase.

### Outcome
Completed the Linux fundamentals and environment setup phase.

---

## Day 11 – Introduction to Metasploitable

### What I Studied
- Studied Metasploitable as an intentionally vulnerable Linux virtual machine.
- Understood its use in controlled cybersecurity training.
- Downloaded the Metasploitable 2 virtual disk image.
- Prepared the virtual machine for lab use.

### Outcome
Understood the purpose of Metasploitable in cybersecurity labs.

---

## Day 12 – Installing & Booting Metasploitable

### What I Studied
- Completed the Metasploitable VM setup in UTM.
- Booted the virtual machine successfully.
- Logged into the lab environment.
- Verified network configuration using `ifconfig`.

### Outcome
Successfully configured and booted Metasploitable.

---

## Day 13 – Configuring a Shared Network Between VMs

### What I Studied
- Configured Kali Linux and Metasploitable on the same virtual network.
- Studied Shared and Bridged network modes.
- Verified network connectivity configuration.
- Learned how virtual network adapters allow communication between VMs.

### Outcome
Configured a shared lab network between virtual machines.

---

## Day 14 – Verifying Network Configuration

### Commands Practised
```bash
ip a
ifconfig
```

### What I Studied
- Checked IP addresses of both virtual machines.
- Identified subnet configuration and interface names.
- Verified network configuration.
- Checked for IP conflicts in the lab environment.

### Outcome
Verified the virtual network configuration.

---

## Day 15 – Connectivity Testing using Ping

### What I Studied
- Used ping to test connectivity from Kali Linux to Metasploitable.
- Observed packet transmission and reception.
- Interpreted packet loss and response statistics.
- Verified connectivity between the virtual machines.

### Outcome
Successfully tested network connectivity using Ping.

---

## Day 16 – Reverse Connectivity Testing

### What I Studied
- Tested connectivity from Metasploitable towards Kali Linux.
- Verified bidirectional communication.
- Documented network connectivity observations.

### Outcome
Verified communication between both virtual machines.

---

## Day 17 – Introduction to Nmap

### What I Studied
- Studied Nmap (Network Mapper).
- Learned its role in host discovery and network reconnaissance.
- Explored basic syntax and scanning options.
- Practised host discovery within the isolated lab.

### Commands Practised
```bash
nmap
nmap -sV
nmap -p
```

### Outcome
Understood the basics of Nmap and network reconnaissance.

---

## Day 18 – Port Scanning with Nmap

### What I Studied
- Practised port scanning within the lab environment.
- Learned how to identify open ports.
- Observed services associated with discovered ports.
- Recorded scan observations.

### Outcome
Learned the basics of port scanning in an authorised lab.

---

## Day 19 – Service & Version Detection

### What I Studied
- Studied service and version detection.
- Learned why identifying service versions is important.
- Explored the security implications of outdated and misconfigured services.

### Commands Practised
```bash
nmap -sV
```

### Outcome
Understood service identification and its role in security assessment.

---

## Day 20 – Exploring Vulnerable Services

### What I Studied
- Observed intentionally vulnerable services in Metasploitable.
- Explored FTP and Telnet service banners.
- Learned banner grabbing concepts.
- Introduced Netcat and Telnet for lab observation.
- Discussed the importance of disabling insecure services.

### Outcome
Understood service banners and basic service security.

---

## Day 21 – Basic Netcat Practice

### What I Studied
- Learned the basics of Netcat (`nc`).
- Studied Netcat as a networking utility.
- Practised basic client-server communication in the lab.
- Explored its use in connectivity testing and troubleshooting.

### Outcome
Understood the basic use of Netcat for networking.

---

## Day 22 – Review, Documentation & Summary

### What I Studied
- Reviewed virtualization and UTM.
- Revised Linux fundamentals.
- Reviewed network configuration and connectivity testing.
- Consolidated Nmap and Netcat concepts.
- Organised training notes and screenshots.
- Prepared the training report.

### Outcome
Completed the 22-day training log covering Linux fundamentals, virtual lab setup and networking basics.

---

# Tools Used

| Tool | Purpose |
|---|---|
| UTM | Virtual machine setup and management |
| Kali Linux | Linux and cybersecurity lab environment |
| Metasploitable 2 | Intentionally vulnerable lab machine |
| Nmap | Network discovery and scanning concepts |
| Netcat | Network connectivity and troubleshooting |

---

# Skills Learned

- Linux Command Line
- Linux File Management
- User and Permission Management
- Linux Package Management
- Shell Basics
- Networking Fundamentals
- Virtual Machine Configuration
- Network Connectivity Testing
- Nmap Fundamentals
- Netcat Fundamentals
- Cybersecurity Lab Setup
- Technical Documentation

---

**Training Focus:** Linux Fundamentals, Networking Basics and Cybersecurity Lab Practice.
