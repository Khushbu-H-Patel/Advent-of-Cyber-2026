# Day 4: /home Alone

**Room:** https://tryhackme.com/room/linuxcli-aoc2026-h0bct7wopg

## Objectives

- Move around a Linux file system.
- Read the contents of a file from the terminal.
- Check basic system information.
- Investigate a running service.

---

## Task 1 - Introduction

I set up OpenVPN to connect to the TryHackMe network and checked my IP address with `ifconfig`. The `tun0` interface (highlighted) shows the VPN connection is up.

![ifconfig showing the tun0 VPN interface](screenshots/1-ifconfig-tun0.png)

Then I connected to the target machine over SSH using the credentials given in the task, and the connection was successful.

```bash
ssh mcskidy@<target-ip>
```

![SSH connection to the target machine](screenshots/2-ssh-connection.png)

---

## Task 2 - Old Ghosts

### Commands covered

| Command | What it does |
|---|---|
| `pwd` | **P**rint **W**orking **D**irectory. Shows the full path of the folder you are currently in. |
| `ls` | **L**ist. Shows the visible files and subdirectories in the current folder. |
| `ls -l` | Long format: permissions, owner, file size and last modified date. |
| `ls -a` | Shows all files, including hidden ones (names starting with a dot, like `.bashrc`). |
| `whoami` | Shows the username of the account you are logged in as. |
| `uptime` | Shows how long the system has been running since its last reboot, the current time, the number of logged-in users and the load averages. |
| `cat` | Con**cat**enate. Prints the entire contents of a file to the terminal (e.g. `cat notes.txt`). |
| `lsb_release -a` | Shows Linux distribution details: distributor ID, description, release version and codename (e.g. Ubuntu 24.04). |
| `systemctl status <service>` | Checks whether a background service (like `ssh`, `apache2` or `docker`) is active, running or failed, with recent log entries. |
| `cd` | **C**hange **D**irectory. Moves you into another folder (e.g. `cd Documents`). |

### Question

**Q:** What is the secret revealed in the script file?

**A:** I used `cd` to go to `/var/www`, the default location for web server content, and `ls` to see what was inside. I then ran `cd ecto1/` and `ls` again, which showed `call-ecto1.sh`, `index.html` and `quotes.txt`. Finally I used `cat` to read the script `call-ecto1.sh`, and the flag was inside it.

```bash
cd /var/www
ls
cd ecto1/
ls
cat call-ecto1.sh
```

![Navigating to /var/www/ecto1 and listing the files](screenshots/3-navigate-var-www.png)

![Contents of call-ecto1.sh with the flag masked](screenshots/4-call-ecto1-script.png)
