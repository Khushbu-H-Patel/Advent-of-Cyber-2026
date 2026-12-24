# Day 23: IAM Home Alone

**Room:** https://tryhackme.com/room/awssecurity-aoc2026-qajqc5u42z

## Objectives

- Enumerate IAM users, policies, and roles from the AWS Console.
- Understand what IAM role assumption ("Switch Role") does and perform it.
- Read objects out of an S3 bucket.
- Use the Lambda console Test feature to run a function.

---

## Task 1 - Introduction

I accessed the environment by clicking on the **Cloud Details** button, which gave me the AWS Console link and credentials for the lab account.

![Cloud Information panel with console link and credentials](screenshots/1-cloud-credentials.png)

---

## Task 2 - Enumeration

**Q:** How many IAM users are there in total in this account?

**A:** `6`

I searched for **IAM** in the search bar and opened the IAM service. In the left panel I clicked **IAM users** to see all the users: `000000000000`, `111111111111`, my own temporary account (`230193014503`), `echo`, `mcskidy` and `techo`.

![IAM users list showing 6 users](screenshots/2-iam-users-list.png)

---

## Task 3 - Finding a Way

**Q:** What is the name of the first role you found?

**A:** I clicked on the user assigned to me (the username from the Cloud Details panel), opened the **Permissions** tab and expanded **TempUserPolicy**. I scrolled down to the `sts:AssumeRole` statement, and that's where I found the first role, in the `Resource` field (`arn:aws:iam::230193014503:role/PowerPlantAuditRole`).

![TempUserPolicy with the sts:AssumeRole statement and PowerPlantAuditRole highlighted](screenshots/3-temp-user-policy-role-a.png)

---

## Task 4 - Escalation

**Q:** What is the access code you found inside the vault?

**A:** `T********9` (found in a `password.txt` file)

**Q:** What is the name of the second role, the one found in the vault file?

**A:** `PowerPlantOpsRole` (this answer can also be found in an `ops-access.txt` file)

To answer these two questions I followed the exact steps given in the task itself: I switched into `PowerPlantAuditRole`, used its permissions to inspect `PowerPlantOpsRole`'s policy, and found the second role's name in its `sts:AssumeRole` statement (`arn:aws:iam::230193014503:role/PowerPlantOpsRole`). The task's steps for reading the S3 bucket then led me to the vault files, `password.txt` and `ops-access.txt`.

![PowerPlantAuditAccess policy with the AssumeRole statement pointing to PowerPlantOpsRole](screenshots/4-audit-role-policy-role-b.png)

---

## Task 5 - Unlock

**Q:** What is the flag returned once the Power Plant is unlocked?

I followed the exact steps given in the task itself. After switching into `PowerPlantOpsRole`, I opened the **PowerPlantUnlock** Lambda function and used its **Test** feature. I first tested the event with an empty JSON body, which failed. I then added the access code I found in the vault as the `password` field and ran the test again. This returned `"status": "ACCESS GRANTED"`, every component listed as unlocked, and the flag.

![Lambda test succeeding with ACCESS GRANTED and the flag masked](screenshots/5-lambda-test-flag.png)
