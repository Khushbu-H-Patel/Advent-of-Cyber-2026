# Day 16: Footprints in the Snow

**Room:** https://tryhackme.com/room/loganalysis-aoc2026-84rlodr7fx

## Objectives

- Understand what SSH is and how remote authentication works.
- Learn how attackers perform password brute-force attacks against SSH services.
- Recognise brute-force activity inside authentication logs.
- Understand how to defend SSH servers against password attacks.

---

## Task 1 - Incident Detection

I started the lab machine by clicking the **Start Lab Machine** button.

![Virtual environment set up with the lab machine running](screenshots/1-environment-setup.png)

---

## Task 2 - Starting From the Basics

**Q:** What UID number do you see after running the `id` command on the compromised host?

**A:** `1**2`

From the AttackBox, I connected to the compromised host over SSH. The prompt changing to `analyst@cort-srv` shows the connection worked and I was on the compromised host.

```bash
ssh analyst@<target-ip>
```

![SSH connection to the compromised host](screenshots/2-ssh-login-compromised-host.png)

I then ran `id`, which verifies the identity of the current user. It displays the user ID, group ID and all supplementary group memberships. Here, `analyst` has UID `1002` and belongs to the `adm` and `sudo` groups.

```bash
id
```

![Output of the id command](screenshots/3-id-command.png)

---

## Task 3 - Threat Actor's Side

**Q:** Which tool do attackers regularly use for brute-force attacks?

**A:** `H***a`

---

## Task 4 - Ready to Detect

### Was the server under a brute-force attack?

**Q:** Was the server actually under a brute-force attack? (Yea/Nay)

**A:** `Y*a`

The log `/var/log/auth.log.1` has too many lines to read through, so I filtered it with `grep`.

1. **Failed attempts:** I searched for failed login attempts (`Failed password`). The file had many failed attempts from the same IP address, `192.168.130.54`, in just a few seconds.

2. **Successful logins:** To check whether the attacker got in, I searched for successful logins:

```bash
grep "Accepted password" /var/log/auth.log.1
```

The same IP address also had accepted logins. This means the attacker was successful and got into the system.

![Failed password attempts followed by the Accepted password results](screenshots/4-failed-and-accepted-passwords.png)

### The attacker's IP address

**Q:** Which IP address was used for the brute-force attack?

**A:** `1**.***.***.*4`, found in `auth.log.1` (see the screenshot above).

### Targeted users

**Q:** Which users were targeted by the brute-force attack? List them in alphabetical order.

**A:** `i*-****n`, `i*-*****p`, `i*-******t`

The logs show that the attacker targeted three user names. `it-admin` and `it-backup` appear as "invalid user", and `it-support` appears in the accepted logins.

![Log lines for the three targeted users highlighted](screenshots/5-targeted-users-highlighted.png)

### The account that exists

**Q:** Which of the user accounts actually exists on the system?

**A:** `i*-******t`

This is the only one of the three accounts with a successful login. The other two were logged as invalid users, so they do not exist on the system.

![Accepted password for it-support](screenshots/6-accepted-password-it-support.png)

### When the password was cracked

**Q:** When was the active user's password first cracked during the brute-force attack? (Format: YYYY-MM-DD HH:MM:SS)

**A:** `2***-**-** **:**:*9`

This is the timestamp of the first `Accepted password` entry for `it-support`.

![First Accepted password timestamp highlighted](screenshots/7-first-successful-login-time.png)

| Time (UTC, 2026-07-28) | Event |
|---|---|
| 10:27:29 | First `Accepted password` for `it-support` from `192.168.130.54`, so the password was cracked |
| 10:29:15 onwards | Rapid bursts of `Failed password` attempts from the same IP against `it-backup` and `it-admin` (invalid users) |
| 10:34:00 | Second `Accepted password` for `it-support` from the same IP |
