# Day 9: Next Door Neighbour

**Room:** https://tryhackme.com/room/idor-aoc2026-n8fbmwsa5v

## Objectives

- Understand what an IDOR is and why it happens.
- Spot a number in a web address that you are allowed to change.
- Read another user's private data by changing it.
- Understand why hiding the number does not fix anything.

---

## Task 1 - The Portal Has Been Busy

I started both machines: the attacker machine (AttackBox) and the lab machine.

![Virtual environment set up with the AttackBox and lab machine running](screenshots/day9-environment-setup.png)

---

## Task 2 - One Number Away

**Q:** What is the name of the parameter in the address bar that decides which account is displayed?

**A:** `user_id`

I opened the URL given in the task and logged in with McSkidy's credentials. The address bar showed the account page with the parameter at the end:

```
http://<target-ip>/account.php?user_id=54
```

That is how I found the parameter. The page showed McSkidy's own account.

![McSkidy's account page with user_id=54 highlighted in the URL](screenshots/day9-mcskidy-account-user-id.png)

**Q:** What flag is stored in the head of security's account notes?

I tried a few different numbers in the `user_id` parameter and could view other subscribers' accounts. The page only checks that I am logged in, not that the account belongs to me. As the task suggested, I then tried `1`, which belongs to the Gazette's own Head of Security. His private account notes contained the flag.

```
http://<target-ip>/account.php?user_id=1
```

![Head of Security's account page with the flag masked](screenshots/day9-head-of-security-flag.png)
