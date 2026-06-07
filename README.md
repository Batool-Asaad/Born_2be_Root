# Born2BeRoot

*This activity has been created as part of the 42 curriculum by basaad.*

> A Linux system administration and virtualization project focused on server setup, security hardening, networking, user management, and automated monitoring.

---

# Overview

`Born2BeRoot` is a system administration project from the 42 curriculum designed to introduce the fundamentals of Linux server management, virtualization, and system security.

The objective of the project is to create and configure a secure Linux server inside a virtual machine while following strict security and administration rules.

Unlike programming-focused projects, `Born2BeRoot` emphasizes:
- operating system architecture
- Linux administration
- virtualization
- security hardening
- user and permission management
- networking
- automated monitoring

---

# Operating System Choice

For this project, **Debian Stable** was selected because it provides:
- high stability
- excellent documentation
- strong community support
- lightweight server environments
- beginner-friendly administration

---

# Debian vs Rocky Linux

## Debian Advantages

- stable and reliable
- huge package ecosystem
- lightweight
- excellent documentation
- easier for beginners

## Debian Disadvantages

- older packages compared to rolling-release systems
- occasional manual hardware setup

---

## Rocky Linux Advantages

- enterprise-focused
- strong SELinux integration
- highly secure
- Red Hat compatible

## Rocky Linux Disadvantages

- steeper learning curve
- more complex administration
- stricter configuration requirements

---

# Virtualization

The project requires using:
- VirtualBox
- or UTM

For this implementation, **VirtualBox** was chosen because it is:
- simple to use
- widely documented
- reliable for Linux virtualization

---

# Minimal Installation

The system was installed without any graphical interface.

Forbidden:
- X.org
- Wayland
- desktop environments

This improves:
- security
- performance
- resource efficiency

---

# Disk Partitioning & Encryption

The system was configured using:
- LUKS encryption
- LVM (Logical Volume Manager)

---

# Disk Structure

```text
Disk (sda)
│
├── sda1 → /boot
│
└── sda5
     │
     └── LUKS Encryption
            │
            └── LVM
                 │
                 ├── root  → /
                 ├── swap  → [SWAP]
                 └── home  → /home
```

---

# Why Use LVM?

LVM allows:
- flexible resizing
- easier storage management
- scalable partitions
- better organization

---

# Why Use Encryption?

LUKS encryption protects sensitive data stored on the disk.

Without the correct password:
- the filesystem remains inaccessible
- stored data stays protected

---

# AppArmor vs SELinux

## AppArmor

Used by Debian.

Advantages:
- easier configuration
- lightweight
- beginner-friendly

---

## SELinux

Used by Rocky Linux.

Advantages:
- powerful security policies
- enterprise-grade access control

Disadvantages:
- harder configuration
- more complex policy management

---

# Users & Groups

A user account using the login name was created and added to:

```bash
sudo
user42
```

---

# Password Policy

Implemented using:
- PAM
- libpam-pwquality

Rules:
- password expires every 30 days
- minimum 2 days before change
- warning 7 days before expiration
- minimum 10 characters
- uppercase + lowercase + number required
- username forbidden inside password
- maximum 3 repeated characters

---

# SSH Configuration

SSH was configured with:
- port changed from `22` to `4242`
- root login disabled

This improves security and reduces automated attacks.

---

# Firewall Configuration

The firewall was configured using **UFW**.

Rules:
- allow port `4242`
- deny unnecessary incoming connections
- enable firewall at startup

---

# UFW vs firewalld

## UFW

Advantages:
- simple syntax
- beginner-friendly
- fast configuration

---

## firewalld

Advantages:
- advanced zone-based management
- dynamic configuration

Disadvantages:
- more complex administration

---

# Sudo Configuration

Implemented security rules:
- maximum 3 authentication attempts
- custom error message
- command logging enabled
- TTY mode enabled
- restricted secure paths

Logs are stored inside:

```bash
/var/log/sudo/
```

---

# Monitoring Script

A Bash script called:

```bash
monitoring.sh
```

was created to display system information every 10 minutes using:
- `cron`
- `wall`

---

# Monitoring Information

The script displays:
- system architecture
- kernel version
- physical CPU count
- virtual CPU count
- RAM usage
- disk usage
- CPU load
- last reboot time
- LVM status
- active TCP connections
- logged users
- IP address
- MAC address
- sudo command count

---

# Cron Automation

Example cron configuration:

```bash
*/10 * * * * /path/to/monitoring.sh
```

This automates system monitoring every 10 minutes.

---

# Project Structure

```bash
Born2BeRoot/
├── README.md
├── signature.txt
└── monitoring.sh
```

---

# Security Concepts Learned

This project improved understanding of:
- Linux administration
- virtualization
- system security
- SSH configuration
- firewall management
- encrypted storage
- PAM authentication
- user permissions
- Bash scripting
- automation
- monitoring systems

---

# Common Commands

## User Management

```bash
adduser
usermod
passwd
groups
```

---

## Services

```bash
systemctl
service
```

---

## Firewall

```bash
ufw status
ufw allow 4242
```

---

## SSH

```bash
ssh username@ip -p 4242
```

---

# Resources

## Documentation

- Debian Documentation
- VirtualBox Documentation
- Linux PAM Documentation
- UFW Documentation
- SSH Documentation

## Articles

- https://wiki.debian.org/
- https://help.ubuntu.com/community/UFW
- https://wiki.archlinux.org/title/LVM
- https://wiki.archlinux.org/title/Dm-crypt

---

# AI Usage

AI tools were used for:
- understanding Linux administration concepts
- refining explanations
- improving documentation structure

All system setup, debugging, configuration, and testing were completed manually as part of the learning process.

---

# What I Learned

`Born2BeRoot` provided foundational experience in Linux system administration and server security.

Through this project, I learned:
- how Linux servers operate
- how virtualization works
- how to secure remote access
- how firewalls and permissions interact
- how monitoring systems work
- how Linux services are configured

This project transformed Linux from a simple operating system into a fully configurable and secure server environment.
