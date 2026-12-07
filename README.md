# Day 04 — Linux CLI Navigation & Service Investigation

## 📌 Overview & Scenario
While cataloging systems in the Wareville Data Centre, McSkidy discovered an old, unattended server named `ECTO1-WEB` running for over a year. The objective of this challenge is to navigate the Linux filesystem via the command line, inspect system health and running services, read historical notes, and examine a web script under `/var/www/ecto1` to uncover a hardcoded secret.

## 🛠️ Tools & Concepts Used
* **Linux CLI Commands:** `pwd`, `ls`, `whoami`, `hostname`, `uptime -p`, `cat`, `lsb_release -a`, `free -h`, `df -h`, `systemctl status`, `cd`, `less`, and command piping (`|`)
* **Concepts:** Linux Filesystem Navigation, System Health & Resource Triage, `systemd` Service Inspection, Bash CGI/CLI Scripts, Secrets Exposure in Source Code

---

## 🔍 Investigation & Walkthrough

### Step 1: Orientation, Identity & Uptime
Started by checking the current working directory, directory contents, logged-in user, hostname, and system uptime:
```bash
pwd
ls
whoami
hostname
uptime -p
cat notes.txt
```
* Confirmed the working directory was `/home/mcskidy` on host `ECTO1-WEB`, running for over a year (`up 397 days, 16 hours, 51 minutes`).
* Reading `notes.txt` revealed development entries from November 2025 documenting the `ECTO1` project and its left-running state prior to the holidays.

### Step 2: System Health & Service Inspection
Checked OS distribution details, memory/disk utilization, and background service status:
```bash
lsb_release -a
free -h
df -h
systemctl status
systemctl status apache2
```
* Identified **Ubuntu 24.04.4 LTS (Noble)** with `435Mi` total RAM, `20G` root disk at `88%` usage (`17G` used, `2.5G` available), and `apache2.service` active and running.

### Step 3: Navigating to the Web Directory & Inspecting the Script
Moved into the Apache web directory and examined the `ecto1` project files:
```bash
cd /var/www/
ls
cd ecto1
ls
cat call-ecto1.sh | less
```
* Found `call-ecto1.sh`, `index.html`, and `quotes.txt` inside `/var/www/ecto1`.
* Piped the output of `cat call-ecto1.sh` into `less` to scroll through the script (`q` to quit) and located the secret embedded in the script file: `THM{m3rry_chr1stm4s_mcsk1dy}`.

---

## ✅ Challenge Answers

| Question | Answer |
| :--- | :--- |
| What is the secret revealed in the script file? | `THM{m3rry_chr1stm4s_mcsk1dy}` |

---