# Day 20: Casing the Joint

**Room:** https://tryhackme.com/room/nmap-aoc2026-qd4d569xun

## Objectives

- Run a basic TCP port scan with `nmap` and interpret the results.
- Use `-p-` to scan all 65535 TCP ports.
- Detect service names and version strings with `-sV`.
- Grab a raw service banner using netcat (`nc`).
- Run a UDP scan with `nmap -sU` and understand why it behaves differently.
- Perform a port knock sequence to open a gated TCP port.

---

## Task 1 - Introduction

I started both VMs given in the task: the attacker machine and the lab machine.

![Virtual environment set up with the AttackBox and lab machine running](screenshots/1-environment-setup.png)

---

## Task 2 - A Knock Before Christmas

**Q:** How many TCP ports were open on the initial nmap scan?

**A:** `4`

```bash
nmap <target-ip>
```

A basic scan shows 4 open TCP ports: `22` (ssh), `80` (http), `3000` (ppp) and `8080` (http-proxy). The other 996 ports were closed.

![Basic nmap scan showing 4 open TCP ports](screenshots/2-nmap-basic-scan.png)

**Q:** What version string does the service on port 8080 report?

**A:** `GridManager/1.6.1`

```bash
nmap -sV -p 8080 <target-ip>
```

The `-sV` flag asks Nmap to probe each port more aggressively and return a real service name and version string, instead of a guess based on the port number.

![nmap -sV showing GridManager/1.6.1 on port 8080](screenshots/3-nmap-sv-port-8080.png)

**Q:** What flag does the Techo-relay service on port 3000 reveal in its banner?

```bash
nc <target-ip> 3000
```

I used netcat to connect to port 3000. It printed the Techo-Relay v3.1 banner, which included the flag.

![Netcat banner from port 3000 with the flag masked](screenshots/4-netcat-port-3000-flag.png)

**Q:** What is the port-knock sequence broadcast by the Techo-relay on UDP 40311?

**A:** `24, 12, 2026`

```bash
sudo nmap -sUVC -p 40311 <target-ip>
```

This command is a combination of three options:

- `-sU`: puts Nmap into UDP mode.
- `-sV`: starts service version detection.
- `-sC`: runs the default scripts to help fingerprint the service.

UDP port 40311 was `open`, and the service response contained a "Grid Relay Beacon" message that revealed the knock order, `24, 12, 2026`.

![UDP scan showing the knock-in-order message](screenshots/5-nmap-udp-40311-knock-sequence.png)

**Q:** Which TCP port opens after a successful knock?

**A:** `1225`

The beacon said the control channel (port 1225) was locked down. I knocked the three ports in the same order, one scan after another:

```bash
nmap -Pn -n -p 24 <target-ip> && nmap -Pn -n -p 12 <target-ip> && nmap -Pn -n -p 2026 <target-ip>
```

All three ports show as `closed`, which is expected for a knock, because the knock sequence itself is what triggers the firewall to open the real port.

![Three knock scans in sequence](screenshots/6-port-knock-sequence.png)

Then I scanned port 1225, which was now open:

```bash
nmap -p 1225 <target-ip>
```

![Port 1225 is now open](screenshots/7-port-1225-open.png)

**Q:** What is the final flag from the uncovered service?

Once port 1225 was open, I connected to it with netcat, which revealed the flag in the "Techo's Relay Unlocked" message.

```bash
nc <target-ip> 1225
```

![Netcat connection to port 1225 with the flag masked](screenshots/8-netcat-port-1225-flag.png)
