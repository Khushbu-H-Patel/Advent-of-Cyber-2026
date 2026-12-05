# Day 5: Open House

**Room:** https://tryhackme.com/room/osint-aoc2026-ux3m6ejgdy

## Objectives

- Understand what OSINT is and why attackers start there.
- Find pages a website did not intend you to visit.
- Read the hidden details stored inside a file.
- Follow a username to the person behind it.

---

## Task 1 - Everybody Got the Same Email

I started both machines from the task: the attacker machine (AttackBox) and the target (lab) machine.

![Virtual environment set up with the AttackBox and lab machine running](screenshots/1-environment-setup.png)

---

## Task 2 - Looking Up Wareville

### Question 1

**Q:** What is the name of the file that tells search engines which pages to skip?
**A:** `r*****.txt` (found in the task explanation itself)

### Question 2

**Q:** Which username is stored in the report's metadata?
**A:** `jfrostwood`

**Steps:**

1. Opened `http://<target-ip>/robots.txt`, which has a `Disallow: /archive` entry. This is a page the site owner did not want search engines to index.
2. Browsed to `http://<target-ip>/archive` and scrolled to the bottom, where there was a PDF report (`WarevilleGazetteAnnualReport2025.pdf`).
3. Downloaded the PDF and extracted its metadata with `exiftool`. The **Author** field held the username.

```bash
ls
exiftool WarevilleGazetteAnnualReport2025.pdf
```

![exiftool output with the Author field highlighted](screenshots/2-exiftool-author.png)

### Question 3

**Q:** Which member of Gazette staff does that username belong to?
**A:** `Jamie Frostwood`

I went back to the `/archive` page. The Contributor Archive lists each byline handle with the staff member it belongs to, and `jfrostwood` matched Jamie Frostwood.

![Contributor Archive page matching jfrostwood to Jamie Frostwood](screenshots/3-contributor-archive.png)
