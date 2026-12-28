# Linux Server Basics

Basic Linux server administration lab focused on users, permissions, SSH, services, and firewall configuration.

## Objective

The objective of this lab is to practice fundamental Linux system administration tasks in a controlled environment.

## Environment

- **OS:** Ubuntu Server 26.04
- **Virtualization:** VirtualBox
- **Hostname:** `UbuntuServerMP`
- **Network:** `192.168.0.14/24` (Bridge Adapter)

## Tasks Performed

### 1. User and Group Management
A Bash script was created to automate user creation by requesting a username and password, and applying a password policy that requires a password change every 90 days and forces the user to set a new password on their first login.

The script is available in the repository as `create_user.sh`.

- Created user: `user01`
- Created group: `Sysadmin`
- Added user to the required group.
- Verified user and group membership.

### 2. File Permissions
- Created `my_document`.
- Configured ownership using `chown`.
- Configured permissions using `chmod`.
- Verified the resulting permissions.

### 3. SSH Configuration
- Installed and configured the SSH service.
- Verified that the service was running.
- Connected to the server remotely (`VM Debian -> Ubuntu Server`).

### 4. Services
- Checked the status of the SSH service.
- Started, stopped, and restarted services using `systemctl`.
- Verified that the required service was running correctly.

### 5. Firewall
- Configured UFW.
- Allowed the required ports: `22` (SSH) and `80` (HTTP).
- Verified the active firewall rules.

## Results

The server was successfully configured with basic user management, file permissions, SSH access, service management, and firewall rules.

## Screenshots

The following screenshots document the main configuration steps:

### 1. User and Group Creation
![User and group creation](Screenshots/1_Create_user&groups.png)

### 2. File Permissions
![File permissions](Screenshots/2_FilePermissions.png)

### 3. SSH Service Installation & Status
![SSH service installation and status](Screenshots/3_SSH_install.png)

### 4. Successful SSH Connection
![Successful SSH connection](Screenshots/4_SSH_Connect.png)

### 5. UFW Status
![UFW firewall status](Screenshots/5_UFW_Status.png)

## What I Learned

- Basic Linux user and group administration
- Linux file ownership and permissions
- SSH remote administration
- Service management with `systemctl`
- Basic firewall configuration with UFW