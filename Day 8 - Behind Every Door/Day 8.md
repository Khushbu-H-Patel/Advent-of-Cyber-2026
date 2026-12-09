# Day 8: Behind Every Door

**Room:** https://tryhackme.com/room/directorybruteforcing-aoc2026-x8fj2k4rqp

## Objectives

- Explain what a "hidden" web page or folder actually is.
- Understand what directory brute-forcing means.
- Use a real brute-forcing tool to discover hidden pages on a website.
- Find an exposed configuration file and use it to log into an admin panel.

---

## Task 1 - Introduction

I started both machines: the attacker machine (AttackBox) and the lab machine.

![Virtual environment set up with the AttackBox and lab machine running](screenshots/1-environment-setup.png)

---

## Task 2 - What is a Hidden Folder, Really?

**Q:** What do we call it when a tool automatically tries thousands of possible folder or file names on a website to find ones the developer didn't link publicly?

**A:** `d******** *****-******g` [found from the task explanation itself]

---

## Task 3 - Brute-Forcing the Wareville Gazette

When I opened the site at the given URL, it looked like a normal local news site, "The Wareville Gazette".

![The Wareville Gazette home page](screenshots/2-wareville-gazette-site.png)

### Finding the hidden admin panel

**Q:** What is the path of the hidden admin panel that Gobuster discovered?

**A:** `/admin`

I ran Gobuster in directory mode with the `common.txt` wordlist to look for hidden folders:

```bash
gobuster dir -u http://<target-ip> -w /usr/share/wordlists/dirb/common.txt
```

Almost every result returned `403` (forbidden). The exception was `/admin`, which returned `301`, a redirect to `/admin/`. That means a real page exists there and it is worth checking.

![Gobuster results with /admin highlighted](screenshots/3-gobuster-admin.png)

I then went to `http://<target-ip>/admin/` and found a **Staff Login** page.

![Staff login page at /admin/](screenshots/4-admin-login.png)

### Finding the exposed config file

**Q:** What is the admin password disclosed in the `config.env` file?

**A:** `G**********!`

I ran Gobuster again with the `-x env` flag, which also tries every word with the `.env` extension:

```bash
gobuster dir -u http://<target-ip> -w /usr/share/wordlists/dirb/common.txt -x env
```

`.env` files are small settings files that many websites use behind the scenes to store things like database logins and admin passwords, so the site's own code can read them automatically. The results showed `/config.env` with status `200`.

![Gobuster results with /config.env highlighted](screenshots/5-gobuster-env.png)

I opened `http://<target-ip>/config.env` in the browser. It was publicly readable and contained the CMS username (`admin`) and password.

![config.env contents with the password masked](screenshots/6-config-env.png)

### Logging in to get the flag

**Q:** What is the flag value after logging in to the admin panel's dashboard?

I logged in at `/admin/` with the username and password from `config.env`. The dashboard then showed the flag.

![Staff dashboard with the flag masked](screenshots/7-admin-dashboard-flag.png)
