# Born2BeRoot

*This activity has been created as part of the 42 curriculum by basaad.*

---

## Description

The goal of this project is to learn basic system administration by setting up a secure Linux server inside a virtual machine.

In this project I installed **Debian Linux** on a virtual machine and configured several security rules such as user management, password policies, sudo configuration, SSH access, firewall rules, and a monitoring script.

This project helped me understand how a Linux server works and how to configure it securely.

---

## Virtual Machine Setup

For this project I used **VirtualBox** to create the virtual machine because I am already familiar with it and it is easy to manage.

Inside VirtualBox I installed **Debian** as the operating system.

During the installation I selected **LVM (Logical Volume Manager)** for disk partitioning because it provides flexible disk management.

The system was installed **without a graphical interface** in order to keep the server minimal and secure.

---

## Debian: Pros and Cons

For this project I chose **Debian** as the operating system.

### Pros

Very **stable** and reliable.
Large **community support** and documentation.
Uses the **APT package manager**, which is simple and easy to use.
Widely used in **servers and system administration**.
Lightweight and works well without a graphical interface.


### Cons

Packages are sometimes **older** compared to other distributions.
Hardware support may require additional configuration in some cases.
Slightly less beginner-friendly than some desktop-focused distributions.

---


## Partitioning

During the installation, I configured the disk using **LUKS encryption and LVM (Logical Volume Manager)** to improve both security and flexibility.

First, the disk was divided into two main partitions:

- `/boot` – contains the bootloader and kernel files required to start the system. This partition is not encrypted because the system needs access to it during boot.
- an **encrypted partition (LUKS)** that contains the rest of the system.

Inside the encrypted partition, I used **LVM** to create logical volumes for better disk management.

The logical volumes are:

- `/` (root) – contains the main system files and operating system.
- `/home` – stores the personal files of users.
- `swap` – used as virtual memory when the RAM is full.

Using **LVM** allows flexible disk management because logical volumes can be resized or modified more easily than traditional partitions.

Using **disk encryption (LUKS)** improves security by protecting the data stored on the disk, ensuring that the data cannot be accessed without the correct password.

---

## Disk Structure

Disk (sda)
│
├─ sda1 → /boot
│
└─ sda5
     │
     └─ LUKS encryption
          │
          └─ LVM
               │
               ├─ root  → /
               ├─ swap  → swap
               └─ home  → /home
---

## Users and Groups

After installing the system I created a user with my login name (basaad).

This user was added to the following groups:

- `sudo`
- `user42`

The **sudo group** allows the user to execute administrative commands without logging in as root.

---

## Password Policy

To improve system security I configured a strong password policy.

The rules are:

- Password expires every **30 days**
- Minimum **2 days** before changing password again
- Warning **7 days** before password expiration
- Minimum password length **10 characters**
- Password must contain:
  - one uppercase letter
  - one lowercase letter
  - one number
- Password cannot contain the username
- No more than **3 repeated characters**

This configuration was implemented using **PAM (libpam-pwquality)**.

---

## Sudo Configuration

The `sudo` command was configured with additional security rules:

- Maximum **3 authentication attempts**
- Custom message when the password is wrong
- All sudo commands are **logged**
- **TTY mode enabled**
- Restricted secure path for commands

These rules help prevent misuse of administrative privileges.

---

## SSH Configuration

SSH was installed to allow remote access to the server.

For security reasons the following changes were applied:

- SSH port changed from **22 → 4242**
- **Root login disabled**

This reduces the risk of automated attacks targeting the default SSH port.

---

## Firewall

The firewall was configured using **UFW (Uncomplicated Firewall)**.

Rules applied:

- Allow **port 4242** for SSH
- Block all other incoming connections

This ensures that only necessary services are accessible.

---

## Monitoring Script

A bash script called:

```
monitoring.sh
```

was created to display system information.

The script runs every **10 minutes** using **cron** and sends the output to all terminals using the `wall` command.

The script displays the following information:

- OS architecture and kernel version
- Number of physical CPUs
- Number of virtual CPUs
- RAM usage
- Disk usage
- CPU load
- Last reboot time
- LVM status
- Active TCP connections
- Number of logged users
- Server IP address and MAC address
- Number of sudo commands executed

---

## Resources

The following resources helped me during this project:

- Debian documentation
- VirtualBox documentation
- 42 project subject
- https://www.datacamp.com/blog/what-is-a-virtual-machine
- https://www.digitalocean.com/community/tutorials/ufw-essentials-common-firewall-rules-and-commands
- https://www.redhat.com/en/blog/configure-hostname-linux
- 

AI tools were used only to help understand some commands and concepts.

---

## Technical Choices

### Debian vs Rocky Linux

I chose **Debian** because it is stable, well documented, and widely used for servers.

---

### AppArmor vs SELinux

Debian uses **AppArmor** by default.  
It is easier to configure compared to SELinux and still provides good security.

---

### UFW vs Firewalld

I used **UFW** because it is simpler and easier to manage for this project.

---

### VirtualBox vs UTM

I used **VirtualBox** because I am already familiar with it and it is widely used for virtualization.

---

## Conclusion

This project helped me understand the basics of Linux system administration and server security.

Through this project I learned how to configure users, manage permissions, secure remote access, apply password policies, and monitor system information automatically.