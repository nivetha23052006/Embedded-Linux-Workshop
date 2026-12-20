# Embedded Linux Workshop – Practical Assessment

## About This Repository

This repository contains my practical work completed as part of the Embedded Linux Workshop Assessment. It documents the Linux commands, package management operations, service management activities and verification tasks performed during the assessment.

## Linux Environment and Tools Used

- **Operating System:** Ubuntu 24.04.4 LTS (running through WSL on Windows 11)
- **Terminal:** Ubuntu Bash
- **Programming/Scripting:** Bash Shell Scripting
- **User and Group Management:** `useradd`, `groupadd`, `usermod`, `passwd`, `chage`, `id`, `getent`
- **Password Generation:** OpenSSL
- **Package Management:** APT, dpkg
- **Service Management:** systemctl, systemctl --user
- **Network Inspection:** ss

## Practical Work Completed

### Day 1 – User and Group Management

- Created 10 department groups.
- Created 100 user accounts, with 10 users assigned to each department.
- Configured home directories and `/bin/bash` login shells.
- Assigned unique UIDs automatically.
- Generated individual random passwords using OpenSSL.
- Stored initial credentials in a root-protected file.
- Configured users to change their passwords at first login.
- Verified user accounts, primary groups, password status and home directories.
- Generated a user-department report.

### Day 2 – APT Package Management

- Checked package installation status.
- Explored package details using APT.
- Checked package versions and available updates.
- Listed files installed by a package using dpkg.
- Identified package ownership.
- Created Bash scripts for package checking and reporting.
- Practised package removal menu options.

### Day 3 – Service Management

- Listed user-level and system service unit files.
- Checked running and failed services.
- Examined network listening sockets using `ss`.
- Checked the status of CUPS, cron and atd.
- Performed final service verification.

## Repository Structure

- **Day 1 – User and Group Management:** Practical screenshots and verification.
- **Day 2 – APT Package Management:** Package management screenshots and script execution.
- **Day 3 – Service Management:** Service status and network inspection screenshots.

## Learning Outcome

Through these practical exercises, I gained hands-on experience with Linux user administration, package management, Bash scripting, service monitoring and network socket inspection.

## Evidence

Screenshots for each practical task are organised inside the respective day folders.
